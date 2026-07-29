## First: correction on Laravel widget ownership

The idea came directly from the quoted clarification in ADR `04`:

> `Widget tool executes → Laravel creates pending WidgetInstance`

I also carried forward the stronger canonical-widget model proposed in `docs/ADR/laravel-api/README.md`.

But I described that too broadly as “Laravel manages the widget.” The main ADR otherwise says:

- The agent returns JSON.
- The frontend controls rendering and styling.
- The frontend owns unfinished drafts.
- Laravel receives the confirmed submission.
- The Pi transcript records the tool invocation and generated widget.

Under your intended design, ownership is:

| Concern | Owner |
|---|---|
| Deciding a widget is needed | Agent/model |
| Generating and validating widget JSON | Agent harness/tool |
| Persisting generated widget interaction | Agent session artifact/blob |
| Rendering and editing | Frontend |
| Unconfirmed draft | Frontend |
| Submission and business validation | Laravel |
| Confirmed result | Laravel/domain state plus agent-session continuation |

Laravel does not need a pending `WidgetInstance` before rendering. The tool-call ID plus persisted agent session can correlate the later submission.

Therefore, ADR `04` is internally inconsistent. If your flow is authoritative, this line:

```text
Widget tool executes
→ Laravel creates pending WidgetInstance
```

should eventually become something like:

```text
Widget tool executes locally
→ validates and returns registered widget JSON + terminate:true
→ assistant tool call and tool result persist
```

Laravel only becomes involved at submission.

There are tradeoffs—particularly reload recovery and validating that a submission corresponds to a legitimately generated widget—but those can be handled through the persisted tool-call ID/session checkpoint without making Laravel own a pending UI object.

---

# Is your proposed Vapi “side actor” feasible?

## Short answer

**Yes, with two important qualifications:**

1. The same semantic section context can move between Pi and Vapi, but the raw Pi runtime session cannot simply become a Vapi conversation unchanged.
2. A Vapi server tool can return widget JSON to the Web SDK, but Vapi does not provide a Pi-equivalent `terminate: true` or hard indefinite pause while the user completes it.

The overall “same frontend, different harness” design is feasible for browser voice.

## Proposed unified model

```text
One section conversation
├── Pi text mode
│   └── Pi harness interprets section context
│
└── Voice mode
    └── Vapi harness interprets the same section context

Shared:
├── frontend widget registry
├── section instructions
├── recent normalized conversation
├── confirmed widget results
├── structured customer knowledge
└── Laravel business APIs
```

The frontend selects which runtime is currently active:

```text
Text mode:
Frontend ⇄ Pi through HTTP/SSE

Voice mode:
Frontend ⇄ Vapi through Web SDK/WebRTC
Vapi ⇄ standalone Node Voice Harness for tools

Widget submissions:
Frontend → Laravel in either mode
```

This keeps the Vapi agent as a side actor rather than turning voice into a completely separate product workflow.

---

# Equivalent Vapi widget cycle

A close equivalent to your Pi flow is possible:

1. Frontend switches the section to voice mode.
2. Voice Harness loads a normalized snapshot of the existing section context.
3. Frontend starts the Vapi call through the Web SDK.
4. Vapi agent decides a widget is needed.
5. Vapi invokes a custom server tool hosted by the Node Voice Harness.
6. Voice Harness validates the model-generated widget JSON.
7. Harness persists the Vapi tool call/result in the voice session artifact/blob.
8. Harness returns the widget as serialized JSON in the Vapi tool result.
9. Vapi forwards `tool-calls-result` to the Web SDK.
10. Frontend receives the SDK message and renders the same registered component used by Pi mode.
11. User fills out or otherwise interacts with the widget.
12. Frontend submits it directly to Laravel.
13. Laravel validates and performs the business operation.
14. Frontend injects the authoritative Laravel response into the active Vapi conversation.
15. Vapi agent continues.

Conceptually:

```text
Vapi model tool call
→ Voice Harness validates JSON
→ Voice Harness persists tool call/result
→ Vapi tool result carries JSON
→ Web SDK emits tool-calls-result
→ frontend renders existing widget
→ frontend submits to Laravel
→ frontend adds Laravel result to Vapi conversation
→ voice conversation continues
```

## Vapi support for this

Vapi supports configuring:

```text
clientMessages:
- tool-calls
- tool-calls-result
```

The Web SDK emits these through its `message` event.

A synchronous server tool returns:

```json
{
  "results": [
    {
      "toolCallId": "...",
      "result": "{\"widgetType\":\"structured-form\", ...}"
    }
  ]
}
```

The result is officially string-shaped, so the widget JSON should be serialized and then parsed and validated by the frontend.

This is a different transport from Pi’s SSE, but it can feed the same frontend widget dispatcher:

```typescript
renderRegisteredWidget(validatedWidgetPayload);
```

Official references:

- https://docs.vapi.ai/tools/custom-tools
- https://docs.vapi.ai/api-reference/webhooks/client-message
- https://github.com/VapiAI/client-sdk-web

---

# The blocking problem

This is the main difference from Pi.

## Pi

```text
Tool returns widget JSON
→ terminate:true
→ Pi request ends
→ no further model activity
→ user submits
→ new Pi turn starts
```

## Vapi

```text
Tool returns widget JSON
→ Vapi considers the tool resolved
→ model is unblocked
→ voice call remains active
```

Vapi does not currently expose:

- `pause-model`
- `resume-model`
- A browser command that later resolves a pending server tool.
- A durable indefinite suspension of a live call.

Muting the assistant only mutes audio. It does not pause model processing.

## Practical solution: soft block the section, not the call

The voice agent can remain available as widget-local assistance while the widget is open:

```text
Vapi requests widget
→ frontend renders it
→ agent acknowledges:
   “I’ve opened the form. Fill it out and let me know
    if you need help.”
→ agent does not advance the section
→ user may ask clarification questions
→ frontend submits widget to Laravel
→ frontend injects submission result
→ agent advances
```

This actually aligns with `spec.md:114-117`, which allows contextual widget assistance while requiring explicit confirmation before the main conversation proceeds.

The system prompt and harness policy would enforce:

- Do not ask the next section question while a blocking widget is open.
- Do not treat proposed widget values as confirmed.
- Do not perform subsequent mutating tools before submission.
- You may answer questions about completing the current widget.
- Continue only after receiving a trusted widget-submission message.

The harness can reject additional mutating tool calls while its voice session is marked as waiting for widget submission. The frontend remains the owner of the open-widget state.

This is a **soft conversational wait**, not a hard Vapi runtime pause.

---

# Returning the Laravel response to Vapi

After successful submission, the frontend can inject an application message into the current call:

```typescript
vapi.send({
  type: "add-message",
  message: {
    role: "user",
    content: JSON.stringify({
      type: "widgetSubmission",
      toolCallId,
      widgetType,
      result: laravelResponse
    })
  },
  triggerResponseEnabled: true
});
```

Vapi documents `add-message` as a way to insert background context and optionally trigger a response.

This is not a late tool result for the original tool call. That tool was already resolved when Node returned the widget JSON. It is a new application message analogous to the new Pi user/custom widget-submission message.

Semantically, the two modes remain aligned:

```text
Pi:
widget tool result
→ request ends
→ new turn contains widgetSubmission

Vapi:
widget tool result
→ voice agent waits
→ add-message contains widgetSubmission
→ voice conversation proceeds
```

---

# Alternative: hard block the Vapi tool

It is technically possible to hold the Vapi server-tool HTTP request open:

```text
Vapi tool call
→ Node validates widget
→ Node sends widget to frontend out-of-band
→ frontend submits to Laravel
→ Node finally returns tool result
→ Vapi continues
```

But:

- Node would need its own SSE/WebSocket connection to the frontend.
- The widget would not arrive through Vapi.
- Vapi’s current maximum server-tool timeout is approximately 300 seconds.
- Uploads and long forms can exceed that.
- Page reload and abandonment become difficult.

I would not use this as the general mechanism.

---

# Switching Pi and Vapi against the same context

This is feasible, but “same context” must mean a normalized semantic context, not the same provider-native session object.

## Pi → Vapi

Before switching:

1. Complete/checkpoint the active Pi turn.
2. Read the section’s Pi session artifact.
3. Produce a Vapi-compatible context projection:
   - Section instructions.
   - Current task/question.
   - Recent finalized user/assistant exchanges.
   - Confirmed widget results.
   - Structured customer knowledge.
   - Compact summary of older conversation.
4. Start Vapi with that context in its model’s initial messages or dynamic variables.

Vapi supports saved or transient assistants, `assistantOverrides`, dynamic variables, and initial model messages.

## Vapi → Pi

Before switching back:

1. End or checkpoint the Vapi call.
2. Obtain finalized Vapi transcript/messages.
3. Persist the voice session artifact.
4. Normalize completed voice exchanges and widget interactions.
5. Inject those into the next Pi turn as application/voice conversation messages or as a bounded context projection.

Pi does not need Vapi’s raw provider-specific tool-message structures. It needs the semantic results:

```text
User and assistant voice transcript
Confirmed widget submission
Relevant structured facts
Current section progress
```

## What cannot transfer exactly

The following cannot move transparently between runtimes:

- In-progress provider stream.
- Hidden model state or reasoning.
- Provider prompt caches.
- Unfinished tool calls.
- Vapi speech/interruption state.
- Provider-specific tool-call message formatting.

Switching should happen at a stable boundary—not in the middle of an utterance or tool execution.

---

# Session persistence implication

Your Pi mode can remain unchanged.

Voice mode needs its own analogous artifact:

```text
Pi section artifact
├── Pi messages
├── Pi tool calls
└── Pi tool results

Vapi voice artifact
├── finalized transcript/messages
├── Vapi tool calls
├── Vapi tool results
└── call metadata
```

At mode-switch time, the active harness receives a context projection assembled from the relevant prior artifacts.

You could eventually define one normalized section transcript format, but that is not required to prove the MVP architecture. The minimal approach is:

- Pi keeps its existing session format.
- Vapi keeps a voice artifact.
- The respective context adapters translate at mode boundaries.
- Confirmed domain data always comes from Laravel.

---

# Frontend impact

The existing widget components can remain unchanged. The new work is mostly routing and interaction state:

```text
section mode:
- text
- voice

voice state:
- connecting
- active
- waiting_for_widget
- ending
- failed

widget source:
- pi-sse
- vapi-tool-result
```

Both sources feed the same widget registry:

```text
Pi SSE widget payload ─────┐
                           ├→ validate → render widget
Vapi tool result payload ──┘
```

While voice mode is active:

- Disable the normal text input.
- Keep widgets editable.
- Keep Vapi microphone/call controls available.
- Optionally allow voice questions about the active widget.
- Submit all widgets through the same Laravel endpoints.
- Inject successful submission responses back into Vapi.
- Re-enable text only after ending/checkpointing voice mode.

---

# Feasibility assessment

| Capability | Feasibility |
|---|---|
| Use same frontend widget components | High |
| Vapi calls custom tool on Node harness | High |
| Node tool result reaches Web SDK as JSON | High; integration-test exact delivery |
| Frontend submits widget to Laravel | High |
| Frontend injects Laravel response into active Vapi call | High |
| Vapi stays active for widget-local help | Medium-high |
| Hard-pause Vapi until submission | Not directly supported |
| Move semantic section context Pi → Vapi | High |
| Move semantic voice context Vapi → Pi | High |
| Reuse raw Pi session directly as Vapi state | Not feasible |
| Preserve exact model state while switching | Not feasible |
| Browser voice with visual widgets | High |
| Phone-only voice with visual widgets | Not feasible without a second screen |

## Overall judgment

Your proposed architecture is feasible if we define the invariant as:

> Pi and Vapi are interchangeable section-conversation actors that consume the same semantic context and emit the same frontend widget protocol, while retaining different runtime/session formats.

The only significant deviation from the Pi cycle is that Vapi cannot hard-terminate or suspend its model loop while preserving the same active call. For browser MVP, a soft waiting state—where the Vapi agent can help with the open widget but cannot advance until the frontend injects the confirmed Laravel result—is a reasonable equivalent and matches the widget-local assistance requirement.
