## Recommendation

Replace the custom `Node → Laravel → agent_runtime_events SQL` pipeline with direct, manual Langfuse instrumentation in the Node agent runtime:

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
└── Complete sessions
    └── Blob storage
```

This should be an intentional reversal of the telemetry ADR, not merely an implementation detail: Langfuse becomes the observability store and UI, while Laravel remains the control plane and product source of truth.

## 1. Trace boundaries

Use **one Langfuse trace per concrete Pi activation attempt**, not one trace for an entire conversation or autonomous workflow.

### Interactive agents

- **Trace:** one interactive turn attempt.
- **Session:** the conversation, using `sessionId: "conversation:<conversation_id>"`.
- **Root observation:** `agent`, representing the request-scoped Pi activation.
- A retry creates a new activation and trace, linked through `retry_of_attempt_id`.

### Autonomous agents

- **Trace:** one bounded Agent A/B/C activation attempt.
- **Session:** the workflow, using `sessionId: "workflow:<workflow_id>"`.
- **Root observation:** `agent`, representing that bounded Pi activation.
- Agent A, B, and C become separate traces grouped into the same Langfuse session.

This matches the durable architecture: Restate can restart an incomplete activation without pretending to resume an open provider stream. A replacement activation gets a new trace rather than appending duplicate observations to the failed trace.

Generate a deterministic Langfuse trace ID from the unique activation-attempt ID. Every actual Pi re-entry must therefore have a distinct attempt ID.

## 2. Proposed observation tree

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

Use manual observations from `@langfuse/tracing`, rather than provider wrappers or automatic function capture. The Pi events start and finish at different callbacks, so the adapter should retain explicit references to:

- the root agent observation;
- the current turn observation;
- the active generation;
- tool observations keyed by `toolCallId`.

Explicit parenting is safer than relying entirely on async context propagation across Pi event callbacks.

## 3. Revised Pi event mapping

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

## 4. Metadata and privacy contract

Preserve the current metadata-only policy. Langfuse adoption should **not** silently expand collection.

### Trace attributes

- `sessionId`
- opaque `userId` for interactive users, if desired
- `environment`
- release/runtime version
- tags such as `interactive`, `autonomous`, agent profile, workflow kind
- metadata:
  - customer UUID or opaque tenant reference;
  - conversation/workflow/task IDs;
  - activation and attempt IDs;
  - retry-of attempt ID;
  - prompt and policy versions;
  - Restate invocation reference for autonomous runs.

Do not send customer names, emails, legal content, or human-readable tenant identifiers.

### Never send by default

- prompts or system messages;
- provider payloads;
- assistant output;
- reasoning;
- tool arguments or normal tool results;
- uploaded content;
- full session data;
- streaming deltas.

Use manual observations with no `input` or `output`, an isolated Langfuse tracer provider, an explicit export filter, and a masking hook as defense in depth. Avoid automatic OpenAI/Anthropic instrumentation unless its content capture is conclusively disabled.

### Usage normalization

Pi’s normalized token structure must be converted carefully into Langfuse `usageDetails` and `costDetails`. Langfuse requires flat usage buckets to be mutually exclusive. Do not blindly send inclusive provider totals alongside cache/reasoning subdivisions, or costs will be double-counted.

Tool and voice costs are not native Langfuse generation costs. Keep those in their appropriate Laravel domain/usage records or as non-authoritative metadata.

## 5. Cooperative updates remain

Langfuse must not replace these Laravel endpoints:

- `POST /internal/v1/interactive-turns/{turn}/started`
- `POST /internal/v1/interactive-turns/{turn}/checkpoint`
- `POST /internal/v1/interactive-turns/{turn}/interrupted`
- `POST /internal/v1/workflows/{workflow}/activations`
- `POST /internal/v1/activations/{activation}/outcome`
- `GET /internal/v1/executions/{execution}/control`
- `POST /internal/v1/agent-actions`
- `PUT /internal/v1/agent-sessions/{session}/checkpoint`

This lets Laravel store a trace link against the `agent_activation` without copying the trace itself.

## 6. Endpoint changes

### Retire

```text
POST /internal/v1/telemetry/events
```

Node should send observations directly through the Langfuse SDK. Keeping Laravel in the path would preserve most of the custom ingestion machinery that the migration is meant to remove.

### Admin endpoints

Recommended MVP behavior:

| Existing endpoint | Proposal |
|---|---|
| `GET /admin/agent-runs` | Return authoritative Laravel activation records and their Langfuse trace links. Use Langfuse itself for trace/model/cost filtering. |
| `GET /admin/agent-runs/{run}` | Return activation/workflow/turn status, checkpoint data, and a Langfuse deep link. |
| `GET /admin/agent-runs/{run}/events` | Remove. Optionally implement later as a server-side proxy over the Langfuse Public API if a single-pane admin UI is required. Do not rematerialize observations into SQL. |
| `GET /admin/agent-runs/{run}/session` | Keep, because the full session artifact remains outside Langfuse. Consider renaming it around activation/session ownership. |
| `GET /admin/customers/{customer}/usage` | Query Langfuse’s Metrics API server-side for model usage/cost and combine it with Laravel-owned tool/voice usage. Never expose Langfuse credentials to the browser. |

For the simplest MVP, staff can use the Langfuse UI directly for trace inspection, avoiding rebuilding its trace viewer in Laravel.

## 7. SQL changes

Remove the proposed:

- `agent_runs`
- `agent_runtime_events`

Retain `agent_activations` and add only correlation fields such as:

- `observability_provider`
- `observability_trace_id`
- `observability_root_observation_id`
- optionally `observability_session_id`

Activation status, checkpoints, budget counters, failure class, and requested model remain because they are control-plane state, not duplicated telemetry.
