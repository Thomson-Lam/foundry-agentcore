# Telemetry Design 

**Proposal:** Do not integrate existing telemetry solutions such as OTel, Arize AI, Langfuse, or Pheonix. Build our own thin layer of telemetry integrated into our existing backend architecture and the cooperative update mechanism.

**Rationale:**

1. OTel GenAI semantic conventions are drifting and will continue to change, meaning that we will likely have to fork and build on top of them. 
2. Arize AI, Langfuse and Phoenix produce their own opinionated agent traces and conventions/their way of doing things that 1) provides features that we do not need, 2) introduces an unfamiliar tracing system that we need to deploy and serve; 3) we need to take into account that each of these existing solutions for telemetry is a standalone product and will need to deploy them additionally and separate from our infra even when we can bake it into our system directly without taking workarounds and roundabout methods, 4) extending and adding our own telemetry that we need will be difficult if we use them.
3. We do not need crazy telemetry; a lightweight thin wrapper around the agent core that lets us be aware of execution traces (when a tool call happened, what was the input into the agent and what the agent outputted, when a LLM call was made and how many turns this agent had before it completed a task) is enough for the MVP, before we consider additional tracing to build into this tailored to our use case specifically. We need a light but fully controllable telemetry solution that makes no assumptions and can work with `pi-agent-core` without us needing to spend additional time and effort on integration and setup pains.
4. Structured logs will answer most of the questions we need to ask for telemetry, which we can serve with the current dashboard for admin. OTel is premature and gives additional machinery without immediate value for our use case.
4. `pi-agent-core` already exposes core events and hooks for said events inside the agent harness, we should instead build the minimal amount of telemetry that we need to review and store runtime execution tracing, rather than try to tack on a full telemetry framework with a learning curve that we do not fully own and need to serve separately.

## Types of Telemetry & Scope Clarification

Telemetry is split into 3 types, which we should integrate with the admin dashboard and serve for production runtime monitoring, debugging, and in the future, evals:

1. **Runtime execution telemetry** — agent, turn, LLM, and tool execution lifecycle. Stored in application SQL through Node → Laravel cooperative updates.
2. **Runtime guardrails** — stopping, budgets, authorization, failure handling, and related runtime controls.
3. **Domain-specific telemetry/actions** — product-specific actions and outcomes used for evaluation and production monitoring.

**Only item 1 is covered in this doc. See `06-[WIP]-agent-evals-tel-extensions/` for extensions to telemetry design after basic runtime telemetry is built (deferred for MVP for the time being).

`pi-agent-core` already exposes what we need. For every part of the agent loop, hooks and event emitters exist and perfectly complements the cooperative update mechanism (from `02`). We use the same method to keep the backend updated and in sync about agent workflows and interactive agent turns to do telemetry, so we do not need to build or deploy another extra thing to get basic runtime information and logs.

This works because SQL receives small, structued and queryable data and execution traces need filtering, ordering, status queries, failure searches, and correlation with customers and workflows. 

### Runtime Execution Telemetry Characteristics & Scaling 

Because runtime execution telemetry tells us: "Did the agent turn run properly?", "Did the tool call fire as expected?", "What did the tool call return?", "What did the agent ingest as input?", "What was sent to the LLM in the payload?", "What did the LLM return?" We only need metadata from the harness, which makes it suitable to be stored in the application DB rather than blob or document storage for a full session.

Separation of concerns:

```text
Node agent runtime
├── Existing Pi hooks/lifecycle boundaries
│   └── POST application-defined trace payloads to Laravel
│       └── SQL
│
└── Complete serialized Pi session
    └── Blob/document storage
```

This delegation will likely not require a responsibility-changing refactor later. Because:

- Trace rows are append-only and bounded to meaningful lifecycle actions, not token deltas.
- Large session content never bloats SQL indexes, backups, or queries.
- Trace tables can later be partitioned or moved to a read replica without changing their logical model.
- Session objects can grow independently of SQL.
- Batched trace POSTs can be introduced later without changing the schema.
- The admin dashboard reads trace metadata from SQL and retrieves the session blob only when someone opens the conversation.

## Telemetry Requirements 

For the MVP Every POST should carry a unified schema that both workflows and interactive agents can use. Proposed example:

```json
{
  event_id: UUID, 
  attempt_id: UUID, // we do not record the number of attempts and the attempt ID, just the attempt ID so we can do a single JOIN and return to the dashboard without storing 2 fields just for a single purpose.
  turn_number: int,
  occurred_at: UNIX time stamp,
  event_type: 'workflow' || 'chat',
}
```

NOTE: We build and own these metadata fields for telemetry, Pi does not supply all of them.

## Pi event mapping to Telemetry

This is a draft of what events in Pi should be reported and logged as telemetry to be POST'ed and stored in the application DB, and the rationale for it.

| Pi event/API | What gets reported/sent back to the DB | Rationale |
|---|---|---|
| `agent_start` | Mark run `running`; `started_at`; agent profile/type; interactive or autonomous surface; requested model; session/workflow/conversation references; Pi runtime version. | Emitted once when `runAgentLoop` starts. This is the authoritative runtime start boundary. The event itself has no metadata, so Node enriches it from activation context. |
| `turn_start` | Insert or mark the next turn `running`; `turn_number`; `started_at`; current run and activation IDs. | A Pi turn is one assistant/model response followed by its tool executions. Maintain the turn number in Node because the event contains no identifier. |
| `before_provider_request` harness hook | Create `llm_call_id`; mark LLM call `running`; timestamp; turn number; requested provider, model and API; transport; timeout; configured retries; cache-retention setting. | This is the cleanest LLM request-start boundary exposed by `AgentHarness`. It runs before payload construction and provider dispatch. Do not store authentication headers. |
| `before_provider_payload` harness hook / `onPayload` | **Do not send the provider payload.** At most, update the current LLM call with `payload_prepared_at` if that timestamp proves useful. | The payload contains system prompts, conversation history, tool schemas, and potentially uploaded content. It duplicates the blob session and does not belong in execution-metadata SQL. |
| `after_provider_response` harness event / `onResponse` | Update the active `llm_call_id` with `response_received_at`, HTTP status, and an allowlisted provider request ID header when available. | This proves that the provider returned an HTTP response. It fires before the response body stream has completed, so it must not mark the LLM call complete. The event does not contain an LLM call ID; correlate it with the call created at `before_provider_request`. |
| Assistant `message_end` | Complete the active LLM call with `ended_at`, duration, API, provider, requested model, `responseModel`, `responseId`, `stopReason`, bounded `errorMessage`, redacted `diagnostics`, and the complete usage/cost structure: input, output, cache-read, cache-write, reasoning, total tokens, and cost breakdown. Do not send message content. | `AssistantMessage` is Pi-AI’s normalized final provider result. Errors and aborts are represented through `stopReason: "error" \| "aborted"` rather than necessarily being thrown. This is the correct completion boundary, unlike `after_provider_response`. |
| `message_start` | No separate DB update for runtime telemetry. | LLM request start is already captured more accurately by `before_provider_request`. User and tool-result message starts belong to the session blob rather than execution telemetry. |
| `message_update` | Nothing. | Contains text, thinking, and tool-call argument deltas. Persisting streaming deltas would produce unnecessary write volume and duplicate session content. |
| `tool_execution_start` | Create/update a tool-call trace using Pi’s `toolCallId`; record `tool_name`, turn number, `requested_at`, and status `requested`. Do not store raw arguments in runtime telemetry. | Despite its name, Pi emits this before tool lookup, argument validation, `beforeToolCall`, and actual execution. Therefore, it means the model requested a tool call—not that the tool was accepted or executed. It captures unknown, invalid, truncated, and subsequently blocked calls. |
| `tool_call` harness hook / `beforeToolCall` | Normally no additional execution-trace row. If desired, update the existing tool call with `validated_at` because the arguments have now passed schema validation. Do not duplicate the tool start event. | This hook runs after tool lookup and argument validation. It is narrower than `tool_execution_start` and does not run for unknown tools or validation failures. It is primarily the guardrail interception point, not the universal tracing boundary. |
| `tool_execution_update` | Nothing. | Tool progress events may be numerous and carry partial result content. Stream them to the client when needed, but do not persist them to application SQL. |
| `tool_result` harness hook / `afterToolCall` | Normally no separate runtime telemetry update. Domain-specific data may later be handled here, but that is outside the current scope. | This hook can modify content, details, usage, `isError`, and termination behavior. It only runs for calls that reached actual tool execution; it is not emitted for all immediate failures. The following `tool_execution_end` contains the final post-hook result. |
| `tool_execution_end` | Complete the matching tool call using `toolCallId`: `ended_at`, duration, final `is_error`, tool-level usage/cost when supplied, termination hint when supplied, and a bounded sanitized error message when failed. Do not store normal result content/details. | This is the universal final tool boundary. It is emitted after `afterToolCall` finalization and also covers unknown tools, invalid arguments, blocked calls, truncated calls, aborts, thrown errors, and normal completion. |
| `turn_end` | Mark turn complete; `ended_at`; duration; final assistant stop reason; LLM-call count; tool-call count; successful/failed tool counts; last completed sequence; checkpoint timestamp. Do not send the assistant message or tool-result content. | Emitted after the assistant response and all tool results for that turn have completed. It is the natural per-turn execution checkpoint. |
| `save_point` harness event | Update `last_checkpointed_turn` and `checkpointed_at` if the harness session backend has successfully persisted the corresponding session state. No separate payload content is needed. | The harness emits this after `turn_end`, pending session writes have been flushed, and any turn listener has completed. It is stronger than `turn_end` for confirming session persistence. Use it only when it corresponds to your actual blob-backed session persistence. |
| `agent_end` | Finalize run: `ended_at`, duration, terminal execution status, final stop reason/error, total turns, total LLM calls, total tool calls/failures, aggregate tokens and cost, and last checkpointed turn. Do not send the event’s `messages` array. | This is the final Pi loop event. `Agent` and `AgentHarness` await subscribed handlers, so the Laravel update participates in run settlement. |
| `settled` harness event | Usually no additional trace row. Optionally set `settled_at` if the admin UI must distinguish “Pi loop ended” from “all harness persistence/listeners settled.” | Emitted after `agent_end`, pending writes are flushed, the harness phase is idle, and queued next-turn count is known. Most applications can treat `agent_end` as sufficient. |
| `abort()` / `abort` harness event | Update cancellation as completed; `aborted_at`; number of cleared steering/follow-up messages if useful. The final assistant message should already provide `stopReason: "aborted"`. | The harness emits `abort` after signalling cancellation and waiting for the active run to settle. This complements the existing cooperative cancellation state without inventing another mechanism. |
| `retry_scheduled`, `retry_attempt_start`, `retry_finished` | If harness compaction or branch summarization is used: operation, attempt, maximum attempts, delay, bounded error message, and timestamps. Otherwise ignore. | These harness events currently cover compaction and branch-summary retries—not ordinary main-agent provider retries. Do not present them as universal LLM retry telemetry. |
| `session_compact` | If compaction is used: timestamp, tokens before compaction, usage/cost of summarization, and whether the result came from a hook. Do not store the generated summary text. | Compaction may make additional paid LLM calls and materially affect runtime behavior. The summary itself remains session content and belongs in blob storage. |
| `context`, `queue_update`, `model_update`, `thinking_level_update`, `tools_update`, `resources_update`, `session_tree` | No runtime-execution trace by default. | These are configuration, queue, context, or session-management events. Model identity is already recorded per LLM call; persisting all of these would expand scope beyond execution telemetry. |

From [`pi-agent-core` source code](https://github.com/earendil-works/pi) at cee5ff7:

- `packages/agent/src/types.ts`
- `packages/agent/src/agent-loop.ts`
- `packages/agent/src/harness/types.ts`
- `packages/agent/src/harness/agent-harness.ts`
- `packages/ai/src/types.ts`
