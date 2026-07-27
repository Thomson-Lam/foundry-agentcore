## Sanity check

Your instinct is sound, with one adjustment:

**Use MCP Apps as an isolation and portability boundary—not as the default rendering system for every chat element.**

MCP Apps already standardizes the difficult parts of embedding arbitrary mini-apps: a tool declares a versioned UI resource, the host loads it into a sandboxed iframe, and the iframe communicates with the host through JSON-RPC over `postMessage`. The official SDK includes an App Bridge for iframe rendering, message routing, tool-call proxying, and security-policy enforcement. ([GitHub][1])

That value exists even when your app does not connect to external services. “Connectivity” is MCP’s original motivation, but **sandboxed application delivery is itself a legitimate reason to adopt MCP Apps**.

However, using an iframe for every weather card, confirmation prompt, table, or progress indicator would add unnecessary complexity.

## The architecture I would recommend

```text
                         ┌─────────────────────────┐
                         │      Agent runtime      │
                         │ tools, state, reasoning │
                         └────────────┬────────────┘
                                      │
                       SSE / HTTP stream / AG-UI
                                      │
                         ┌────────────▼────────────┐
                         │       Chat shell        │
                         │ messages, composer,     │
                         │ threads, attachments    │
                         └────────────┬────────────┘
                                      │
              ┌───────────────────────┴────────────────────────┐
              │                                                │
    Native component registry                       MCP Apps host
    trusted first-party widgets                 untrusted/rich/portable UI
              │                                                │
       React components                         sandboxed iframe + bridge
```

Use two rendering paths:

1. **Native components for common, trusted UI**

   * Cards
   * Tables
   * Forms
   * Approvals
   * Progress indicators
   * Search results
   * Citations
   * File previews

2. **MCP Apps for UI that is**

   * Supplied by plugins or separate teams
   * Potentially untrusted
   * Complex enough to behave like a mini-application
   * Intended to run in Claude, ChatGPT, Copilot, or another compatible host
   * Dependent on separate framework bundles or custom JavaScript

This hybrid approach gives you polished native chat most of the time while preserving the option to embed arbitrary application experiences safely.

## Why not use MCP Apps for everything?

An iframe solves security isolation, but it creates costs:

* Separate JavaScript and CSS bundles
* More memory per active widget
* Focus and keyboard-navigation boundaries
* More complicated accessibility testing
* Cross-frame event and state synchronization
* Theme propagation rather than normal CSS inheritance
* Awkwardness around menus, dialogs, tooltips, and overlays
* Harder integration with the surrounding message layout
* Potential cumulative layout shifts during resizing

MCP Apps provides host style variables, theme synchronization hooks, and automatic resize support, but your chat host still owns the outer message layout, width constraints, spacing, loading states, and fallback presentation. ([Model Context Protocol][2])

In other words: **MCP Apps saves you from implementing a secure micro-frontend runtime. It does not replace your chat design system.**

## The most practical stack choices

| Need                                  | Strong option                                   | My assessment                                       |
| ------------------------------------- | ----------------------------------------------- | --------------------------------------------------- |
| Complete customizable chat shell      | **assistant-ui**                                | Best neutral/open React starting point              |
| Lower-level streaming and tool parts  | **Vercel AI SDK UI**                            | Best when you want architectural control            |
| Backend–frontend agent event protocol | **AG-UI**                                       | Useful for long-running, stateful agent interaction |
| Turnkey OpenAI-oriented chat          | **OpenAI ChatKit**                              | Fastest when OpenAI dependence is acceptable        |
| Sandboxed portable mini-apps          | **MCP Apps**                                    | Best fit for your iframe requirement                |
| More complete MCP Apps host renderer  | **`@mcp-ui/client`**                            | Prefer over building all host machinery yourself    |
| Low-level MCP Apps host integration   | **`@modelcontextprotocol/ext-apps/app-bridge`** | Good when you need to control host behavior         |

### 1. assistant-ui

assistant-ui provides the chat shell and lets you register React renderers for tool calls, including running, result, interaction, and error states. It can sit on top of the Vercel AI SDK and also supports structured generative UI patterns. ([assistant-ui][3])

This is probably the strongest starting point when:

* You want your own visual identity
* You want to swap model or agent backends
* Most widgets are first-party React components
* You do not want to build message scrolling, composer behavior, tool-call states, and threading yourself

A typical pattern looks conceptually like this:

```tsx
const toolRenderers = {
  show_chart: ChartCard,
  ask_confirmation: ConfirmationCard,
  display_records: RecordsTable,
  launch_workspace: McpAppRenderer,
};
```

The agent emits structured tool results. It does not emit React, HTML, or executable JavaScript for ordinary widgets.

### 2. Vercel AI SDK

The AI SDK gives you streaming chat state, typed message parts, tool invocation handling, and a direct mapping from tool results to UI components. Its generative-UI model is essentially “tool call → React component.” ([AI SDK][4])

Use it directly when:

* You already have a design system and chat components
* You want less framework opinion
* You need end-to-end TypeScript typing
* You are comfortable implementing more of the chat UX

I would often use **AI SDK underneath assistant-ui**, rather than choosing one exclusively.

### 3. AG-UI and CopilotKit

AG-UI addresses the connection between an agent runtime and a user-facing frontend. It covers streaming, tool events, shared state, interruptions, approvals, frontend tool calls, progress, and custom events. It is complementary to MCP: MCP is largely agent-to-tools, while AG-UI is agent-to-user-interface. ([Agent User Interaction Protocol][5])

Consider it when your frontend needs to do more than display messages:

* Users can interrupt or redirect active runs
* The agent and UI collaboratively edit shared state
* Work continues through several stages
* You need approval checkpoints
* Multiple agent frameworks may sit behind the same frontend

CopilotKit provides a more batteries-included implementation and supports static, declarative, and open-ended generative-UI patterns. ([CopilotKit][6])

For a relatively conventional chat agent, AG-UI might initially be more machinery than necessary. You can introduce it later if your custom streaming protocol begins accumulating many event types.

### 4. OpenAI ChatKit

ChatKit provides an embeddable chat shell, tool invocation UX, attachments, customization, interactive widgets, actions, and a custom-server integration that can connect to your own agent service. ([OpenAI Developers][7])

Its widgets are declarative structures served by your backend. Widget buttons emit action payloads that your application handles. This is attractive when reducing time-to-feature matters more than portability away from OpenAI’s frontend ecosystem. ([OpenAI Developers][8])

ChatKit is probably the fastest route to a polished result, but I would not choose it if model-provider neutrality or complete frontend ownership is a primary requirement.

## Using MCP Apps specifically

There are two relevant implementation levels.

### `@mcp-ui/client`

The official MCP documentation points host builders toward `@mcp-ui/client` as a React framework for rendering and interacting with MCP Apps. ([Model Context Protocol][9])

Start here when your main motivation is exactly:

> “I do not want to build iframe lifecycle management, bridge plumbing, resizing, and resource rendering myself.”

It is closer to the turnkey host layer you are looking for.

### `@modelcontextprotocol/ext-apps/app-bridge`

The official package contains the lower-level bridge for:

* Creating sandboxed iframe views
* Communicating through `postMessage`
* Proxying tool calls
* Enforcing permissions and security policies
* Delivering tool inputs and results

But the official repository explicitly says it does not currently offer a fully supported host implementation beyond its example host; it directs clients wanting a fuller framework toward MCP-UI. ([GitHub][1])

Therefore:

* Choose **App Bridge** when you want to own the chat host and security lifecycle.
* Choose **`@mcp-ui/client`** when you want more host functionality out of the box.

## How to make iframe UI look native

Do not expect the iframe to format itself like a chat message. Split responsibility deliberately.

### Host owns

* Message width
* Outer card background
* Border and radius
* Loading skeleton
* Error boundary
* Retry button
* Toolbar
* Collapse/expand controls
* “Open larger” or fullscreen control
* Height limits
* Mobile behavior
* Conversation persistence
* Fallback text

### Embedded app owns

* Internal application layout
* Form controls
* Charts
* Local navigation
* Temporary selection state
* App-specific interaction

MCP Apps can provide theme and CSS variables from the host to the iframe. ([Model Context Protocol][2]) For your own host, define a small, stable token contract:

```css
:root {
  --chat-bg: ...;
  --chat-fg: ...;
  --chat-muted: ...;
  --chat-border: ...;
  --chat-accent: ...;
  --chat-radius: ...;
  --chat-font-family: ...;
}
```

Do not expose your entire application stylesheet to embedded apps. Expose semantic tokens.

Inside first-party components or your embedded applications, shadcn/ui is useful because you receive the component source and can adapt it to your token system. Radix provides lower-level accessible behavior while leaving styling under your control. ([Shadcn UI][10])

## Define one message-part protocol

Avoid coupling your frontend directly to whichever agent SDK you initially select. Introduce your own small application-level envelope:

```ts
type ChatPart =
  | {
      type: "text";
      text: string;
    }
  | {
      type: "tool";
      callId: string;
      name: string;
      state: "pending" | "running" | "complete" | "error";
      input?: unknown;
      output?: unknown;
    }
  | {
      type: "component";
      component: string;
      version: number;
      props: unknown;
    }
  | {
      type: "mcp-app";
      serverId: string;
      resourceUri: string;
      callId: string;
      fallback?: {
        title: string;
        text: string;
      };
    };
```

Then render trusted components through a registry:

```ts
const components = {
  "records-table@1": RecordsTableV1,
  "confirmation@1": ConfirmationV1,
  "chart@2": ChartV2,
};
```

This gives you:

* Versioned conversations
* Replayability
* Server-side validation
* Graceful fallback
* Model-provider independence
* The ability to replace your chat framework later
* A clean dividing line between native and iframe-rendered UI

## Important design rule

**Do not allow the model to generate arbitrary React or HTML for normal messages.**

Have the model choose:

* A known tool
* A known component name
* Validated component props
* Or an approved MCP App resource

Open-ended generated HTML belongs in a tightly sandboxed environment. Static component selection should remain the default because it gives you predictable design, accessibility, analytics, testing, and security.

A useful hierarchy is:

1. Plain text
2. Markdown
3. Registered native component
4. Declarative component tree from an allowlist
5. MCP App iframe
6. Fully model-generated HTML only in exceptional, disposable environments

## My concrete recommendation

For your first production version, I would use:

* **React**
* **assistant-ui** for the chat shell
* **Vercel AI SDK UI** for streaming and typed tool parts
* **shadcn/ui or Radix** for native widgets
* **`@mcp-ui/client`** for MCP Apps
* Your own small, versioned `ChatPart` envelope
* SSE initially; adopt AG-UI when you need richer shared-state and interrupt semantics

Use native tool renderers for roughly 80–90% of interactions. Use MCP Apps for workspaces, dashboards, canvases, document viewers, advanced configuration flows, plugin-provided UI, and anything that genuinely benefits from independent sandboxed execution.

That approach preserves the strongest part of your idea—avoiding reinvention of secure embedded-app infrastructure—without forcing every conversational UI element through an iframe.

[1]: https://github.com/modelcontextprotocol/ext-apps "GitHub - modelcontextprotocol/ext-apps: Official repo for spec & SDK of MCP Apps protocol - standard for UIs embedded AI chatbots, served by MCP servers · GitHub"
[2]: https://apps.extensions.modelcontextprotocol.io/api/functions/_modelcontextprotocol_ext-apps_react.useHostStyleVariables.html?utm_source=chatgpt.com "Function useHostStyleVariables"
[3]: https://www.assistant-ui.com/docs/tools/tool-ui "Tool UI — assistant-ui"
[4]: https://ai-sdk.dev/docs/introduction?utm_source=chatgpt.com "AI SDK by Vercel"
[5]: https://docs.ag-ui.com/introduction "AG-UI Overview - Agent User Interaction Protocol"
[6]: https://www.copilotkit.ai/?utm_source=chatgpt.com "CopilotKit | Bring Users and AI Agents together inside real apps"
[7]: https://developers.openai.com/api/docs/guides/chatkit "ChatKit | OpenAI API"
[8]: https://developers.openai.com/api/docs/guides/custom-chatkit?utm_source=chatgpt.com "Advanced integrations with ChatKit | OpenAI API"
[9]: https://modelcontextprotocol.io/extensions/apps/overview "MCP Apps - Model Context Protocol"
[10]: https://ui.shadcn.com/docs?utm_source=chatgpt.com "Introduction - shadcn/ui"
