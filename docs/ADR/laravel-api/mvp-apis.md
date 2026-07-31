# MVP APIs, Flows, and Database Design

**Status:** Approved MVP planning baseline. Paths are concrete planning names, but exact payloads, response schemas, status codes, pagination envelopes, SQL types, and provider-specific Vapi request bodies remain implementation contracts.

## 1. Scope

This document defines the dependency-closed MVP surface for:

- greenfield Laravel identity, customer, invitation, and authorization;
- autonomous customer preparation through Restate and bounded Node/Pi activations;
- staff preparation approval and customer invitation;
- independent section conversations using Pi text SSE;
- structured-form and document widgets;
- browser-based Vapi voice using the standalone Node voice harness;
- ordered SQL conversation persistence and shared confirmed customer knowledge;
- Langfuse activation correlation;
- staff inspection, section reopening, immutable attorney export, and lifecycle completion.

Review threads, in-platform follow-up messaging, template-authoring interfaces, generalized workflow consoles, and final-document delivery are not MVP scope. See [`post-mvp-proposed-endpoints.md`](post-mvp-proposed-endpoints.md).

## 2. Server ownership and endpoint namespaces

The path alone is not a trust boundary; deployment routing must bind each namespace to the correct server and caller.

| Logical origin | Server/owner | Reachability | Accepted callers | Endpoint families |
|---|---|---|---|---|
| Product API, e.g. `api.<product-domain>` | **Laravel** | Public HTTPS through the application reverse proxy | Customer/admin browser with Laravel auth; Node with service auth only on `/internal` | `/api/v1/...`, `/api/v1/admin/...`, `/internal/v1/...`, `/.well-known/jwks.json`, `/health` |
| Agent API, e.g. `agents.<product-domain>` | **Node voice/Pi service** | Mixed routing: the Pi stream is browser-reachable; bootstrap is Laravel-only; Vapi routes accept provider traffic only | Browser with a short-lived Laravel ticket, Laravel service identity, Vapi signatures, or Restate ingress according to route | `/agent/v1/interactive/...`, `/agent/v1/voice/...`, `/restate/*`, `/health` |
| Vapi provider APIs and WebRTC | **Vapi** | External provider infrastructure | Browser Vapi Web SDK and Foundry's Node voice harness | Vapi-owned SDK/API paths; no Foundry route lives on Vapi |
| Durable workflow ingress | **Restate** | Private infrastructure ingress | Laravel workflow dispatcher and registered Node handlers | Restate-owned invocation API; invokes Node `/restate/*` handlers |
| Observability API/UI | **Langfuse** | Private ingestion; separately authenticated admin UI | Node SDK for ingestion; admins for UI | Langfuse-owned APIs; no Foundry telemetry endpoint |

### Vapi placement clarification

Vapi does not host any endpoint listed under `/api`, `/internal`, or `/agent`.

```text
Browser ──Vapi Web SDK/WebRTC──> Vapi provider
Vapi ──signed tool/callback HTTP──> Node voice harness
Node voice harness ──service-authenticated events/actions──> Laravel
Laravel ──application SQL──> database
```

The Node voice harness owns provider-specific verification, payload translation, widget-tool handling, and Vapi configuration. Laravel sees normalized voice/application events and remains the business source of truth.

## 3. Customer and shared Laravel endpoints

All endpoints in this section live on **Laravel** under the product API origin. Resource reads may authorize either a customer member or an admin, avoiding duplicate admin read routes.

Every retryable browser/admin mutation—including customer creation, preparation commands, turn creation/cancellation, response/document submission, voice creation/cancellation, onboarding submission, section reopening, export creation, and completion—requires an `Idempotency-Key`. Laravel claims it in `command_receipts` with the authenticated actor/tenant, command scope, and request hash before executing the transaction. Authentication attempts and ordinary GET requests are excluded.

### 3.1 Authentication and invitation

| Server | Endpoint | Caller/auth policy | What it does | MVP rationale |
|---|---|---|---|---|
| Laravel | `POST /api/v1/auth/login` | Anonymous, rate-limited | Authenticates a returning customer or staff user and creates the normal Laravel session/token. | Required for both portals. The greenfield design uses one identity model with role and membership policies. |
| Laravel | `POST /api/v1/auth/logout` | Authenticated user | Revokes the current session/token. | Required security lifecycle. |
| Laravel | `GET /api/v1/auth/me` | Authenticated user | Returns the current user, global role, customer memberships, and permitted application area. | Gives the frontend one authoritative auth bootstrap endpoint. |
| Laravel | `POST /api/v1/auth/password/forgot` | Anonymous, rate-limited | Starts Laravel's standard password-reset process using a non-enumerating response. | Basic production recovery, mostly supplied by Laravel facilities. |
| Laravel | `POST /api/v1/auth/password/reset` | Anonymous with valid reset token | Validates the reset token and changes the password. | Completes account recovery. |
| Laravel | `GET /api/v1/invitations/{token}` | Anonymous with invitation token, rate-limited | Validates an invitation and returns only safe customer/invite context. | Lets the acceptance screen identify the company before password creation. |
| Laravel | `POST /api/v1/invitations/{token}/accept` | Anonymous with valid unused invitation token | Sets the initial password, activates membership, consumes the invitation, records an audit event, and starts a session. | Completes invitation-only onboarding without public registration. |

### 3.2 Workspace and conversations

| Server | Endpoint | Caller/auth policy | What it does | MVP rationale |
|---|---|---|---|---|
| Laravel | `GET /api/v1/workspace` | Active customer member | Returns the customer, lifecycle stage, preparation state, progress projection, and ordered section list. | Replaces separate workspace, lifecycle-detail, progress, and section-list endpoints. |
| Laravel | `GET /api/v1/sections/{section}` | Active member of the owning customer | Returns section instructions/configuration, questions, status, conversation ID, and current/recent voice-session reference. | One request loads the section page. |
| Laravel | `GET /api/v1/conversations/{conversation}/history` | Owning customer member or authorized staff | Returns a normalized paginated view of finalized ordered SQL events, including messages, widget tool calls/results, voice events, and authoritative widget submissions. | Required for reload, admin inspection, and Pi/Vapi context reconstruction. |
| Laravel | `POST /api/v1/conversations/{conversation}/turns` | Active owning customer member | Atomically persists the initiating user/application event, creates a pending turn, and returns a short-lived Node stream ticket. It may carry `retry_of_turn_id`. | Central entry point for new Pi turns, widget continuations, and retries. |
| Laravel | `GET /api/v1/turns/{turn}` | Initiating/owning customer member or authorized staff | Returns pending, streaming, completed, interrupted, failed, or cancelled state and the last committed event sequence. | Reconciles the UI after reload or stream failure. |
| Laravel | `POST /api/v1/turns/{turn}/cancel` | Initiating/owning customer member or authorized staff | Records authoritative turn cancellation while the browser aborts the SSE request. | Keeps Laravel and Node cancellation state aligned. |
| Laravel | `POST /api/v1/onboarding/submit-for-review` | Active customer member with submission capability | Verifies required sections/responses, creates an immutable submission manifest/version, and advances the customer to internal review. | Explicit customer confirmation before staff export the collected information. |

There is no public section-completion endpoint. The agent may complete a section through the internal action boundary, and final submission performs authoritative completeness validation.

### 3.3 Form and document widget submissions

| Server | Endpoint | Caller/auth policy | What it does | MVP rationale |
|---|---|---|---|---|
| Laravel | `POST /api/v1/sections/{section}/responses` | Active owning customer member | Commits a validated structured form/question submission and updates confirmed shared customer knowledge. It accepts conversation, agent-session, tool-call, optional voice-session, and idempotency correlation. For Vapi-originated submissions, the same transaction appends the authoritative application event before returning. | Authoritative structured-form endpoint shared by Pi and Vapi modes without losing the submitted result from ordered history. |
| Laravel | `POST /api/v1/sections/{section}/documents` | Active owning customer member | Accepts multipart files plus conversation/session/tool-call and optional voice-session correlation, validates count/type/size, stores and associates them with the section requirement, and returns the authoritative resource result. For Vapi-originated submissions, the same transaction appends the authoritative application event before returning. | Combines upload creation, upload completion, and document-response association while preserving Vapi ordered history. |
| Laravel | `GET /api/v1/documents/{document}` | Owning customer member or authorized staff | Returns safe metadata, upload/processing state, and an authorized short-lived download URL when permitted. | Supports upload progress, reload, customer review, and admin inspection without a second download endpoint. |

For MVP, Laravel may proxy multipart bytes to object storage. Presigned direct upload, explicit upload-finalization, deletion/version retirement, and manual processing retry are deferred.

### 3.4 Vapi voice sessions

| Server | Endpoint | Caller/auth policy | What it does | MVP rationale |
|---|---|---|---|---|
| Laravel | `POST /api/v1/sections/{section}/voice-sessions` | Active owning customer member | Authorizes and creates a voice session, sends an authorized normalized section projection to the Node bootstrap endpoint, and returns restricted Vapi Web SDK setup. | Combines voice-session creation and browser-access issuance. |
| Laravel | `GET /api/v1/voice-sessions/{session}` | Owning customer member or authorized staff | Returns lifecycle state, transcript availability, extraction state, duration, normalized conversation coverage, and safe failure information. | Supports reload, admin inspection, and stable switching back to Pi. |
| Laravel | `POST /api/v1/voice-sessions/{session}/cancel` | Active owning customer member or authorized staff | Atomically records terminal cancellation and enqueues an idempotent voice-termination command for Node. Late provider events cannot reopen it. | Laravel remains authoritative for cancellation even though Vapi owns audio transport. |

`GET /api/v1/sections/{section}` supplies active/recent voice-session references, so the MVP does not need a separate voice-session list endpoint.

## 4. Admin Laravel endpoints

All endpoints in this section live on **Laravel** and require an explicit internal staff role/policy.

| Server | Endpoint | Caller/auth policy | What it does | MVP rationale |
|---|---|---|---|---|
| Laravel | `GET /api/v1/admin/customers` | Authorized staff | Lists/searches customers with lifecycle stage, preparation status, completion projection, current section, and last activity. | Minimum admin landing page. |
| Laravel | `POST /api/v1/admin/customers` | Authorized onboarding staff | Atomically creates the customer, initial invitation/membership intent, preparation workflow, and workflow-start outbox entry. | One command starts the complete onboarding process. |
| Laravel | `GET /api/v1/admin/customers/{customer}` | Authorized staff | Returns identity, preparation output, sections, responses, documents, voice references, conversation references, submission versions, exports, and warnings. | Aggregates the operational view instead of exposing many narrow admin resources. |
| Laravel | `POST /api/v1/admin/customers/{customer}/preparation/approve` | Authorized reviewer | Verifies preparation output, freezes the generated section/question snapshot, advances lifecycle, and dispatches the pending invitation. | Required human gate before customer access. |
| Laravel | `POST /api/v1/admin/customers/{customer}/preparation/cancel` | Authorized operator | Records cancellation and writes the Restate signal/outbox command. | Required control for expensive autonomous work. |
| Laravel | `POST /api/v1/admin/customers/{customer}/preparation/retry` | Authorized operator | Starts a replacement attempt from current durable state without repeating completed actions. | Required preparation recovery path. |
| Laravel | `POST /api/v1/admin/sections/{section}/reopen` | Authorized reviewer | Reopens a completed/submitted section with an audited reason and advances the customer back to correction state when necessary. | Supports attorney-requested corrections without building review messaging. |
| Laravel | `POST /api/v1/admin/customers/{customer}/exports` | Authorized reviewer | Creates an immutable asynchronous attorney-export artifact from a selected submission version. | Core output of the MVP. |
| Laravel | `GET /api/v1/admin/exports/{export}` | Authorized staff | Returns generation status, source submission/version, failure state, and a short-lived download URL when ready. | Combines export status and download capabilities. |
| Laravel | `POST /api/v1/admin/customers/{customer}/complete` | Authorized reviewer | Records lifecycle completion after external attorney/final-document work, with actor, timestamp, and optional redacted reference/note. | Closes the MVP lifecycle without in-platform final-document delivery. |

Admins use shared policy-protected reads instead of duplicate routes:

- `GET /api/v1/conversations/{conversation}/history`
- `GET /api/v1/documents/{document}`
- `GET /api/v1/voice-sessions/{session}`

## 5. Internal Node to Laravel endpoints

All endpoints in this section live on **Laravel**. They are reachable only from Node over the private service network with scoped service identity, audience checks, replay protection, request correlation, and rate limits.

| Server | Endpoint | Caller/auth policy | What it does | MVP rationale |
|---|---|---|---|---|
| Laravel | `POST /internal/v1/interactive-turns/{turn}/claim` | Node Pi harness with interactive scope | Reauthorizes and atomically claims the pending turn, registers the Node-generated activation attempt and immutable Langfuse trace correlation, and returns input, conversation context, shared knowledge, permissions, budgets, versions, and cancellation state. | Combines the previous projection and started/activation calls into one atomic operation. |
| Laravel | `POST /internal/v1/interactive-turns/{turn}/outcome` | Node Pi harness owning the activation | For a completed turn, atomically appends stable ordered finalized events and advances the turn/conversation; for interruption/cancellation, records terminal attempt state without accepting partial assistant content. | Combines checkpoint and interruption capabilities while preserving transactional rules by outcome type. |
| Laravel | `POST /internal/v1/workflows/{workflow}/activations` | Node Restate handler with autonomous scope | Registers/claims one bounded autonomous attempt and returns preparation tasks, resources, evidence/claims, prior attempts, permissions, limits, versions, and cancellation state. | Combines autonomous projection loading and activation registration. |
| Laravel | `POST /internal/v1/activations/{activation}/outcome` | Node harness owning the activation | Records completed, failed, blocked, or waiting activation state and its checkpoint summary. | Laravel projects product truth while Restate retains the execution cursor. |
| Laravel | `GET /internal/v1/activations/{activation}/control` | Node harness owning the activation | Returns current cancellation, remaining budgets, permitted actions, and projection version. | Uses the authoritative activation identity for checks before provider requests and effects. |
| Laravel | `POST /internal/v1/agent-actions` | Node harness with typed action scope | Executes an allowlisted typed business action using an idempotency scope/key and action ledger. A repeated request returns or reconciles the canonical result. | One business-action boundary for interactive and autonomous agents; no generic controller execution. |
| Laravel | `POST /internal/v1/voice-sessions/{session}/events` | Node voice harness with voice scope | Accepts normalized versioned voice lifecycle, transcript, assistant-message, and widget-tool events from the Node voice harness. It deduplicates and applies monotonic transitions. | Vapi and Node never touch SQL, and widget events are committed before browser delivery. |

Examples of typed actions accepted by `POST /internal/v1/agent-actions` include recording preparation resources/evidence/claims, selecting reference FDDs, generating section/question snapshots, changing section progress, starting expensive child workflows, and recording deterministic processing outcomes.

## 6. Node and infrastructure endpoints

| Server | Endpoint | Caller | What it does | MVP rationale |
|---|---|---|---|---|
| Laravel | `GET /.well-known/jwks.json` | Node | Publishes public verification keys for short-lived interactive-turn tickets. | Node verifies tickets without Laravel's private signing key. |
| Node | `POST /agent/v1/interactive/turns/{turn}/stream` | Browser with Laravel ticket | Verifies the ticket, claims the turn through Laravel, runs one request-scoped Pi activation, streams SSE, performs authorized actions, and commits the outcome. | Core text-chat transport. |
| Node | `POST /agent/v1/voice/sessions/{session}/bootstrap` | Laravel service identity only | Converts Laravel's authorized normalized section projection into Vapi assistant overrides/configuration and returns browser-safe setup. | Keeps provider configuration and context adaptation in the standalone voice harness. |
| Node | `POST /agent/v1/voice/tool-calls` | Vapi tool execution infrastructure after the model selects a tool, routed through `tool.server.url` with a configured credential | Handles synchronous Vapi tool calls, validates widget JSON, commits the normalized event through Laravel, and then returns the model-facing result. | Required persist-before-delivery behavior for voice widgets; this is the model-selected path. |
| Node | `POST /agent/v1/voice/callbacks` | Vapi infrastructure automatically through `assistant.server.url`; **required HMAC Custom Credential** | Verifies the HMAC against the raw request body plus configured timestamp/replay controls, accepts only allowlisted `assistant.serverMessages` (`end-of-call-report` required; `status-update` optional), normalizes the provider event, and forwards it to Laravel. | This is a provider webhook, never an agent tool call. It gives Laravel a trusted terminal call state and final transcript while keeping Vapi payloads outside Laravel. |
| Node | `POST /agent/v1/voice/sessions/{session}/terminate` | Laravel service identity only | Idempotently ends the matching active Vapi transport through the provider API and reports the requested outcome through Laravel's normalized voice-event endpoint. | Delivers authoritative Laravel cancellation without giving Laravel provider-specific Vapi logic. |
| Node | `/restate/*` | Restate ingress only | Registered preparation/child-workflow handlers that invoke bounded Pi activations. Exact paths come from the Restate service definition. | Required autonomous durability boundary. |
| Laravel and Node | `GET /health` | Deployment infrastructure | Reports liveness/readiness without tenant data or secrets. | Required orchestration support. Restate and Langfuse use their own health mechanisms. |

Node exports observability directly to Langfuse through its SDK/API. Foundry does not add a telemetry proxy endpoint.

Vapi configuration must deliberately separate the two Node routes: `assistant.server.url` points to `/agent/v1/voice/callbacks`, while each widget tool's `tool.server.url` points to `/agent/v1/voice/tool-calls`. The callback server uses a Vapi [HMAC Custom Credential](https://docs.vapi.ai/server-url/server-authentication); Node verifies the raw-body signature and timestamp before parsing or forwarding the event. See Vapi's [Server URL routing](https://docs.vapi.ai/server-url/setting-server-urls) and [server events](https://docs.vapi.ai/server-url/events).

## 7. Complete MVP endpoint flows

### 7.1 Admin creates and prepares a customer

```text
Admin → Laravel
POST /api/v1/admin/customers
  → create customer
  → create pending invitation/membership intent
  → create preparation workflow/tasks
  → write workflow-start outbox entry

Laravel outbox dispatcher → Restate
  → start workflow using workflow ID as the idempotent invocation key

Restate → Node /restate/* handler

Node → Laravel
POST /internal/v1/workflows/{workflow}/activations
  → register activation + immutable Langfuse trace correlation
  → receive current preparation projection

Node → Laravel
POST /internal/v1/agent-actions
  → capture website/public resources
  → classify industry
  → reuse/find reference FDDs
  → record evidence and claims
  → generate customer section/question snapshots

Node → Laravel
POST /internal/v1/activations/{activation}/outcome

Admin → Laravel
GET /api/v1/admin/customers/{customer}
  → inspect preparation state and output
```

### 7.2 Admin approves preparation and sends the invitation

```text
Admin → Laravel
GET  /api/v1/admin/customers/{customer}
POST /api/v1/admin/customers/{customer}/preparation/approve
  → validate required output
  → freeze customer-owned section/question snapshot
  → advance lifecycle
  → dispatch pending invitation through the outbox
```

Failure controls:

```text
POST /api/v1/admin/customers/{customer}/preparation/retry
POST /api/v1/admin/customers/{customer}/preparation/cancel

Cancellation:
Laravel → Restate signal → Node abort
Node → GET /internal/v1/activations/{activation}/control
Laravel rejects subsequent effects at POST /internal/v1/agent-actions
```

### 7.3 Invitation and first customer access

```text
Customer → Laravel
GET /api/v1/invitations/{token}
  → render safe company/invitation context

POST /api/v1/invitations/{token}/accept
  → set password
  → activate membership
  → consume invitation
  → start session

GET /api/v1/auth/me
GET /api/v1/workspace
```

Returning users call `POST /api/v1/auth/login`.

### 7.4 Open or resume a section

```text
Browser → Laravel
GET /api/v1/workspace
  → render progress and ordered sections

GET /api/v1/sections/{section}
  → load instructions/questions
  → receive conversation ID and voice-session reference

GET /api/v1/conversations/{conversation}/history
  → render finalized Pi, Vapi, and widget events
  → resume from the last committed sequence
```

### 7.5 Normal Pi text turn

```text
Browser → Laravel
POST /api/v1/conversations/{conversation}/turns
  → persist initiating user event
  → create pending turn
  → return turn ID + short-lived ticket

Browser → Node
POST /agent/v1/interactive/turns/{turn}/stream
Authorization: Bearer <ticket>

Node → Laravel
POST /internal/v1/interactive-turns/{turn}/claim
  → reauthorize and claim turn
  → register activation/Langfuse correlation
  → return conversation projection

Node
  → run Pi
  → stream SSE text
  → call POST /internal/v1/agent-actions when needed

Node → Laravel
POST /internal/v1/interactive-turns/{turn}/outcome
  → append finalized events
  → complete turn
```

If the stream fails, the browser discards partial assistant text:

```text
GET  /api/v1/turns/{turn}
POST /api/v1/conversations/{conversation}/turns
     { retry_of_turn_id: <turn> }
```

### 7.6 Structured form widget in Pi

```text
Pi selects a registered form widget tool
  → Node validates widget JSON
  → Node calls POST /internal/v1/interactive-turns/{turn}/outcome
  → Laravel commits the assistant tool call and validated tool result
  → only after commit, Node emits widget JSON over SSE
  → turn ends

Customer confirms form

Browser → Laravel
POST /api/v1/sections/{section}/responses
  → validate values
  → commit immutable response submission
  → update confirmed shared claims
  → return canonical domain result

Browser → Laravel
POST /api/v1/conversations/{conversation}/turns
  → persist Laravel's result as the next initiating application event
  → return next Pi ticket
```

Laravel does not create a widget resource or store the unconfirmed draft.

### 7.7 Document widget in Pi

```text
Pi emits a persisted document widget
  → frontend renders it

Browser → Laravel
POST /api/v1/sections/{section}/documents
  → validate multipart files
  → store object/resource metadata
  → associate resources with the section requirement
  → return authoritative document result

Browser → Laravel
POST /api/v1/conversations/{conversation}/turns
  → continue Pi with the authoritative result
```

If deterministic or agentic processing continues asynchronously:

```text
GET /api/v1/documents/{document}
  → accepted | processing | ready | failed
```

Expensive classification/extraction may be started by an allowlisted action as a Restate child workflow; a normal SSE turn is not held open for it.

### 7.8 Start Vapi voice mode

```text
Browser → Laravel
POST /api/v1/sections/{section}/voice-sessions

Laravel
  → authorize customer and section
  → create voice-session + logical agent-session records
  → produce normalized section context through a fixed conversation sequence

Laravel → Node
POST /agent/v1/voice/sessions/{session}/bootstrap
  → authenticated with Laravel service identity
  → receives authorized normalized projection

Node voice harness
  → create Vapi assistant overrides/configuration
  → return browser-safe setup

Laravel → Browser
  → restricted Vapi Web SDK configuration

Browser ⇄ Vapi
  → Vapi-owned Web SDK/WebRTC transport
```

The browser never receives permanent Vapi provider secrets.

### 7.9 Widget generated in Vapi voice mode

```text
Vapi model requests a registered widget

Vapi → Node
POST /agent/v1/voice/tool-calls

Node
  → verify Vapi request
  → validate widget JSON

Node → Laravel
POST /internal/v1/voice-sessions/{session}/events
  → deduplicate event
  → append finalized normalized widget tool-call/result

After Laravel commit only:
Node → Vapi model-facing tool result
Vapi → Browser client tool-calls-result
Browser → render the same first-party widget used by Pi
```

Structured form completion:

```text
Browser → Laravel
POST /api/v1/sections/{section}/responses
  → commit response and confirmed claims
  → because voice_session_id is present, atomically allocate and append the
    authoritative application conversation event
  → return canonical result + committed event ID/sequence

Browser → Vapi Web SDK
vapi.send({ type: "add-message", authoritativeLaravelResult })
  → Vapi continues only after the Laravel event commit
```

Document completion uses `POST /api/v1/sections/{section}/documents`, which likewise commits the resource association and authoritative application event before returning, followed by the same Vapi SDK `add-message`. If Vapi later echoes that injected message in a callback, the Node/Laravel event identity and tool/submission correlation deduplicate it. The SDK operation is not a Foundry endpoint.

### 7.10 Vapi lifecycle, reload, and mode switching

This section contains several independent flows. They do not form one long HTTP request: provider callback ingestion ends after Laravel durably accepts the normalized event; extraction, cancellation delivery, reload recovery, and mode switching proceed through their own boundaries.

#### 7.10.1 Provider callback and final transcript ingestion

```text
Vapi infrastructure (not the voice model) → Node
POST /agent/v1/voice/callbacks
  → route configured as assistant.server.url
  → HMAC Custom Credential signs the raw request
  → serverMessages includes end-of-call-report
    (status-update is optional)

Node
  → verify HMAC over the raw body
  → verify timestamp is inside the replay window
  → reject an invalid/expired request before processing
  → allowlist the Vapi message type
  → map Vapi call ID to the Laravel voice-session ID
  → normalize the provider-specific payload

Node → Laravel
POST /internal/v1/voice-sessions/{session}/events
  → deduplicate provider event/payload hash
  → apply a monotonic lifecycle/transcript transition
  → append finalized normalized voice events
  → when a final transcript arrives, atomically create the
    voice-extraction workflow/tasks and its outbox entry

Node → Vapi
  → return success only after Laravel accepts or deduplicates the event
```

**Annotation — trigger:** Vapi's infrastructure invokes this route automatically because it is configured as the assistant Server URL. The model does not see or select this endpoint. Model-selected widget tools instead use `tool.server.url` and `/agent/v1/voice/tool-calls`.

**Annotation — minimum subscribed event:** `end-of-call-report` is required because it supplies the end reason and final artifact containing transcript/messages. `status-update` is optional if the product needs provider-confirmed in-progress/ended state before or in addition to the final report. Partial `transcript`, speech, and audio events are not subscribed for MVP.

**Annotation — authentication:** The callback must use a Vapi HMAC Custom Credential. Node verifies the signature against the unmodified raw request bytes and validates the signed timestamp/replay window before JSON normalization. A bearer token alone does not meet this callback requirement. Laravel additionally deduplicates the provider event so a valid repeated delivery cannot append the transcript twice.

**Annotation — durable result:** Laravel stores only the normalized terminal status and finalized conversation events/resource metadata. It does not store the raw provider webhook merely for observability. An invalid HMAC request never reaches Laravel.

#### 7.10.2 Optional structured extraction from free-form voice answers

```text
Laravel outbox → Restate → Node bounded extraction activation
POST /internal/v1/workflows/{workflow}/activations
  → load transcript resource and current section knowledge

Node → Laravel
POST /internal/v1/agent-actions
  → record extracted evidence and proposed claims
  → advance voice extraction state

Node → Laravel
POST /internal/v1/activations/{activation}/outcome

Browser → Laravel
GET /api/v1/voice-sessions/{session}
  → review machine-proposed values when extraction is ready

POST /api/v1/sections/{section}/responses
  → explicitly confirm corrected voice-originated values
  → persist authoritative response with voice_session_id correlation
```

**Annotation — purpose:** The final transcript is unstructured conversation history. Extraction is used only when free-form voice answers must be mapped into proposed structured fields/claims for section completeness, shared knowledge, or export.

**Annotation — what it does not process:** Values already committed through a confirmed form/document widget during the Vapi call are authoritative and are not extracted again. The transcript remains useful for history and Pi handoff even when no extraction is required.

**Annotation — authority:** Extracted values remain proposals. Only the customer's corrected/confirmed `POST /sections/{section}/responses` result becomes authoritative shared knowledge.

**Annotation — asynchronous boundary:** The callback does not wait for an LLM extraction. Its Laravel transaction creates the workflow/outbox entry and returns; Restate executes and retries extraction separately. If extraction terminally fails, the user may start a new voice session or continue in Pi text mode. A manual processing-retry console is post-MVP.

#### 7.10.3 Authoritative cancellation and provider termination

```text
Browser/Admin → Laravel
POST /api/v1/voice-sessions/{session}/cancel
  → transactionally mark terminal cancellation
  → write a voice-terminate outbox entry

Laravel dispatcher → Node
POST /agent/v1/voice/sessions/{session}/terminate

Node → Vapi provider API
  → end matching transport idempotently

Node → Laravel
POST /internal/v1/voice-sessions/{session}/events
  → record normalized termination outcome without reopening the session
```

**Annotation — purpose:** Laravel records cancellation before attempting the provider side effect, so a browser crash or network error cannot leave product state dependent on whether the browser successfully called the Vapi SDK.

**Annotation — normal end versus cancellation:** A user finishing a call or switching to Pi normally ends it through the Vapi SDK and produces a completed final report. `/cancel` is for an authoritative abort and produces terminal `cancelled` state.

**Annotation — late callbacks:** A later HMAC-valid Vapi `status-update` or `end-of-call-report` may be retained/deduplicated as a receipt, but monotonic transition rules prevent it from changing `cancelled` back to `active` or `completed`.

#### 7.10.4 Browser reload recovery

```text
Browser → Laravel
GET /api/v1/sections/{section}
  → recover conversation ID and active/recent voice-session reference

GET /api/v1/voice-sessions/{session}
  → recover call, transcript, and extraction states

GET /api/v1/conversations/{conversation}/history
  → recover finalized Pi, Vapi, and widget events
```

**Annotation — what recovery means:** These endpoints rebuild durable application UI state after JavaScript memory is lost. They do not reconnect the browser to an existing Vapi WebRTC transport.

**Annotation — interrupted transport:** If reload/disconnection loses an active browser call, the provider's terminal callback should close the session. The frontend waits for terminal state or requests cancellation before creating another Pi turn or Vapi session; it never starts both modes concurrently.

#### 7.10.5 Vapi to Pi mode switch

```text
Browser → Vapi Web SDK
  → normally end the Vapi call

Vapi infrastructure → Node callback → Laravel
  → commit terminal status and final normalized transcript

Browser → Laravel
GET /api/v1/voice-sessions/{session}
  → wait until terminal transcript state is committed

POST /api/v1/conversations/{conversation}/turns
  → create the next Pi turn
  → Pi projection includes normalized voice history
```

**Annotation — stable boundary:** The frontend starts Pi only after the Vapi session is terminal and the final transcript sequence is committed. This enforces one active runtime mode per conversation.

**Annotation — transferred state:** Pi receives normalized SQL conversation history and confirmed customer knowledge. It does not receive Vapi's live model state, hidden reasoning, prompt cache, audio state, or unfinished tool calls.

**Annotation — extraction timing:** Pi may resume after the final transcript commit without waiting for optional structured extraction. Proposed extracted values are not authoritative until separately confirmed.

#### 7.10.6 Pi to Vapi mode switch

```text
Browser/Node
  → finish and commit the current Pi turn

Browser → Laravel
POST /api/v1/sections/{section}/voice-sessions
  → create the Vapi session from conversation history through the
    latest committed sequence
  → call Node bootstrap and return browser-safe Vapi setup

Browser → Vapi Web SDK
  → start the new voice call
```

**Annotation — stable boundary:** A Vapi session is created only after the current Pi turn completes. Laravel locks the conversation and changes the active runtime pointer from none to Vapi.

**Annotation — continuity model:** The Node bootstrap translates Laravel's normalized semantic context into Vapi configuration. This is context reconstruction, not transfer of the in-memory Pi agent.

### 7.11 Submission, external review, correction, export, and completion

```text
Customer → Laravel
POST /api/v1/onboarding/submit-for-review
  → validate required sections
  → create immutable submission manifest/version
  → advance lifecycle to internal review

Admin → Laravel
GET /api/v1/admin/customers/{customer}
GET /api/v1/conversations/{conversation}/history
GET /api/v1/documents/{document}
GET /api/v1/voice-sessions/{session}

POST /api/v1/admin/customers/{customer}/exports
  → create queued export bound to one immutable onboarding submission
  → write export-generate outbox entry in the same transaction

Laravel export worker
  → claim outbox/export idempotently
  → load and validate the submission's tenant-scoped manifest
  → read the exact pinned response/claim/resource/conversation revisions
  → write a new immutable versioned object key
  → atomically set artifact key, checksum, size, and ready status once

Admin → Laravel
GET /api/v1/admin/exports/{export}
  → obtain short-lived download URL when ready

Admin sends the artifact to the attorney outside the platform
```

If the attorney requests clarification:

```text
Admin contacts customer outside the platform
POST /api/v1/admin/sections/{section}/reopen
Customer returns to the existing Pi/Vapi section conversation
Customer submits a new onboarding version
Admin creates a new immutable export
```

After external attorney/final-document work finishes:

```text
POST /api/v1/admin/customers/{customer}/complete
```

There is no review thread, unread cursor, follow-up request, attorney account, or message-attachment subsystem in the MVP.

## 8. Greenfield database design

### 8.1 Design rules

- Laravel alone reads and writes these tables.
- Public identifiers are opaque UUIDs or ULIDs; the exact SQL representation is selected during migrations.
- All timestamps are UTC. Mutable tables include `created_at`/`updated_at`; immutable event/ledger tables use an occurrence/finalization timestamp.
- Every tenant-owned table includes `customer_id` and `UNIQUE(customer_id, id)`. A tenant-owned child repeats `customer_id` and uses a composite foreign key such as `(customer_id, section_id) → customer_sections(customer_id, id)`. This rule applies recursively to sections, questions, responses, resources, claims, conversations, turns/events/sessions, workflows/tasks/activations/actions, submissions, and exports. Global `users`, `industries`, and `reference_fdds` are exceptions.
- Tenant-owned hot-path indexes begin with `customer_id` or with an already tenant-scoped parent ID. Authorization policy remains mandatory even with composite tenant foreign keys.
- JSON is used for versioned structured values, manifests, schemas, and bounded metadata—not as a replacement for lifecycle, ownership, sequence, or idempotency columns. Before committing a manifest, Laravel resolves every referenced row through the same `customer_id` and pins immutable versions/checksums.
- Status columns use database checks/enums where supported and application transition guards in every case.
- Every retryable browser/admin command has a stable actor/tenant/command-scoped idempotency key in `command_receipts`; `tenant_scope` is explicit (`customer:<id>` or a named global creation scope), never implicit inside an arbitrary string. Domain tables retain narrower unique constraints where they are part of business identity. Internal actions use customer-scoped `action_ledger` keys.
- Ordered events allocate sequence numbers while locking or compare-and-swapping the parent conversation row.
- Pi turn creation and voice-session creation lock the conversation row and require both active pointers to be empty. They set exactly one active pointer/mode; terminal outcome handling clears only the matching pointer using the expected conversation version.
- Raw invitation/reset tokens, permanent provider secrets, raw Vapi webhook payloads, hidden reasoning, and token deltas are never stored in these domain tables.
- Accepted resource object keys are immutable and versioned; their size/checksum/version become write-once. Submission manifests pin those values rather than only a mutable resource ID. Export artifact locator/checksum/size fields become write-once when the export reaches `ready`.
- Object storage keys are never accepted from an untrusted caller and are never exposed directly. SQL stores the authoritative locator, checksum, version, and metadata.
- Foreign-key deletion defaults to restrict for immutable history. Customer deletion, if added later, is an explicit retention workflow rather than cascading through audit/evidence/export history.

### 8.2 Identity and customer lifecycle

| Table | Purpose and important columns | Required keys and indexes |
|---|---|---|
| `users` | One greenfield identity model for staff and customers: `id`, normalized `email`, password hash, display name, global role (`staff` or `customer`), active state, last-login time. | `UNIQUE(normalized_email)`; index `(global_role, active)` for staff policy/admin lookup. Laravel framework tables handle sessions and password-reset tokens. |
| `customers` | Company and one MVP onboarding lifecycle: `id`, legal/display name, normalized search name, website/normalized host, classified industry, lifecycle status, preparation status, preparation approval actor/time, progress counts, last activity, submitted/completed timestamps, optimistic `version`. | Index `(lifecycle_status, last_activity_at)` for admin list; index `(preparation_status, updated_at)`; index `(normalized_search_name)` for prefix search; optional engine-specific full-text/trigram search later; optional unique normalized customer slug if exposed. |
| `customer_memberships` | Tenant access: `id`, `customer_id`, `user_id`, role, status, invited/joined/suspended/revoked timestamps and actors. | `UNIQUE(customer_id, user_id)`; index `(user_id, status)` for auth bootstrap; index `(customer_id, status, role)` for policy checks. |
| `customer_invitations` | Pending customer access: `id`, `customer_id`, normalized email, intended role, token hash, status, inviter, prepared/sent/expires/accepted/revoked timestamps, send count/error. | `UNIQUE(token_hash)`; index `(customer_id, status)`; index `(normalized_email, status)`; index `(status, expires_at)` for expiry cleanup. |
| `command_receipts` | Durable idempotency for retryable browser/admin commands: `id`, optional `customer_id`, explicit `tenant_scope`, actor type/id, command scope, idempotency key, request hash, state (`claimed`, `completed`, `failed`), canonical result type/id or bounded replay response, status code, expiry, timestamps. `tenant_scope` is `customer:<id>` or a named global creation scope. Never cache secrets or large response bodies. | `UNIQUE(actor_type, actor_id, tenant_scope, command_scope, idempotency_key)`; index `(customer_id, created_at DESC)`; index `(state, updated_at)` for abandoned-claim reconciliation; index `(expires_at)` for safe cleanup. |
| `audit_events` | Immutable significant actions: `id`, `customer_id`, actor type/id, action, subject type/id, reason, bounded redacted metadata, request/correlation ID, `occurred_at`. | Index `(customer_id, occurred_at DESC)`; index `(subject_type, subject_id, occurred_at)`; index `(actor_type, actor_id, occurred_at)`. |

Suggested customer lifecycle values:

```text
preparing
awaiting_preparation_approval
invited
in_progress
submitted
correction_requested
completed
cancelled
```

### 8.3 Sections, questions, responses, and immutable submissions

| Table | Purpose and important columns | Required keys and indexes |
|---|---|---|
| `customer_sections` | Approved customer-owned snapshot: `id`, `customer_id`, deliverable kind (`fdd`/`ops_manual`), stable key, position, title, instructions, versioned configuration JSON, required flag, status/waiting reason, snapshot version, frozen time, completed/reopened/last-activity timestamps, optimistic `version`. | `UNIQUE(customer_id, stable_key)`; `UNIQUE(customer_id, position)` if one global order is used; index `(customer_id, status, position)`; index `(customer_id, deliverable_kind, position)`. |
| `section_questions` | Generated/reused question snapshot: `id`, `customer_id`, `section_id`, stable key, position, wording, answer shape/config JSON, preferred input mode, required flag, status, generation workflow/prompt version. | `UNIQUE(section_id, stable_key)`; `UNIQUE(section_id, position)`; index `(customer_id, status)`; index `(section_id, required, status)`. |
| `section_response_submissions` | Immutable authoritative form/question commands: `id`, `customer_id`, `section_id`, optional `question_id`, submitting user, modality (`pi`, `vapi`, `admin`), structured payload JSON, schema version, `conversation_id`, `agent_session_id`, `tool_call_id`, optional `voice_session_id`, idempotency key, `submitted_at`. | `UNIQUE(customer_id, idempotency_key)`; index `(section_id, submitted_at DESC)`; index `(question_id, submitted_at DESC)`; index `(conversation_id, tool_call_id)`; index `(voice_session_id, submitted_at)`. |
| `onboarding_submissions` | Immutable customer confirmation boundary: `id`, `customer_id`, monotonic version, status, submitter/time, manifest JSON containing exact section response IDs, claim IDs/versions, voice-session IDs/terminal versions, per-conversation through-sequences, and resource object keys/versions/checksums; manifest checksum; superseded-by link if corrected. Every reference is tenant-validated before commit. | `UNIQUE(customer_id, version)`; `UNIQUE(manifest_checksum)` if checksums are globally stable; index `(customer_id, submitted_at DESC)`; index `(customer_id, status)`. |

A section response is immutable. Corrections create another submission and new claim versions; they do not overwrite the historical response used by an earlier onboarding submission/export.

### 8.4 Reference research, resources, evidence, and shared knowledge

| Table | Purpose and important columns | Required keys and indexes |
|---|---|---|
| `industries` | Managed classification used by preparation: `id`, stable key, name, status, bounded classification metadata. Initial rows may be seeded rather than admin-authored. | `UNIQUE(stable_key)`; `UNIQUE(name)` if names are canonical; index `(status, name)`. |
| `reference_fdds` | Reusable global FDD library: `id`, `industry_id`, company, canonical source URL, jurisdiction/effective date, retrieval date, object key, checksum/content hash, suitability/status, processing state, last verified time. | `UNIQUE(canonical_source_url)`; `UNIQUE(content_hash)` when available; index `(industry_id, suitability_status, last_verified_at)`; index `(processing_state, updated_at)`. |
| `preparation_reference_selections` | Exact references used for one customer preparation: `id`, `customer_id`, `workflow_id`, `reference_fdd_id`, purpose, pinned checksum/version, suitability rationale, reused/new origin, selecting activation/reviewer, timestamp. | `UNIQUE(workflow_id, reference_fdd_id, purpose)`; index `(customer_id, created_at)`; index `(reference_fdd_id, created_at)` for lineage. |
| `resources` | Customer-owned file/source metadata: `id`, `customer_id`, kind (`document`, `transcript`, `website`, `registry`, etc.), source kind/URL, immutable versioned object key/version, original name, MIME, write-once size/checksum after acceptance, security/processing state, provenance JSON, creating user/activation, timestamps. A `{document}` endpoint ID addresses a resource constrained to document kind. | `UNIQUE(object_key, object_version)`; index `(customer_id, kind, created_at DESC)`; index `(customer_id, processing_state, updated_at)`; index `(customer_id, checksum)` for duplicate detection; canonical source URL index where present. |
| `section_resources` | Association of accepted resources with a section/question requirement: `id`, `customer_id`, `section_id`, optional `question_id`, `resource_id`, `conversation_id`, `agent_session_id`, `tool_call_id`, optional `voice_session_id`, idempotency key, accepted time. | `UNIQUE(customer_id, idempotency_key)`; `UNIQUE(section_id, resource_id, question_id)` with an implementation-safe null strategy; index `(resource_id, section_id)`; index `(section_id, accepted_at)`; index `(voice_session_id, accepted_at)`. |
| `evidence_records` | Provenance-bearing normalized observations: `id`, `customer_id`, `resource_id`, optional locator/page/JSON pointer, normalized observation JSON/text, extraction method/version, confidence, collecting activation/user, `created_at`. | Index `(customer_id, created_at)`; index `(resource_id, created_at)`; index `(customer_id, confidence)` when confidence filtering is needed. |
| `claims` | Versioned shared customer knowledge: `id`, `customer_id`, semantic key/type, structured value JSON, status (`proposed`, `confirmed`, `rejected`, `superseded`), confidence, source section/question/response/resource, version, optional supersedes claim, confirmer/time, creating activation/user. | `UNIQUE(customer_id, semantic_key, version)`; index `(customer_id, status, semantic_key)` for context projection; index `(customer_id, semantic_key, version DESC)`; index `(source_section_id, status)`; index `(supersedes_claim_id)`. |
| `claim_evidence` | Tenant-scoped support/contradiction links: `id`, `customer_id`, `claim_id`, `evidence_id`, relation, relevance/weight, creator/time. Both parent references use composite tenant foreign keys. | `UNIQUE(customer_id, id)`; `UNIQUE(customer_id, claim_id, evidence_id, relation)`; index `(customer_id, evidence_id, relation)`; index `(customer_id, claim_id, relation)`. |

The MVP stores provenance and claim versions but does not expose a generalized knowledge-curation UI. Laravel builds a bounded confirmed-knowledge projection from indexed claims for each agent activation.

### 8.5 Conversations, turns, events, Pi/Vapi sessions

| Table | Purpose and important columns | Required keys and indexes |
|---|---|---|
| `conversations` | One main conversation per section: `id`, `customer_id`, `section_id`, status, active runtime mode, nullable `active_turn_id`, nullable `active_voice_session_id`, last event sequence, context/projection version, last activity, optimistic `version`. A transaction locks this row before starting either mode, requires both pointers empty, and sets exactly one pointer; terminal handling clears only the matching pointer with expected-version/CAS semantics. | `UNIQUE(section_id)`; index `(customer_id, last_activity_at DESC)`; index `(customer_id, status)`; index `(section_id, version)` for CAS operations; index `(customer_id, active_runtime_mode)` for active-session inspection. |
| `conversation_turns` | Pi request/control boundary: `id`, `customer_id`, `conversation_id`, turn number, kind (`text`, `domain_result`, `retry`), initiating user, idempotency key, ticket JTI/version/expiry/revocation, status, attempt count, original/retry link, first/last committed sequence, started/completed/interrupted timestamps, failure class. | `UNIQUE(conversation_id, turn_number)`; `UNIQUE(conversation_id, idempotency_key)`; `UNIQUE(ticket_jti)`; index `(conversation_id, status, created_at)`; index `(customer_id, status, updated_at)`; index `(original_turn_id)`. |
| `conversation_events` | Immutable finalized transcript state: `id`, `customer_id`, `conversation_id`, optional turn/activation/agent-session/voice-session/resource owner, monotonic sequence, stable event ID, modality, event type, role, versioned payload JSON, tool-call/provider correlation, schema version, `finalized_at`. | `UNIQUE(conversation_id, sequence)`; `UNIQUE(conversation_id, event_id)`; index `(conversation_id, finalized_at)`; index `(turn_id, sequence)`; index `(voice_session_id, sequence)`; index `(conversation_id, tool_call_id)`; index `(activation_id, sequence)`. |
| `agent_sessions` | Logical runtime session correlation without owning message content: `id`, `customer_id`, `conversation_id`, runtime type (`pi`/`vapi`), status, prompt/policy/runtime versions, first/last covered sequence, provider session reference where safe, checkpoint time. | Index `(conversation_id, runtime_type, created_at DESC)`; index `(customer_id, status)`; provider reference unique within runtime when supplied. |
| `voice_sessions` | Vapi lifecycle/control: `id`, `customer_id`, `section_id`, `conversation_id`, `agent_session_id`, optional originating tool call, provider call/transport IDs, lifecycle/transcript/extraction states, monotonic state version, context through-sequence, transcript resource ID, extraction workflow ID, duration, terminal/end reason, safe provider metadata, timestamps. Creation uses the locked conversation active-mode predicate; terminal processing clears the matching active voice pointer. | `UNIQUE(provider_call_id)` when assigned; index `(section_id, created_at DESC)`; index `(conversation_id, status, created_at)`; index `(customer_id, status, updated_at)`; index `(transcript_resource_id)`; index `(extraction_workflow_id)`. |
| `provider_event_receipts` | Vapi webhook replay/deduplication: `id`, `customer_id`, provider, provider event ID, related voice session, event kind/version, HMAC credential/key version, verified timestamp, signature result, payload hash, received/processed timestamps, processing status/error. The voice-session reference is a composite tenant FK. Raw provider bodies are not retained after verification/normalization. | `UNIQUE(provider, provider_event_id)`; `UNIQUE(customer_id, id)`; index `(customer_id, voice_session_id, received_at)`; index `(processing_status, received_at)` for retry workers; reject timestamps outside the configured replay window before insert. |

No `widgets` table exists. A generated widget is a finalized conversation tool event. Its authoritative result enters ordered history through the next Pi turn or, in Vapi mode, atomically in the same Laravel transaction that commits the response/resource before the frontend injects it into Vapi.

### 8.6 Durable workflows, activations, action safety, and delivery

| Table | Purpose and important columns | Required keys and indexes |
|---|---|---|
| `workflow_instances` | Product projection of a Restate workflow: `id`, `customer_id`, kind (`preparation`, `document_processing`, etc.), status/phase, Restate invocation key, projection version, budget policy/counters, cancellation actor/time, waiting/failure details, started/completed timestamps. | `UNIQUE(restate_invocation_key)`; index `(customer_id, kind, created_at DESC)`; index `(status, updated_at)`; index `(customer_id, status)`. |
| `workflow_tasks` | Durable domain task ledger read by bounded activations: `id`, `customer_id`, `workflow_id`, stable task key, task type/profile, optional parent task, priority, status, required input/output references, attempt count, block/escalation reason, optimistic version, timestamps. Workflow and parent references use composite tenant FKs. | `UNIQUE(workflow_id, stable_task_key)`; index `(workflow_id, status, priority)`; index `(customer_id, status, updated_at)`; index `(customer_id, parent_task_id)`. |
| `workflow_task_dependencies` | Normalized task dependency edges: `id`, `customer_id`, `workflow_id`, `task_id`, `depends_on_task_id`, created time. Both task references must belong to the same customer and workflow. | `UNIQUE(customer_id, task_id, depends_on_task_id)`; index `(customer_id, depends_on_task_id)`; index `(workflow_id, task_id)`. |
| `agent_activations` | One actual Pi activation attempt: `id`, `customer_id`, either `workflow_task_id` or `conversation_turn_id`, client-generated attempt ID, profile, Restate correlation when autonomous, model/prompt/policy/runtime versions, limits, status, checkpoint summary, observability provider/project, immutable Langfuse trace/session IDs, timestamps, failure class. | `UNIQUE(attempt_id)`; `UNIQUE(observability_provider, observability_project, langfuse_trace_id)`; index `(workflow_task_id, created_at)`; index `(conversation_turn_id, created_at)`; index `(customer_id, status, created_at)`; enforce exactly one owner FK. |
| `action_ledger` | Idempotent agent business effects: `id`, `customer_id`, required `activation_id`, action type, normalized idempotency scope, idempotency key, subject, bounded redacted request metadata, status, canonical result/resource reference, error class, timestamps. The activation composite FK supplies the single tenant-consistent execution owner; turn/workflow are reached through that activation rather than polymorphic owner columns. | `UNIQUE(customer_id, idempotency_scope, idempotency_key)`; index `(customer_id, activation_id, created_at)`; index `(customer_id, action_type, created_at)`; index `(status, updated_at)` for reconciliation. |
| `outbox_messages` | Reliable post-commit delivery for Restate starts/signals, invitation email, voice extraction/termination, and export jobs/notifications: `id`, customer/aggregate reference, topic, idempotency key, bounded payload/reference, available time, claim/attempt count, published time, failure state. | `UNIQUE(topic, idempotency_key)`; index `(published_at, available_at)` or a generated pending flag; index `(claimed_at, available_at)`; index `(customer_id, created_at)`. |
| `exports` | Immutable attorney artifact generation: `id`, `customer_id`, `onboarding_submission_id`, format/purpose, status, requested actor/time, write-once artifact object key/version/checksum/size when ready, generated time, failure class, download audit metadata. | Index `(customer_id, requested_at DESC)`; index `(onboarding_submission_id, status)`; index `(status, created_at)` for workers; `UNIQUE(artifact_object_key, artifact_object_version)` when assigned. |

Restate's journal is not copied into SQL. Laravel stores the product projection, action safety records, activation correlation, and immutable business outcomes needed to reconstruct authorized work.

### 8.7 Critical access-path index summary

| Access path | Supporting index/invariant |
|---|---|
| Authenticate by email | `users.UNIQUE(normalized_email)` |
| Accept invitation without scanning | `customer_invitations.UNIQUE(token_hash)` plus `(status, expires_at)` |
| Load user memberships | `customer_memberships(user_id, status)` |
| Deduplicate retryable browser/admin commands | `command_receipts.UNIQUE(actor_type, actor_id, tenant_scope, command_scope, idempotency_key)` plus request-hash equality |
| Reject cross-customer references | `UNIQUE(customer_id, id)` parent keys plus composite tenant foreign keys on every tenant-owned child |
| Render admin customer list | `customers(lifecycle_status, last_activity_at)` and `(preparation_status, updated_at)` |
| Render workspace sections in order | `customer_sections(customer_id, status, position)` |
| Enforce one section conversation | `conversations.UNIQUE(section_id)` |
| Enforce one active Pi/Vapi mode | locked `conversations` row, empty active-pointer predicate, exactly one active pointer/mode, expected-version clear on terminal outcome |
| Allocate/replay ordered history | `conversation_events.UNIQUE(conversation_id, sequence)` and `conversations.version` CAS/row lock |
| Deduplicate a turn | `conversation_turns.UNIQUE(conversation_id, idempotency_key)` |
| Load bounded confirmed knowledge | `claims(customer_id, status, semantic_key)` |
| Detect repeated document content | `resources(customer_id, checksum)` |
| Resume active preparation work | `workflow_tasks(workflow_id, status, priority)` |
| Prevent duplicate side effects | `action_ledger.UNIQUE(customer_id, idempotency_scope, idempotency_key)` |
| Correlate Laravel and Langfuse | unique activation attempt ID and unique provider/project/trace tuple |
| Deduplicate Vapi callbacks | `provider_event_receipts.UNIQUE(provider, provider_event_id)` |
| Dispatch reliable pending work | pending/available index on `outbox_messages` |
| Reproduce an attorney package | tenant-validated manifest with pinned response/claim/resource/voice/event versions, `onboarding_submissions(customer_id, version)`, and write-once export artifact identity |

If the selected SQL engine supports partial indexes, use them for pending outbox rows and active lifecycle states. Otherwise use explicit generated/persisted pending flags or transactionally maintained parent pointers; do not rely on queries whose correctness depends on an unsupported partial uniqueness feature.

## 9. Explicitly absent MVP tables

Do not create these for the approved MVP:

- generic `widgets` or widget lifecycle/draft tables;
- review threads, review participants, review messages, read cursors, or follow-up requests;
- repeatable engagements;
- attorney users, grants, or portal links;
- section-template authoring/version tables;
- Question Bank authoring/promotion tables;
- generalized approval-request or workflow-console projections beyond preparation approval fields;
- final-document publication/delivery tables;
- SQL token deltas, hidden reasoning, raw provider webhook payloads, or duplicated Langfuse observations;
- SQL-derived conversation-session artifact manifests, which remain post-MVP.
