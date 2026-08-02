# Telemetry Design 

## Summary 

- Integrate Langfuse and deploy a Langfuse container accessed through an admin dashboard
- Cleanly split telemetry and related concepts into runtime execution telemetry (managed by Langfuse), runtime guardrails (integrated into the harness directly), and a concise summary + domain specific action tracing (our thin wrapper/dashboard + cooperative update mechanism POST'ed to DB)
- Use both cooperative update and Langfuse telemetry, because just Langfuse is not enough 
- Do not integrate SSO provider auth for our own backend and Langfuse; use Langfuse's own built in auth for MVP because the feature is internal facing and we should prioritize MVP first before improving integration aspects between Langfuse and our admin dashboard such as auth

**Rationale:**

1. Langfuse has most of the features we need so we do not need to build our own telemetry and infra right off the bat; if we need more special harness telemetry later down the line (unlikely for our core product), we can simply use OTel instead. Langfuse will provide the best time to feature and test grounds for us without high investment cost. It is a springboard that we can use to achieve working telemetry the fastest, and for us to decide if we need to build our own down the line.
2. `pi-agent-core` already exposes core events and hooks for said events inside the agent harness, we should instead build the minimal amount of telemetry that we need to review and store runtime execution tracing, rather than try to tack on a full telemetry framework with a learning curve that we do not fully own and need to serve separately.

## Types of Telemetry & Scope Clarification

Telemetry & the corresponding actions revolved around it are split into 3 types, which we should integrate with the admin dashboard and serve for production runtime monitoring, debugging, and in the future, evals:

1. **Runtime execution telemetry** — detailed agent, turn, LLM, and tool execution lifecycle stored in Langfuse. Laravel SQL stores only authoritative activation status/summaries, ordered finalized conversation events, and immutable Langfuse correlation IDs.
2. **Runtime guardrails** — stopping, budgets, authorization, failure handling, and related runtime controls stored/enforced through Laravel, Node, and Restate according to ownership.
3. **Domain-specific telemetry/actions** — product-specific authoritative actions and outcomes stored through Laravel; future evaluation extensions remain separate.

(4.) Does not really count as telemetry, but for the MVP, the full session history is stored in SQL.

**Only item 1 is covered in this doc. See `07-[deferred]-agent-evals-tel-extensions/` for extensions to telemetry design after basic runtime telemetry is built (deferred for MVP for the time being).

### Separation of responsiblities 

| Owner | Responsibility |
|---|---|
| **Langfuse** | Detailed runtime observability: traces, generations, tool calls, latency, tokens, costs, errors. |
| **Laravel cooperative updates** | Authoritative product/execution state: running/completed/failed, cancellation, budgets, checkpoints, authorization, and idempotent effects. |
| **Restate** | Durable autonomous workflow cursor, retries, waiting, and signals. |
| **Application SQL** | Authoritative finalized normalized conversation messages/tool events and active recovery sequence. |
| **Blob storage** | Documents, transcripts when needed, reference resources, and exports. SQL-derived normalized conversation snapshots are deferred until post-MVP. |

Langfuse tracing should include: 

 ```text
   IDs, lifecycle, model, usage, costs, timing, status, sanitized errors
 ```

Laravel cooperative updates should include:

 ```text
   claim status, cancellation, budgets, checkpoint locator,
   activation outcome, failure class, Langfuse trace ID
 ```

Laravel should also avoid copying prompts and responses merely for monitoring. 

For the MVP, conversation history/session content is read from SQL as specified in `02-agentcore-durable-architecture/`.  

### rationale for Langfuse 

We need more than Langfuse because we don't know:

- whether an interactive turn has already been claimed;
- whether a workflow has been cancelled;
- whether an action may still execute;
- which session checkpoint is authoritative;
- whether an effect was already committed;
- which workflow task should run next;
- whether the application should expose a result to the user.

A trace may also be delayed or missing after a hard process failure. Consequently, Langfuse should not drive application state; Langfuse owns all runtime telemetry, while we build a thin layer of runtime summary (a single table) over Langfuse and use it as a subsystem, which will allow us to easily extend it beyond v1 MVP:

```text
Node agent runtime
├── Pi lifecycle hooks
│   └── PiLangfuseTelemetryAdapter
│       └── Langfuse JS/TS SDK
│           └── Langfuse
├── Cooperative control/domain updates
│   └── Laravel internal APIs
├── Autonomous durability
│   └── Restate
├── conversation/product state snapshots (turn based convos, business data)
│   └── Laravel → application SQL
└── Large product artifacts (deferred)
    └── Blob storage
        (SQL-derived conversation snapshots, deferred)
```

### Langfuse trace boundaries

We should use one Langfuse trace per concrete Pi activation attempt and not one trace for a full conversation or autonomous workflow:

- **Interactive agents**:
  - **Trace:** one interactive turn attempt.
  - **Session:** the conversation, using `sessionId: "conversation:<conversation_id>"`.
  - **Root observation:** `agent`, representing the request-scoped Pi activation.
  - A retry creates a new activation and trace, linked through `retry_of_attempt_id`.
- **Autnomous workflows**:
  - **Trace:** one bounded Agent A/B/C activation attempt.
  - **Session:** the workflow, using `sessionId: "workflow:<workflow_id>"`.
  - **Root observation:** `agent`, representing that bounded Pi activation.
  - Agent A, B, and C become separate traces grouped into the same Langfuse session.

This matches the durable architecture specifications in `02`; we generate a deterministic Langfuse trace ID from the unique activation-attempt ID, and do Langfuse telemetry before the cooperative update for Laravel. Every actual Pi re-entry must therefore have a distinct attempt ID.

Proposed observation tree:

```text
Langfuse session: conversation:<id> or workflow:<id>
└── Trace: activation attempt
    └── agent: agent activation
        ├── span: turn 1
        │   ├── generation: provider call
        │   ├── tool: tool call A
        │   └── tool: tool call B
        ├── span: turn 2
        │   └── generation: provider call
        ├── event: session checkpoint        [optional]
        └── generation: session compaction   [when it makes a paid LLM call]
```

We should use manual observations from `@langfuse/tracing` rather than provider wrappers or automatic function capture since the Pi events start and finish at different callbacks; the adapter should retain explicit references to the following rather than relying on async context propagation across Pi event callbacks:

- the root agent observation;
- the current turn observation;
- the active generation;
- tool observations keyed by `toolCallId`.

## Pi event to Langfuse telemetry mapping

| Pi event/API | Langfuse mapping |
|---|---|
| `agent_start` | Start/update the root `agent` observation. Attach surface, profile, activation/attempt IDs, requested model, runtime version, workflow/conversation references, and policy/prompt versions. |
| `turn_start` | Start a child `span` named `agent-turn`, with `turn_number`. |
| `before_provider_request` | Start a child `generation`. Set provider, requested model, API, timeout, retry configuration, transport, and cache policy. |
| `before_provider_payload` | No update. Never attach the provider payload. |
| First `message_update` | Optionally record only `completionStartTime` for time-to-first-token. Do not record text or reasoning deltas. Ignore subsequent updates. |
| `after_provider_response` | Update the generation with HTTP status, response-received timestamp, and an allowlisted provider request ID. Do not end it yet. |
| Assistant `message_end` | Update and end the generation with actual response model, response ID, stop reason, usage, cost, diagnostics, and bounded error information. Omit message output. |
| `message_start` | Nothing. |
| `tool_execution_start` | Start a `tool` observation keyed by `toolCallId`. Record tool name, turn number, and status `requested`; omit arguments. |
| `tool_call` / `beforeToolCall` | Update the existing tool observation with `validated_at`. |
| `tool_execution_update` | Nothing. |
| `tool_result` / `afterToolCall` | Normally nothing; final state is captured after post-hook processing. |
| `tool_execution_end` | Update and end the tool observation with duration, error state, termination hint, usage, and bounded sanitized error. Omit normal result content/details. |
| `turn_end` | Update and end the turn span with stop reason and LLM/tool success/failure counts. |
| `save_point` | Either add a lightweight `event` observation or update root metadata with `last_checkpointed_turn` and `checkpointed_at`. Prefer root metadata unless checkpoint events are operationally useful. |
| `agent_end` | Update and end the root agent observation with terminal status, totals, last checkpoint, and bounded error. |
| `settled` | Ensure all observations are closed. Optionally trigger a best-effort SDK flush; do not create another observation. |
| `abort` | Mark the active/root observation `WARNING`, with status `aborted`; close remaining observations during normal settlement. |
| Retry events | Add discrete events or short spans carrying operation, attempt, delay, and sanitized error. Continue to label them as compaction/summary retries, not general provider retries. |
| `session_compact` | Represent the paid summarization call as a `generation` where a start/end boundary is available; otherwise use a span/event and document the cost-tracking limitation. |
| Configuration/session-management events | Ignore by default, as in the current ADR. |

Langfuse supports `agent`, `tool`, `generation`, `span`, and `event` observation types directly. 

### Notes 

- Pi’s normalized token structure must be converted carefully into Langfuse `usageDetails` and `costDetails`. Langfuse requires flat usage buckets to be mutually exclusive. Do not blindly send inclusive provider totals alongside cache/reasoning subdivisions, or costs will be double-counted.
- Voice costs and external tool costs (outside of the LLM agent loop such as web search API, OCR, data providers, email/SMS delivery, etc.) are not native Langfuse generation costs.

## Telemetry integration into admin dashboard 

Laravel keeps a small execution summary on records such as `agent_activations`, and the dashboard initially displays that. Then Langfuse can show runtime telemetry of agent activations in greater depth:

```text
Laravel
  workflow/turn status
  current task
  cancellation and checkpoint state
  domain outcomes
  Langfuse trace link
        │
        ▼
Langfuse
  detailed generations
  tool timeline
  tokens/cost
  latency
  runtime errors
```

Example `agent_activation` shape:

- status;
- profile and requested model;
- start/end timestamps;
- failure class;
- current or final checkpoint;
- budget consumption when needed for enforcement;
- `langfuse_trace_id`;
- `langfuse_session_id`.
