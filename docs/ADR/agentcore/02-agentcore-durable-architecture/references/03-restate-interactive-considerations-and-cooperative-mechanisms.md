## Short answer

### Interactive agents

Use the **same agent kernel, action boundary, and checkpoint format**, but not necessarily the same Restate workflow wrapper.

An interactive user turn is already naturally bounded:

```text
user submits message
    ↓
agent streams response
    ↓
tools execute
    ↓
assistant message/widget completes
    ↓
wait for next user input
```

That human-input boundary gives you a natural durable checkpoint. For the initial implementation, I would keep interactive turns request-scoped and persist their final state through Laravel rather than immediately placing Restate in the streaming path.

Using Restate for interactive turns is reasonable later—or immediately if surviving disconnects/deployments is a firm requirement—but it introduces a separate problem: **durable execution does not automatically provide live token delivery to the connected browser**.

### Laravel update volume

**10–50 short internal API calls per autonomous workflow is not inherently a Laravel scaling problem.** At agent speeds, that is a modest request rate. The important questions are payload size, transaction contention, idempotency, and whether you are persisting at meaningful boundaries rather than per token.

---

# A. Interactive durability

## Reuse the execution layer, not necessarily the coordinator

```text
                              AgentActivationPort
                                      ▲
                     ┌────────────────┴───────────────┐
                     │                                │
InteractiveTurnCoordinator              AutonomousWorkflowCoordinator
request-scoped or durable                Restate workflow
                     │                                │
                     └──────────── Pi adapter ────────┘
```

Both surfaces can share:

- Pi context construction.
- Model registry and selection.
- Tool definitions.
- `ActionExecutor`.
- Policy enforcement.
- Cancellation integration.
- Turn checkpoint format.
- Usage and cost accounting.
- Pi-to-domain event translation.

They do not have to share the same lifecycle wrapper.

## Recommended initial interactive model

```text
1. Laravel authenticates and creates Turn record
2. Frontend connects to Node with turn ticket
3. Node loads conversation projection
4. Node runs bounded Pi activation
5. Node streams transient deltas directly
6. Tools call Laravel idempotently
7. Node finalizes completed assistant turn through Laravel
8. Node exits and waits for the next user request
```

The Laravel conversation record gives you durable recovery between user turns. If Node dies mid-response:

- The active turn is marked interrupted or remains incomplete.
- Completed business actions remain committed.
- The partial token stream can be discarded.
- The user retries or the system regenerates from the last complete turn.

For a normal chat interaction, this is often an acceptable durability contract.

## When Restate is justified for interactive turns

Use Restate if you need one or more of these guarantees:

- The agent continues after the browser disconnects.
- A turn survives a Node deployment or worker crash automatically.
- Users can reconnect and observe an in-progress turn.
- Interactive agents perform expensive multi-step tool work.
- Explicit cancellation must reach the correct worker across replicas.
- Duplicate user submissions must resolve to exactly one logical turn.
- Concurrent turns on the same conversation must be serialized.
- Some “interactive” turns may run for several minutes.

Because Restate is already present for autonomous workflows, its incremental operational cost is lower. The remaining complexity is live event delivery.

## Recommended Restate granularity

If you add it, use **one Restate workflow/invocation per user turn**, not one indefinitely running workflow for the entire conversation.

```text
Conversation
├── Turn T1 → Restate invocation T1
├── Turn T2 → Restate invocation T2
└── Turn T3 → Restate invocation T3
```

Laravel remains authoritative for conversation state. The stable `turn_id` becomes the Restate invocation/workflow identity and idempotency key.

Avoid putting a conversation into one workflow that waits indefinitely for every future user message unless you specifically need conversation-level serialization through Restate.

---

# Restate does not solve browser streaming by itself

A durable worker and an active browser connection are separate concerns:

```text
Restate worker executes turn
             │
             ├── durable result/checkpoints
             │
             └── transient token events
                         ↓
                  connected browser
```

If the Node process directly serving SSE is also executing the turn, streaming is easy—but a crash breaks both.

If Restate can schedule the turn on any worker, the connected gateway needs a way to receive events from that worker:

- Mercure.
- Centrifugo.
- NATS/Redis pub-sub.
- A durable event stream.
- A platform-specific subscription mechanism.
- Persisted chunk polling, although that is usually undesirable.

This is the main reason not to place Restate in interactive execution immediately.

A practical compromise is:

- Restate durably executes the turn.
- Token deltas are best-effort.
- Completed messages are persisted in Laravel.
- If the stream breaks, the frontend reconnects and retrieves the final completed message when available.

If seamless token-stream reconnection is mandatory, then a realtime delivery layer becomes justified.

---

# Recommended durability levels by interaction type

| Interaction | Recommended durability |
|---|---|
| Short chat response with no side effects | Laravel turn record; request-scoped Pi execution |
| Chat response with ordinary idempotent tools | Laravel turn record + `ActionExecutor` |
| Long research triggered from chat | Chat creates autonomous Restate workflow; return progress widget |
| Document ingestion triggered from widget | Persist upload; start autonomous workflow; do not hold chat request open |
| Multi-minute interactive agent with expensive work | Restate-backed turn plus realtime event delivery |
| Voice session | Persist transcript/events independently; process final structured extraction as bounded activation |
| Widget submission | Laravel transaction is the durable boundary |

A useful pattern is to move long work out of chat:

```text
User: "Analyze these financial statements"
    ↓
Chat tool creates durable ingestion workflow
    ↓
Assistant renders progress widget
    ↓
Autonomous Restate workflow performs analysis
    ↓
Result becomes available to later chat turns
```

This gives the user responsive interaction without turning every stream into a long-lived durable workflow.

---

# B. Are 10–50 Laravel calls per workflow sustainable?

Yes.

Suppose a workflow makes 50 calls over five minutes:

```text
50 / 300 seconds = 0.17 requests per second per active workflow
```

Even 100 simultaneously active workflows would produce roughly 17 requests per second at that rate. That is not intrinsically demanding for a properly deployed Laravel API and SQL database.

You should load-test your actual payloads and transactions, but the call count itself is not alarming.

## The real risks

### 1. Writing on every token

Do not do this:

```text
token delta → Laravel POST
token delta → Laravel POST
token delta → Laravel POST
```

Token streaming belongs in the transient delivery and telemetry layer.

### 2. Excessively granular lifecycle updates

Do not separately persist:

```text
assistant message started
assistant token received
assistant thinking updated
tool execution announced
tool progress changed
```

Persist completed semantic units instead.

### 3. Updating one hot row repeatedly

Repeatedly updating the same `workflow` row can create contention if several agents act concurrently.

Prefer:

- Append-only action/checkpoint records.
- An occasional projected status update.
- Optimistic concurrency through `state_version`.
- Indexed workflow and activation IDs.

### 4. Large request payloads

Do not repeatedly POST complete document text or the entire historical transcript.

Use:

- Artifact IDs.
- Incremental message/checkpoint records.
- Object-storage references.
- Context projections fetched once per activation.
- Batched result references.

---

# Reduce calls without weakening durability

## One checkpoint call per completed turn

Instead of POSTing every Pi event:

```http
POST /internal/agent/activations/{id}/checkpoints
```

```json
{
  "checkpoint_key": "activation-123:turn:4",
  "turn": 4,
  "assistant_message": {},
  "tool_results": [],
  "usage_delta": {},
  "projection_version": 19,
  "status": "running"
}
```

That single request can persist:

- Completed assistant message.
- Completed tool-result messages.
- Usage delta.
- Cost delta.
- Turn count.
- New resumable checkpoint.
- Cancellation response.

## Action calls remain separate

Side-effecting actions need their own request-response boundary because the model needs their results:

```http
POST /internal/agent/actions/execute
```

This is not merely logging overhead. It is the business operation itself.

If Laravel performs the complete action, it can authorize, execute, and journal it in one request.

If Node performs an external effect, you may need:

```text
begin action → Node effect → complete action
```

Use that only for meaningful external effects.

## Batch low-value records

At activation completion, send:

- Aggregate token usage.
- Model call metadata.
- Non-critical event summaries.
- Evaluation metadata.

Do not synchronously persist every telemetry detail.

---

# Laravel-specific considerations

Laravel is fully capable of serving this internal command API.

Optimize only when measurements justify it:

- Reuse HTTP connections from Node.
- Keep internal endpoints narrow and fast.
- Avoid expensive middleware irrelevant to service requests.
- Use service-to-service authentication.
- Index workflow, activation, action, and idempotency columns.
- Keep DB transactions short.
- Store large artifacts outside ordinary rows.
- Scale Laravel workers horizontally.
- Consider Laravel Octane only if profiling shows framework boot overhead matters.

Redis would not eliminate the authoritative database writes and is not needed merely to make Laravel faster. A cache would also be dangerous for policy and workflow state if it became a second authority.

---

# Recommended decision

## Initial implementation

### Autonomous

```text
Restate workflow
  → bounded Pi activation
  → checkpoint each completed turn through Laravel
  → execute actions through Laravel
```

### Interactive

```text
request-scoped bounded Pi turn
  → direct HTTP streaming
  → execute actions through Laravel
  → one completed-turn persistence call
```

Both share the same `AgentActivationPort`, `ActionExecutor`, checkpoint schema, policies, and Pi adapter.

## Add Restate to interactive turns when required

Do so when you need survival across disconnects/deployments or long-running interactive work. At that point, explicitly choose a live event-delivery mechanism rather than assuming durable execution also provides reconnectable token streaming.

So the right principle is:

> Use the same product and agent abstractions for both surfaces, but apply durable workflow orchestration only where the cost of restarting a bounded interaction exceeds the complexity of durable execution and reconnectable streaming.
