## Working rules

- Treat `docs/ADR/**/README.md` files as the primary summaries of architectural decisions; use their `references/` and `planning-sessions/` only when the user instructs you to do so.
- Keep new architectural decisions in the nearest ADR subsystem rather than in a planning source repository.
- `docs/planning-source-repos/` contains nested reference snapshots, not this repository's AgentCore implementation. Do not edit or add indexes inside them unless a task explicitly targets that snapshot.
- When working inside `docs/planning-source-repos/pi/`, also follow its own `AGENTS.md`.
- Preserve WIP and deferred status explicitly; do not present placeholder ADR directories as settled designs.
- Upon updates to the codebase or the documentation, update the corresponding index here in AGENTS.md.

## Index

### Product and API planning

- [`docs/ADR/specs/spec.md`](docs/ADR/specs/spec.md) — Core product behavior: onboarding, section conversations, widgets, shared structured knowledge, review, and admin workflows.
- [`docs/ADR/specs/FDD Items - Optimal Knowledge Ingestion.md`](docs/ADR/specs/FDD%20Items%20-%20Optimal%20Knowledge%20Ingestion.md) — Item-by-item FDD data requirements and preferred acquisition methods.
- [`docs/ADR/laravel-api/README.md`](docs/ADR/laravel-api/README.md) — Proposed Laravel capability/data-model catalog with SQL-backed ordered conversation events, deferred-for-MVP derived session artifacts, correlated type-specific submissions, and no Laravel-owned widget lifecycle; it is a planning baseline, not a finalized API schema.

### AgentCore architecture

- [`docs/ADR/agentcore/README.md`](docs/ADR/agentcore/README.md) — AgentCore ADR map and recommended reading order.
- [`docs/ADR/agentcore/01-stack-choice/README.md`](docs/ADR/agentcore/01-stack-choice/README.md) — Node/TypeScript, Pi Agent Core/Pi-AI, and thin Foundry-owned harness decisions.
- [`docs/ADR/agentcore/02-agentcore-durable-architecture/README.md`](docs/ADR/agentcore/02-agentcore-durable-architecture/README.md) — Laravel/Node/Restate ownership, bounded activation durability, SQL-authoritative cooperative persistence, deferred conversation snapshots, cancellation, and interactive SSE design.
- [`docs/ADR/agentcore/03-agent-telemetry/README.md`](docs/ADR/agentcore/03-agent-telemetry/README.md) — Langfuse trace boundaries, Pi event mapping, and separation between observability and authoritative application state.
- [`docs/ADR/agentcore/04-interactive-agents/README.md`](docs/ADR/agentcore/04-interactive-agents/README.md) — Harness-executed widget tools with SQL-backed transcript events, frontend-owned rendering/drafts, type-specific Laravel submissions, Pi SSE and Vapi SDK delivery, and the decision not to use MCP Apps.
- `docs/ADR/agentcore/05-autonomous-harness-design/` — Placeholder for the autonomous harness design.
- `docs/ADR/agentcore/06-[WIP]-agent-evals-tel-extensions/` — Placeholder for evaluation and extended telemetry design.
- `docs/ADR/agentcore/07-[WIP]-backend-agentcore-auth-correspondence/` — Placeholder for backend/runtime authentication correspondence.

Each completed AgentCore ADR may contain:

- `references/` — Supporting analyses and narrower design clarifications intended for human consumption only. Do not read them unless explicitly instructed to do so.
- `planning-sessions/` — Archived HTML planning/review sessions; do not read unless explicitly instructed to do so.

### Planning source snapshots

May not be present on fresh clones.

- [`docs/planning-source-repos/foundry/`](docs/planning-source-repos/foundry/) — Nested Laravel application snapshot used by the backend reuse assessment. Its own overview points to `docs/plan.md` within that snapshot.
- [`docs/planning-source-repos/pi/`](planning-source-repos/pi/) — Nested Pi monorepo snapshot used to inspect Agent Core and Pi-AI implementation details.
- [`docs/planning-source-repos/pi/packages/agent/`](planning-source-repos/pi/packages/agent/) — `@earendil-works/pi-agent-core` source, tests, harness docs, and package metadata.
- [`docs/planning-source-repos/pi/packages/ai/`](planning-source-repos/pi/packages/ai/) — `@earendil-works/pi-ai` provider, model, streaming, auth, and package implementation.
