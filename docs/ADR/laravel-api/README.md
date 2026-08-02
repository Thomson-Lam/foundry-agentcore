# Laravel API and Application Data Architecture

**Status:** Approved greenfield MVP planning baseline. Exact payloads, response schemas, status codes, SQL types, and provider-specific Vapi contracts remain implementation decisions.

## Decision

The product starts from a new Laravel application schema. The prior PHP backend, its tables, and its route conventions are not migration or compatibility constraints.

For the MVP:

- Laravel is the sole owner of application SQL, authentication, authorization, tenant policy, business rules, product state, and immutable product submissions/exports.
- Node owns the Pi interactive harness, standalone Vapi voice harness, Restate handlers, context construction, and transient agent execution.
- Restate makes autonomous preparation workflows durable by wrapping bounded Node activations.
- Vapi hosts the voice provider and browser WebRTC transport. Vapi hosts no Foundry endpoint; it calls Foundry's Node voice-harness endpoints.
- Langfuse receives runtime observability directly from Node. It does not drive application state.
- The frontend owns widget rendering and unconfirmed drafts. Laravel owns type-specific submitted results; there is no generic widget table or widget lifecycle API.
- Finalized normalized conversation events are authoritative in SQL. Token deltas, hidden reasoning, raw provider payloads, and unconfirmed drafts are not application state.
- The MVP includes Pi text chat, structured-form and document widgets, browser-based Vapi voice, autonomous customer preparation, admin approval/inspection, immutable attorney export, and externally coordinated corrections.
- In-platform review messaging and follow-up requests are deferred. Staff communicates attorney questions outside the platform and may reopen the affected section.
- One customer has one onboarding lifecycle for MVP. A separate repeatable `engagement` aggregate is not introduced.
- SQL-derived immutable conversation-session blob snapshots remain deferred. Object storage is still used for documents, transcripts when needed, reference FDDs, and exports.

## Documents

- [`mvp-apis.md`](mvp-apis.md) — Approved MVP endpoints, server ownership, complete endpoint flows, and greenfield database table/index design.
- [`post-mvp-proposed-endpoints.md`](post-mvp-proposed-endpoints.md) — Deferred endpoint proposals. These are not approved implementation scope.
- [`../specs/spec.md`](../specs/spec.md) — Core product behavior.
- [`../agentcore/01-stack-choice/README.md`](../agentcore/01-stack-choice/README.md) — Agent runtime stack and harness boundary.
- [`../agentcore/02-agentcore-durable-architecture/README.md`](../agentcore/02-agentcore-durable-architecture/README.md) — Laravel/Node/Restate ownership and durability.
- [`../agentcore/03-agent-telemetry/README.md`](../agentcore/03-agent-telemetry/README.md) — Langfuse trace boundaries and activation correlation.
- [`../agentcore/04-interactive-agents/README.md`](../agentcore/04-interactive-agents/README.md) — Pi/Vapi modes and first-party widget behavior.
- [`../agentcore/05-interactive-agent-tools-and-context/README.md`](../agentcore/05-interactive-agent-tools-and-context/README.md) — Minimal interactive-agent tool catalog, bounded Laravel context projection, and capability exclusions.

## Server and trust-boundary map

| Surface | Hosted by | Callers | Purpose |
|---|---|---|---|
| `/api/v1/...` | Laravel | Customer/admin frontend | Authenticated product queries and commands. |
| `/api/v1/admin/...` | Laravel | Admin frontend | Staff-only customer preparation, inspection, export, and lifecycle commands. |
| `/internal/v1/...` | Laravel | Node only | Service-authenticated projections, cooperative persistence, control checks, voice events, and business actions. |
| `/.well-known/jwks.json` | Laravel | Node | Public verification keys for short-lived interactive-turn tickets. |
| `/agent/v1/interactive/...` | Node | Browser | Ticket-authenticated Pi SSE turns. |
| `/agent/v1/voice/.../bootstrap` and `/terminate` | Node | Laravel only | Creates provider-safe Vapi setup or idempotently terminates an authorized voice transport. |
| `/agent/v1/voice/tool-calls` and `/callbacks` | Node | Vapi only | Tool calls use tool-specific Server URLs; provider lifecycle callbacks use the assistant Server URL and a required HMAC Custom Credential with timestamp/replay verification. |
| `/restate/*` | Node, registered with Restate | Restate ingress only | Durable autonomous workflow handlers. |
| Vapi Web SDK/WebRTC APIs | Vapi | Browser | External voice transport; not Foundry-owned endpoints. |
| Langfuse ingestion API | Langfuse | Node | Runtime telemetry; not a product-state API. |

## Required invariants

1. Every customer-owned read or mutation is tenant-scoped in Laravel; an ID is never authorization. Tenant-owned relations also use composite customer foreign keys.
2. Only Laravel accesses application SQL. Node and Vapi use scoped Laravel APIs.
3. Each customer section owns one main conversation. Confirmed structured knowledge may be projected across sections, but complete cross-section transcripts are not injected.
4. A conversation has only one active runtime mode: one Pi turn or one Vapi session. Creation, event sequencing, and completion use parent-row locking/CAS, idempotency keys, and optimistic versions.
5. A failed stream never commits partial assistant text. Completed Laravel actions survive, and retry starts from the last committed sequence.
6. Finalized messages, widget tool calls/results, and trusted business results are stored as ordered SQL conversation events. Frontend drafts and token deltas are not stored.
7. Widget JSON is validated and persisted before it is delivered to the browser. Widget submission uses a type-specific Laravel endpoint and then continues through a normal Pi turn or Vapi `add-message` SDK operation.
8. Restate wraps bounded autonomous activations, not a long-lived Pi object or provider stream.
9. Retryable browser/admin commands use command receipts; agent side effects pass through an allowlisted Laravel action boundary with an action ledger and stable idempotency scope.
10. Every actual Pi activation attempt has a distinct immutable activation ID and Langfuse trace correlation. Langfuse remains observability only.
11. Vapi assistant-server callbacks require a configured HMAC Custom Credential; Node verifies the raw-body signature and timestamp/replay window before normalization, and Laravel deduplicates accepted events. Voice state transitions are monotonic, and late events cannot reopen a terminal session.
12. Preparation approval freezes the generated customer section/question snapshot before invitation delivery.
13. Customer submission and attorney exports bind to fixed immutable manifests so later edits cannot silently change an earlier export.
14. Attorney communication and final-document delivery remain outside the product in the MVP; the application records only the lifecycle state and immutable exports needed for operations.
