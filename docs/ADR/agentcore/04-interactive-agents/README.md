# Interactive Agent Widgets

## Summary

- Implement widgets as first-party components owned and handled by the frontend instead of using MCP Apps.
- Defer a widget knowledge base because the initial widgets are simple and do not have enough meaningful variation to justify one.
- Treat widget presentation as a regular agent tool call: the model generates JSON, the harness validates it, and Node persists the finalized assistant tool call and tool result as ordered conversation events through Laravel before delivery.
- Use TypeBox for Pi widget-tool validation, which is already built into `pi-agent-core`.
- The frontend **owns the widgets, rendering and unconfirmed draft state**. Laravel owns the type-specific business endpoints, validation, and domain records created when the user submits.
- Pi delivers persisted widget JSON over SSE. In voice mode, the standalone Vapi harness returns a model-facing tool result while Vapi separately emits the serialized widget JSON to the Web SDK as a client `tool-calls-result` message.
- Integrate Vapi as voice and treat it as an entirely separate harness from the text based (Pi) harness, rather than trying to force it through Pi.
- Vapi is integrated through an additonal voice harness on the Node runtime as a voice agent, with the sole tradeoff that conversations are not turn based and are going to be a continuous stream to the Vapi agent, which is an inherent behavior of Vapi and is acknowledged in the architecture design.
- Runtime telemetry records widget tool execution metadata, and actual widget data is stored in SQL through cooperative update for MVP. System/infra scaling and improvements are deferred.
- The approved interactive-agent tool catalog, bounded context projection, authority rules, and explicit non-tools are specified in [`../05-interactive-agent-tools-and-context/README.md`](../05-interactive-agent-tools-and-context/README.md).

## Goals

1. Keep Laravel as the central backend for business logic without introducing a Laravel widget resource or generic widget lifecycle.
2. Be able to view widget interaction data from SQL after page reloads, interrupted streams, and runtime failures; unconfirmed drafts remain frontend-owned.
3. Make completed interactions visible in conversation and admin history.
4. Support assistance while a widget is open without treating unconfirmed values as application truth.
5. Allow additional first-party widget types without changing the core chat architecture.
6. Let Pi text mode and standalone Vapi voice mode feed the same frontend widget protocol, and allow seamless transition and usage between Vapi and Pi modes.
7. Keep each agent runtime small, direct, observable, and replaceable as per `02`.

## Chat modalities 

We split interaction modes into voice (Vapi) and default (Pi). While we use 2 distinct harnesses, they share the same unified model:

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

The 2 modes remain aligned and functionally achieve the same thing:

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

**Rationale:** We do not need to end up building 2 different widget flows and manage them. Additionally, the user should not turn on voice mode just to get a compeletely blind agent, the transition should be seamless from Pi to Vapi modes and conversely from Vapi back to Pi mode.

```
Pi → Vapi → Vapi agent knows the previous session information and continues onward from there, instead of completely blind, which would break the UX. 
```
```
```

The frontend is responsible for ensuring that only one mode is selected and active at a time such that the modes do not interfere and break; there should only also be one mode responsible for extending the current session as well. The frontend selects which runtime is currently active:

```text
Text mode:
Frontend ⇄ Pi through HTTP/SSE

Voice mode:
Frontend ⇄ Vapi through Web SDK/WebRTC
Vapi ⇄ standalone Node Voice Harness for tools

Widget submissions:
Frontend → Laravel in either mode
```

This keeps the Vapi agent as a side actor rather than turning voice into a completely separate product workflow. For more information, see `docs/ADR/agentcore/04-interactive-agents/references/08-voice-mode-widget-loop-feasibility-assessment.md`.

### Where each component lives 

For both Pi and Vapi modes, they live under the same Node runtime: 

```text
Node agent service
├── Pi Interactive Harness
│   ├── Pi Agent Core
│   ├── text turns
    ├── save conversation-event through SQL 
│   └── SSE widget delivery
│
└── Vapi Voice Harness
    ├── Vapi configuration/client
    ├── section-context adapter
    ├── Vapi tool handlers
    ├── widget JSON validation
    ├── save conversation-event through SQL 
    └── Vapi callback endpoints
```

- **Voice agent:** runs on Vapi.
- **Voice Harness:** runs on Node.
- **Business logic:** runs on Laravel.
- **Rendering and draft state:** live in the frontend.

The actual voice agent/model runs in Vapi’s infrastructure. The Node Voice Harness configures and integrates it.

Resulting flow:

```text
Frontend → Laravel
           authorize voice session

Laravel → Node Voice Harness
          obtain Vapi setup/configuration

Frontend ⇄ Vapi
           direct WebRTC conversation

Vapi → Node Voice Harness (all tools and agent integrations on Node runtime)
       tool calls and callbacks

Frontend → Laravel
           widget business submission

Frontend → Vapi
           inject Laravel result and continue
```

Separation of concerns, for both Pi and Vapi modes:

| Concern | Owner |
|---|---|
| Deciding a widget is needed | Agent/model |
| Generating and validating widget JSON | Agent harness/tool |
| Persisting widget interaction | Node through Laravel as ordered SQL conversation events |
| Rendering and editing | Frontend |
| Unconfirmed draft | Frontend |
| Submission and business validation | Laravel |
| Confirmed result | Laravel/domain state plus agent-session continuation |

### Pi (text) mode

Pi text mode is enabled directly after frontend obtains JWT from Larvel, and communicates directly with the Node agent runtime.

```text
User message
→ frontend creates a conversation turn and opens the Pi SSE stream
→ Node loads the conversation session and runs Pi
→ model selects a registered widget tool and generates JSON
→ TypeBox validates the tool arguments
  → invalid: return a tool error to the model; send nothing to the frontend
  → valid: execute the presentation-only widget tool with terminate:true
→ Node commits the finalized assistant tool call and validated tool result
  through Laravel as SQL conversation events
→ after the SQL commit, the SSE adapter sends the widget JSON and its
  conversation/session/tool-call correlation to the frontend
→ request ends

Frontend
→ validates the payload against the registered widget schema
→ selects and renders the first-party component
→ owns the unconfirmed draft

User submits
→ frontend POSTs values and/or resource IDs to the widget type's Laravel
  business endpoint with conversation/session/tool-call correlation and an
  idempotency key
→ Laravel authorizes, performs type-specific validation, commits domain data,
  and returns the authoritative business result
→ frontend obtains a new turn ticket and starts a new Pi turn carrying that result
→ Node loads conversation history containing the original widget tool call/result through Laravel -> SQL
→ Node appends the Laravel result as a new user/application message
→ Pi continues
```

The tool-call ID is correlation metadata, not the ID of a Laravel widget record. Laravel does not create, persist, expose, cancel, confirm, supersede, resume, or claim a widget. It owns only the submitted business command and the domain resources or records that command creates or changes.

### Vapi voice mode

The Vapi harness uses the same generated widget JSON and frontend registry through a different transport:

```text
Vapi model selects a registered widget tool and generates JSON
→ Vapi calls the tool on the standalone voice harness
→ voice harness validates the tool call/result and writes to SQL
→ voice harness returns the model-facing tool result to Vapi
→ Vapi separately emits the serialized widget JSON to the Web SDK as a
  client tool-calls-result message
→ frontend validates and renders the same first-party component
→ frontend submits to the same type-specific Laravel business endpoint
→ frontend adds Laravel's authoritative result to the active Vapi context
→ the Vapi agent continues
```

For more clarification, see `docs/ADR/agentcore/04-interactive-agents/references/09-vapi-flow-clarification.md`.

#### Core blocking difference between Vapi and Pi mode: no turn-based termination 

Vapi does not provide Pi's `terminate:true` semantics while preserving the same active call. While a blocking widget is open, the voice agent may provide widget-local assistance but must not advance the section or treat draft values as confirmed. The frontend disables text input while voice mode is active and remains responsible for widget interaction and submission.

Thus, we soft block the section and not the call itself. The voice agent can remain available as widget-local assistance while the widget is open:

```text
Vapi requests widget
→ frontend renders it
→ agent acknowledges:
   “I’ve opened the form. Fill it out and let me know
    if you need help.”
→ agent does not advance the section; either through 1) system prompt, 2) custom tool call to enforce frontend to mute the agent conversation, 3) pause the conversation and restart once needed (the frontend can have a button for this)
→ user may ask clarification questions
→ frontend submits widget to Laravel
→ frontend injects submission result
→ agent advances
```

Which actually aligns with `spec.md:114-117` to allow contextual widget assistance while requiring explicit confirmation before the main conversation proceeds, even in voice mode.

We can use the system prompt and harness policy to enforce the following in voice mode:

- Do not ask the next section question while a blocking widget is open.
- Do not treat proposed widget values as confirmed.
- Do not perform subsequent mutating tools before submission.
- You may answer questions about completing the current widget.
- Continue only after receiving a trusted widget-submission message.

Which is adequate guardrails for the voice agent, as the actual progression is gated by the widget flow and dictated by the client frontend and Laravel. The voice agent is a side actor that is constrained and will not proceed with a conversation and break the user in this case.

An alternative is hard blocking the Vapi tool. It is technically possible to hold the Vapi server-tool HTTP request open:

```text
Vapi tool call
→ Node validates widget
→ Node sends widget to frontend out-of-band
→ frontend submits to Laravel
→ Node finally returns tool result
→ Vapi continues
```

With the following tradeoffs:

- Node would need its own SSE/WebSocket connection to the frontend.
- The widget would not arrive through Vapi.
- Vapi’s current maximum server-tool timeout is approximately 300 seconds.
- Uploads and long forms can exceed that.
- Page reload and abandonment become difficult.

So, TODO: We should explore other methods once MVP is complete if it is needed, such as a frontend muting mechanism to prevent the voice agent from ingesting random noise after a turn, when the user is filling out the widget themselves.

#### Giving feedback to Vapi voice agent after a single widget flow/turn is complete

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

### Seamless bridging between Vapi and Pi

We achieve this by creating a normalized adapter on the Node agent runtime, for example through an interface to do provider-neutral section context injection:

```typescript
interface SectionAgentContext {
  sectionId: string;
  conversationId: string;
  contextVersion: number;

  sectionInstructions: string;
  currentObjective: string;
  conversationSummary: string;
  recentMessages: NormalizedMessage[];

  confirmedKnowledge: ConfirmedFact[];
  completedDomainResults: DomainResult[];

  piSessionId?: string;
  piLeafId?: string;
  vapiCallId?: string;
}
```

#### Pi to Vapi 

The user starts off in Pi (text) mode, and requests voice mode. The Node runtime then:

1. Completes/checkpoints the active Pi turn.
2. Reads the section’s SQL conversation history.
3. Produces a Vapi-compatible context projection:
   - Section instructions.
   - Current task/question.
   - Recent finalized user/assistant exchanges.
   - Confirmed widget results.
   - Structured customer knowledge.
   - Compact summary of older conversation.
4. Starts Vapi with that context in its model’s initial messages or dynamic variables.

Vapi supports saved or transient assistants, `assistantOverrides`, dynamic variables, and initial model messages.

#### Switching back from Vapi to Pi 

Because the default is Pi mode, we can always be sure that when this transition happens, the user is switching back to Pi mode. Before switching back, we:

1. End or checkpoint the Vapi call.
2. Obtain finalized Vapi transcript/messages.
3. Normalize and save voice exchanges and widget interactions through Laravel to SQL.
4. Inject the normalized SQL history into the next Pi turn as application/voice conversation messages or as a bounded context projection.

Pi does not need Vapi's raw provider-specific tool message structures, and only needs the semantics:

```text
User and assistant voice transcript
Confirmed widget submission
Relevant structured facts
Current section progress
```

We will not move the following from Vapi to Pi:

- In-progress provider stream.
- Hidden model state or reasoning.
- Provider prompt caches.
- Unfinished tool calls.
- Vapi speech/interruption state.
- Provider-specific tool-call message formatting.

Because of this rationale, switching should happen at a stable boundary, such as when the user requests to do so, and not in the middle of a conversation or tool execution. Any in progress conversation streaming will be cut off, and managed by the frontend.

## Session persistence 

Structure:

```text
Customer
├── SectionConversation A
│   ├── session saved to SQL as conversation events
│   └── current context handoff cursor
│
├── SectionConversation B
│   ├── session saved to SQL as conversation events
│   └── current context handoff cursor
│
└── Shared confirmed customer knowledge
    └── Laravel projection available to every section
```

Each section uses the same Pi/Vapi harness implementations with different:

- Section identity.
- Instructions and questions.
- Conversation/session IDs.
- Relevant customer knowledge.
- Current progress.

We retain widget interactions as authoritative ordered SQL conversation events containing the finalized assistant tool call, validated tool result, and later authoritative domain result.

Telemetry in `03`; it records execution metadata and is not conversation persistence. Any normalized export is derived from SQL by Laravel and is not part of interactive-session recovery.

The conversational order records the generated widget and later authoritative business result directly:

```text
User message
Assistant message containing the widget tool call
Tool-result message containing validated widget JSON
New user/application message containing Laravel's authoritative domain result
Assistant continuation
```

This lets us:

- re-render a generated widget after reload by replaying its persisted tool result;
- display the widget tool output and subsequent domain result in conversation history;
- correlate a submission using conversation ID, agent session ID, and tool-call ID;
- restore the conversation from the last SQL event sequence;
- show the same interaction in the admin history; and
- continue the agent from Laravel's response without querying a widget record.

This means:

1. The frontend owns an unfinished draft. It remains local and ephemeral unless the frontend deliberately stores it locally.
2. On reload, the client obtains conversation history from Laravel and frontend can render previous submitted widgets. 
3. Laravel persists the transcript/session history without owning a generic widget lifecycle, and separately persists real resources and domain records such as documents, voice sessions, answers, and claims.
4. The final submitted widget result is persisted as the input to the continuation, preserving the completed interaction in agent history.

### rationale for session persistence 

The specification requires distinct conversation state, not necessarily a separately implemented agent class for every section. `spec.md` requires:

- One independent conversation thread per section.
- Returning to a section exactly where the user left it.
- Shared confirmed customer knowledge across sections.
- More proactive cross-section knowledge for Operations Manual sections.

That maps naturally to:

```text
Section A → conversation/session A
Section B → conversation/session B
Section C → conversation/session C
```

So we do not need a complex `TreeManager` and should keep this as straightforward as possible.

## Final frontend impact 

The frontend owns the widget components and only renders based on the intake JSON which goes through the Node runtime's tool guardrails. This does not mean that the frontend should not do error handling for the respective intake JSON; but there is virtually no change to how the frontend would look even with the 2 modes (we can use the same page for this with `useState` to do routing, and modes management), since the work is mostly routing and interaction state:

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

### Important requirements for frontend chat UI

We need to make sure that while voice mode is active:

- Disable the normal text input.
- Keep widgets editable.
- Keep Vapi microphone/call controls available.
- Optionally allow voice questions about the active widget.
- Submit all widgets through the same Laravel endpoints.
- Inject successful submission responses back into Vapi.
- Re-enable text only after ending/checkpointing voice mode.

## Rationale for not using MCP Apps

MCP Apps standardizes a useful set of concerns for portable interactive tools. It defines how an MCP tool identifies a UI resource, how a host renders that resource in a sandboxed frame, how the embedded application and host exchange messages, and how capabilities such as display modes and host context are negotiated, but it is not valuable to us because we do not have the same interactive tool needs to run in multiple independently owned MCP hosts, and we will need to scaffold and build more to use MCP, which outweighs the benefits.

Those responsibilities add more product-specific work. MCP Apps does not define what we need to get a working product but rather what our app needs to comply with to use it, and everything else still needs to be built.  

### Advantages

- **portability**: A widget packaged as an MCP App can potentially be presented by several compatible hosts without developing a separate host-specific integration for each one.
- **built in sandboxxing**: provides a security boundary when a host executes external UI using iframes.
- **standardization**: offers a standard vocabulary for connecting tool results to interactive UI. 

For self-contained widgets running in a single first-party host, these benefits do not offset the additional protocol and hosting work.

### Tradeoffs

- Sandbox is less valuable to us because code is first-party and ships with the customer frontend. We own the app, so the iframes make it more complicated with no benefit.
- We own the whole harness and chat and be responsible for the host side of MCP Apps rather than receiving that functionality from another platform. 
- We would still need to implement MCP session management, capability negotiation, resource loading, sandbox hosting, host-to-app message routing, lifecycle handling, security policy enforcement, error handling, and recovery behavior.
- MCP Apps make a second application protocol we do not need, which leads to more routing complexity and auth scaffolding for server tools and credentials.

## Rationale for going with self-owned widgets

A self-owned widget system keeps rendering inside the first-party frontend while preserving the current backend and agent-runtime boundaries.

### Advantages & Tradeoffs 

We have simple UI for the initial product and that owning the full widget within our application natively takes away all of the tradeoffs mentioned in MCP Apps. This means that our widgets will be first-party and will only work on our system (which is intended), and not having iframes will mean that the widgets share the same properties/security as the core product application, with the frontend controlling and reviewing all widget code directly instead.

The harness owns widget tool execution, Node commits finalized transcript events through Laravel, and the frontend owns presentation and draft state. Laravel retains the ordered conversation history as session turns/events plus the ordinary business endpoints and validation rules required by each widget type. Laravel does not manage widget cycle and should only care about the results of the widgets, not what each widget from the agent is and what they should look like; widgets are closely coupled to the agent and should stay that way. The only tradeoff is that we need to do 2 stage validation to ensure that the widgets' data submitted to Laravel through the frontend hook is of the right shape.

