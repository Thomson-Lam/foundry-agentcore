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

## Architecture Proposal


```text
                        ┌──────────────────────────┐     ┌──────────────────────────┐
                        │ Existing SQL database    │     │ Session (blob) storage   │
                        │ domain source of truth   │     │ full agent sessions      │
                        └────────────▲─────────────┘     └────────────▲─────────────┘
                                     │ Laravel-only DB access         │ session read/write
                                     └──────────────────┬─────────────┘
                                                        │
┌──────────┐     ┌──────────────────────────────────────┴────┐◀──────────────────────────┐
│ Frontend │────▶│ Laravel backend                           │                           │
└────┬─────┘     │                                           │                           │ cooperative update 
     │           │ • user/tenant authorization               │                           │
     │           │ • business rules                          │                           │
     │           │ • workflow and conversation records       │                           │
     │           │ • evidence/claim/action ledger APIs       │                           │
     │           └──────────────────────┬────────────────────┘                           │
     │                                  │ invokes via Restate HTTP ingress               │
     │                                  ▼                                                │
     │           ┌───────────────────────────────────────────┐                           │
     │           │ Restate Server (& durable storage)        │                           │
     │           │                                           │                           │
     │           │ • retries and timers                      │                           │
     │           │ • workflow lifecycle                      │                           │
     │           │ • cancellation/signals                    │                           │
     │           │ • durable execution journal               │                           │
     │           │ • activation scheduling                   │                           │
     │           └──────────────────────┬────────────────────┘                           │
     │                                  │ proxies to agent runtime                       │
     │                                  ▼                                                │
     │                 ┌───────────────────────────────────────────┐                     │
     └─── SSE (JWT) ──▶│ Node agent (micro)service                 │─────────────────────┘
                       │                                           │
                       │ • PiAgentCoreAdapter                      │
                       │ • AgentActivationPort                     │
                       │ • autonomous durable worker handlers      │
                       │ • ActionExecutor PHP client               │
                       └───────────────────────────────────────────┘
```

The resulting ownership boundary between all application servers is:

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

- Laravel decides what is true and permitted, and all access to LLM agents are gated by the Laravel backend and the corresponding auth needed to access them.
- The durable platform decides what execution should resume.  
- Node connects those responsibilities as the dumb executor without owning the product database, because we should separate the agentic application from the business logic.

TODO: Decide on blob storage solution with Jef.

3 different types of outputs are produced from this architecture:

1. durable execution journal maintained by Restate for crash proof durable execution of autonomous workflows. 
2. Runtime Execution Telemetry (see `03-agent-telemetry/`)
3. domain data - customer resources, evidence, claims, approvals, workflow statuses for both autonomous and interactive agents.; deferred for MVP
4. The full session data - for both autonomous workflows and chat agents 

| Event category | Destination | Examples |
|---|---|---|
| **Runtime execution telemetry (2)** | Node -> Laravel -> DB | text deltas, thinking updates, tool progress |
| **Durable-platform execution history (1)** | Restate | activation started, retry scheduled, timer fired, cancellation received |
| **Product-domain audit events (3)** | Node -> Laravel -> database | claim proposed, evidence recorded, action authorized, confirmation requested |
| **Full session data (4)** | Node (-> Laravel (TBD) ->) blob storage | the full conversation and session history of a chat agent |

### Storage Architecture Design 

We put application data that is frequently queried such as user data, runtime execution telemetry data (under the assumption that we will build simple telemetry to monitor execution for the time being until there is a need to migrate both DB and UI/application code for telemetry to somewhere else) into the SQL DB and complete serialized sessions in blob/document storage (TBD).

```text
Node agent runtime
├── Existing Pi hooks/lifecycle boundaries
│   └── POST application-defined trace payloads to Laravel
│       └── SQL
│
└── Complete serialized Pi session
    └── Blob/document storage
```

- **SQL**: At the existing lifecycle boundaries—agent start/end, model request, tool call, failure—the Node runtime creates its own payload and POSTs it to Laravel. We are not persisting raw Pi event objects or translating the streamed events; we are also not adopting OTel and Phoenix, or a completely separate (in both code and production deployment) telemetry pipeline. The goal is to build lightweight and simple but closely integrated telemetry into the MVP infrastructure. One run query followed by its ordered events produces the execution trace, and no tables per model/tool/event type and no complex joins.
  - **constraints**: Use an idempotent event ID or unique `(run_id, sequence)` because cooperative updates may be retried.
- We can store the complete (and large) serialized session as one opaque document, ie. `sessions/{session_id}.json`, which contains the full ordered conversation/session history in the format required to restore or display it, with SQL only storing the locator/key for the file.

NOTE: Pi coding agent natively uses `.jsonl` with built in `/tree`; we can consider re-using that framework for controlled section management needed for the chat agents.

## Restate Durable Execution Specifications for autonomous workflows

### What is durable execution and why do we need it for our autonomous workflow?

**Durable execution** means every step taken (in this case, each agent being run orchestrated/run by the runner) is recorded in a **journal**. 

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

They should not communicate directly at all, and context should be managed through our own application state from passing the work of one agent to the other (ie., after searching the web, maintain this context as state for the next agent, not let one agent talk to the other agent). This is because the nature of the autonomous workflow we are building mainly consists of sequential operations, and parallel or nested subagents introduce diminishing returns such as higher orchestration complexities.

```text
Agent A
  → Resources / Evidence / Claims / Attempts
  → Agent B reads updated projection
  → More resources/evidence/claims
  → Agent C reads updated projection
```

Each bounded agent receives the following:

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
3. Laravel starts the durable workflow using the workflow ID as an idempotent start key.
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

## 2. Interactive agents (chat agents)

**Summary:** While the autonomous and long running workflows use Restateb for durable execution, the chat agents do not need durable execution and simply use the cooperative update. 

Restate requires proxying through a Restate server before reaching the agent runtime for autonomous workflows, but due to 1) the need to stream SSE to the client, 2) not needing durable execution (see rationale below), the client can connect to the agent runtime directly via JWT from the backend server. 

This does not impact the Node agent runtime at all. The Node service can use 2 independent HTTP surfaces with different auth models for queries from both the backend for autonomous workflows and the client for chat agents, and both models will work without a visible difference to the client.

Autonomous workflows:
```

Frontend → Laravel → Restate ingress → Node Restate handler
                                      → Laravel cooperative updates
```

Chat agents:
```

Frontend → Laravel
         ← short-lived signed turn JWT

Frontend → Node interactive endpoint
         ← SSE response stream

Node → Laravel cooperative updates/business actions

```

Restate only controls the handlers explicitly registered behind its ingress, and does not intercept every endpoint exposed by the Node runtime, so an ordinary endpoint can bypass Restate entirely and work non-intrusively to achieve this proposed model.

Example route separation:

```text
Internal:
POST /restate/*                         Restate → Node only

Public through reverse proxy:
POST /agent/chat/turns/{turnId}/stream  Browser → Node with JWT
```

Separation of concerns on the Node server:

| Concern | Autonomous workflow | Interactive chat |
|---|---|---|
| Invocation | Restate | Direct HTTP |
| Authentication | Internal Restate endpoint security | Laravel-issued short-lived JWT |
| Streaming | Workflow progress/status | Direct SSE |
| Durability | Restate workflow and bounded activations | Completed-turn persistence |
| Cancellation | Restate cancellation plus Laravel state | HTTP abort plus Laravel state |
| Agent lifecycle | Disposable bounded activation | Request-scoped interactive turn |

This model works fine if we:
 
- Do not share one mutable `AgentHarness` instance between concurrent requests.
- Restrict the Restate endpoint to Restate/internal traffic.
- Validate JWT signature, expiry, audience, turn ID, conversation ID, tenant/user, and permitted scope at the interactive endpoint with proper auth (see `07-[WIP]-backend-agentcore-auth-correspondence/`).
- Keep all business actions and data flows going through Laravel for both surfaces.
- Configure proxy timeouts and buffering correctly for SSE (networking config specification).
- If sending a bearer JWT in an `Authorization` header, use streaming `fetch()` with SSE framing; native `EventSource` does not support arbitrary authorization headers.

### Reusing the same agent harness for chat agents 

Because chat agents require only basic ReAct for basically 95% of all use cases where chat agents are involved, we can reuse the same underlying harness and runtime.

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

Both surfaces can share the following without the need for a separate new harness:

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


The Laravel conversation record gives durable recovery between user turns. If Node dies mid-response:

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

- One centralized implementation of business rules.
- No duplicated ORM models or schema assumptions.
- Laravel retains tenant and authorization enforcement.
- Agent actions use the same validations as ordinary product actions.
- Database migrations remain owned by one application.
- Node can be replaced without untangling database writes.

We acknowledge that it comes with the following tradeoffs and address them accordingly:

- Every state-changing tool becomes a network call - this will be a matter of tool design and separation of concerns for tools responsibilities, and how we delegate them (see below).
- Laravel availability becomes part of agent availability - we should not run into any issues here.
- Internal API versioning matters - not a problem for us for the time being.
- Poorly designed endpoints can create excessive round trips - the only time round trips would really happen is during 1) the cooperative updating mechanism between the agent runtime and the Laravel backend (which is intended to allow incremental checkpointing), 2) we place tool calls with sensitive and vital information gated behind the Laravel backend. 2) has greater potential to be an issue, but even then, there will be no significant round trips because a) long running tool calls will be placed on the agent runtime, b) tool calls on the Laravel backend will mainly involve all tool calls that need to query the DB; the purpose of placing these tool calls on the Laravel backend is primarily for security and separation of concerns, so the tradeoff of a modest network latency from a short duration tool call is neglible and worth it especially for agent workflow latency demands (which is low).

The network overhead is unlikely to matter relative to LLM latency, and the consistency tradeoff is worth it.

## 5. Cooperative Update Mechanism 

The cooperative update mechanism is intended to update and sync application state between the ephemeral but durable agent runtime (the "dumb" actor) and our central business backend that authorized and orchestrated/kicked off a workflow or an interactive agent session. We also use this same underlying mechanism for lightweight telemetry; see `03-agent-telemetry/`.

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
running on the Node runtime. [reference](./references/restate-interactive-considerations-and-cooperative-mechanisms.md)
