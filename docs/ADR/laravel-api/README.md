# Laravel API Capability and Data Model Planning Catalog

**Status:** Proposed planning baseline — not an API schema or implementation design.

This document translates the product specification and AgentCore ADRs into:

1. the endpoint capabilities a backend developer must be able to design;
2. the way those capabilities cooperate across complete product journeys;
3. candidate business tables and important attributes; and
4. a reuse assessment of the Laravel snapshot in `docs/planning-source-repos/foundry/`.

Route names, payloads, response shapes, status codes, pagination, and exact SQL types remain intentionally undecided. Paths below are illustrative so that the next API-design pass has a concrete checklist.

## Sources and scope

Primary decisions come from:

- `../specs/spec.md`
- `../agentcore/01-stack-choice/README.md`
- `../agentcore/02-agentcore-durable-architecture/README.md`
- `../agentcore/03-agent-telemetry/README.md`
- `../agentcore/04-interactive-agents/README.md`

The existing backend assessment comes from the Laravel snapshot at `../../planning-source-repos/foundry/`. This repository itself contains planning documents, not a Node/Restate/AgentCore implementation.

This catalog does **not** define:

- exact JSON request or response contracts;
- validation syntax or database column types;
- the detailed autonomous-agent harness in the still-empty ADR `05`;
- evaluation infrastructure from the still-empty ADR `06`;
- the final service-auth/JWT design from the still-empty ADR `07`;
- a billing/subscription API, which is not required by the current product specification; or
- exact Vapi payloads, SDK configuration, and provider callback contracts, which require a later implementation-design pass.

## 1. Architectural boundaries carried into the API

| Surface | Caller → owner | Responsibility |
|---|---|---|
| Product API | Customer/admin frontend → Laravel | Authentication, tenancy, customer/section state, type-specific business submissions, uploads, voice sessions, review, exports, and all business rules. |
| Interactive stream | Browser → Node | One request-scoped agent turn streamed as SSE using a short-lived Laravel-issued ticket. |
| Internal agent API | Node → Laravel | Load authorized projections, execute business commands, register checkpoints, and inspect cancellation/budgets. Node never accesses SQL directly. Runtime observability is exported directly from Node to Langfuse. |
| Durable workflow ingress | Laravel → Restate → Node | Start and resume autonomous workflows made from bounded agent activations. This is not a browser API. |
| Vapi callback API | Vapi → standalone voice harness | Verify Vapi requests, normalize tool/lifecycle events, and forward only scoped events or business commands to Laravel. Vapi does not call a public Laravel webhook. |
| Blob/object storage | Laravel through the application storage adapter and background workers | Large resources and immutable exports remain supported; SQL-derived conversation snapshots are **(deferred for MVP)**. SQL stores authoritative conversation events and any resource/export object locators. |

Important consequences:

- Laravel is the source of truth for tenant access, resources, evidence, claims, sections, actions, approvals, workflow status, and finalized normalized conversation events.
- Restate owns the autonomous execution cursor, retries, timers, suspension, and cancellation delivery—not product truth.
- Node owns transient agent execution, but a process restart must be recoverable from Laravel projections and the last committed conversation event sequence.
- Interactive chat uses SSE, not Restate, for the normal request path.
- Finalized agent messages, generated widget definitions, tool calls, and tool results belong in ordered SQL conversation events. Token deltas, hidden reasoning, and unconfirmed frontend drafts do not.
- The frontend owns widget rendering and unconfirmed drafts. Laravel owns the durable transcript envelope plus type-specific submissions and the domain resources or records those submissions create or change; it does not own a generic widget lifecycle.
- Human review messages are separate product records and should remain queryable in SQL. They are not agent-session messages.

## 2. Naming and planning conventions

- `/api/v1/...` denotes browser-facing Laravel endpoints.
- `/api/v1/admin/...` denotes internal-team capabilities protected by admin authorization.
- `/internal/v1/...` denotes service-to-service Laravel endpoints that are never browser-accessible.
- `/agent/v1/...` denotes Node runtime endpoints.
- `{customer}` is the API name for the existing Laravel `Brand` aggregate.
- `{engagement}` is a **provisional** name for one customer onboarding/review lifecycle. The endpoint list uses it to avoid overloading company identity with process state, but the exact aggregate/cardinality is a schema decision—not an ADR decision.
- `{section}` is a customer-owned snapshot. It is not a live reference to a mutable template.
- “Command” endpoints represent guarded state transitions or side effects and must be idempotent where a retry is possible.

## 3. Required behavioral invariants

These rules should shape the eventual schemas even though their exact implementation is deferred:

1. Every customer-owned lookup is tenant-scoped in Laravel; possessing an ID is never authorization.
2. A customer section keeps one independent main conversation. Cross-section transcripts are not injected wholesale.
3. Confirmed structured claims form shared customer knowledge and may be projected into other sections.
4. Operations Manual sections use shared knowledge more proactively than FDD sections to avoid duplicate questions and infer follow-ups.
5. Only one active main turn may mutate a conversation at a time. A turn is bound to its conversation, user, customer, purpose, and short expiry.
6. A failed interactive stream does not commit a partial assistant response. Completed Laravel actions survive, and retry begins from the last complete turn.
7. A widget-producing assistant response contains exactly one presentation-only widget tool call and no unrelated tool calls.
8. Node commits the validated widget tool call and final tool result as ordered, idempotent conversation events through Laravel before sending the widget payload to the frontend over Pi SSE or Vapi client messages.
9. The frontend owns widget rendering and the unconfirmed draft. Laravel exposes the finalized transcript event needed to re-render a generated widget but does not create a widget resource, own its lifecycle, or act as a fallback draft store.
10. A widget submission goes to a type-specific Laravel business endpoint. Laravel authorizes, validates, and idempotently commits domain data or resources, then returns the authoritative result.
11. Every widget-originated submission carries conversation ID, agent-session ID, tool-call ID, and an idempotency key as correlation metadata. These identifiers do not create or address a Laravel widget resource.
12. The frontend forwards Laravel's authoritative response into a normal new Pi turn or the active Vapi context. No widget confirmation or continuation-claim transition exists in Laravel.
13. Assistance while a widget is open remains in the section conversation. Unconfirmed draft values do not enter shared section/customer context; only Laravel's committed domain result does.
14. Autonomous actions use an idempotency key and an action ledger so Restate retries cannot duplicate business effects.
15. Cancellation is authoritative in Laravel. Node checks it before agents, provider calls, and effects; Laravel rejects new effects after cancellation.
16. Runtime observability is exported directly from Node to Langfuse according to ADR `03` and contains bounded metadata only. Finalized normalized messages and tool events live in application SQL; raw provider payloads, token deltas, and hidden reasoning are not retained as conversation state.
17. Every concrete interactive or autonomous agent activation attempt has one immutable Langfuse trace ID. Laravel stores that external correlation on the authoritative `agent_activation`; replacement/retry attempts receive new activation and trace IDs.
18. Provider events are signature-verified, deduplicated, and applied through monotonic state transitions. A distinct late event cannot reopen a terminal/cancelled voice session.
19. Upload acceptance and the submitted domain response are distinct from later agentic extraction. Expensive classification or claim extraction is an outbox-backed Restate workflow, not a long request or an unobserved Laravel LLM job.
20. Reference FDDs are deduplicated before a new search/download and retain source provenance and retrieval dates.
21. Template publication never silently changes existing customer sections.
22. Attorney interaction remains outside the product for the initial version; the existing attorney portal is not a launch dependency.

## 4. Endpoint capability catalog

### 4.1 Authentication, invitation, and first login

The existing internal Fortify login can remain for the current admin portal. The separate customer frontend still needs an invitation-only API flow.

| Method and illustrative path | What it does |
|---|---|
| `POST /api/v1/auth/login` | Authenticates a customer-portal user and starts the normal Laravel API session/token mechanism. Must enforce active user and membership state. |
| `POST /api/v1/auth/logout` | Revokes the current customer session/token. |
| `GET /api/v1/auth/me` | Returns the authenticated user, authorized customer memberships, role/capabilities, and walkthrough state. |
| `POST /api/v1/auth/password/forgot` | Starts the standard password-reset flow without disclosing whether an email exists. |
| `POST /api/v1/auth/password/reset` | Completes a password reset using Laravel’s password broker/token rules. |
| `GET /api/v1/invitations/{token}` | Validates an invitation and returns only the safe company/invite context needed by the acceptance screen. |
| `POST /api/v1/invitations/{token}/accept` | Sets the initial password, activates or links the invited user, accepts membership, consumes the single-use token, and records the audit event. |
| `PATCH /api/v1/me/walkthrough` | Records the product walkthrough version as completed so first-login UX is durable across devices. |

There is no public self-registration endpoint in the current product behavior. Internal staff initiates customer access. Login, invitation preview/acceptance, and password-reset routes require coordinated per-IP/account/token throttles, generic failure responses, audit/alerting, and escalating lockout or challenge controls so they do not become account/invitation enumeration or credential-attack surfaces.

### 4.2 Customer workspace, engagement, and section progress

| Method and illustrative path | What it does |
|---|---|
| `GET /api/v1/workspace` | Loads the customer’s primary workspace: company identity, active engagement, stage, overall progress, outstanding follow-ups, and permitted next actions. |
| `GET /api/v1/engagements/{engagement}` | Loads one engagement’s stage, preparation/review status, assigned team contact, and aggregate progress. |
| `GET /api/v1/engagements/{engagement}/sections` | Lists FDD and Operations Manual sections in display order with status, completion, waiting reason, last activity, and active conversation/turn indicators. |
| `GET /api/v1/sections/{section}` | Loads section instructions, its snapshotted field/rule configuration, generated questions, status, and conversation reference. |
| `POST /api/v1/sections/{section}/activity-ping` | Starts or refreshes a bounded activity period used for “current section,” last activity, and approximate time-spent reporting. It must not count an indefinitely open tab. |
| `POST /api/v1/sections/{section}/complete` | Requests section completion. Laravel verifies required questions, domain responses, resources, and claims and either completes it or returns the unmet requirements. This may also be invoked through an authorized agent action. |
| `POST /api/v1/engagements/{engagement}/submit-for-review` | Recommended explicit final customer confirmation after every required section passes. Laravel freezes the submission snapshot and advances to internal review. If product chooses automatic submission, this becomes an internal transition instead. |
| `GET /api/v1/events/stream` | Optional authenticated Laravel event stream for section, upload, voice, follow-up, and review-state changes. The exact real-time transport remains open; polling the corresponding GET endpoints must remain possible. |

### 4.3 Section conversations and turns

| Method and illustrative path | What it does |
|---|---|
| `GET /api/v1/sections/{section}/conversation` | Returns or identifies the section's single conversation and current turn/session metadata. Generated widgets are reconstructed from finalized ordered conversation events. |
| `GET /api/v1/conversations/{conversation}/history` | Returns an authorized, normalized, paginated/renderable view of ordered SQL conversation events, including widget tool calls/results and later Laravel domain-result turns. |
| `POST /api/v1/conversations/{conversation}/turns` | Atomically creates an idempotent pending turn and its initiating finalized user/application conversation event, binds text or an authoritative Laravel domain-result envelope, rejects conflicting active turns, and returns a short-lived Node stream ticket plus `turn_id`. It does not claim a widget. |
| `GET /api/v1/turns/{turn}` | Reconciles UI state after reload/disconnection: pending, streaming, completed, interrupted, failed, cancelled, and last committed event/checkpoint sequence. |
| `POST /api/v1/turns/{turn}/cancel` | Records cancellation for an active interactive turn. The browser also aborts the HTTP stream; Node and Laravel stop accepting new turn effects. |
| `POST /api/v1/turns/{turn}/retry` | Creates an idempotent replacement attempt from the last complete SQL checkpoint. It does not append or trust the prior partial stream. |

### 4.4 Type-specific business submissions

Laravel exposes no generic widget CRUD or lifecycle API. Each frontend component submits to the business endpoint for the data it collects. Requests include an idempotency key plus `conversation_id`, `agent_session_id`, and `tool_call_id` for audit correlation. Laravel validates and commits the domain operation, then returns the authoritative result that the frontend forwards into the next Pi turn or active Vapi context.

| Method and illustrative path | What it does |
|---|---|
| `POST /api/v1/sections/{section}/responses` | Validates and commits structured section/question values and returns the authoritative response and claim projection. A voice-originated submission carries `voice_session_id` as additional correlation metadata. |
| `POST /api/v1/sections/{section}/document-responses` | Validates accepted document resource IDs for the relevant section requirement and commits their domain association. |

A future widget type should submit to its actual aggregate or command rather than extend a generic widget controller.

### 4.5 Document uploads and resources

The eventual API design may use multipart upload through Laravel or a presigned object-storage flow. These capabilities are required either way.

| Method and illustrative path | What it does |
|---|---|
| `POST /api/v1/sections/{section}/documents` | Creates section-scoped upload records, validates allowed count/type/size for the relevant requirement, and either accepts the bytes or returns upload instructions. The request carries conversation/session/tool-call correlation. |
| `POST /api/v1/documents/{document}/upload-complete` | Finalizes a direct-to-object-storage upload after Laravel verifies object existence, checksum, size, and ownership, then queues deterministic security/format checks. Not needed as a separate call for simple multipart upload. |
| `GET /api/v1/documents/{document}` | Returns distinct upload, security-check, text-extraction, and agentic-ingestion states plus safe metadata. |
| `GET /api/v1/documents/{document}/download` | Authorizes and streams the file or returns a short-lived signed download URL. Never exposes a raw storage path. |
| `DELETE /api/v1/documents/{document}` | Removes an unsubmitted upload when policy permits. A document already used as evidence is retired/versioned rather than silently destroyed. |

The frontend submits accepted document IDs through the relevant section/document business endpoint. Upload acceptance remains separate from expensive classification or claim extraction, which may use hardened Laravel workers or an outbox-backed Restate workflow.

### 4.6 Voice sessions and standalone Vapi delivery

The MVP uses a standalone Vapi voice harness rather than Vapi as a speech shell around Pi. Voice and Pi modes consume the same semantic section context and deliver the same frontend widget protocol while retaining separate runtime/session formats.

| Method and illustrative path | What it does |
|---|---|
| `POST /api/v1/sections/{section}/voice-sessions` | Creates an authorized voice session linked to the section, customer, conversation, agent-session context, purpose, and originating tool-call correlation when applicable. |
| `GET /api/v1/sections/{section}/voice-sessions` | Recovers current and prior authorized voice attempts after reload. |
| `POST /api/v1/voice-sessions/{session}/browser-access` | Issues safe Vapi Web SDK configuration or a restricted short-lived browser JWT. It must not expose permanent provider secrets. |
| `GET /api/v1/voice-sessions/{session}` | Returns browser transport state, transcript and extraction state, machine-extracted proposed values for frontend review, duration, terminal version, and safe failure information. User-edited drafts remain frontend-only. |
| `POST /api/v1/voice-sessions/{session}/cancel` | Applies a terminal cancellation and ends the browser transport. Later or out-of-order provider events may be retained as receipts but cannot reopen it. |

Vapi widget tools execute on the standalone voice harness, which validates each tool call/result, commits its finalized normalized conversation event through Laravel, and returns a model-facing tool result to Vapi. Vapi emits a client `tool-calls-result` message to the Web SDK only after the durable event commit. The frontend submits through the same type-specific Laravel endpoint used in Pi mode, with `voice_session_id` as correlation when applicable. Vapi lifecycle callbacks terminate at the standalone harness, which forwards normalized events through the internal Laravel contract; a callback never commits customer-approved domain values by itself.

### 4.7 Human review messaging and follow-ups

These are human-to-human records and remain separate from AI conversations. Message, follow-up, assignment, and delivery notifications are dispatched through the same reliable outbox used for emails/signals; thread participant read cursors remain the authoritative in-app unread state unless a separate notification center is later added.

| Method and illustrative path | What it does |
|---|---|
| `GET /api/v1/engagements/{engagement}/review-thread` | Loads the customer-visible review thread, participants, unread state, and open follow-up count. |
| `GET /api/v1/review-threads/{thread}/messages` | Paginates human messages and safe attachments. |
| `POST /api/v1/review-threads/{thread}/attachments` | Uploads/creates customer-authorized attachment resources for a later human message or follow-up response. |
| `POST /api/v1/review-threads/{thread}/messages` | Sends a customer message and referenced attachments to the internal team during review; creates notifications and audit events. |
| `POST /api/v1/review-threads/{thread}/read` | Advances the current participant’s read cursor without updating every message row. |
| `GET /api/v1/engagements/{engagement}/follow-ups` | Lists clarification requests with section/question context, status, due date, and response state. |
| `POST /api/v1/follow-ups/{followUp}/respond` | Saves the customer response/attachments, links resulting confirmed claims, and notifies the internal assignee. It does not contact the attorney directly. |
| `GET /api/v1/engagements/{engagement}/final-documents` | Lists customer-visible final deliverables **only if** in-platform final-document delivery is included in the release. |
| `GET /api/v1/final-documents/{document}/download` | Authorizes final-document download and records delivery/access. This is decision-gated for v1. |

### 4.8 Admin customer onboarding and preparation

| Method and illustrative path | What it does |
|---|---|
| `GET /api/v1/admin/customers` | Lists/searches customers with completion, current section, last activity, assignee, preparation status, and workflow stage. |
| `POST /api/v1/admin/customers` | Creates the company/customer aggregate, website, initial engagement, and proposed invitees in one transaction; writes an outbox entry for automated preparation. |
| `GET /api/v1/admin/customers/{customer}` | Loads company identity, members, engagement summary, preparation state, and operational warnings. |
| `PATCH /api/v1/admin/customers/{customer}` | Edits company/profile fields under audit. Knowledge-bearing corrections should create claim versions rather than silently rewriting provenance. |
| `POST /api/v1/admin/customers/{customer}/assign` | Assigns or changes the internal owner/team member and notifies the new assignee. |
| `GET /api/v1/admin/customers/{customer}/members` | Lists invited/active/suspended customer users and their roles/status. |
| `PATCH /api/v1/admin/customers/{customer}/members/{membership}` | Changes an accepted member’s allowlisted role/capabilities under policy and audit; it cannot remove the last required owner accidentally. |
| `POST /api/v1/admin/customers/{customer}/members/{membership}/suspend` | Immediately suspends customer access and active sessions while preserving authored history. |
| `POST /api/v1/admin/customers/{customer}/members/{membership}/reactivate` | Restores an eligible suspended membership and records the approving admin. |
| `POST /api/v1/admin/customers/{customer}/members/{membership}/revoke` | Permanently revokes an accepted membership and its sessions/credentials while retaining historical attribution. |
| `POST /api/v1/admin/customers/{customer}/invitations` | Creates an invitation without sending it before preparation approval. Supports the one-user MVP while keeping membership cardinality open. |
| `POST /api/v1/admin/invitations/{invitation}/resend` | Rotates/resends an eligible invitation with rate limits and audit history. |
| `POST /api/v1/admin/invitations/{invitation}/revoke` | Revokes an unaccepted invitation. |
| `POST /api/v1/admin/customers/{customer}/preparation-runs` | Explicitly starts/restarts automated website research, classification, reference-FDD/material reuse/search, section snapshot, and question generation as a durable workflow. This returns a preparation view of the same `workflow_instance`; normal customer creation can invoke it automatically via outbox. |
| `GET /api/v1/admin/preparation-runs/{run}` | Returns the workflow-backed preparation projection: domain progress, warnings, pinned reference selections/rationale, generated sections/questions, and workflow identity. It does not expose Restate’s raw journal. |
| `POST /api/v1/admin/preparation-runs/{run}/cancel` | Records cancellation and signals the associated durable workflow. |
| `POST /api/v1/admin/preparation-runs/{run}/retry` | Creates a retry/replacement from durable state; completed actions and downloaded resources are reused. |
| `POST /api/v1/admin/preparation-runs/{run}/approve` | Verifies required preparation outputs, freezes/approves the customer section/question snapshot, advances the engagement, and dispatches queued welcome invitations. |

### 4.9 Admin customer operations and inspection

| Method and illustrative path | What it does |
|---|---|
| `GET /api/v1/admin/customers/{customer}/progress` | Returns overall/per-section status, time spent, last activity, active/waiting section, required gaps, active turns, tasks, and follow-ups. |
| `GET /api/v1/admin/customers/{customer}/sections` | Lists the customer-owned snapshots, including both FDD and Operations Manual sections. |
| `POST /api/v1/admin/customers/{customer}/sections` | Adds a customer-specific section without changing a template. |
| `PATCH /api/v1/admin/sections/{section}` | Changes that customer’s title/content/config/rules/required state with version/audit controls. |
| `POST /api/v1/admin/customers/{customer}/sections/reorder` | Atomically changes display order. |
| `POST /api/v1/admin/customers/{customer}/apply-template-version` | Explicitly applies selected changes from a newer template version; never automatic. The operation records what was copied or kept. |
| `POST /api/v1/admin/sections/{section}/reopen` | Reopens a completed section for clarification, with a reason and optional follow-up link. |
| `GET /api/v1/admin/customers/{customer}/conversations` | Lists section conversations, latest turn/checkpoint, latest widget tool output from ordered conversation events, voice activity, and failure state. |
| `GET /api/v1/admin/conversations/{conversation}/history` | Returns the authorized normalized transcript/session, including persisted widget tool calls/results and subsequent domain-result messages, for operational review. |
| `GET /api/v1/admin/customers/{customer}/documents` | Lists uploaded/researched/generated documents and processing state. |
| `POST /api/v1/admin/documents/{document}/retry-processing` | Retries the failed deterministic stage or creates a replacement agentic workflow without duplicating the document/resource. |
| `GET /api/v1/admin/customers/{customer}/voice-sessions` | Lists browser voice sessions, transcripts, extraction state, and provider-safe metadata. |
| `POST /api/v1/admin/voice-sessions/{session}/retry-processing` | Under policy/audit, retries only an eligible failed normalization/extraction stage with active-run deduplication, attempt/budget limits, and an idempotency key. |
| `GET /api/v1/admin/customers/{customer}/knowledge` | Returns current structured claims, evidence/provenance, contradictions, confidence/confirmation state, and section usage. |
| `POST /api/v1/admin/claims/{claim}/correct` | Creates an audited replacement/version of a structured claim and marks downstream projections that need reconsideration. |
| `POST /api/v1/admin/claims/{claim}/confirm` | Records an authorized human confirmation for a proposed claim. |
| `POST /api/v1/admin/claims/{claim}/reject` | Rejects a proposal with reason while retaining its provenance/audit history. |
| `GET /api/v1/admin/customers/{customer}/audit-events` | Paginates significant product events from invitation through completion. |

### 4.10 Admin review, export, follow-up, and deliverables

| Method and illustrative path | What it does |
|---|---|
| `POST /api/v1/admin/engagements/{engagement}/start-review` | Advances a valid submitted engagement into internal review and creates/opens the review thread. |
| `POST /api/v1/admin/engagements/{engagement}/follow-ups` | Creates a structured clarification request linked to sections/questions/claims, optionally reopens work, and posts a human message to the customer. |
| `POST /api/v1/admin/follow-ups/{followUp}/resolve` | Marks a satisfactorily answered follow-up resolved and records the reviewer. |
| `POST /api/v1/admin/engagements/{engagement}/exports` | Creates an immutable, asynchronous attorney-export snapshot from conversation-session widget output, authoritative domain responses/resources, structured data, follow-up requests/responses/attachments, and unresolved caveats. |
| `GET /api/v1/admin/exports/{export}` | Returns export generation status, snapshot version, failure state, and artifact readiness. |
| `GET /api/v1/admin/exports/{export}/download` | Authorizes download and records who exported the package. |
| `POST /api/v1/admin/engagements/{engagement}/external-handoffs` | Records which exact export/artifact and follow-up round was sent externally, by whom, to which recipient/channel, and when; then moves the workflow to attorney review without creating an attorney account. |
| `POST /api/v1/admin/engagements/{engagement}/external-deliveries` | Records final documents delivered outside the platform, including artifact/reference, recipient/channel, actor, and date. |
| `POST /api/v1/admin/engagements/{engagement}/complete` | Completes the engagement only after required review/follow-ups and the applicable external delivery receipt. |
| `POST /api/v1/admin/engagements/{engagement}/final-documents` | Uploads a final deliverable and versions it. Required only if staff will manage final documents in the platform. |
| `POST /api/v1/admin/final-documents/{document}/publish` | Makes a final document customer-visible and notifies the customer. Decision-gated for v1. |
| `POST /api/v1/admin/final-documents/{document}/withdraw` | Removes customer visibility while retaining the audit/version record. Decision-gated for v1. |

### 4.11 Admin templates, industry library, reference FDDs, and Question Bank

#### Industries and reference FDD library

| Method and illustrative path | What it does |
|---|---|
| `GET /api/v1/admin/industries` | Lists industries with customer, template, question, and reusable-reference counts. |
| `POST /api/v1/admin/industries` | Creates a managed industry classification. |
| `PATCH /api/v1/admin/industries/{industry}` | Updates safe classification metadata without silently recategorizing existing customers. |
| `GET /api/v1/admin/industries/{industry}/reference-fdds` | Searches the reusable FDD library by industry and suitability/freshness. |
| `POST /api/v1/admin/industries/{industry}/reference-fdds` | Adds/imports a known FDD with source/provenance and duplicate checks. |
| `GET /api/v1/admin/reference-fdds/{fdd}` | Loads metadata, retrieval/processing state, lineage, and safe artifact access. |
| `POST /api/v1/admin/industries/{industry}/reference-fdd-searches` | Starts a durable search only after Laravel determines the existing library cannot satisfy the required five suitable examples. |
| `POST /api/v1/admin/reference-fdds/{fdd}/archive` | Excludes an obsolete/invalid reference while preserving prior usage lineage. |
| `GET /api/v1/admin/reference-materials` | Searches curated Operations Manual templates/examples and other reusable preparation material by industry, kind, version, and status. |
| `POST /api/v1/admin/reference-materials` | Adds a curated template/example with immutable source/artifact provenance and suitability metadata. |

#### Section templates

This versioned CRUD family is a recommended implementation of the specification’s **suggested** configurable-template model. It is decision-gated; a smaller first release may seed immutable versions rather than expose all authoring endpoints.

| Method and illustrative path | What it does |
|---|---|
| `GET /api/v1/admin/section-templates` | Lists template families and active/published versions by deliverable and industry. |
| `POST /api/v1/admin/section-templates` | Creates a template identity; customer assignment always uses a version. |
| `GET /api/v1/admin/section-templates/{template}` | Loads template metadata and version history. |
| `POST /api/v1/admin/section-templates/{template}/versions` | Creates a draft version by copying a selected version or starting blank. |
| `PATCH /api/v1/admin/section-template-versions/{version}` | Edits draft section definitions, field schemas, rules, validation, and ordering. Published versions are immutable. |
| `POST /api/v1/admin/section-template-versions/{version}/publish` | Validates and publishes a version for future customer snapshots. |
| `POST /api/v1/admin/section-template-versions/{version}/archive` | Prevents new assignments without altering existing snapshots. |

#### Question Bank and customer-generated questions

| Method and illustrative path | What it does |
|---|---|
| `GET /api/v1/admin/question-bank` | Searches reusable questions by industry, deliverable, topic, tags, answer shape, status, and prior use. |
| `POST /api/v1/admin/question-bank` | Creates or approves a reusable canonical question. |
| `PATCH /api/v1/admin/question-bank/{question}` | Versions/updates wording and metadata under audit. Existing customer snapshots remain unchanged. |
| `POST /api/v1/admin/question-bank/{question}/archive` | Prevents future reuse while preserving historical assignments. |
| `GET /api/v1/admin/customers/{customer}/questions` | Reviews generated/reused customer questions grouped by section, origin, and coverage state. |
| `PATCH /api/v1/admin/customer-questions/{question}` | Edits that customer’s question snapshot or required/input-method settings. |
| `POST /api/v1/admin/customer-questions/{question}/promote-to-bank` | Reviews and promotes a newly generated question into a canonical bank entry while retaining generation/customer provenance. |
| `POST /api/v1/admin/customers/{customer}/questions/reorder` | Atomically reorders questions within their customer sections. |

### 4.12 Durable workflows, approvals, and operational control

Preparation, long document analysis, and other expensive chat-requested tasks all use the same workflow resources.

| Method and illustrative path | What it does |
|---|---|
| `GET /api/v1/admin/workflows` | Searches product workflows by customer, kind, status, assignee, age, and failure/cancellation state. |
| `GET /api/v1/admin/workflows/{workflow}` | Returns Laravel’s workflow projection, current task/phase, budgets, progress, attempts, and Restate invocation reference—not the raw Restate journal. |
| `GET /api/v1/admin/workflows/{workflow}/tasks` | Lists current/completed/blocked tasks, dependencies, attempts, and escalation reasons. |
| `GET /api/v1/admin/workflows/{workflow}/actions` | Lists authorized action-ledger entries and reconciliation state. Sensitive arguments/results remain redacted. |
| `POST /api/v1/admin/workflows/{workflow}/cancel` | Records `cancellation_requested`, writes an outbox/signal request, and causes Laravel to reject subsequent effects. |
| `POST /api/v1/admin/workflows/{workflow}/retry` | Starts an authorized replacement/resume from the latest durable projection without deleting prior attempts. |
| `GET /api/v1/admin/approval-requests` | Lists pending human decisions/escalations across workflows. |
| `POST /api/v1/admin/approval-requests/{approval}/resolve` | Approves/rejects with a decision payload, actor, reason, and optimistic version; signals a waiting workflow. |

### 4.13 Internal Node → Laravel contract

Every route in this section requires service identity, strict audience/scope checks, tenant correlation, request signing or equivalent transport security, rate limits, and idempotency where applicable.

| Method and illustrative path | What it does |
|---|---|
| `GET /internal/v1/interactive-turns/{turn}/projection` | Returns the authorized pending input, conversation/section scope, relevant confirmed shared knowledge, finalized normalized conversation events/context, last committed sequence, tool permissions, budgets, cancellation state, and prompt/policy versions. |
| `POST /internal/v1/interactive-turns/{turn}/started` | Mandatory connection-time claim: rechecks current turn/ticket version, cancellation, user membership, and conversation access, then atomically creates or idempotently returns the interactive `agent_activation`. The payload must include the Node-generated `attempt_id` and Langfuse trace correlation. A repeated attempt must carry the same trace ID; a mismatch is rejected. The response returns the canonical `activation_id`. |
| `POST /internal/v1/interactive-turns/{turn}/checkpoint` | Atomically appends the completed turn's finalized normalized messages and tool events, commits the assistant outcome/progress consequences, and advances the turn/conversation checkpoint using stable event IDs, ordered sequence values, and expected-version/CAS semantics. It identifies the activation and asserts the same immutable Langfuse trace ID. Enqueuing immutable snapshot generation through a fixed `through_sequence` is **(deferred for MVP)**; the endpoint remains required for SQL cooperative persistence. |
| `POST /internal/v1/interactive-turns/{turn}/interrupted` | Marks the identified activation attempt interrupted/failed/aborted without committing partial assistant content and asserts the same immutable Langfuse trace ID. |
| `GET /internal/v1/workflows/{workflow}/projection` | Returns current tasks, resources, evidence, claims, contradictions, prior failed attempts, approvals, policies, budgets, and cancellation state for a bounded activation. |
| `POST /internal/v1/workflows/{workflow}/activations` | Registers or idempotently claims a bounded activation attempt with the Node-generated `attempt_id`, mandatory Langfuse trace correlation, profile, limits, versions, and Restate correlation. A repeated attempt must carry the same trace ID; a mismatch is rejected. The response returns the canonical `activation_id`. |
| `POST /internal/v1/activations/{activation}/outcome` | Commits the activation outcome/checkpoint summary and allows Laravel’s projection to determine continue, wait, fail, or complete. It asserts the activation’s immutable Langfuse trace ID. |
| `GET /internal/v1/executions/{execution}/control` | Lightweight authoritative check for cancellation, remaining budgets, permitted actions, and projection version before provider/effect boundaries. |
| `POST /internal/v1/agent-actions` | The `ActionExecutor` boundary. Validates a typed business command and policy, claims its idempotency key, journals started/completed/failed, performs the transaction, and returns the canonical result. |
| `GET /internal/v1/agent-actions/{action}` | Reconciles an ambiguous network retry so Node can learn whether a side effect already completed. |
| `POST /internal/v1/voice-sessions/{session}/events` | Allows the standalone Vapi harness to commit normalized, versioned voice lifecycle and transcript-delivery outcomes through Laravel instead of touching SQL. Laravel applies deduplication, monotonic terminal-state transitions, and any transcript-resource/outbox rules. |
| `POST /internal/v1/tickets/{turn}/introspect` | Optional additional ticket inspection. It does not replace the mandatory turn claim or authoritative cancellation/budget checks at provider/effect boundaries. |

Widget tools execute locally in the Pi or Vapi harness as validated presentation tools. They do not call `POST /internal/v1/agent-actions` merely to create or register a widget. The typed command families accepted by `POST /internal/v1/agent-actions` must eventually cover at least:

- select/pin preparation references with suitability rationale;
- record/update resource processing;
- propose evidence and claims with provenance;
- link evidence to a claim;
- record a contradiction;
- complete/fail/block a task or section;
- request human approval/escalation;
- start a durable child workflow for expensive work; and
- execute other explicitly allowlisted Laravel domain actions.

It is not a general “run arbitrary controller/service” endpoint.

#### Agent activation and Langfuse correspondence

Node generates a unique activation-attempt ID and valid W3C trace ID before registering either an interactive or autonomous activation. The registration/claim transaction stores both on `agent_activations`; Node then uses that exact trace ID for the root Langfuse `agent` observation. Langfuse creates the trace when the first observation is ingested, so no separate Langfuse registration request is required.

The correspondence obeys these rules:

- one concrete activation attempt maps to one Langfuse trace;
- `attempt_id` and trace correlation are immutable and idempotent after registration;
- a replacement or retry that actually invokes Pi receives a new activation attempt and trace ID;
- lifecycle updates identify the canonical `activation_id` and assert its expected trace ID, while generic projection, control, action, and session APIs use `activation_id` rather than treating a trace ID as authorization;
- Laravel may hold a trace ID before asynchronous Langfuse ingestion makes the trace queryable, and a failed export may leave a correlation without a trace;
- the Langfuse project/configuration discriminator is part of the correlation when more than one project can receive traces; and
- W3C `traceparent` propagation may additionally correlate individual Node → Laravel HTTP requests, but it does not replace the persisted activation-to-trace mapping.

This is an external correlation key, not a relational foreign key into Langfuse. Future Laravel admin queries join workflow/task/turn records to `agent_activations` in application SQL, then use the stored project and trace ID to deep-link to or query Langfuse.

### 4.14 Node and infrastructure endpoints

| Method and illustrative path | What it does |
|---|---|
| `GET /.well-known/jwks.json` (Laravel) | Publishes current public verification keys so Node can verify short-lived turn tickets without possessing Laravel’s signing key. |
| `POST /agent/v1/interactive/turns/{turn}/stream` (Node) | Verifies the signed ticket locally, then must claim/re-authorize its current turn version through Laravel before execution. It runs one request-scoped Pi activation, checks Laravel control at provider/effect boundaries, streams SSE, calls Laravel tools, checkpoints finalized turn events, and closes. |
| Vapi tool server and callback endpoints (standalone voice harness) | Receive Vapi tool calls and lifecycle events, commit normalized finalized events through scoped Laravel APIs, and return serialized widget JSON through Vapi client messages. Exact provider paths remain an implementation contract. |
| `/restate/*` (Node/internal) | Restate-registered handlers for autonomous workflows. The concrete paths belong to the Restate service definition, not the product API schema. |
| `GET /health` on Laravel/Node/Restate ingress | Liveness/readiness checks that reveal no tenant or dependency secrets. |

## 5. Complete product data flows

### 5.1 Internal onboarding → research → invitation

```text
Admin
  POST /admin/customers
    → Laravel creates Brand + Engagement + proposed invitation
    → Laravel creates WorkflowInstance/tasks + workflow-start outbox entry

Outbox dispatcher
  → starts Restate using workflow_id as idempotent key

Restate → Node bounded activations
  GET  /internal/workflows/{id}/projection
  → Node generates attempt_id + Langfuse trace_id
  POST /internal/workflows/{id}/activations
    → Laravel creates/claims agent_activation and returns activation_id
  → Node uses the same trace_id for the root Langfuse observation
  POST /internal/agent-actions
    → capture website/public resources
    → classify industry
    → reuse suitable reference FDDs; search only for the shortfall to five
    → record evidence/claims
    → generate customer section/question snapshots
  → Pi runtime observability is exported directly to Langfuse
  POST /internal/activations/{id}/outcome

Admin
  GET  /admin/preparation-runs/{id}
  POST /admin/preparation-runs/{id}/approve
    → Laravel freezes approved preparation
    → welcome email is sent

Customer
  GET  /invitations/{token}
  POST /invitations/{token}/accept
  POST /auth/login
  PATCH /me/walkthrough
```

A welcome email must not be sent merely because a background run stopped; preparation must be successful and approved.

### 5.2 Normal section chat turn

```text
Customer
  GET  /engagements/{id}/sections
  GET  /sections/{id}
  GET  /sections/{id}/conversation
  GET  /conversations/{id}/history
  POST /conversations/{id}/turns
    → Laravel atomically persists the pending turn and initiating conversation event,
      then returns turn_id + short JWT

Browser
  POST /agent/v1/interactive/turns/{turn}/stream with Bearer ticket

Node
  GET  /internal/interactive-turns/{turn}/projection
  → generates attempt_id + Langfuse trace_id
  POST /internal/interactive-turns/{turn}/started with attempt_id + trace correlation
    → Laravel atomically claims the turn, creates/claims agent_activation, and returns activation_id
  → Node uses the same trace_id for the root Langfuse observation
  → Pi streams text SSE to browser
  → Pi tools use POST /internal/agent-actions
  → Pi runtime observability is exported directly to Langfuse
  POST /internal/interactive-turns/{turn}/checkpoint
    → atomically commits finalized normalized conversation events and the turn outcome

Laravel snapshot worker **(deferred for MVP)**
  → reads ordered conversation events through the requested fixed sequence
  → writes a compressed immutable JSON/JSONL artifact
  → records the artifact revision, locator, checksum, and covered sequence

Browser reload/disconnect recovery
  GET /turns/{turn}
  GET /conversations/{conversation}/history
```

If Node fails before a complete SQL checkpoint, the partial stream is discarded and the client calls the retry endpoint. A failed or delayed snapshot does not invalidate the committed turn and can be regenerated from SQL.

### 5.3 Widget render → submit → continue

```text
During a Pi turn, the model selects a registered widget tool
  → TypeBox validates generated JSON
  → harness executes the presentation-only tool with terminate:true
  → Node appends the finalized assistant tool call and validated tool result
    through the Laravel turn checkpoint
  → after the SQL commit, Node emits the widget JSON and
    conversation/session/tool-call correlation over SSE
  → an immutable session snapshot may be generated asynchronously
  → request closes

Frontend
  → validates and renders the registered first-party component
  → owns the unconfirmed draft
  → POSTs values/resources to the type-specific Laravel endpoint with
    conversation_id, agent_session_id, tool_call_id, and idempotency key

Laravel
  → authorizes and performs type-specific domain validation
  → idempotently commits domain data/resources
  → returns the authoritative business result

Frontend
  POST /conversations/{conversation}/turns with Laravel's result
  POST /agent/v1/interactive/turns/{newTurn}/stream

Node
  → loads the normalized conversation history containing the original widget
    tool call/result
  → appends Laravel's result as a new user/application message
  → Pi continues
```

The SQL conversation event is not a Laravel widget record and creates no generic widget lifecycle, confirmation transition, or continuation claim. It is the durable transcript envelope used for history and recovery. A duplicate continuation request is controlled through the ordinary turn/event idempotency and concurrency rules.

### 5.4 Document upload and submission

```text
POST /sections/{section}/documents
  → upload records created; bytes uploaded
[optional] POST /documents/{document}/upload-complete
  → object integrity checked; deterministic security/format processing queued
GET /documents/{document} until the upload is accepted, or receive a Laravel event
POST /sections/{section}/document-responses with accepted document IDs
  → Laravel validates and commits the section/resource association
POST /conversations/{conversation}/turns with Laravel's authoritative result
  → a normal continuation turn starts

Laravel outbox
  → starts Restate workflow for agentic classification/claim extraction
  → workflow/resource IDs remain visible in document status
```

Submitting accepted uploads does not inherently wait for expensive agentic extraction. If the next answer depends on extracted content, the agent renders progress/waiting state and resumes after the durable workflow; it does not hold a normal SSE turn open for minutes.

### 5.5 Standalone Vapi voice mode

```text
POST /sections/{section}/voice-sessions
POST /voice-sessions/{voiceSession}/browser-access

Frontend
  → starts the Vapi Web SDK with the same semantic section context used by Pi
  → disables text input while voice mode is active

Vapi agent selects a registered widget tool
  → Vapi calls the standalone voice harness
  → harness validates the tool call/result and commits its normalized event through Laravel
  → harness returns the model-facing tool result to Vapi
  → Vapi separately emits serialized widget JSON to the Web SDK as a
    client tool-calls-result message
  → frontend renders the same first-party widget used in Pi mode
  → frontend submits to the relevant type-specific Laravel endpoint
  → frontend adds Laravel's authoritative response to the active Vapi context
  → Vapi continues

Vapi lifecycle/transcript events
  → signed Vapi webhook or normalized voice-harness event
  → Laravel deduplicates and monotonically applies events
  → final transcript becomes a Resource
  → optional outbox-backed extraction proposes Evidence/Claims

After reload or mode switch
  GET /sections/{section}/voice-sessions
  GET /voice-sessions/{voiceSession}
```

Pi and Vapi retain different runtime/session formats; mode switching transfers a normalized semantic context rather than provider-native execution state. The MVP voice flow is browser-only through the Vapi Web SDK.

### 5.6 Autonomous retry and cancellation

```text
Admin POST /admin/workflows/{workflow}/cancel
  → Laravel sets cancellation_requested and writes signal outbox
  → Restate delivers cancellation to Node
  → Node aborts provider/tool work
  → Laravel rejects any later POST /internal/agent-actions effect

If Node dies inside an activation
  → Restate re-enters the bounded activation
  → Node loads the latest Laravel projection and committed event sequence
  → action idempotency prevents repeated effects
  → incomplete model turn may be regenerated
```

### 5.7 Completion → internal review → attorney handoff → follow-up

```text
Customer completes required sections
POST /engagements/{engagement}/submit-for-review

Admin
  POST /admin/engagements/{engagement}/start-review
  GET  /admin/customers/{customer}/knowledge
  GET  /admin/customers/{customer}/conversations
  POST /admin/engagements/{engagement}/exports
  GET  /admin/exports/{export}/download
  POST /admin/engagements/{engagement}/external-handoffs
    → records exact export + recipient/channel/date

Attorney asks externally for clarification
Admin POST /admin/engagements/{engagement}/follow-ups
Customer GET /engagements/{engagement}/follow-ups
Customer POST /follow-ups/{followUp}/respond
Admin POST /admin/follow-ups/{followUp}/resolve
Admin creates a new export snapshot and a new external handoff receipt
Admin POST /admin/engagements/{engagement}/external-deliveries
Admin POST /admin/engagements/{engagement}/complete
```

The initial release does not require an attorney account or direct customer-attorney messaging.

## 6. Existing Laravel reuse assessment

### 6.1 Keep/reuse with minor extension

| Existing capability | Relevant code | Reuse decision |
|---|---|---|
| Internal admin authentication and 2FA | `app/Models/User.php`, Fortify actions/config, authenticated Livewire routes | Keep Fortify for internal staff, but explicit admin roles/policies are required before exposing the new admin API; ordinary authentication alone is not authorization. |
| Customer/company aggregate | `app/Models/Brand/Brand.php`, `brands`, `brand_profiles` | Use `Brand` as the likely customer/company identity rather than inventing a third company table. Migrate its mandatory cascade-deleting `user_id` ownership before onboarding customer members; do not defer this until after rollout. |
| Industry catalog and 23-item domain catalog | `Industry`, `FddItemCatalog`, `fdd_item_templates` | Keep the industry and FDD-item content. `fdd_item_templates` are drafting content, not the new configurable section templates. |
| FDD/Operations Manual outputs | `fdd_versions`, `fdd_item_versions`, `ops_manuals`, `ops_manual_chapters` and compiler/drafter services | Keep as downstream deliverable models. Do not use them as the sole onboarding/question/conversation state. |
| Coverage reporting | `gap_reports`, `GapAnalysisService` | Reuse the projection concept; recompute it from first-class section/question/claim state rather than only loose KG node types. |
| Audit pattern | `audit_logs`, `AuditLogger` | Keep and extend actor support to internal user, portal user, service, and provider; add request/correlation IDs and before/after or reason metadata where needed. |
| Existing Laravel queues/outbox-compatible infrastructure | queue config, jobs tables, current jobs | Keep for email, hardened deterministic processing, exports, and outbox dispatch. Restate—not a Laravel job chain—owns the autonomous agent execution cursor. |

### 6.2 Adapt substantially; do not expose as-is

| Existing capability | Relevant code | Why it needs adaptation |
|---|---|---|
| Customer portal identity | `PortalUser`, `PortalAuthController`, `VerifyPortalUser`, `portal_users` | The current single plaintext `api_token` has no expiry/rotation family and query-string tokens are accepted. Keep user records/roles if useful, but replace token handling with standard Laravel session/Sanctum-style auth and hashed, revocable credentials. |
| Customer access relation | `portal_user_accesses` | It is tied to legacy `fdd_process_id`, not `brand_id`/engagement. Replace or migrate it to brand membership with policy-backed roles. |
| Legacy portal websites/documents | `portal_websites`, `portal_documents`, corresponding `PortalController` methods | Migrate useful company URLs/files into Brand-scoped profile/resources. Their current `fdd_process_id` ownership and optional portal-user authorization cannot back the new product. |
| Current onboarding JSON routes | `routes/api.php`, `Api/Onboarding/*` | Useful behavior and formatter examples, but routes are protected by one static application key rather than per-user tenant policies. They model profile/forms/interview blocks, not section conversations and correlated type-specific submissions. |
| Brand onboarding Livewire UI | `Livewire/Brand/*` | Reuse workflows and domain services, not server-rendered components, for a separate frontend/API architecture. |
| Document upload/extraction code | `DocumentUploadService`, `DocumentTextExtractor`, `DocumentChunker`, `IngestDocumentJob` | Reuse only after hardening. Current code trusts client extensions, parses complex documents in-process, stores absolute local paths, and loses page/structure provenance. Add MIME/content validation, parser isolation/resource limits, object storage, scanning, and reliable locators. |
| Website/FDD acquisition code | `FiledFddDownloader`, `OutreachScraper` | Reuse techniques only behind explicit URL normalization, DNS/IP and redirect revalidation, egress policy, response-size/type/time limits, and provenance. An agent tool allowlist alone is not SSRF protection. |
| SQL knowledge graph | `kg_nodes`, `kg_edges`, `KnowledgeGraphService` | Useful transitional read model. It lacks durable evidence-to-claim provenance, confidence/confirmation, contradiction, and version semantics required by the ADRs. Do not make it the sole source of truth. |
| Direct Laravel LLM services | `LlmJsonClient`, `KnowledgeExtractionService`, `OpsManualInterviewService`, `FddItemDrafter` | Retain prompts/domain logic where valuable, but model calls governed by the new harness should move behind Node/Pi policies and report results through Laravel actions. Avoid two unobserved agent runtimes. |
| Founder/Ops voice interview rows | `founder_interview_sessions`, `ops_manual_interview_sessions` | Reuse the coverage/session ideas, but replace chapter/block-specific coupling with section/conversation-correlated Vapi voice-session resources. |
| Pipeline progress fields | `FddProcess.processing_*`, `IngestedDocument.processing_*` | Reuse UI concepts, not the god-table pattern. Workflow/task/activation/action records should hold execution state. |
| Phone-number pool | `phone_number_pool`, `PhoneNumberPoolService`, `phone_number_requests` | Outside the MVP browser-voice flow. Keep legacy-only or retire independently; do not connect it to the new voice-session API. |

### 6.3 Legacy or unrelated to this product flow

| Existing capability | Decision |
|---|---|
| `FddProcess` as a second company/pipeline aggregate | Do not base new product state on it. It mixes legacy Vapi build progress, demo links, phone assignment, FDD settings, UMRs, and business profile. Keep an adapter/link during migration only. |
| Legacy Vapi assistant prompt/model/memory ownership (`VapiAssistant`, `VapiDocument`, demo payloads) | Do not reuse unchanged. The standalone voice harness owns the new versioned Vapi assistant configuration, tool protocol, and projection of shared section context. |
| Vapi call/customer history | Migrate/use as historical data if needed. Carry forward transcript/duration/provider-ID concepts into the new section-correlated voice sessions/resources. |
| Existing Vapi webhook controller | Do not expose unchanged. It lacks signature verification and retry-safe webhook processing and stores full provider payloads broadly. Reuse only the dispatcher concept. |
| Attorney portal endpoints, links, and lawyer grants | Disable these active routes for the new launch and revoke/expire legacy access unless a separately approved legacy product still requires them. The spec says the attorney is not a v1 platform user. |
| Leads, outbound SDR calling, prompt suggestions, and outreach reports | Unrelated to the new onboarding/review UX. Avoid coupling the new schema to them. |
| Static `api.key` as browser or Node authorization | Not suitable. Browser access needs user/tenant policies; internal service calls need scoped service identity and replay protection. |

### 6.4 Provisional legacy data ownership map

This map prevents the new schema from quietly leaving business truth in both `Brand` and `FddProcess`:

| Current source | Proposed owner or required decision |
|---|---|
| `brands` + `brand_profiles` company identity/website/profile | Keep as the likely company/profile owner after replacing mandatory `brands.user_id` ownership. Knowledge-bearing values also need claim provenance. |
| `portal_user_accesses` | Migrate to `brand_memberships`; do not preserve `fdd_process_id` tenancy. |
| `FddProcess.status`, processing fields, submission time | Move product stage/submission to the chosen lifecycle aggregate and execution progress to workflow/task records. Keep legacy pipeline fields only for legacy jobs. |
| `FddProcess.fdd_jurisdiction`, `fdd_region`, `business_profile` | Map deliberately to Brand profile, engagement settings, and/or confirmed claims; do not retain two writable copies. |
| `FddProcess.umrs` | Decompose/migrate into customer sections, structured claims, and deliverable fields as appropriate. |
| `FddProcess.fdd_url`, filed/local PDF paths | Migrate to reference/customer resources and object locators with checksums/provenance. |
| `FddProcess` Vapi assistant, prompt, phone, and demo fields | Keep legacy-only or retire; they do not configure Pi conversations or the standalone Vapi harness. |
| `portal_websites`, `portal_documents` | Migrate to Brand-scoped profile/resources before retiring their `fdd_process_id` APIs. |
| One-per-Brand `ops_manuals` | Keep only if the product has one lifetime manual; otherwise migrate uniqueness/foreign keys to the selected engagement/deliverable version model. |

### 6.5 Required legacy authorization cutover

The new API cannot safely coexist with the snapshot’s broad legacy access paths without an explicit cutover. Before production rollout:

- remove or strictly admin-protect unauthenticated `/api/memory...` inspection/global deletion;
- retire static-key and query-string browser authorization;
- require a resolved active membership and policy for every portal mutation instead of `portal.user.maybe`;
- remove the session-wide `portal_brand_authenticated` bypass and authorize each Brand request;
- require explicit internal roles/policies on all existing and new admin routes; and
- disable/revoke the attorney routes, review links, and lawyer grants when they are outside the selected v1 scope.

Maintain a route-by-route compatibility/decommission ledger during implementation; merely adding `/api/v1` does not neutralize the old endpoints.

### 6.6 Important current-backend gaps

- No section-template/version/customer-snapshot model.
- No Question Bank or generated customer-question model.
- No engagement-level lifecycle separate from `Brand`.
- No section conversations, turns, short-lived tickets, SSE, or blob session manifests.
- No harness/session-owned widget event protocol or correlated type-specific submission contract.
- No evidence/claim/action/approval/workflow ledgers.
- No Restate integration, workflow outbox, or cooperative cancellation.
- No Langfuse integration or runtime-observability correlation on agent activations.
- No human customer-team messaging/follow-up workflow.
- No customer invitation/welcome/walkthrough API.
- No standalone Vapi browser voice harness or shared Pi/Vapi section-context projection.
- No general billing/subscription domain was found; existing cost code is limited to outreach and Vapi/call metadata.

## 7. Candidate business tables and key attributes

These are candidate logical records, not final migrations. Existing table names are retained where practical. Several candidates may be collapsed after query/access patterns are designed. In particular, `engagements` is a planning option until Brand/FddProcess/deliverable cardinalities are settled; endpoint behavior is still required even if those fields initially live elsewhere.

### 7.1 Existing tables to retain or extend

| Table | Important existing/new attributes |
|---|---|
| `users` | Internal staff identity with required role/status/policy support before the admin API is exposed. |
| `portal_users` | Customer user identity, email/password, active state; replace plaintext `api_token` use. |
| `brands` | Likely customer/company identity: legal name, DBA, slug, industry, status. Migrate mandatory `user_id`/cascade ownership to memberships and add no workflow execution details here. |
| `brand_profiles` | Website and current customer-facing profile projection. Do not use its JSON alone as evidence provenance. |
| `industries` | Name, slug, system/custom status, classification metadata. |
| `fdd_item_templates` | Industry/item drafting content. Keep distinct from onboarding section templates. |
| `ingested_documents` | Brand, uploader/source, section/question/conversation/session/tool-call correlation, resource reference, original name, object key, mime/size/checksum, scan/processing state, classification, error, timestamps. |
| `document_chunks` | Document, customer, ordinal/page, content or secure content locator, extraction metadata. |
| `extraction_runs` | Source, workflow/activation, extractor/prompt version, status, error, started/completed timestamps. |
| `fdd_versions`, `fdd_item_versions` | Deliverable version/item, content/field values/status/source references. |
| `ops_manuals`, `ops_manual_chapters` | Deliverable/chapter versions and content; link to engagement and confirmed source claims if repeated engagements/manual versions are accepted. The current one-manual-per-Brand uniqueness must be reconciled first. |
| `gap_reports` | Versioned coverage projection, generation time, source projection version. |
| `audit_logs` | Customer, actor type/id, action, subject type/id, reason, redacted metadata, correlation/request ID, occurred time. |

### 7.2 Identity and customer access

| Candidate table | Key attributes and purpose |
|---|---|
| `brand_memberships` | `brand_id`, customer user, role/capabilities, status (`invited`, `active`, `suspended`, `revoked`), invited/joined/suspended/revoked/last-active timestamps and actors, walkthrough version/completed time; unique membership per user/customer. Replaces the `FddProcess`-scoped access relation. |
| `customer_invitations` | Customer, engagement, email/name/role, token hash, inviter, prepared/sent/expires/accepted/revoked timestamps, send count, last delivery error. Never store the raw token. |

### 7.3 Engagement, templates, sections, and questions

| Candidate table | Key attributes and purpose |
|---|---|
| `engagements` | **Provisional aggregate:** customer, kind/scope, stage/status, internal assignee, preparation/submission/review/attorney/completion timestamps, completion projection, optimistic version. May collapse into a one-time Brand lifecycle if repeated engagements are rejected. |
| `section_templates` | Conditional on accepting configurable DB templates: stable key/name, deliverable type, optional industry, owner, active/archive state. |
| `section_template_versions` | Conditional template version, draft/published/archived state, ordered section/field/rule definition or linked children, author, published time. Published versions are immutable. |
| `engagement_sections` | Engagement/customer, deliverable type, source template/version, stable key, order, title/instructions, configuration snapshot, required flag, status/waiting reason, conversation ID, completion/review/last-activity timestamps, optimistic version. |
| `question_bank_entries` | Canonical wording, topic, industry/deliverable tags, answer shape, preferred methods, validation/guardrail metadata, approved/archive state, version, reuse statistics. |
| `engagement_questions` | Engagement section, source bank entry (nullable for newly generated), wording/config snapshot, order, required/status, answer/claim reference, generated/reused origin, generation workflow/prompt version, promoted bank entry/reviewer/time when applicable. |
| `section_activity_periods` | Section, user, started/last-seen/ended timestamps, bounded duration, source/device/session. Supports approximate time spent without trusting a permanently open page. |

### 7.4 Research library and structured customer knowledge

| Candidate table | Key attributes and purpose |
|---|---|
| `reference_fdds` | Industry, company, source URL/provider, jurisdiction/effective date, retrieval date, object key, checksum/content hash, suitability/status, processing state, last verified time. Unique URL/hash rules prevent duplicates. |
| `reference_materials` | Curated global Operations Manual templates/examples and other preparation sources: kind, industry, title/source, immutable artifact/checksum/version, suitability/status, captured/verified times. |
| `preparation_reference_selections` | Preparation workflow/customer, reference FDD/material, purpose, selected/pinned artifact version or checksum, suitability rationale, reused-vs-new origin, selecting activation/reviewer, timestamps. This preserves exactly which five FDDs/examples shaped a customer. |
| `resources` | Generic customer/workflow resource: type (`website`, `document`, `transcript`, `registry`, `reference_fdd`, etc.), domain-record reference, URI/object key, checksum, title, captured time, provenance metadata, sensitivity/status. |
| `evidence_records` | Customer, resource, locator/excerpt reference, normalized observation, extraction method/version, confidence, collected by activation/user, timestamps. Avoid duplicating large source text. |
| `claims` | Customer, semantic key/type, structured value, status (`proposed`, `confirmed`, `rejected`, `superseded`), confidence, source section/question/domain response/resource, version/supersedes link, confirmer and timestamp. This is shared cross-section knowledge. |
| `claim_evidence` | Claim/evidence relation, support/contradict role, weight/relevance, creator. |
| `contradictions` | Customer, conflicting claim/evidence references, status, severity, resolution claim/reason/actor/time. |

`kg_nodes`/`kg_edges` may remain as a generated search/read projection, but the records above supply the provenance and confirmation semantics required by the ADRs.

### 7.5 Conversations, turns, and sessions

| Candidate table | Key attributes and purpose |
|---|---|
| `conversations` | Customer, engagement, section, agent profile/context policy, status, active runtime mode, active session/turn/call, last committed event sequence, last activity, and optimistic version. Enforce one product conversation per section. A latest completed normalized-snapshot reference is **(deferred for MVP)**. |
| `conversation_turns` | Conversation, turn sequence, kind (`text`, `domain_result`, retry), originating session/tool-call correlation when applicable, idempotency key, ticket JTI/version/expiry/revocation state, status, attempt count, replacement/original turn links, started/completed/interrupted times, failure class, first/last committed event sequence, and checkpoint version. The turn is the request/control boundary; message content belongs to ordered conversation events. |
| `conversation_events` | Conversation, nullable turn/activation/session owner, monotonic conversation sequence, stable event ID/idempotency key, modality, normalized event type and role, JSON payload or large-content resource reference, originating tool-call/provider correlation, schema version, and finalized timestamp. Enforce unique `(conversation_id, sequence)` and event identity. Store finalized messages and widget tool calls/results, not token deltas, hidden reasoning, or frontend drafts. |
| `agent_sessions` | Logical conversation/workflow runtime session, runtime type (`pi`, `vapi`), prompt/policy/runtime versions, last covered conversation sequence or activation boundary, checkpointed time, and status. It does not own authoritative message content. |
| `session_artifacts` **(deferred for MVP)** | Agent session, immutable SQL-derived normalized-snapshot revision, covered conversation sequence/turn/call or activation boundary, object key, format/schema version, checksum/etag, compression, byte size, generation status/error, and timestamps. Never infer the latest revision by listing object storage. Attorney/customer deliverable exports use the separate `exports` model and are not deferred by this decision. |
| `voice_sessions` | Customer, section/question, conversation, agent-session/tool-call correlation, Vapi browser call/transport identifiers, separate transport/transcript/extraction/result-publication states, monotonic event/state version, terminal timestamp, started/ended times, duration, transcript resource, machine-extracted proposal reference, extraction workflow, interruption/end reason, and safe provider metadata. User-edited drafts remain frontend-only. |

Finalized normal agent messages and widget tool calls/results are ordered SQL conversation events. This is transcript persistence, not a generic Laravel widget lifecycle. Do not add token-delta or separate SQL widget-state tables. Large values use resource/object references, and human review messages use the separate SQL tables below. Compiling normalized session artifacts asynchronously from events is **(deferred for MVP)**.

### Execution-record ownership and cardinality

- A preparation run is a customer/admin projection of one underlying `workflow_instance`, not a second execution aggregate/table.
- A `conversation_turn` is authoritative request/control state and may have multiple replacement/activation attempts.
- A `conversation_event` is immutable finalized transcript state; sequence allocation and event deduplication occur in the same Laravel transaction that advances a completed turn checkpoint.
- An `agent_activation` is one control/execution attempt for a workflow task or interactive turn. Workflow/task/turn summaries join to this application record by its Laravel ID; Langfuse correspondence uses its immutable provider/project/trace tuple.
- A conversation turn or workflow task may have multiple activation rows when execution is replaced or retried, and each row has a distinct Langfuse trace ID.
- Session checkpoints advance monotonically with expected-version/CAS checks. Artifact generation and registration are independently retryable and cannot roll back the committed event sequence.

### 7.6 Durable workflows and action safety

| Candidate table | Key attributes and purpose |
|---|---|
| `workflow_instances` | Customer/engagement, kind, status/phase, Restate invocation key, projection version, budget policy/counters, cancellation request/actor/time, waiting reason, started/completed/failed timestamps, failure class. |
| `workflow_tasks` | Workflow, task type/profile, parent/dependencies, priority, status, required inputs/outputs references, attempt count, block/escalation reason, lease/version, timestamps. |
| `agent_activations` | Canonical activation ID; `workflow_id`/`workflow_task_id` for an autonomous owner or `conversation_turn_id` for an interactive owner; immutable client-generated attempt ID; profile; Restate correlation when autonomous; model/prompt/policy versions; max turns/tools/time/cost; status; checkpoint/session reference; observability provider; Langfuse project/configuration discriminator; W3C-format Langfuse trace ID; optional Langfuse session ID; started/ended times; failure class. Enforce uniqueness of the attempt ID in its execution scope and of `(observability provider, project, trace ID)`; index the owner foreign keys and trace-correlation tuple for admin lookup; an idempotent repeated registration must match the stored trace correlation. |
| `action_ledger` | Workflow/activation/turn, action type, idempotency key, scope/subject, requested redacted metadata, status (`claimed`, `started`, `completed`, `failed`, `reconciliation_required`), canonical result reference, error class, timestamps. Unique idempotency within the proper business scope. |
| `approval_requests` | Workflow/task/customer, approval type, subject/proposed action, status, requester, assigned reviewer, decision/reason, created/due/resolved times, signal/outbox state. |
| `workflow_outbox` | Aggregate/type/id, event/command type, idempotency key, recipient/channel or payload reference, available/claimed/published timestamps, delivery attempt/error state. Used for workflow starts/signals and reliable invitation, review-message, assignment, follow-up, export, and delivery notifications after DB commit. Rename to a generic outbox if its scope is no longer workflow-specific. |

Restate’s journal remains in Restate and is not duplicated into these tables.

### 7.7 Human review, exports, and integration receipts

| Candidate table | Key attributes and purpose |
|---|---|
| `review_threads` | Engagement/customer, status, opened/closed timestamps. |
| `review_thread_participants` | Thread, actor type/id, role, joined/left timestamps, last-read message/time. Supports more than one internal member without a single shared cursor. |
| `review_messages` | Thread, sender type/id, body, attachment/resource references, reply reference if needed, sent/edited timestamps. No attorney participant in v1. |
| `follow_up_requests` | Engagement/thread, section/question/claim links, prompt, status, requester/assignee, due/responded/resolved timestamps, response message/claim references. |
| `exports` | Engagement, immutable snapshot/projection version, format/purpose, status, requested by, artifact object key/checksum, generated/error/download timestamps. |
| `external_handoff_receipts` | Engagement, purpose (`attorney_export`, `final_delivery`), immutable artifact/export ID plus version/checksum, follow-up round, actor, stable external recipient/account reference, channel, sent/delivered time, optional delivery-evidence resource/attachment, redacted notes. Audit events may implement this only if they are queryable and enforce the same links. |
| `deliverable_documents` | Conditional final-document table: engagement, kind/version, object key/checksum, status, uploaded/published/withdrawn actors and times, customer-visible flag. |
| `webhook_receipts` | Provider, provider event/call ID, signature verification result, event/state version, payload hash/object reference, received/processed timestamps, status/error, related voice/document resource. Unique provider event identity makes retries safe; resource transitions remain monotonic. |

## 8. Decisions that must be closed before the exact API schema

1. **Widget ownership is decided:** generated widget JSON and tool results are persisted as normalized ordered conversation events; this does not create a Laravel widget resource or lifecycle. The frontend owns rendering and drafts; Laravel owns correlated type-specific domain submissions; continuation is a normal new Pi turn or an update to the active Vapi context. Including these events in immutable conversation-session snapshots is **(deferred for MVP)**.
2. **Voice implementation details:** the browser-only MVP uses a standalone Vapi harness rather than Vapi as a shell around Pi. Exact assistant configuration, tool/callback contracts, context projection limits, artifact retention, and soft-wait behavior while a widget is open still require a focused implementation design.
3. **Final documents:** the specification says both that v1 delivery is outside the platform and that admins can upload/manage final documents, while its opening summary says documents are shared through the platform. Final-document endpoints are therefore decision-gated; external handoff/delivery receipts are still required operationally.
4. **Conversation-session artifact storage role is decided but deferred:** application SQL is authoritative for finalized normalized conversation events. Laravel background compilation of immutable normalized conversation snapshots and their storage metadata is **(deferred for MVP)**. Object storage for documents, recordings, attorney/customer exports, and other product resources remains a separate implementation concern.
5. **Customer identity migration:** decide whether to retain separate `users` and `portal_users` or converge on one authenticatable model. Do not preserve plaintext/query-string portal tokens, and migrate mandatory `brands.user_id` ownership before customer memberships launch.
6. **Brand/FddProcess/engagement cardinality:** decide whether an engagement is a real repeatable aggregate or a one-time Brand lifecycle. Map `FddProcess` jurisdiction/region/profile, UMRs, filed PDFs, portal websites/documents, submission state, and current one-per-Brand Ops Manual into their selected owners before migrations are drafted.
7. **Engagement submission:** decide whether completion automatically enters review or requires the recommended explicit customer `submit-for-review` command.
8. **Admin real-time transport:** chat SSE is decided, but admin/customer product updates could use Laravel SSE, Reverb/WebSocket broadcasting, or polling plus events.
9. **Knowledge migration:** decide whether existing KG rows are migrated to evidence/claims or remain a legacy/generated projection.
10. **Template product scope and shape:** first decide whether the specification’s suggested configurable template authoring/version lifecycle ships, then choose JSON snapshots versus normalized section/field/rule children. Customer snapshots remain required either way.
11. **Processing boundary:** settle hardened deterministic scan/text-extraction ownership separately from agentic classification/claim extraction, which this catalog routes through outbox → Restate → Node.
12. **Legacy route cutover:** identify any legacy product that still needs the static-key portal, public Brand session, memory, Vapi, or attorney endpoints; otherwise disable and revoke them before v1 exposure.
13. **Internal authentication:** ADR `07` must define service identities, ticket keys/JWKS rotation, audience/scopes, replay protection, and reverse-proxy boundaries before implementation.

## 9. Recommended implementation order for the backend schema pass

1. Identity/membership/invitation and policy boundaries.
2. Brand ownership migration + chosen lifecycle aggregate + customer-section snapshot (and template versions only if that scope is accepted).
3. Conversation/turn/ordered-event metadata and short-lived ticket contract. Session-artifact metadata and asynchronous normalized snapshot generation are **(deferred for MVP)**.
4. Type-specific structured-response and document-resource endpoints, including their conversation/session/tool-call correlation contract.
5. Resource/evidence/claim/action ledgers and internal projection/action endpoints.
6. Workflow/outbox/activation/approval records and Restate kickoff/cancellation.
7. Langfuse trace correlation on activation records.
8. Admin progress/history/knowledge views.
9. Review messaging, follow-ups, and immutable exports.
10. Voice-session resources and standalone Vapi harness integration after the focused voice implementation design.
11. Final-document delivery only after its v1 scope contradiction is resolved.
