# Post-MVP Proposed Endpoints

**Status:** Deferred proposals only. None of these endpoints are approved implementation scope. Revalidate product need, aggregate boundaries, authorization, and payload design before building them.

The MVP surface is defined in [`mvp-apis.md`](mvp-apis.md). This file preserves capabilities intentionally removed from the MVP rather than forcing them into the initial Laravel/Node integration.

## Server ownership rules

| Prefix | Server | Expected caller |
|---|---|---|
| `/api/v1/...` | Laravel | Authenticated customer/admin browser |
| `/api/v1/admin/...` | Laravel | Explicitly authorized internal staff browser |
| `/internal/v1/...` | Laravel | Node service identity only |
| `/agent/v1/...` | Node | Browser, Laravel, or Vapi only as specified by each route |

Vapi hosts none of these Foundry endpoints. Any future phone/voice provider callback remains on the Node voice harness and is normalized into Laravel through `/internal/v1/...`.

## 1. Review messaging and structured follow-ups

The MVP deliberately uses external email/phone coordination plus `POST /api/v1/admin/sections/{section}/reopen`. Build this family only if the product needs durable in-platform customer/staff communication.

### Customer-facing Laravel proposals

| Server | Proposed endpoint | Deferred capability |
|---|---|---|
| Laravel | `GET /api/v1/customers/{customer}/review-thread` | Load the human review thread, participants, unread state, and open follow-up count. |
| Laravel | `GET /api/v1/review-threads/{thread}/messages` | Paginate human messages separately from AI conversations. |
| Laravel | `POST /api/v1/review-threads/{thread}/attachments` | Upload attachment resources for a later human message. Prefer reusing a generalized resource upload contract if one exists by then. |
| Laravel | `POST /api/v1/review-threads/{thread}/messages` | Send a customer/staff message and notify participants. |
| Laravel | `POST /api/v1/review-threads/{thread}/read` | Advance a participant read cursor. |
| Laravel | `GET /api/v1/customers/{customer}/follow-ups` | List structured clarification tasks linked to sections/questions/claims. |
| Laravel | `POST /api/v1/follow-ups/{followUp}/respond` | Commit a customer response/attachment and notify the internal assignee. |

### Admin Laravel proposals

| Server | Proposed endpoint | Deferred capability |
|---|---|---|
| Laravel | `POST /api/v1/admin/customers/{customer}/review/start` | Explicitly open a review thread if submission no longer starts review automatically. |
| Laravel | `POST /api/v1/admin/customers/{customer}/follow-ups` | Create a structured clarification request and optionally reopen a section. |
| Laravel | `POST /api/v1/admin/follow-ups/{followUp}/resolve` | Record reviewer acceptance/resolution. |

Likely new tables: `review_threads`, `review_thread_participants`, `review_messages`, and `follow_up_requests`. Do not add them preemptively.

## 2. Customer, membership, invitation, and assignment operations

The MVP supports one initial customer invitation and does not build a complete account-administration console.

| Server | Proposed endpoint | Deferred capability |
|---|---|---|
| Laravel | `PATCH /api/v1/admin/customers/{customer}` | Edit profile fields under audit; knowledge-bearing corrections should still version claims. |
| Laravel | `POST /api/v1/admin/customers/{customer}/assign` | Assign/change an internal owner and notify them. |
| Laravel | `GET /api/v1/admin/customers/{customer}/members` | List invited/active/suspended/revoked customer members. |
| Laravel | `PATCH /api/v1/admin/customers/{customer}/members/{membership}` | Change allowlisted customer roles/capabilities. |
| Laravel | `POST /api/v1/admin/customers/{customer}/members/{membership}/suspend` | Suspend access and active sessions while preserving attribution. |
| Laravel | `POST /api/v1/admin/customers/{customer}/members/{membership}/reactivate` | Restore eligible suspended access. |
| Laravel | `POST /api/v1/admin/customers/{customer}/members/{membership}/revoke` | Permanently revoke access while preserving authored history. |
| Laravel | `POST /api/v1/admin/customers/{customer}/invitations` | Invite another customer member. |
| Laravel | `POST /api/v1/admin/invitations/{invitation}/resend` | Rotate and resend an eligible invitation with rate limits. |
| Laravel | `POST /api/v1/admin/invitations/{invitation}/revoke` | Revoke an unaccepted invitation. |
| Laravel | `PATCH /api/v1/me/walkthrough` | Persist product-walkthrough completion across devices. |

## 3. Realtime progress and activity analytics

The MVP uses normal GET reconciliation/polling and coarse `last_activity_at` projections.

| Server | Proposed endpoint | Deferred capability |
|---|---|---|
| Laravel | `GET /api/v1/events/stream` | Authenticated Laravel SSE for upload, voice, section, preparation, and export state changes. Re-evaluate Laravel SSE versus Reverb/WebSockets first. |
| Laravel | `POST /api/v1/sections/{section}/activity-ping` | Track bounded activity periods for approximate time-spent reporting. |

Likely new table: `section_activity_periods`. Do not infer time spent from an indefinitely open tab.

## 4. Advanced document lifecycle

The MVP uses multipart upload through Laravel, one combined section association, and status/download data from `GET /api/v1/documents/{document}`.

| Server | Proposed endpoint | Deferred capability |
|---|---|---|
| Laravel | `POST /api/v1/sections/{section}/document-uploads` | Create direct-to-object-storage upload instructions without accepting bytes through Laravel. |
| Laravel | `POST /api/v1/documents/{document}/upload-complete` | Verify object existence, checksum, size, and ownership after direct upload. |
| Laravel | `DELETE /api/v1/documents/{document}` | Remove an unsubmitted resource or retire/version one already used as evidence. |
| Laravel | `POST /api/v1/admin/documents/{document}/retry-processing` | Retry an eligible deterministic stage or replacement agentic workflow. |

Direct upload is an optimization, not a prerequisite for object storage or document security.

## 5. Customer-specific section administration

The MVP freezes generated customer-owned snapshots at preparation approval. It permits reopening but not arbitrary structural editing after approval.

| Server | Proposed endpoint | Deferred capability |
|---|---|---|
| Laravel | `GET /api/v1/admin/customers/{customer}/sections` | Dedicated section administration projection if aggregated customer detail becomes insufficient. |
| Laravel | `POST /api/v1/admin/customers/{customer}/sections` | Add a customer-specific section. |
| Laravel | `PATCH /api/v1/admin/sections/{section}` | Edit title, instructions, configuration, rules, or required state with version/audit controls. |
| Laravel | `POST /api/v1/admin/customers/{customer}/sections/reorder` | Atomically reorder customer sections. |
| Laravel | `POST /api/v1/admin/customers/{customer}/apply-template-version` | Explicitly apply selected changes from a newer template without silently mutating snapshots. |
| Laravel | `GET /api/v1/admin/customers/{customer}/questions` | Dedicated generated/reused question administration view. |
| Laravel | `PATCH /api/v1/admin/customer-questions/{question}` | Edit a customer question snapshot or required/input-mode settings. |
| Laravel | `POST /api/v1/admin/customers/{customer}/questions/reorder` | Atomically reorder questions inside customer sections. |

## 6. Template authoring, Question Bank, and reference-library administration

The MVP may seed templates/questions and let the preparation workflow read/write only the domain records required by approved actions. It does not ship a curation product.

### Industries and reference material

| Server | Proposed endpoint | Deferred capability |
|---|---|---|
| Laravel | `GET /api/v1/admin/industries` | List industries and usage counts. |
| Laravel | `POST /api/v1/admin/industries` | Create a managed classification. |
| Laravel | `PATCH /api/v1/admin/industries/{industry}` | Edit safe classification metadata. |
| Laravel | `GET /api/v1/admin/industries/{industry}/reference-fdds` | Search reusable FDDs by suitability/freshness. |
| Laravel | `POST /api/v1/admin/industries/{industry}/reference-fdds` | Manually add/import a known reference FDD. |
| Laravel | `GET /api/v1/admin/reference-fdds/{fdd}` | Inspect metadata, processing state, lineage, and artifact access. |
| Laravel | `POST /api/v1/admin/industries/{industry}/reference-fdd-searches` | Manually start a durable search for a reference shortfall. |
| Laravel | `POST /api/v1/admin/reference-fdds/{fdd}/archive` | Exclude an obsolete reference while preserving usage lineage. |
| Laravel | `GET /api/v1/admin/reference-materials` | Search curated Operations Manual examples/templates. |
| Laravel | `POST /api/v1/admin/reference-materials` | Add curated reusable material with provenance. |

### Section template authoring

| Server | Proposed endpoint | Deferred capability |
|---|---|---|
| Laravel | `GET /api/v1/admin/section-templates` | List template families and published versions. |
| Laravel | `POST /api/v1/admin/section-templates` | Create a template identity. |
| Laravel | `GET /api/v1/admin/section-templates/{template}` | Read metadata and version history. |
| Laravel | `POST /api/v1/admin/section-templates/{template}/versions` | Create a draft version. |
| Laravel | `PATCH /api/v1/admin/section-template-versions/{version}` | Edit draft sections/fields/rules/order. |
| Laravel | `POST /api/v1/admin/section-template-versions/{version}/publish` | Validate and publish an immutable version. |
| Laravel | `POST /api/v1/admin/section-template-versions/{version}/archive` | Prevent future assignment without changing customer snapshots. |

### Question Bank

| Server | Proposed endpoint | Deferred capability |
|---|---|---|
| Laravel | `GET /api/v1/admin/question-bank` | Search reusable canonical questions. |
| Laravel | `POST /api/v1/admin/question-bank` | Create/approve a canonical question. |
| Laravel | `PATCH /api/v1/admin/question-bank/{question}` | Version wording or metadata. |
| Laravel | `POST /api/v1/admin/question-bank/{question}/archive` | Prevent future reuse while preserving assignments. |
| Laravel | `POST /api/v1/admin/customer-questions/{question}/promote-to-bank` | Review and promote a generated customer question. |

Potential tables are `section_templates`, `section_template_versions`, `question_bank_entries`, and `reference_materials`. Their schemas should be designed only after the authoring workflow is approved.

## 7. Deep knowledge and audit administration

The MVP stores evidence/claim provenance but exposes it through the aggregated customer inspection projection rather than a dedicated curation API.

| Server | Proposed endpoint | Deferred capability |
|---|---|---|
| Laravel | `GET /api/v1/admin/customers/{customer}/knowledge` | Dedicated claims/evidence/contradiction view. |
| Laravel | `POST /api/v1/admin/claims/{claim}/correct` | Create an audited replacement claim. |
| Laravel | `POST /api/v1/admin/claims/{claim}/confirm` | Record explicit staff confirmation. |
| Laravel | `POST /api/v1/admin/claims/{claim}/reject` | Reject a proposal while retaining provenance. |
| Laravel | `GET /api/v1/admin/customers/{customer}/audit-events` | Paginate significant product events. |

A first-class `contradictions` table may be added if contradiction resolution becomes a reviewed product workflow rather than bounded metadata/evidence links.

## 8. General workflow, task, action, and approval console

The MVP exposes preparation status/actions through the aggregated customer endpoints. Restate and Langfuse provide lower-level operational inspection.

| Server | Proposed endpoint | Deferred capability |
|---|---|---|
| Laravel | `GET /api/v1/admin/workflows` | Search workflows by customer/kind/status/failure. |
| Laravel | `GET /api/v1/admin/workflows/{workflow}` | Read a generic Laravel workflow projection. |
| Laravel | `GET /api/v1/admin/workflows/{workflow}/tasks` | Inspect tasks/dependencies/attempts/escalations. |
| Laravel | `GET /api/v1/admin/workflows/{workflow}/actions` | Inspect redacted action-ledger/reconciliation state. |
| Laravel | `POST /api/v1/admin/workflows/{workflow}/cancel` | Generic cancellation outside customer preparation routes. |
| Laravel | `POST /api/v1/admin/workflows/{workflow}/retry` | Generic retry/resume outside customer preparation routes. |
| Laravel | `GET /api/v1/admin/approval-requests` | List pending human workflow decisions. |
| Laravel | `POST /api/v1/admin/approval-requests/{approval}/resolve` | Resolve and signal a waiting workflow. |

Likely new table: `approval_requests`. Restate's raw journal should still not be copied into Laravel.

## 9. Export operations, external receipts, and final documents

The MVP creates immutable attorney exports and records coarse customer completion. It does not manage attorney accounts or final documents.

| Server | Proposed endpoint | Deferred capability |
|---|---|---|
| Laravel | `POST /api/v1/admin/customers/{customer}/external-handoffs` | Record which export/version was sent to whom, through which external channel, and when. |
| Laravel | `POST /api/v1/admin/customers/{customer}/external-deliveries` | Record final-document delivery outside the product. |
| Laravel | `POST /api/v1/admin/customers/{customer}/final-documents` | Upload/version a final deliverable. |
| Laravel | `GET /api/v1/customers/{customer}/final-documents` | List customer-visible final deliverables. |
| Laravel | `GET /api/v1/final-documents/{document}` | Read metadata and obtain an authorized short-lived download URL. |
| Laravel | `POST /api/v1/admin/final-documents/{document}/publish` | Make a final document visible and notify the customer. |
| Laravel | `POST /api/v1/admin/final-documents/{document}/withdraw` | Remove customer visibility while retaining history. |

Potential tables are `external_handoff_receipts` and `deliverable_documents`. Attorney identities/portal routes remain a separate future decision.

## 10. Voice extensions beyond browser Vapi MVP

Browser voice, widget tools, transcript persistence, and Pi/Vapi switching are already MVP. These are optional extensions.

| Server | Proposed endpoint | Deferred capability |
|---|---|---|
| Laravel | `GET /api/v1/sections/{section}/voice-sessions` | Dedicated full voice-attempt history if section/detail projections are insufficient. |
| Laravel | `POST /api/v1/voice-sessions/{session}/browser-access` | Refresh browser credentials separately from session creation. |
| Laravel | `GET /api/v1/admin/customers/{customer}/voice-sessions` | Dedicated admin voice list if aggregated customer detail is insufficient. |
| Laravel | `POST /api/v1/admin/voice-sessions/{session}/retry-processing` | Retry eligible transcript normalization/extraction. |
| Laravel | `POST /api/v1/voice-sessions/{session}/phone-access` | Allocate or return a dedicated phone participation route if phone mode is approved. |
| Node | Provider-specific phone callbacks under `/agent/v1/voice/...` | Handle inbound/outbound phone call lifecycle in the standalone voice harness. |

## 11. Conversation storage and internal-contract extensions

| Server | Proposed endpoint | Deferred capability |
|---|---|---|
| Laravel | `POST /internal/v1/tickets/{turn}/introspect` | Additional ticket inspection if local JWT verification plus mandatory claim is insufficient. |
| Laravel | `GET /internal/v1/agent-actions/{action}` | Dedicated action reconciliation if repeating the idempotent POST cannot safely return the canonical outcome. |
| Laravel | Internal session-artifact generation commands | Trigger/reconcile immutable SQL-derived normalized conversation snapshots after object-storage retention policy is approved. |

Potential post-MVP table: `session_artifacts`, containing immutable revision, covered sequence, object key, schema/format, checksum, compression, generation state, and timestamps. SQL conversation events remain authoritative.

## 12. Intentionally superseded endpoints

The following are not deferred features and should not be restored merely to match the older catalog:

| Older capability | MVP replacement |
|---|---|
| Separate workspace, lifecycle detail, progress, and customer section-list endpoints | Aggregated `GET /api/v1/workspace` and `GET /api/v1/admin/customers/{customer}` |
| Separate interactive projection and started endpoints | Atomic `POST /internal/v1/interactive-turns/{turn}/claim` |
| Separate turn checkpoint and interrupted endpoints | Outcome-sensitive `POST /internal/v1/interactive-turns/{turn}/outcome` |
| Separate workflow projection and activation-registration endpoints | `POST /internal/v1/workflows/{workflow}/activations` |
| Separate turn retry endpoint | `POST /api/v1/conversations/{conversation}/turns` with `retry_of_turn_id` |
| Legacy multipart upload decomposition into creation, completion, association, and download routes | Combined MVP multipart `POST /sections/{section}/documents` plus `GET /documents/{document}`. Section 4's direct-to-storage creation/finalization pair remains a deliberate post-MVP transport alternative, not a restoration of the multipart decomposition. |
| Separate initial voice-session creation and initial browser-access routes | MVP `POST /sections/{section}/voice-sessions` calls Node bootstrap internally. Section 10's browser-access route is only a possible credential-refresh capability for an existing session. |
| Duplicate admin conversation/document/voice read endpoints | Shared role-authorized resource reads |
| Separate export status and download endpoints | `GET /api/v1/admin/exports/{export}` with a short-lived URL |
| Legacy `Brand`, `FddProcess`, portal-token, attorney-route, and PHP table migration APIs | No replacement; the backend is greenfield |
