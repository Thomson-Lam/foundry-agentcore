## Direct answer

Your instinct is correct:

1. **The autonomous runner should live in Node**, alongside the Pi-based agent runtime.
2. **Durable execution should primarily wrap the runner/workflow**, not the internal stateful `Agent` instance.
3. Use the **core Restate TypeScript workflow/service primitives**, not a Restate agent SDK that would overlap or compete with Pi Agent Core.
4. Restate maintains an execution journal, but it should **not** become your chat transcript, evidence ledger, or application logging system.

The important qualification is that runner-level durability does not automatically make arbitrary side effects inside a Pi activation exactly-once.

---

# Recommended ownership split

```text
Laravel
├── Receives product request
├── Creates WorkflowInstance
├── Owns authorization and business rules
├── Owns resources/evidence/claims/actions
├── Exposes internal projection and command APIs
├── Records cancellation request
└── Starts/signals/cancels durable workflow

Restate
├── Owns execution cursor
├── Remembers completed durable steps
├── Handles retries, timers, suspension, and wake-up
├── Delivers cancellation
└── Re-invokes Node after interruption

Node
├── Contains Restate workflow implementation
├── Contains deterministic runner logic
├── Contains Pi Agent Core adapter
├── Instantiates bounded Agent A/B/C activations
├── Builds contexts from Laravel projections
└── Executes tools through Laravel APIs
```

Laravel dispatches the business workflow once. Restate becomes the execution coordinator after that. Node remains the actuator.

---

# Where the runner belongs

## Put it in Node

```typescript
async function runKnowledgeIngestionWorkflow(
  workflowId: string,
): Promise<void> {
  await runAgentA(workflowId);
  await checkIntermediateState(workflowId);
  await runAgentB(workflowId);
  await checkIntermediateState(workflowId);
  await runAgentC(workflowId);
}
```

That code belongs near the Pi integration because it can share:

- Agent profile definitions.
- Context construction.
- Model selection.
- Tool catalogs.
- Activation budgets.
- Cancellation propagation.
- Pi event translation.
- Common TypeScript types.
- `AgentActivationPort`.

Putting the sequence in PHP would split orchestration across two applications:

```text
PHP invokes A
Node returns
PHP determines B
PHP invokes B
Node returns
PHP determines C
```

That is workable, but PHP then becomes the real runner and must own retries, ambiguous responses, waiting, and cancellation between every activation. It defeats much of the value of introducing a durable Node execution layer.

Laravel should still be able to reject or redirect the workflow through its business APIs. It simply should not micromanage the execution cursor.

---

# Where durability functions

Durability exists at three different levels.

| Level | Owner | Guarantee |
|---|---|---|
| **Workflow/runner durability** | Restate | Remembers that Agent A completed and that Agent B should run next; handles retries, timers, waiting, and cancellation. |
| **Activation durability** | Restate + Node | A bounded Agent A invocation is retried or replaced if the Node worker dies. The activation is re-entered rather than resumed from a JavaScript continuation. |
| **Action durability** | Laravel ledger + idempotent APIs | Prevents completed or partially completed business side effects from being duplicated when an activation is retried. |

The durable execution is therefore **primarily on the runner**, but the side effects performed by agents still need action-level durability.

## What Restate can remember

Conceptually:

```typescript
await durableStep("agent-a", () => runAgentA(workflowId));
await durableStep("ledger-gate-a", () => checkLedger(workflowId));
await durableStep("agent-b", () => runAgentB(workflowId));
await durableStep("ledger-gate-b", () => checkLedger(workflowId));
await durableStep("agent-c", () => runAgentC(workflowId));
```

If `agent-a` has completed and the process dies before `agent-b`, Restate does not need to rerun `agent-a`.

However, if the Node process dies **inside** `agent-a`, the Pi model stream and in-memory loop cannot generally resume at the exact instruction where they stopped. Restate will rerun or replace that bounded activation.

That is safe because:

- Agent A reconstructs context from Laravel.
- Completed tool actions are already in the action ledger.
- Repeated action requests use idempotency keys.
- The new activation observes completed evidence.
- The agent replans from current state.

---

# Do not make the Pi `Agent` itself durable

Avoid trying to serialize and restore:

- An active Pi `Agent` object.
- Its pending promises.
- An in-progress provider stream.
- In-memory steering queues.
- JavaScript closures.
- Hidden model reasoning.

Instantiate an agent for a bounded activation:

```typescript
async function runAgentA(workflowId: string) {
  const projection = await laravel.getAgentProjection(workflowId);

  return agentActivationPort.execute({
    workflowId,
    profile: "research",
    projection,
    maxTurns: 6,
    maxToolCalls: 10,
    timeoutMs: 120_000,
  });
}
```

Then discard it after the activation completes. The durable objects are the workflow, activation, task, evidence, claim, and action records—not the `Agent` instance.

---

# Restate workflow versus agent SDK

Your proposed choice is appropriate:

> Use Restate’s core TypeScript workflow/service functionality and keep Pi as the agent framework.

A Restate agent SDK would likely introduce opinions around:

- Agent state.
- Model invocation.
- Tool calls.
- Conversation persistence.
- Agent loops.
- Durable agent semantics.

Those are exactly the mechanics you have already selected Pi Agent Core to provide or intend to own through your adapter.

The clean composition is:

```text
Restate workflow
    ↓ invokes
AgentActivationPort
    ↓ implemented by
PiAgentCoreAdapter
    ↓ tools call
Laravel Action API
```

Do not stack two agent abstractions unless a specific Restate agent capability proves impossible to reproduce cleanly with its core workflow primitives.

Exact Restate APIs may name these constructs workflows, services, handlers, durable runs, or durable side effects, but the architecture should remain the same: **one Restate workflow per long-lived autonomous process, with bounded Pi activations as durable execution steps.**

---

# Example shape

Illustrative rather than exact Restate syntax:

```typescript
const knowledgeIngestionWorkflow = restate.workflow({
  name: "knowledge-ingestion",

  handlers: {
    run: async (ctx, input: { workflowId: string }) => {
      await ctx.run("agent-a", async () => {
        return runBoundedAgent({
          workflowId: input.workflowId,
          profile: "research",
        });
      });

      const gateA = await ctx.run("gate-after-agent-a", async () => {
        return laravel.evaluateWorkflowGate({
          workflowId: input.workflowId,
          gate: "research-complete",
        });
      });

      if (!gateA.proceed) {
        return { status: gateA.status };
      }

      await ctx.run("agent-b", async () => {
        return runBoundedAgent({
          workflowId: input.workflowId,
          profile: "document-ingestion",
        });
      });

      const gateB = await ctx.run("gate-after-agent-b", async () => {
        return laravel.evaluateWorkflowGate({
          workflowId: input.workflowId,
          gate: "ingestion-complete",
        });
      });

      if (!gateB.proceed) {
        return { status: gateB.status };
      }

      await ctx.run("agent-c", async () => {
        return runBoundedAgent({
          workflowId: input.workflowId,
          profile: "reconciliation",
        });
      });

      return { status: "completed" };
    },
  },
});
```

The actual Restate SDK may impose specific rules around `ctx.run`, service calls, retries, and cancellation. The important design property is that provider calls and arbitrary HTTP side effects are placed in Restate-approved nondeterministic execution boundaries.

---

# Agent tool calls inside a durable activation

Suppose Agent A performs three tools:

```text
search_company
fetch_registry_record
propose_claim
```

Restate may see Agent A as one durable step. It does not necessarily journal each internal Pi tool call as its own Restate operation.

Therefore, tools still go through your application action boundary:

```typescript
async function executeAction(input: DomainAction) {
  return laravel.post("/internal/agent/actions/execute", {
    workflowId: input.workflowId,
    activationId: input.activationId,
    actionAttemptId: input.actionAttemptId,
    idempotencyKey: input.idempotencyKey,
    expectedStateVersion: input.expectedStateVersion,
    action: input.action,
  });
}
```

If Agent A dies after Laravel commits `propose_claim`, the replacement Agent A sees that claim in the next projection and should not propose it again. Even if it does, Laravel handles the idempotency key or duplicate semantics.

This is where the real side-effect safety lives.

---

# Session persistence for autonomous agents

This should be a much smaller problem than it appears.

Autonomous Agent A, B, and C should not primarily communicate through session transcripts:

```text
Agent A transcript → Agent B transcript → Agent C transcript
```

They should communicate through the blackboard:

```text
Agent A
  → Resources / Evidence / Claims / Attempts
  → Agent B reads updated projection
  → More resources/evidence/claims
  → Agent C reads updated projection
```

Each bounded agent receives:

- Current task.
- Relevant resources.
- Existing evidence and claims.
- Outstanding contradictions.
- Prior failed attempts.
- Permitted actions.
- Budgets and policies.

It does not need the complete conversational reasoning of earlier agents.

## Persist per-activation metadata

A useful activation record might contain:

```text
activation_id
workflow_id
agent_profile
task_id
input_projection_version
model
prompt_version
policy_version
status
started_at
completed_at
turn_count
tool_call_count
token_usage
cost
result_artifact_ids
error_category
```

You may optionally retain the complete Pi transcript for debugging and evaluation, but it should be treated as an audit artifact—not workflow state.

For large or sensitive transcripts, store an artifact reference rather than passing the full content through the durable workflow journal.

---

# Are you logging to the Restate server?

## Restate automatically journals execution

Restate needs to persist information such as:

- Workflow invocation and identity.
- Completed durable steps.
- Step results or references.
- Failures and retry state.
- Timers and suspensions.
- Signals and cancellation.
- Service/workflow calls.
- Execution progress.

You do not manually use Restate as a generic logging database. Its journal exists so it can reconstruct durable execution.

## Keep three records separate

| Record type | Storage |
|---|---|
| **Restate execution journal** | Restate server/platform |
| **Domain ledger and workflow state** | Laravel/database |
| **Application logs and traces** | Normal logger/OTel/APM system |

For example:

```text
Restate:
  "step agent-a completed"

Laravel:
  "evidence E-123 supports claim C-456"
  "action A-789 was authorized and completed"

Application telemetry:
  "Agent A used model X, 4 turns, 18,200 tokens, 42 seconds"
```

Restate’s server or UI may expose invocation history for operational diagnosis, but it should not be your primary log aggregation system.

## Do not journal unnecessary payloads

Avoid placing the following directly in Restate workflow inputs or step results unless needed:

- Entire uploaded documents.
- Full evidence corpora.
- Long model transcripts.
- Token-by-token output.
- Secrets or provider credentials.
- Large tool results.

Prefer references:

```typescript
return {
  activationId,
  outputArtifactIds: ["artifact-123"],
  createdClaimIds: ["claim-456"],
  resultingProjectionVersion: 42,
};
```

This keeps the Restate journal small and avoids duplicating sensitive domain data.

---

# Cancellation

The cancellation path should be:

```text
User/internal action
    ↓
Laravel records cancellation_requested
    ↓
Laravel signals/cancels Restate workflow
    ↓
Restate notifies active Node handler
    ↓
Node aborts Pi with AbortController
    ↓
Pi propagates signal to active tool
    ↓
Laravel rejects new actions for cancelled workflow
```

The runner should check cancellation:

- Before starting each agent.
- Before every provider request.
- Before each tool effect.
- After each activation.
- Before advancing to the next workflow phase.

Restate provides the durable delivery of the cancellation intent. Laravel provides authoritative business enforcement.

---

## Final architecture

```text
PHP/Laravel
    = domain authority and initial dispatcher

Restate workflow implemented in Node
    = durable autonomous runner

Pi runAgentLoop inside bounded Node activations
    = nondeterministic agent execution

Laravel ActionExecutor endpoints
    = durable business effects

Restate journal
    = operational execution history

Laravel ledger
    = authoritative product history
```

So yes: **runner and agents together in Node, durability at the runner level, and application-level durability at every side-effecting action.**

The “single dispatcher and actuator” simplification is directionally correct, with a slight terminology adjustment:

- Laravel is the **domain dispatcher**.
- Restate is the **durable execution coordinator**.
- Node is the **workflow and agent actuator**.
