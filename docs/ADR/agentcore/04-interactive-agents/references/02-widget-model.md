No files changed. Here is a paste-ready section.

## Widget flow

```text
┌──────────────┐
│ User message │
└──────┬───────┘
       │ direct HTTP request
       ▼
┌──────────────────────────────┐
│ Node interactive agent       │
│                              │
│ 1. Load conversation session │
│ 2. Run Pi agent loop         │
│ 3. Stream text through SSE   │
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│ Model decides structured UI  │
│ is more appropriate than text│
└──────────────┬───────────────┘
               │ widget tool call
               ▼
┌──────────────────────────────┐
│ Pi Agent Core                │
│                              │
│ Validates tool arguments     │
│ against strict JSON Schema   │
└──────────┬───────────┬───────┘
           │ invalid   │ valid
           ▼           ▼
┌──────────────────┐  ┌──────────────────────────────┐
│ Tool error sent  │  │ Widget tool executes         │
│ back to model    │  │                              │
│                  │  │ • Returns model-facing text  │
│ Nothing sent to  │  │ • Returns UI data in details │
│ the frontend     │  │ • Sets terminate: true       │
└──────────────────┘  └──────────────┬───────────────┘
                                     │
                                     ▼
                      ┌──────────────────────────────┐
                      │ Session transcript persists  │
                      │                              │
                      │ • Assistant tool call        │
                      │ • Final tool result/details  │
                      └──────────────┬───────────────┘
                                     │ persisted first
                                     ▼
                      ┌──────────────────────────────┐
                      │ Node SSE adapter             │
                      │                              │
                      │ Converts the persisted Pi    │
                      │ tool-result message into an  │
                      │ application widget event     │
                      └──────────────┬───────────────┘
                                     │ SSE
                                     ▼
                      ┌──────────────────────────────┐
                      │ Frontend                     │
                      │                              │
                      │ 1. Validates widget payload  │
                      │ 2. Selects registered        │
                      │    first-party component     │
                      │ 3. Renders component         │
                      │                              │
                      │ The frontend never renders   │
                      │ model-provided code or HTML. │
                      └──────────────┬───────────────┘
                                     │ user confirms
                                     ▼
                      ┌──────────────────────────────┐
                      │ New direct request to Node   │
                      │                              │
                      │ • Widget tool-call ID        │
                      │ • Submitted widget values    │
                      └──────────────┬───────────────┘
                                     │
                                     ▼
                      ┌──────────────────────────────┐
                      │ Node validates submission    │
                      │ and appends it to session    │
                      └──────────────┬───────────────┘
                                     │
                                     ▼
                      ┌──────────────────────────────┐
                      │ Agent starts next turn using │
                      │ the submitted widget result  │
                      └──────────────────────────────┘
```

Pi’s native tool schema is TypeBox/JSON Schema. Zod may additionally validate HTTP and SSE boundaries, but a Zod-to-JSON-Schema layer is not required for the agent tool.

The application should emit the widget SSE event after receiving the persisted `toolResult` message rather than from the earlier `tool_execution_start` event. `tool_execution_start` contains raw, not-yet-validated model arguments.

## Why there is no widget knowledge base

A widget knowledge base solves a problem the initial product does not have.

The frontend owns a small, finite registry of trusted components. The agent does not need to retrieve an existing widget definition; it only needs to select an allowed interaction type and generate its content.

For example, the agent can draft:

- Field labels and descriptions.
- Allowed field types.
- Selection options.
- Required-field settings.
- Initial values.
- User-facing instructions.

The agent cannot draft:

- React components.
- HTML or JavaScript.
- Arbitrary component names.
- Executable validation logic.
- Network destinations or business actions.

The tool’s strict schema limits the model to the presentation data understood by the frontend. Pi validates this data before the tool executes, and the frontend validates it again before rendering.

A widget knowledge base would add:

- A lookup tool and another model/tool round trip.
- Laravel and network availability in the rendering path.
- Version synchronization between stored definitions and frontend code.
- Stale or unsupported definitions.
- Authorization and caching concerns.
- A storage system for definitions already represented more reliably in source code.

The frontend registry is already the catalog of supported widgets. The agent receives more useful freedom by composing a form from approved primitives than by searching for a previously stored form that may not fit the current conversation.

If the product later gains a large collection of administratively managed business forms, those can be stored as form templates. That is business configuration, not a knowledge base of executable widgets, and should only be introduced when such forms actually exist.

## Session persistence

The conversation session is the sole record of the widget interaction. No separate widget instance, widget ledger, or widget-state table is required.

A session records the interaction in its natural conversational order:

```text
User message
Assistant message containing widget tool call
Tool-result message containing validated widget data
User/application message containing confirmed widget result
Assistant continuation
```

This provides everything needed to:

- Re-render an active widget after a page reload.
- Display completed widgets in conversation history.
- Correlate a submission using the original tool-call ID.
- Restore the conversation after a Node restart.
- Show the same history in the admin interface.
- Allow the agent to continue from the confirmed result.

The frontend’s unfinished draft may remain local and ephemeral. Only the generated widget and confirmed submission need to enter the session.

On reload, the client obtains the session transcript and interprets widget tool results through the same frontend component registry. A widget tool result without a later matching submission is pending; one with a matching submission is completed.

Files or other external resources still require their normal storage. Their identifiers can appear in the submitted widget result, but that resource storage is separate from persisting the widget interaction itself.
