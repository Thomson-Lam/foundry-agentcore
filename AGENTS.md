## Working rules

- Treat `docs/ADR/**/README.md` files as the primary summaries of architectural decisions; use their `references/` and `planning-sessions/` only when the user instructs you to do so.
- Keep new architectural decisions in the nearest ADR subsystem rather than in a planning source repository.
- `docs/planning-source-repos/` contains nested reference snapshots, not this repository's AgentCore implementation. Do not edit or add indexes inside them unless a task explicitly targets that snapshot.
- When working inside `docs/planning-source-repos/pi/`, also follow its own `AGENTS.md`.
- Preserve WIP and deferred status explicitly; do not present placeholder ADR directories as settled designs.
- Upon updates to the codebase or the documentation, update the corresponding index here in AGENTS.md.

## Index

### Product and API planning

- [`docs/ADR/specs/spec.md`](docs/ADR/specs/spec.md) — Core greenfield product behavior and approved MVP scope: preparation/onboarding, Pi and browser-Vapi section conversations, widgets, shared structured knowledge, external review coordination, polling-compatible admin inspection, and external final-document delivery.
- [`docs/ADR/specs/FDD Items - Optimal Knowledge Ingestion.md`](docs/ADR/specs/FDD%20Items%20-%20Optimal%20Knowledge%20Ingestion.md) — Item-by-item FDD data requirements and preferred acquisition methods.
- [`docs/ADR/laravel-api/README.md`](docs/ADR/laravel-api/README.md) — Approved greenfield Laravel API/data-ownership ADR and index: one customer onboarding lifecycle for MVP, Laravel-only SQL/business truth, Node-owned Pi/Vapi harnesses, external review coordination, and no generic widget lifecycle.
- [`docs/ADR/laravel-api/mvp-apis.md`](docs/ADR/laravel-api/mvp-apis.md) — Approved MVP endpoint catalog with explicit Laravel/Node/Vapi/Restate/Langfuse ownership, HMAC-authenticated Vapi assistant callbacks separated from model-selected tool routes, annotated UX/data flows, and greenfield SQL table/index design.
- [`docs/ADR/laravel-api/post-mvp-proposed-endpoints.md`](docs/ADR/laravel-api/post-mvp-proposed-endpoints.md) — Deferred, unapproved endpoint families for review messaging, account operations, realtime updates, curation/admin consoles, advanced documents, deliverables, and later voice/storage extensions.

### AgentCore architecture

- [`docs/ADR/agentcore/README.md`](docs/ADR/agentcore/README.md) — AgentCore ADR map and recommended reading order.
- [`docs/ADR/agentcore/01-stack-choice/README.md`](docs/ADR/agentcore/01-stack-choice/README.md) — Node/TypeScript, Pi Agent Core/Pi-AI, and thin Foundry-owned harness decisions.
- [`docs/ADR/agentcore/02-agentcore-durable-architecture/README.md`](docs/ADR/agentcore/02-agentcore-durable-architecture/README.md) — Greenfield Laravel/Node/Restate ownership, bounded activation durability, SQL-authoritative cooperative persistence, deferred conversation snapshots, cancellation, and approved interactive SSE route design.
- [`docs/ADR/agentcore/03-agent-telemetry/README.md`](docs/ADR/agentcore/03-agent-telemetry/README.md) — Langfuse trace boundaries, Pi event mapping, and separation between observability and authoritative application state.
- [`docs/ADR/agentcore/04-interactive-agents/README.md`](docs/ADR/agentcore/04-interactive-agents/README.md) — Harness-executed widget tools with SQL-backed transcript events, frontend-owned rendering/drafts, type-specific Laravel submissions, Pi SSE and Vapi SDK delivery, and the decision not to use MCP Apps.
- [`docs/ADR/agentcore/05-interactive-agent-tools-and-context/README.md`](docs/ADR/agentcore/05-interactive-agent-tools-and-context/README.md) — Approved MVP interactive-agent capability boundary: three model-callable tools, one bounded Laravel context projection, Pi/Vapi behavior, confirmation authority, explicit non-tools, and acceptance criteria.
- [`docs/ADR/agentcore/06-autonomous-harness-design/README.md`](docs/ADR/agentcore/06-autonomous-harness-design/README.md) — Proposed MVP autonomous preparation harness: fixed Restate task flow, three bounded Pi profiles, five governed tools, Laravel action/idempotency contracts, deterministic gates, retries, budgets, approval boundary, and explicit full-ingestion deferrals.
- `docs/ADR/agentcore/07-[deferred]-agent-evals-tel-extensions/` — Deferred placeholder for evaluation and extended telemetry design.
- `docs/ADR/agentcore/08-[deferred]-backend-agentcore-auth-correspondence/` — Deferred placeholder for backend/runtime authentication correspondence.

Each completed AgentCore ADR may contain:

- `references/` — Supporting analyses and narrower design clarifications intended for human consumption only. Do not read them unless explicitly instructed to do so.
- `planning-sessions/` — Archived HTML planning/review sessions; do not read unless explicitly instructed to do so.

### Planning source snapshots

May not be present on fresh clones.

- [`docs/planning-source-repos/foundry/`](docs/planning-source-repos/foundry/) — Nested Laravel application snapshot used by the backend reuse assessment. Its own overview points to `docs/plan.md` within that snapshot.
- [`docs/planning-source-repos/pi/`](planning-source-repos/pi/) — Nested Pi monorepo snapshot used to inspect Agent Core and Pi-AI implementation details.
- [`docs/planning-source-repos/pi/packages/agent/`](planning-source-repos/pi/packages/agent/) — `@earendil-works/pi-agent-core` source, tests, harness docs, and package metadata.
- [`docs/planning-source-repos/pi/packages/ai/`](planning-source-repos/pi/packages/ai/) — `@earendil-works/pi-ai` provider, model, streaming, auth, and package implementation.
