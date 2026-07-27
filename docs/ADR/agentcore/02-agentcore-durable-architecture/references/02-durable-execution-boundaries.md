## 1. Restate owns execution durability, not your business history

Yes, with a terminology adjustment: Restate maintains an **execution journal**, not merely execution logs.

Restate uses that journal to remember:

- Which workflow handler is running.
- Which durable steps completed.
- Step results or result references.
- Timers, retries, failures, and backoff.
- Signals and cancellation.
- Where workflow execution should continue.

It should not replace:

- Your evidence and claim ledger.
- Business audit history.
- Chat transcripts.
- Product workflow state.
- Application logs, metrics, or traces.

| Information | Owner |
|---|---|
| “Agent A completed; execute gate A next” | Restate |
| “Claim C-12 is supported by evidence E-8” | Laravel/database |
| “Action A-32 was authorized and committed” | Laravel/database |
| “Agent A used 19,200 tokens and took 43 seconds” | Application telemetry |
| Token-by-token streamed output | Normally ephemeral |
| Completed agent transcript/checkpoint | Laravel/database or referenced artifact storage |

Restate may support telemetry integrations and operational inspection, but that does not make it your product telemetry or audit store.

---

## 2. Restate cannot see progress hidden inside an opaque Agent A call

If Restate sees this as one durable operation:

```typescript
await ctx.run("agent-a", () => runAgentA());
```

then its effective boundary is:

```text
agent-a started
    ↓
opaque Pi execution
    ↓
agent-a completed
```

If Node dies inside the opaque execution, Restate knows that the step did not complete, but it does not inherently know:

- Which Pi turns completed.
- Which assistant messages completed.
- Which tool calls ran.
- Which evidence was discovered.
- Which context should be used to continue.

Without application checkpointing, Agent A will be invoked again from its initial input.

Therefore, your concern is correct: **prior output-generation cost could be wasted**, although completed business actions should still survive if they were already committed through Laravel.

---

# Do not use only `beforeToolCall`

`beforeToolCall` is useful, but it is only one part of the persistence protocol.

It runs:

- After a complete assistant response has already been generated.
- After tool arguments have been validated.
- Before that specific tool executes.

It does not capture:

- Assistant turns that contain no tool calls.
- The completed assistant message itself.
- Completed tool results.
- End-of-turn context.
- Token and budget totals.
- A safe resumable transcript boundary.

Use three Pi integration points instead.

## 1. Agent event sink for transcript/checkpoint persistence

Persist completed agent events through the event callback supplied to `runAgentLoop`, or through `Agent.subscribe()`.

Particularly relevant events are:

```text
message_end
tool_execution_end
turn_end
agent_end
```

The safest resumable checkpoint is normally **`turn_end`**, because the assistant message and all of its tool-result messages are complete.

## 2. `beforeToolCall` for pre-execution authorization

Use it to:

- Recheck permitted actions.
- Check cancellation.
- Confirm scope and budget.
- Block an action that is no longer valid.
- Optionally create an action-attempt identity.

It should not itself be your complete persistence mechanism.

## 3. `ActionExecutor` around the actual effect

The tool implementation should use an action executor that:

```text
authorizes
  → claims idempotency
  → persists action_started
  → performs effect
  → validates result
  → persists action_completed/action_failed
```

This protects side effects if the process dies after the tool has taken effect but before Pi reaches `turn_end`.

---

# Recommended checkpoint granularity

Do not persist every token. Persist at complete semantic boundaries.

```text
Provider request starts
    ↓
tokens stream                    ← ephemeral
    ↓
assistant message completes
    ↓
tool calls execute               ← action-level journaling
    ↓
tool results complete
    ↓
turn_end                         ← resumable agent checkpoint
    ↓
next provider request
```

A checkpoint might contain:

```typescript
interface AgentCheckpoint {
  activationId: string;
  agentProfile: string;
  completedTurn: number;

  messages: AgentMessage[];       // or artifact reference
  projectionVersion: number;

  model: string;
  promptVersion: string;
  policyVersion: string;

  usedToolCalls: number;
  usedInputTokens: number;
  usedOutputTokens: number;
  accumulatedCost: number;

  status: "running" | "completed" | "interrupted";
}
```

For large transcripts, persist the messages in artifact/object storage and store only a reference in the database.

---

# Recovery behavior

Suppose Agent A has five turns:

```text
Turn 1 completed and checkpointed
Turn 2 completed and checkpointed
Turn 3 completed and checkpointed
Turn 4 provider request interrupted
```

Recovery becomes:

```text
Restate reinvokes Agent A
    ↓
Node loads Agent A checkpoint from Laravel
    ↓
Turns 1–3 are already present
    ↓
Node refreshes current evidence/actions
    ↓
Agent continues from the last complete turn
```

Only Turn 4’s incomplete provider work is lost.

Previously completed messages may still be sent as input context to the next provider request, so they can incur normal input-token costs again. Provider prompt caching may reduce this, but it should not be considered a durability guarantee.

The key difference is that you do not regenerate Turns 1–3 or lose their business effects.

---

# Incomplete turns should normally be discarded

Avoid treating an assistant message with unresolved tool calls as a resumable checkpoint.

For example:

```text
assistant message persisted
tool A completed
tool B started
process died
```

Restoring that exact provider transcript requires producing valid tool results for every tool call and reconciling Tool B. That can become complicated.

A simpler recovery policy is:

1. Persist individual messages and events for audit if desired.
2. Mark the last fully completed `turn_end` as the resumable checkpoint.
3. Preserve all completed domain actions independently.
4. Discard the incomplete transcript tail for model continuation.
5. Restart from the previous complete turn plus the refreshed ledger.
6. Let the agent replan.

This is another reason to default side-effecting tools to sequential execution.

---

# Cooperative persistence as an awaited barrier

Pi awaits its event sink/listeners. You can deliberately use `turn_end` persistence as a barrier:

```typescript
async function handleAgentEvent(event: AgentEvent) {
  if (event.type !== "turn_end") return;

  const result = await laravel.saveAgentCheckpoint({
    activationId,
    checkpointKey: `${activationId}:turn:${turnNumber}`,
    messages: currentMessages,
    counters,
    projectionVersion,
  });

  if (result.cancellationRequested) {
    abortController.abort();
  }
}
```

If Laravel is unavailable:

- Do not continue generating additional expensive turns.
- Fail or abort the activation.
- Let Restate retry it.
- Use an idempotent checkpoint key so an ambiguous HTTP retry is safe.

Do not make token-delta streaming wait for Laravel writes.

---

# How this composes with Restate

Conceptually:

```typescript
await ctx.run("agent-a", async () => {
  const checkpoint = await laravel.loadAgentCheckpoint({
    workflowId,
    agent: "agent-a",
  });

  if (checkpoint.status === "completed") {
    return checkpoint.resultReferences;
  }

  return runAgentA({
    checkpoint,

    onTurnCompleted: async (nextCheckpoint) => {
      await laravel.saveAgentCheckpoint(nextCheckpoint);
    },

    executeAction: async (action) => {
      return actionExecutor.execute(action);
    },
  });
});
```

If Restate invokes the callback again after an ambiguous failure, the callback first asks Laravel what has already completed.

This makes the callback itself re-entrant:

```text
Restate retries operation
    ↓
Node loads latest durable application checkpoint
    ↓
Node no-ops if already complete
or
Node continues from last safe turn
```

---

# An alternative: make every turn a Restate step

You could model Agent A as:

```typescript
while (!complete) {
  checkpointRef = await ctx.run(`agent-a-turn-${turn}`, () =>
    runOnePiTurn(checkpointRef)
  );
}
```

This lets Restate durably record each turn. It also gives Restate more control over retries.

However, it has costs:

- You are partially moving the agent loop into the workflow runner.
- Restate step history may contain more model-related data.
- You must carefully reconstruct Pi context between calls.
- It increases coupling between the agent kernel and Restate.

Given your desired ownership boundary, I would initially prefer:

> One Restate operation per bounded agent activation, with application checkpoints after each complete Pi turn.

That gives you fine enough recovery without making Restate the owner of agent state.

---

## Final clarification

Your statement is essentially correct, with this refinement:

> Restate durably owns the autonomous runner’s execution cursor. Laravel durably owns product state, action effects, and safe agent checkpoints. Pi owns the in-process model/tool loop.

Use:

- Pi events for complete-turn checkpoints.
- `beforeToolCall` for pre-execution policy and cancellation.
- `ActionExecutor` for durable side-effect handling.
- Laravel endpoints for persistence.
- Restate for retrying and continuing the runner.

With that structure, a failure does **not** require throwing away all of Agent A. At worst, you lose the currently incomplete provider turn rather than every completed turn and action.
