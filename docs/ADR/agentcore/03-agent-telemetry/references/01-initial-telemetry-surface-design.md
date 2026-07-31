Confirmed:

1. **Runtime execution telemetry** — agent, turn, LLM, and tool execution lifecycle. Stored in application SQL through Node → Laravel cooperative updates.
2. **Runtime guardrails** — stopping, budgets, authorization, failure handling, and related runtime controls.
3. **Domain-specific telemetry/actions** — product-specific actions and outcomes used for evaluation and production monitoring.

The table below covers **only item 1**.

Every POST should carry the common application envelope:

```text
event_id
run_id / activation_id
attempt_id
turn_number
sequence
occurred_at
event_type
```

These identifiers are application-owned; Pi does not supply all of them.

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

### Important implementation details

- Use `toolCallId` for tool correlation. Parallel tools finish in completion order, not source order.
- Create your own `llm_call_id` at `before_provider_request`; Pi does not expose one across all provider lifecycle hooks.
- Do not mark an LLM call complete at `after_provider_response`; the body may later fail or be aborted.
- A failed request may never emit `after_provider_response`, but it should still end with an assistant `message_end` carrying `stopReason: "error"` or `"aborted"`.
- `AgentHarness.subscribe()` and `.on()` handlers are awaited. A failed Laravel POST can therefore fail/interfere with the run unless your cooperative update client handles retry and idempotency.
- Use an idempotent `event_id` or unique logical key for retried POSTs.
- Persist starts, completions, and turn checkpoints—not token or progress deltas.

Source basis:

- `docs/planning-source-repos/pi/packages/agent/src/types.ts`
- `docs/planning-source-repos/pi/packages/agent/src/agent-loop.ts`
- `docs/planning-source-repos/pi/packages/agent/src/harness/types.ts`
- `docs/planning-source-repos/pi/packages/agent/src/harness/agent-harness.ts`
- `docs/planning-source-repos/pi/packages/ai/src/types.ts`
