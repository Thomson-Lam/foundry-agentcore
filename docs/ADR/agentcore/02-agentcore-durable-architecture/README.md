# Proposed architecture integration with backend & frontend 

This architecture decision record details runtime architecture, durable execution design for autonomous, longer running workflows, and the
rationale detailing designing and building the agent runtime taking into account Foundry's existing core Laravel backend and Next frontend.

## Decisions 

- Use `restate` workflows as the durable execution runner. 
- Keep all business logic on Laravel and use the Node runtime as an agent microservice. 
- **Laravel remains as the central backend and access to the agent runtime is gated through auth on the Laravel backend; only the Laravel backend has access to the DB.**
- Both autonomous agents and interactive agents implement cooperative update/cancellation with the DB through the Laravel backend.
- Use 2 different durable execution strategies to ensure crash-proof execution with agents:
  - interactive agents - turn based cooperative update/sync between DB persistence (through Laravel) and the client 
  - autonomous workflow - use Restate to make the core bounded ReAct agent runner durable
- The durable platform should wrap **bounded agent activations**, not try to checkpoint Pi’s model stream or internal reasoning after every token.
- For autonomous workflows, the backend kicks off to the agent runtime; for interactive agents, auth is done via JWT ephemeral token assigning and validation, and responses are streamed directly between the frontend to the agent runtime.

## Goals 

- Integrate into the existing backend as seamlessly as possible without requiring 
- Implement durable execution for the long running workflows (must).
- Be able to implement evals and telemetry into the system easily.
- Support both autonomous and interactive agents without drawbacks.

## Proposed separation of concerns

```
                        ┌──────────────────────────┐
                        │ Existing SQL database    │
                        │ domain source of truth   │
                        └────────────▲─────────────┘
                                     │ Laravel-only DB access
                                     │
┌──────────┐     ┌───────────────────┴───────────────────────┐
│ Frontend │────▶│ Laravel backend                           │
└──────────┘     │                                           │
                 │ • user/tenant authorization               │
                 │ • business rules                          │
                 │ • workflow and conversation records       │
                 │ • evidence/claim/action ledger APIs       │
                 └──────────────┬────────────────────────────┘
                                │ invokes via Restate HTTP ingress
                                ▼
                 ┌───────────────────────────────────────────┐
                 │ Restate Server (& durable storage)        │
                 │                                           │
                 │ • retries and timers                      │
                 │ • workflow lifecycle                      │
                 │ • cancellation/signals                    │
                 │ • durable execution journal               │
                 │ • activation scheduling                   │
                 └──────────────┬────────────────────────────┘
                                │ proxies to your service
                                ▼
                 ┌───────────────────────────────────────────┐
                 │ Node agent (micro)service                 │
                 │                                           │
                 │ • PiAgentCoreAdapter                      │
                 │ • AgentActivationPort                     │
                 │ • autonomous durable worker handlers      │
                 │ • ActionExecutor PHP client               │
                 └───────────────────────────────────────────┘
```

The resulting ownership boundary is:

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

- Laravel decides what is true and permitted, and all access to LLM agents sit behind the Laravel backend.
- The durable platform decides what execution should resume.  
- Node connects those responsibilities as the dumb executor without owning the product database, because we should separate the agentic application from the business logic.

3 types of logs are produced from this architecture:

1. durable execution journal maintained by Restate for crash proof durable execution of autonomous workflows. 
2. Tokens streamed from the working agent  
3. domain data - customer resources, evidence, claims, approvals, workflow statuses for both autonomous and interactive agents.

| Event category | Destination | Examples |
|---|---|---|
| **Transient Pi streaming events** | Browser/telemetry | text deltas, thinking updates, tool progress |
| **Durable-platform execution history** | Restate | activation started, retry scheduled, timer fired, cancellation received |
| **Product-domain audit events** | Laravel/database | claim proposed, evidence recorded, action authorized, confirmation requested |

## Restate Durable Execution Specifications for autonomous workflows

### What is durable execution and why do we need it for our autonomous workflow?

**Durable execution** means every step your agent takes (LLM calls, tool executions, decisions) is recorded in a **journal**. 

If the process crashes mid-run:

1. Restate detects the failure and restarts the handler
2. Already-completed steps are **replayed from the journal** (not re-executed)
3. Execution resumes from the first incomplete step

Long-running agents are especially vulnerable because they:

- Make **expensive LLM calls** - without durability, a crash means paying for them again
- Execute **side-effecting tools** (booking, sending emails, writing to DBs) — without durability, these can be duplicated on retry
- Run for **minutes or hours** — far beyond typical HTTP timeout windows
- May need to **pause and wait** for human approvals or external events

Without durable execution, a single network blip or server restart means starting the entire agent from scratch and burning tokens for nothing.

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

### Integrating Restate (durable execution) into our autonomous agent workflow

We will only use Restate for our autonomous workflow. Mostly likely, the bounded ReAct agent workflow will look something like this:

```text
request comes in --> kickoff --> runner runs agent A --> agent A completes --> agent B
--> agent C 
```
```
```

The most reasonable approach here is to avoid all graph based frameworks, FSM models, and directly wire this execution model using async/await on the durable execution platform directly in code:

```typescript
async function runKnowledgeIngestionWorkflow(
  workflowId: string,
): Promise<void> {
  await runAgentA(workflowId); // runAgent --> light wrapper around pi-agent-core's ReAct loop
  await checkIntermediateState(workflowId);
  await runAgentB(workflowId);
  await checkIntermediateState(workflowId);
  await runAgentC(workflowId);
}
```

The code we write on the Node server is the runner itself; this gives us basically everything we need from a stable graph based execution framework can offer when we have an underlying durable execution platform while enabling us to sidestep most of the pain points of needing to wire abstractions specifically for our infra and use case.
The runner lives in Node alongside the Pi-based agent runtime. *We are wrapping the runner and not the internal stateful `Agent` instance using the core Restate TypeScript workflow/service primitives, not using a Restate Agent SDK that would overlap with Pi Agent Core.* 

This runner orchestration code belongs near the Pi integration because it can share:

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

Which is fine, but then PHP becomes the real runner and must own retries, response invalidation, waiting and cancellation, which must all be addressed over the network, and defeats much of the value in introducing a durable Node execution layer. Laravel should still be able to reject, redirect or kick off an autonomous workflow or allow permissions for an interactive agent through its business APIs, but not letting the Laravel backend micromanage the execution details is the right level of abstraction and separation.

Durability exists at three different levels with this application of Restate:

| Level | Owner | Guarantee |
|---|---|---|
| **Workflow/runner durability** | Restate | Remembers that Agent A completed and that Agent B should run next; handles retries, timers, waiting, and cancellation. |
| **Activation durability** | Restate + Node | A bounded Agent A invocation is retried or replaced if the Node worker dies. The activation is re-entered rather than resumed from a JavaScript continuation. |
| **Action durability** | Laravel ledger + idempotent APIs | Prevents completed or partially completed business side effects from being duplicated when an activation is retried. |

This means Restate remembers:

```typescript
await durableStep("agent-a", () => runAgentA(workflowId));
await durableStep("ledger-gate-a", () => checkLedger(workflowId));
await durableStep("agent-b", () => runAgentB(workflowId));
await durableStep("ledger-gate-b", () => checkLedger(workflowId));
await durableStep("agent-c", () => runAgentC(workflowId));
```

If `agent-a` has completed and the process dies before `agent-b`, Restate does not need to rerun `agent-a`. However, if the Node process dies **inside** `agent-a`, the Pi model stream and in-memory loop cannot generally resume at the exact instruction where they stopped. Restate will rerun or replace that bounded activation.

That is a design choice, and because:

- Agent A can reconstruct context from Laravel.
- Completed tool actions are already in the action ledger.
- Repeated action requests will likely use idempotency keys.
- The new activation observes completed evidence.
- The agent replans from the current state.


### Rationale for runner-level durability over durable agent instances

The durable boundary should be the workflow runner and its bounded activations—not an in-process Pi Agent instance.

Making the Agent itself durable would require recovering the logical equivalent of transient process state such as:

- The active Pi Agent object and transcript.
- Pending asynchronous operations.
- An in-progress provider stream.
- In-memory steering and follow-up queues.
- Active tool executions.
- Runtime callbacks and closures.
- Partially generated model output.

Some of this state is inherently non-resumable. Provider streams cannot generally be continued after a process failure, and internal model reasoning is neither
accessible nor a suitable source of workflow truth. Durable execution platforms journal completed operations; they do not preserve arbitrary JavaScript heap state or
network streams.

The Node agent runtime should therefore be operationally stateless between activations. During an activation, the Pi agent may maintain temporary in-memory state, but
authoritative state remains outside the agent:

- Restate owns the durable workflow cursor, retries, timers, and cancellation.
- Laravel owns resources, evidence, claims, tasks, actions, approvals, and workflow projections.
- Optional agent checkpoints preserve the last completed turn or transcript reference.
- Side-effecting tools use idempotent, journaled actions through the business backend.

On recovery, the runner does not restore the previous Agent object. It creates a new bounded agent from the latest state updated/synced in the backend and (when possible) the
last completed turn checkpoint:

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

The agent is discarded after the activation completes. The durable objects are the workflow, activation, task, evidence, claim, approval, and action records—not the
runtime Agent instance.

Cooperative persistence provides recovery at safe semantic boundaries:

- Completed actions are journaled before and after their effects.
- Completed turns may be checkpointed through the business backend.
- Cancellation and budget state are checked between turns and actions.
- An interrupted activation is re-entered from the latest durable projection.

This does not guarantee byte-for-byte continuation of an interrupted provider response. At worst, the current incomplete turn may need to be regenerated, but this means we can produce the same persistence and resumption mechanism as with granular durable agents without the additional overhead and friction specified above. It does
ensure that completed business work survives and that recovery does not depend on serializing ephemeral runtime state.

### **Session persistence for autonomous workflows**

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

It does not need the complete conversational reasoning of earlier agents, so persistence is simply checkpointing, which will become a single line of code calling a function on the runner.

## 1. Autonomous workflow 

### Start flow

1. Laravel creates the product-level `WorkflowInstance`.
2. Laravel commits any initial resources/tasks to its database.
3. Laravel starts the durable workflow using the product workflow ID as an idempotent start key.
4. The durable worker invokes one or more bounded Pi activations.
5. Each activation loads a projection from Laravel.
6. Pi tools invoke Laravel command endpoints through `ActionExecutor`.
7. Laravel validates and commits evidence, claims, and actions transactionally.
8. The durable workflow either schedules more work, waits for input, or completes.

```text
Laravel transaction
├── create WorkflowInstance
├── record initial tasks/resources
└── create workflow-start outbox entry
          │
          ▼
Durable coordinator (Restate)
├── load projection from Laravel
├── derive next task/profile
├── invoke bounded Pi agent
├── commit actions through Laravel
├── checkpoint activation outcome
└── continue, wait, or finish
```

## 3. Interactive agents (chat agents)

We can reuse the same underlying harness and runtime:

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
- action boundary and tool permission framework/system.
- `ActionExecutor`.
- Policy enforcement.
- Cancellation integration.
- Turn checkpoint format.
- Usage and cost accounting.
- Pi-to-domain event translation.

But not the same lifecycle management, same API surface, and resources/scopes/action boundaries for the respective agents.

### Proposed flow (client usage)

1. Laravel issues a short-lived ticket.
2. The browser streams directly from Node.
3. A reverse proxy routes the request and handles TLS.
4. Node calls Laravel for business operations and persistence.

```text
1. Frontend → Laravel
   POST /api/chat/start

2. Laravel
   • authenticates user
   • validates conversation access
   • creates turn/user-message record
   • returns short-lived signed turn ticket

3. Frontend → reverse proxy → Node
   POST /agent/chat/turns/{turnId}/stream
   Authorization: Bearer <ticket>

4. Node
   • verifies ticket
   • loads context projection from Laravel
   • runs bounded Pi activation
   • streams response to browser
   • invokes Laravel for tools/business actions
   • persists completed assistant result through Laravel
```


The Laravel conversation record gives you durable recovery between user turns. If Node dies mid-response:

- The active turn is marked interrupted or remains incomplete.
- Completed business actions remain committed.
- The partial token stream can be discarded.
- The user retries or the system regenerates from the last complete turn.

For a normal chat interaction, this is an acceptable durability contract, so Restate is not needed for interactive 
agents. See rationale below.

### Rationale

An interactive user turn is naturally bounded:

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


- That human-input boundary gives us a natural durable checkpoint. 
- We should keep interactive turns request-scoped and persist their final state through Laravel rather than immediately placing Restate in the streaming path. 
- using Restate for the interactive agents introduces diminishing returns like complications with streaming responses.

Because most of what we do with the chat agent are more digestible and short running, we do not need 
an entire durable execution infra platform. Durable execution for chat agents introduce diminishing returns, and 
we should only make it Restate-backed when the turn itself must survive disconnection or process failure and cannot reasonably be restarted.

```text
Chat turn
  ├── answer/question/widget → complete normally
  └── expensive or critical task
        → start Restate workflow
        → return workflow/progress widget
        → persist result through Laravel
        → expose result to subsequent chat turns
```


### Rationale for HTTP (SSE) over WebSocket 

Normal chat generation is primarily:

```text
client request → server event stream
```

A streaming `fetch()` response using SSE framing or NDJSON is usually simpler than a WebSocket:

- Supports `Authorization` headers.
- Works with ordinary HTTP infrastructure.
- Easier cancellation through `AbortController`.
- No separate bidirectional connection protocol.
- Widget submissions can remain normal HTTP requests.

We should use WebSockets only if you need sustained bidirectional traffic, such as low-latency voice control or multiple concurrent control messages.

### Rationale for JWT validation

The Node service does not need to call Laravel on every connection if the ticket is independently verifiable. The model is:

- Laravel signs with a private key.
- Node verifies with a public key or JWKS.
- Node cannot mint valid user tickets.

For the initial system, we should keep the ticket short-lived (30–120 seconds) for connection establishment, plus an idempotent `turn_id`. Node can optionally perform one Laravel authorization/introspection request when opening the connection, and compared with model latency, cost is negligible.

## 4. Rationale for Laravel-only database access

The choice for gating the DB to be Laravel-only has the following advantages:

- One authoritative implementation of business rules.
- No duplicated ORM models or schema assumptions.
- Laravel retains tenant and authorization enforcement.
- Agent actions use the same validations as ordinary product actions.
- Database migrations remain owned by one application.
- Node can be replaced without untangling database writes.

The tradeoffs become:

- Every state-changing tool becomes a network call.
- Laravel availability becomes part of agent availability.
- Internal API versioning matters.
- Poorly designed endpoints can create excessive round trips.

The network overhead is unlikely to matter relative to LLM latency, and the consistency tradeoff is worth it.

## 5. Cooperative Cancellation (conversely, update)

Proposed flow:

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

From Laravel: 

1. Laravel records `cancellation_requested`.
2. Laravel signals/cancels the durable workflow.
3. The active Node activation receives an abort/cancellation signal.
4. Node aborts the Pi provider stream through `AbortController`.
5. Pi passes the signal to tools.
6. `ActionExecutor` checks cancellation before starting an effect.
7. Laravel rejects new commands for a cancelled workflow.
8. An already completed side effect is reconciled rather than “uncalled.”

The runner should check cancellation at either:

- Before starting each agent.
- Before every provider request.
- Before each tool effect.
- After each activation.
- Before advancing to the next workflow phase.

Restate provides the durable delivery of the cancellation intent and Laravel provides authoritative business enforcement. 

### Considerations for scalability & Update Volume 

At most, we will have 10-50 internal API calls for the autonomous workflow, 
and around 1 API call per minute for the interactive agent that implement the cooperative mechanism respectively.

**10–50 short internal API calls per autonomous workflow is not a Laravel scaling problem.** At agent speeds, that is a modest request rate. The important questions are payload size, transaction contention, idempotency, 
and whether you are persisting at meaningful boundaries rather than per token. Which we take into consideration and only provide metadata to keep the backend in sync with both the interactive agent and the autonomous agent 
running on the Node runtime. [reference](reference-responses/restate-interactive-considerations-and-cooperative-mechanisms.md)



