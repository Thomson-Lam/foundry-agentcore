# Interactive Agent Tools and Context

## Summary

The interactive section agent receives one bounded, Laravel-authorized context projection and should have only three model-callable tools:

1. `request_structured_input`: request a form
2. `request_document_upload`: request a document to be uploaded to Laravel
3. `complete_section`: request a section to be completed

### Rationale 

The first two tools present blocking first-party widgets. The third requests validated completion of the current section. They are available through both the Pi text harness and the standalone Vapi voice harness.

Everything else—context retrieval, authorization, persistence, widget submission, voice lifecycle, mode switching, streaming, telemetry, and business validation—is a harness, frontend, or Laravel responsibility rather than a model tool, and the tools should only be responsible as the bridge between them.

This design applies only to customer-facing interactive section conversations. Autonomous preparation, research, extraction, and export workflows have separate action scopes.

## Goals

- Give the section agent the minimum capabilities needed to collect the information required by [`../../specs/spec.md`](../../specs/spec.md).
- Preserve one independent conversation per section while making relevant confirmed customer knowledge available across sections.
- Require explicit customer confirmation before model-proposed structured values become authoritative.
- Keep all application data, authorization, validation, and business state in Laravel.
- Use the same conceptual tools and frontend widget protocol in Pi and Vapi modes.
- Prevent the interactive model from receiving generic infrastructure, database, network, or administrative capabilities.

## Ownership boundary

| Concern | Owner |
|---|---|
| Select a permitted widget or request section completion | Model through a registered tool |
| Authorize the activation and tool scope | Laravel and Node harness |
| Construct bounded model context | Node from a Laravel projection |
| Validate tool arguments and resolve allowlisted keys | Node harness |
| Persist finalized tool calls and results | Node through Laravel |
| Render widgets and own unconfirmed drafts | Frontend |
| Validate and commit widget submissions | Laravel type-specific endpoints |
| Own confirmed responses, resources, claims, and section state | Laravel |
| Operate Pi SSE or Vapi transport | Node harness and frontend |
| Access application SQL | Laravel only |

Tool-call IDs are correlation metadata. They do not identify a generic widget resource, and Laravel does not own a generic widget lifecycle.

## Model-callable tools

All tool schemas are defined with TypeBox and registered explicitly for the active agent profile. Laravel's activation projection supplies the allowed keys and actions. The model cannot expand its own scope by inventing identifiers.

### `request_structured_input`

Presents a blocking structured-form widget for one or more questions from the frozen customer section snapshot.

Proposed (non-example) arguments:

```typescript
interface RequestStructuredInput {
  definitionKey: string;
  questionKeys: string[];
  instructions: string;
  reason: string;
  prefill?: Record<string, unknown>;
}
```

Notes:

- `definitionKey` and every `questionKey` must resolve to definitions authorized for the current section.
- The harness, not the model, resolves field types, options, required fields, and validation rules.
- `prefill` contains proposals only. It may be derived from the current conversation or confirmed customer knowledge, but it is never authoritative by itself.
- The model cannot provide HTML, JavaScript, executable code, arbitrary validation rules, or unknown fields.
- A valid tool call is persisted before the widget envelope is delivered.
- The section cannot advance until Laravel accepts the customer's explicit submission.

Model-facing result:

```typescript
interface StructuredInputRequested {
  status: "awaiting_user_confirmation";
  toolCallId: string;
  definitionKey: string;
  questionKeys: string[];
}
```

The tool endpoint to send JSON back to the client also contains field definitions for validation corresponding to the frontend component.

This tool covers:

- predefined structured forms
- single-question confirmation forms
- confirmation of values extracted from ordinary text conversation
- corrections through a new form prefilled with previous confirmed values
- generated Operations Manual question groups from the frozen section snapshot.

When a free-form text answer must become structured customer knowledge, the agent uses this tool to present the proposed structured interpretation for confirmation. 

Rationale: The agent does not need 3 serparate `write_fact`, `record_claim`, or `submit_response` tools that we have to trace and manage.

### `request_document_upload`

Presents a blocking document-upload widget for one or more document requirements from the frozen customer section snapshot.

Proposed arguments:

```typescript
interface RequestDocumentUpload {
  requirementKeys: string[];
  instructions: string;
  reason: string;
}
```

Notes:

- Every requirement key must be authorized for the current section.
- File type, size, count, security, and storage constraints come from Laravel/frontend configuration, not model-generated values.
- The tool never accepts file bytes, object-storage credentials, paths, or arbitrary URLs.
- The frontend performs the upload through the type-specific Laravel document endpoint.
- Only Laravel's accepted resource result can satisfy the requirement or enter confirmed conversation context.
- A valid tool call is persisted before the widget envelope is delivered, and section progression blocks until submission.

model-facing result:

```typescript
interface DocumentUploadRequested {
  status: "awaiting_user_upload";
  toolCallId: string;
  requirementKeys: string[];
}
```

Rationale: The document upload is separate from structured input because it has a different frontend interaction, validation policy, storage flow, and Laravel submission endpoint.

### `complete_section`

Requests authoritative completion of the current section through Laravel's allowlisted agent-action boundary.

Proposed arguments:

```typescript
interface CompleteSection {
  summary?: string;
}
```

Notes:

- The current customer, conversation, and section come from the authorized activation; the model cannot select them.
- The harness derives a stable idempotency scope from the activation and tool call.
- Laravel checks required questions, confirmed responses, required documents, blocking interactions, and current section state.
- Laravel either commits completion or returns structured missing requirements.
- The tool cannot assign an arbitrary status, reopen a section, bypass validation, or complete another section.

Example result:

```typescript
interface CompleteSectionResult {
  status: "completed" | "requirements_missing";
  missingRequirementKeys?: string[];
}
```

NOTE: A rejected completion request is not a system failure. The agent uses the returned missing requirements to continue the section conversation.

## Read-only context resource

The model does not call retrieval tools for ordinary MVP context. Before an activation, Node receives one bounded `InteractiveSectionContext` from Laravel and injects it into the model context.

For Pi, this is returned through the authorized interactive-turn claim flow. For Vapi, Laravel supplies the equivalent normalized projection during voice-session bootstrap. Node and Vapi never query application SQL.

```typescript
interface InteractiveSectionContext {
  identity: SectionIdentity;
  section: SectionDefinition;
  conversation: SectionConversationContext;
  confirmedKnowledge: ConfirmedKnowledgeItem[];
  resources: SectionResourceContext[];
  activeInteraction?: ActiveInteractionContext;
  permissions: InteractivePermissionSet;
  control: ActivationControl;
}
```

This is one transport projection with the following logical parts.

### Section definition

- Customer, section, conversation, and activation identity.
- Deliverable kind, section title, instructions, and current objective.
- Frozen question, form, and document-requirement definitions.
- Required/optional status and completion criteria.
- Current progress and waiting state.
- Allowed tool and typed-action scope.

Only keys present in this projection may be used in tool arguments.

### Section conversation context

- Finalized ordered events from the current section conversation only.
- Recent normalized messages.
- A compact summary of older finalized events when needed for context limits.
- Confirmed widget results and authoritative Laravel continuation results.
- Current conversation and projection versions.

Complete transcripts from other sections are not injected. Token deltas, hidden reasoning, unfinished tool calls, failed partial assistant text, and raw provider payloads are excluded.

### Confirmed customer knowledge

- Relevant confirmed structured values and claims.
- Stable semantic keys and versioned values.
- Source section, question, response, or resource references where useful.
- Known contradictions, superseded values, and missing required facts when projected by Laravel.

Unconfirmed widget drafts, model speculation, and proposed values are excluded.

FDD sections use conservative relevance filtering because their conversations are expected to be mostly independent. Operations Manual sections use a broader relevance policy so the agent can avoid duplicate questions, prefill known information, ask better follow-ups, and maintain consistency. This is a context-selection policy, not a separate tool suite.

### Relevant resources

- Uploaded document identifiers and safe metadata.
- Processing or extraction status.
- Approved extraction results or bounded summaries.
- Finalized voice transcript references and relevant normalized content.
- Completed domain results needed for the current objective.

The projection does not expose storage credentials, arbitrary filesystem access, unrestricted document blobs, unsafe raw content, or another customer's resources.

### Active interaction

When a blocking widget is open, the context may include:

- Widget type and tool-call correlation.
- Resolved instructions and definition keys.
- Submission status.
- Previously confirmed values where applicable.

Frontend-owned draft values are not included unless the customer deliberately sends them in an authorized widget-assistance interaction. Assistance must remain scoped to completing the active widget and cannot advance the main section.

### Permissions and control

- Permitted tools and typed actions.
- Remaining turn/tool/cost budgets.
- Cancellation state.
- Prompt, policy, schema, and context versions.
- Current active runtime mode.

These values constrain the harness. They are not editable model instructions or model-callable controls.

## Harness responsibilities

The Pi and Vapi harnesses implement the following capabilities without exposing them as tools:

- Verify the caller, ticket or provider credential, tenant, customer, conversation, section, and activation scope.
- Load the authorized Laravel projection and construct bounded context.
- Select relevant confirmed shared knowledge.
- Register only the permitted TypeBox tool schemas.
- Resolve model-provided keys against the frozen section snapshot.
- Reject invalid or unauthorized tool arguments before frontend delivery.
- Persist finalized assistant tool calls and validated tool results through Laravel.
- Enforce cancellation, budgets, timeouts, idempotency, and active-mode constraints.
- Record telemetry without treating telemetry as application state.
- Discard interrupted partial assistant output and recover from the last committed conversation sequence.
- Normalize conversation state when switching modes at a stable boundary.

No mutable Pi or Vapi agent instance is application truth.

## Pi and Vapi behavior

Both modes expose the same conceptual tool names and schemas but use separate harness integrations. This means that they have the same interface and the domain-level tool contracts are shared but each harness (Pi and Vapi) expose them differently (Vapi as API endpoints on the Node runtime and Pi as native tools).

The following are shared:

- Tool names
- Argument and result schemas
- Allowlist checks
- Business execution logic
- Laravel action/persistence clients
- Frontend widget envelope

While the separate adapters are:

- Pi `AgentTool` registration and `terminate` behavior
- Vapi tool configuration and HTTP request handling
- Authentication
- Provider-specific request/result formatting
- Widget delivery transport
- Blocking behavior

```text
request_structured_input contract ─┬→ Pi AgentTool adapter
                                   └→ Vapi server-tool adapter
                                             ↓
                                  shared tool application service
                                             ↓
                                          Laravel
```

We would not expose the Pi tool implementation itself as an HTTP endpoint. Both adapters should call the same underlying typed handler to avoid implementing the tool behavior twice.

### Pi text mode

```text
Model selects a registered tool
→ Node validates and executes it
→ Node commits finalized tool events through Laravel
→ Node emits the persisted result over SSE
→ a blocking widget ends the Pi turn
→ frontend submits to Laravel
→ frontend starts a normal continuation turn with Laravel's trusted result
```

`request_structured_input` and `request_document_upload` terminate the Pi turn. `complete_section` returns Laravel's authoritative result and allows the model to provide a final user-facing acknowledgement.

### Vapi voice mode

```text
Model selects a registered tool
→ Vapi invokes the Node voice tool handler
→ Node validates and commits the normalized tool event through Laravel
→ Node returns the model-facing result
→ Vapi emits the serialized widget result to the Web SDK
→ frontend submits to Laravel
→ frontend injects Laravel's trusted result into the active call
```

Vapi does not have Pi's turn termination semantics. While a blocking widget is open, harness policy must prevent the agent from advancing the section or invoking `complete_section`. The voice agent may answer questions about the active widget until it receives a trusted submission message.

Voice itself is a frontend-selected conversation mode, not an agent-requested widget tool. Voice-session creation, microphone controls, browser WebRTC, and mode switching remain outside the model tool surface.

## Widget submission vs request mechanism through tool calling 

The widget request and widget submission are different operations:

```text
Agent tool call
→ validated presentation request
→ persisted conversation event
→ frontend-owned draft
→ explicit customer submission
→ Laravel business validation
→ authoritative response/resource result
→ confirmed knowledge projection
→ agent continuation
```

The agent tool creates no response, resource, or claim. Only the type-specific Laravel response or document submission can do that.

For ordinary chat answers that contribute required structured data:

```text
Customer gives a free-form answer
→ agent asks appropriate follow-up questions
→ agent calls request_structured_input with proposed prefill
→ customer reviews and confirms
→ Laravel commits the structured response
```

This preserves conversational input while maintaining an explicit confirmation boundary.

## Explicit non-tools

The interactive agent must not receive:

- SQL, ORM, or generic database tools.
- A generic Laravel controller, API, RPC, or unrestricted HTTP tool.
- Autonomous web research, scraping, registry, USPTO, or FDD-discovery tools.
- Cross-section transcript search or unrestricted conversation retrieval.
- Arbitrary filesystem, object-storage, document-blob, or shell access.
- A generic `render_widget` tool or arbitrary JSON, HTML, iframe, or script execution.
- Widget submission, confirmation, cancellation, or draft-persistence tools.
- Direct confirmed-fact, response, claim, evidence, or customer-record writes.
- Generic section status mutation or section reopening.
- Voice bootstrap, microphone, phone-call, Vapi lifecycle, or mode-switch controls.
- Context loading, session persistence, streaming, model selection, telemetry, or token controls.
- Admin inspection, approval, onboarding submission, export, email, or final-document tools.
- Attorney communication, attorney escalation, or internal review messaging tools.

A future requirement must justify a new narrow tool against this list rather than adding a generic capability.

## Requirements mapping

| Product requirement | Design response |
|---|---|
| Independent conversation per section | Section-only finalized history in `InteractiveSectionContext`. |
| Resume where the customer stopped | Laravel's ordered conversation events and projection versions reconstruct the next activation. |
| Shared structured customer data | Bounded confirmed-knowledge projection without cross-section transcripts. |
| Sparse FDD cross-section references | Conservative relevance filtering. |
| Strong Operations Manual shared understanding | Broader relevance policy using the same context contract. |
| Structured-form interaction | `request_structured_input`. |
| Document-upload interaction | `request_document_upload`. |
| Explicit widget confirmation | Frontend submission followed by Laravel validation. |
| Text answers converted to structured data | Prefilled structured-input confirmation before authoritative persistence. |
| Widget-local assistance | Active-interaction context with progression blocked. |
| Completed widgets in history | Persisted tool call/result followed by Laravel's authoritative domain result. |
| Section completion | Narrow `complete_section` action validated by Laravel. |
| Voice input | Frontend-selected Vapi mode with the same tool schemas and context semantics. |
| Seamless Pi/Vapi transition | Normalized SQL history and confirmed knowledge at stable mode boundaries. |
| Admin visibility | Laravel-backed finalized events and domain records, not an agent tool. |
| Internal review and attorney export | Laravel/admin workflow outside the interactive tool scope. |
