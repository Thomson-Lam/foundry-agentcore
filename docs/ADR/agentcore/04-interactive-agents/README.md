# Interactive Agent Widgets

## Summary

- Implement widgets as first-party components instead of using MCP Apps for our chat agent.
- Defer the knowledge base of widgets idea because most of our widgets are simple and do not actually have big variations that would warrant a full knowledge base with widgets that are diverse enough for it.
- Treat widgets as regular tool calls in the agent loop (see widget flow below) and let the frontend code control all styling and design of the widgets; the agent should only invoke a skill to use the tool and call the tool to return JSON.
- Use Typebox to do widget tool call type validation, which is already built into `pi-agent-core`.
- Because telemetry in `03` already accounts for tool calling and session persistence is addressed in `02`, the conversation session will be the only needed full record storage of widget interaction while telemetry will provide runtime execution metadata of the widget as a tool call subtype.
- The choice and decision of Voice AI **is currently deferred**.

## Goals 

The most important criteria are:

1. Deliver the initial product within a short implementation window.
2. Keep Laravel as the central backend for all business logic.
3. The chat widgets must recover cleanly across page reloads, interrupted streams, and Node process failures.
4. The completed interactions must be visible in conversation and admin history.
5. Support widget-local assistance without contaminating the main conversation.
6. Allow additional first-party widget types without changing the core chat architecture.
7. Keep the agent runtime small, direct, observable, and replaceable as per `02`.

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
               │ agent loads skill, calls widget tool call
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
                                     │ tool call telemetry (cooperative update)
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
                                     │ user completes form 
                                     ▼
                      ┌──────────────────────────────┐
                      │ POST to Laravel backend      │
                      │                              │
                      │ • with Widget tool-call ID   │
                      │ • auth and DB CRUD           │
                      └──────────────┬───────────────┘
                                     │ returns response to frontend 
                                     ▼
                      ┌──────────────────────────────┐
                      │ frontend returns result to   │
                      │ agent appended as next agent │
                      │ turn                         │
                      └──────────────┬───────────────┘
                                     │
                                     ▼
                      ┌──────────────────────────────┐
                      │ Agent starts next turn using │
                      │ the submitted widget result  │
                      └──────────────────────────────┘
```

Clarification for the widget flow: Because the widgets assigned are mostly forms and need to go through the Laravel backend, the frontend is responsible for continuing the next agent turn from the prior tool call result in this current assumption:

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
An alternative is to simply treat specific widgets as tool calls that query the Laravel backend and:

1. create a `submit_form` tool and directly rely on the agent (not recommended)
2. create an endpoint to handle widget submissions on the agent runtime and restarting the terminated agent turn after the frontend submits the widget given the session ID (ideal and recommended, with the tradeoff of being more roundabout and not as direct but likely safer than the current proposed flow)

> TODO: the full widget flow requires a decision and a second pass/discussion.

## Session persistence & telemetry

We persist tool calls and examine the traces in 2 ways:

1. Full session record/transcript (`.json`, `.jsonl`)
2. Telemetry through tool calls (addressed in `03`)

The conversational order records the widget tool call's full output and result directly:

```text
User message
Assistant message containing widget tool call
Tool-result message containing validated widget data
User/application message containing confirmed widget result
Assistant continuation
```

This already provides us with everything we need to:

- re-render an active widget after a page reload on the frontend.
- display completed widgets in conversation history.
- correlate a submission using the original tool-call id.
- restore the conversation after a node restart.
- show the same history in the admin interface.
- allow the agent to continue from the confirmed result.

This means: 

1. A frontend with a widget open that has an unfinished draft may remain local and ephermeral, and only the generated widget and confirmed submission need to enter the session. 
2. On reload, the client obtains the session transcript and interprets the widget tool results through a frontend component.
3. Files or other external resources still require their normal storage. Their identifiers can appear in the submitted widget result, but that resource storage is separate from persisting the widget interaction itself.

## Rationale for not using MCP Apps

MCP Apps standardizes a useful set of concerns for portable interactive tools. It defines how an MCP tool identifies a UI resource, how a host renders that resource in a sandboxed frame, how the embedded application and host exchange messages, and how capabilities such as display modes and host context are negotiated, but it is not valuable to us because we do not have the same interactive tool needs to run in multiple independently owned MCP hosts, and we will need to scaffold and build more to use MCP, which outweighs the benefits.

Those responsibilities add more product-specific work. MCP Apps does not define what we need to get a working product but rather what our app needs to comply with to use it, and everything else still needs to be built.  

### Advantages

- **portability**: A widget packaged as an MCP App can potentially be presented by several compatible hosts without developing a separate host-specific integration for each one.
- **built in sandboxxing**: provides a security boundary when a host executes external UI using iframes.
- **standardization**: offers a standard vocabulary for connecting tool results to interactive UI. 

For self-contained widgets running as a single host, these benefits will reduce time to feature.

### Tradeoffs

- Sandbox is less valuable to us because code is first-party and ships with the customer frontend. We own the app, so the iframes make it more complicated with no benefit.
- We own the whole harness and chat and be responsible for the host side of MCP Apps rather than receiving that functionality from another platform. 
- We would still need to implement MCP session management, capability negotiation, resource loading, sandbox hosting, host-to-app message routing, lifecycle handling, security policy enforcement, error handling, and recovery behavior.
- MCP Apps make a second application protocol we do not need, which leads to more routing complexity and auth scaffolding for server tools and credentials.

## Rationale for going with self-owned widgets

A self-owned widget system keeps rendering inside the first-party frontend while preserving the current backend and agent-runtime boundaries.

### Advantages & Tradeoffs 

We have simple UI for the initial product and that owning the full widget within our application natively takes away all of the tradeoffs mentioned in MCP Apps. This means that our widgets will be first-party and will only work on our system (which is intended), and not having iframes will mean that the widgets share the same properties/security as the core product application, with the frontend controlling and reviewing all widget code directly instead.

The only tradeoff is that we have to manage the full widget lifecycle and bake it into the agent harness as a tool call.

