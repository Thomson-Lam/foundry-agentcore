# Widget suspension spot check

## Overall verdict

The design is good through widget rendering, persistence, and SSE delivery. The important defect is at the end:

> “return tool call result to agent”

The widget tool already returned its tool result before `terminate: true` stopped the loop. A widget submission cannot later become a **second result for that same tool call**.

## What is correct

### Pi validates before execution

Confirmed in `src/agent-loop.ts:618`:

```ts
const validatedArgs = validateToolArguments(tool, preparedToolCall);
```

Invalid arguments become an error tool result delivered to the model.

One qualification: Pi still emits `tool_execution_start`, `tool_execution_end`, and a tool-result message for the error. “Nothing sent to the frontend” must therefore be an explicit SSE adapter filtering policy, not an inherent Pi behavior.

### `details` becomes part of the tool-result message

Confirmed in `src/agent-loop.ts:773+`:

```ts
return {
  role: "toolResult",
  toolCallId: finalized.toolCall.id,
  toolName: finalized.toolCall.name,
  content: finalized.result.content ?? [],
  details: finalized.result.details,
  ...
};
```

Using:

- `content` for model-facing text,
- `details` for application widget data,

is appropriate.

### Persistence before SSE notification works with `AgentHarness`

Confirmed at:

`src/harness/agent-harness.ts:539-541`

```ts
if (event.type === "message_end") {
  await this.session.appendMessage(event.message);
  await this.emitAny(event, signal);
}
```

Therefore, an `AgentHarness` subscriber receives the tool-result `message_end` only after it was appended to the configured session storage.

Your SSE adapter should listen at that committed `message_end` boundary, as shown in the diagram—not directly to `tool_execution_end`.

### `terminate: true` stops the automatic follow-up

Yes, with one caveat. Pi stops only when **every result in the tool-call batch** has `terminate: true`:

`src/agent-loop.ts:582-583`

```ts
function shouldTerminateToolBatch(finalizedCalls: FinalizedToolCallOutcome[]): boolean {
  return finalizedCalls.length > 0 &&
    finalizedCalls.every((finalized) => finalized.result.terminate === true);
}
```

If the model emits a widget call and another nonterminating tool call in the same assistant response, the loop continues.

You should enforce the invariant:

> A widget-producing assistant response may contain exactly one widget tool call and no other tool calls.

At minimum, validate this at the runner/policy layer rather than relying only on prompting.

## The incorrect resume sequence

Your current tail is:

```text
Frontend POSTs completed widget to Laravel
→ return tool call result to agent
→ append it to session
→ agent starts next turn
```

But the session already contains:

```text
assistant tool call
→ toolResult saying widget was rendered/waiting
→ agent terminates
```

Appending another `toolResult` using the same tool-call ID would produce two results for one assistant tool call. That is not the correct conversation protocol.

### Correct sequence

```text
Widget tool executes
→ Laravel creates pending WidgetInstance
→ tool returns widget details + terminate:true
→ assistant tool call and tool result persist
→ widget SSE event renders
→ request ends

User completes widget
→ frontend POSTs widgetInstanceId + values to Laravel
→ Laravel validates and atomically confirms widget
→ frontend obtains a new turn ticket
→ frontend starts a new Node interactive turn
→ Node loads the authoritative confirmed widget from Laravel
→ Node appends a new user/custom widget-submission message
→ Pi starts the next turn
```

The submitted widget should be represented as a new application/user message, for example:

```ts
{
  role: "widgetSubmission",
  widgetInstanceId,
  widgetType,
  submittedValue,
  timestamp
}
```

Then `convertToLlm` can transform that into model-readable context.

It should **not** be a second tool result for the old call.

## Laravel needs a pending widget record before rendering

Your current diagram only sends “tool call telemetry” to Laravel before rendering. Telemetry is insufficient for authoritative widget submission because Laravel must know:

- that the widget was legitimately issued,
- its conversation and tenant,
- its expected type/schema/version,
- its current status,
- who may submit it,
- whether it has already been confirmed.

I recommend making widget creation a domain action inside the widget tool:

```text
Widget tool
→ POST idempotent create-widget command to Laravel
→ Laravel creates pending WidgetInstance
→ Laravel returns canonical widgetInstanceId and public definition
→ tool stores those details in the Pi tool result
→ session persists
→ SSE renders
```

Use both identifiers:

- Pi `toolCallId` for transcript correlation.
- Laravel `widgetInstanceId` for domain identity and submission.

Submission should atomically transition something like:

```text
pending → confirmed
```

with optimistic versioning/idempotency so duplicate POSTs do not resume the conversation twice.

## Revised bottom half

```text
Widget tool executes
  • Laravel creates pending WidgetInstance idempotently
  • Returns model-facing text
  • Returns canonical widget public data in details
  • Sets terminate:true
        ↓
AgentHarness persists assistant call and tool result
        ↓
Committed message_end becomes application widget SSE event
        ↓
Frontend renders registered component
        ↓
User POSTs widgetInstanceId + values to Laravel
        ↓
Laravel authorizes, validates, and confirms submission
        ↓
Frontend requests a new interactive-turn ticket
        ↓
Frontend starts a new Node turn with widgetInstanceId
        ↓
Node loads authoritative submission from Laravel
        ↓
Node appends widgetSubmission user/custom message
        ↓
Pi continues the conversation
```

With that correction, the suspension model fits Pi’s actual termination and session semantics well.
