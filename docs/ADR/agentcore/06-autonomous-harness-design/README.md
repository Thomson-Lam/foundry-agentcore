# Autonomous Preparation Harness Design

## Summary

The MVP autonomous harness prepares a newly created customer for onboarding. It does not autonomously complete the customer's FDD or Operations Manual.

One Restate workflow coordinates a small deterministic runner around at most three bounded Pi agent profiles:

1. `company-researcher`: captures public company information and proposes an industry classification.
2. `reference-fdd-curator`: runs only when the reusable library does not already contain five suitable references and proposes candidates for the deficit.
3. `onboarding-planner`: generates the customer-specific section and question snapshot from versioned requirement manifests, approved preparation evidence, and the selected references.

Ownership separation:

- Laravel remains the sole owner of SQL, workflow/task projections, resources, evidence, claims, reference FDDs, customer snapshots, authorization, and idempotent business effects. 
- Restate owns the durable execution cursor, retries, waits, and signals. 
- Node owns the deterministic runner, bounded Pi activations, governed external-source tools, context construction, and action execution through Laravel.

Notes:

1. The autonomous agents propose bounded outputs. 
2. Deterministic gates and Laravel business rules decide whether those outputs are valid enough to advance. 
3. Staff approval remains mandatory before the section/question snapshot is frozen and the customer invitation is sent.

## Requirements 

The autonomous preparation workflow must:

1. Capture relevant public information from the customer's website and other public sources.
2. Identify the company and propose one active industry classification with evidence.
3. Reuse suitable reference FDDs already stored for that industry when possible.
4. Discover and ingest only the reference-FDD deficit when fewer than five suitable reusable references exist.
5. Select exactly five distinct suitable reference FDDs from the same or a closely related industry, with rationale and immutable version/checksum references.
6. Generate a customer-specific candidate snapshot of FDD and Operations Manual sections and questions.
7. Validate the candidate snapshot and expose its evidence, warnings, references, and generation versions for staff review.
8. Stop at `awaiting_preparation_approval`. Laravel freezes the snapshot and sends the invitation only after explicit staff approval.

The workflow does not collect the customer's substantive onboarding answers, which are collected later by the interactive Pi/Vapi section agents.

## not included in MVP

This workflow does not implement:

- Secretary of State, USPTO, Copyright Office, LinkedIn, DocuSign, POS, accounting, Quant Agent, financial, map, benchmark, clause-library, or other provider integrations that do not yet have approved MVP contracts.
- Autonomous extraction of all data required by FDD Items 1–23.
- Autonomous legal drafting, financial-number generation, attorney judgment, CPA verification, or customer attestations.
- Attorney/CPA communication, escalation messaging, or approval workflows.
- Cross-customer Question Bank authoring, curation, or promotion tables.
- A generalized workflow builder, graph editor, dynamic agent registry, or arbitrary task topology.
- A long-lived autonomous Pi session or transcript passed from one agent profile to another.

The item-level ingestion map may influence generated question modality and safety metadata. It does not grant the preparation agent access to the integrations named in that map.

## Workflow and task model

Laravel creates one `workflow_instance` of kind `preparation` and stable `workflow_tasks` when the customer is created. The runner does not let the model invent arbitrary tasks or dependencies.

Recommended stable tasks:

| Stable task key | Type | Execution |
|---|---|---|
| `research-company` | `company_research` | One bounded `company-researcher` activation; one bounded semantic retry if required. |
| `resolve-reference-fdds` | `reference_resolution` | Deterministic reuse gate; invoke `reference-fdd-curator` only for a deficit. |
| `process-reference-fdds` | `reference_processing` | Deterministic child workflows for newly captured documents; no general ReAct loop. |
| `generate-onboarding-snapshot` | `snapshot_generation` | One bounded `onboarding-planner` activation; one correction activation if validation rejects the first proposal. |
| `validate-preparation` | `preparation_validation` | Deterministic Laravel/runner gate; no model call. |

The fixed dependencies are:

```text
research-company
        ↓
resolve-reference-fdds
        ↓
process-reference-fdds
        ↓
generate-onboarding-snapshot
        ↓
validate-preparation
        ↓
awaiting_preparation_approval
```

A task may be skipped only when its durable output already satisfies its gate. For example, reference discovery is skipped when five reusable references already satisfy the selection policy.

## Deterministic runner

The runner is ordinary TypeScript control flow inside the Restate handler. Example (not actual implementation code):

```typescript
async function prepareCustomer(ctx: RestateContext, workflowId: string) {
  await assertNotCancelled(workflowId);

  await ensureTask(ctx, workflowId, "research-company", async () => {
    await runBoundedActivation(workflowId, "company-researcher");
    await validateCompanyResearch(workflowId);
  });

  await ensureTask(ctx, workflowId, "resolve-reference-fdds", async () => {
    const deficit = await laravel.getReferenceDeficit(workflowId, 5);

    if (deficit > 0) {
      await runBoundedActivation(workflowId, "reference-fdd-curator", {
        requiredCount: deficit,
      });
    }

    await reconcileReferenceCandidates(workflowId);
  });

  await ensureTask(ctx, workflowId, "process-reference-fdds", async () => {
    await runReferenceProcessingChildren(ctx, workflowId);
    await selectExactlyFiveSuitableReferences(workflowId);
  });

  await ensureTask(ctx, workflowId, "generate-onboarding-snapshot", async () => {
    await runBoundedActivation(workflowId, "onboarding-planner");
    await validateSnapshotCandidate(workflowId);
  });

  await ensureTask(ctx, workflowId, "validate-preparation", async () => {
    await validatePreparationManifest(workflowId);
    await markAwaitingPreparationApproval(workflowId);
  });
}
```

The runner decides the following:

- which task is next;
- whether existing durable output allows a task to be skipped;
- whether the reference library has a deficit;
- when document-processing children are started or awaited;
- whether deterministic validation passed;
- whether a bounded correction activation is allowed;
- whether to retry, block, cancel, or finish; and
- when preparation is ready for staff approval.

The model does not decide workflow topology, retry policy, budgets, task completion, or approval state.

## Bounded agent profiles

### `company-researcher`

Objective:

- inspect the supplied company website;
- collect a bounded set of relevant public facts;
- distinguish observed facts from inference;
- propose one industry from Laravel's active industry catalog; and
- report uncertainty or source conflicts.

Required output:

- company summary;
- normalized public facts with source/resource references;
- selected industry key and alternatives considered;
- classification rationale and confidence band;
- contradictions, missing evidence, and warnings.

The agent cannot create a new industry key. If no active industry is defensible, it returns `insufficient_evidence` and the workflow blocks for operator retry rather than inventing one.

### `reference-fdd-curator`

This profile runs only when the deterministic reuse query reports fewer than five suitable reusable references.

Objective:

- search for the exact deficit plus a small bounded number of backups;
- prefer the selected industry;
- use a closely related industry only when exact-industry sources are insufficient;
- identify likely FDD documents rather than ordinary franchise marketing pages; and
- submit candidate metadata and suitability rationale.

Required output per candidate:

- canonical public URL;
- company/franchise name;
- represented industry and relationship to the customer's industry;
- jurisdiction/effective date when observable;
- inspected resource reference;
- suitability rationale;
- uncertainty and warnings.

The agent proposes candidates. Laravel reconciles duplicates by canonical URL/content hash, document processing verifies retrievability, and the deterministic selection gate chooses the final five.

### `onboarding-planner`

Objective:

- generate the customer-specific candidate section and question snapshot;
- preserve the required baseline FDD coverage;
- generate tailored Operations Manual questions from the company profile;
- avoid duplicate questions;
- choose only supported MVP input modes; and
- encode safety and confirmation requirements.

Inputs include:

- approved preparation evidence and proposed company profile;
- selected industry;
- the exact five pinned reference FDDs and bounded extracted summaries when available;
- a versioned FDD requirement manifest;
- versioned baseline section/question definitions shipped with the application; and
- the supported interactive capabilities from [`../05-interactive-agent-tools-and-context/README.md`](../05-interactive-agent-tools-and-context/README.md).

Required output:

- ordered sections with stable keys, titles, instructions, deliverable kind, and required state;
- ordered questions with stable keys, wording, answer shape, supported preferred input mode, validation metadata, and required state;
- requirement-to-question coverage;
- source/rationale metadata;
- explicit safety or external-review flags; and
- generation manifest versions.

The planner cannot create new model-callable widget types or mark unsupported external integrations as available.

## Requirement-manifest policy

The FDD item map is represented as versioned data/prompt configuration rather than 23 workflow nodes. It guides question generation as follows:

| Requirement kind | MVP planning behavior |
|---|---|
| Narrative/tacit knowledge | Prefer voice or ordinary text conversation, followed by structured confirmation when needed. |
| Business decision | Prefer guided chat plus a structured confirmation form. Do not fabricate a benchmark when no approved benchmark source exists. |
| Short fact or attestation | Prefer a structured form with explicit confirmation. |
| Existing document | Request a document upload and preserve provenance. |
| Verifiable fact with an unavailable future API | Ask for confirmation/document evidence or mark the requirement for review; do not pretend the integration ran. |
| Attorney/CPA-gated information | Collect only the permitted factual gate or source document and mark external review required. Do not generate legal conclusions. |
| System-derived item | Do not ask a redundant customer question; record the derivation dependency in section configuration. |
| API-only or hallucination-locked value | Mark blocked on the required trusted source. Never ask the LLM to invent the value. |

Examples:

- Litigation and bankruptcy remain explicit attestations with external-review flags on a positive response.
- Financial Performance Representation numbers are never model-generated. In the absence of an approved Quant integration, the snapshot may ask the decision gate but must mark the figures as requiring a trusted external source.
- System-generated Items 9, 22, and 23 do not become redundant founder questions.

## Activation input contract

Every Pi activation is disposable and receives a bounded projection from:

`POST /internal/v1/workflows/{workflow}/activations`

Conceptual input:

```typescript
interface AutonomousActivationProjection {
  workflow: {
    id: string;
    kind: "preparation";
    phase: string;
    projectionVersion: number;
  };
  task: {
    id: string;
    stableKey: string;
    profile: AutonomousProfile;
    objective: string;
    attemptNumber: number;
    priorFailureSummaries: FailureSummary[];
  };
  customer: {
    id: string;
    companyName: string;
    website: string;
  };
  resources: ResourceProjection[];
  evidence: EvidenceProjection[];
  claims: ClaimProjection[];
  reusableReferences?: ReferenceFddProjection[];
  selectedReferences?: ReferenceFddProjection[];
  requirementManifest?: RequirementManifestProjection;
  baselineSnapshot?: BaselineSnapshotProjection;
  permissions: AutonomousPermissionSet;
  budgets: ActivationBudget;
  cancellation: CancellationProjection;
  versions: PolicyAndPromptVersions;
}
```

The projection contains resource references and bounded extracted content, not unrestricted object-storage access. Prior agents communicate only through Laravel-owned resources, evidence, claims, task outcomes, and selected references. Their Pi transcripts are not passed to later agents.

## Activation output contract

An activation ends in one of four outcomes:

```typescript
type AutonomousActivationOutcome =
  | { status: "completed"; resultRefs: string[]; summary: string }
  | { status: "blocked"; reason: BlockReason; missing: string[] }
  | { status: "failed"; failureClass: FailureClass; retryable: boolean }
  | { status: "cancelled"; summary: string };
```

Normal product output must already have been committed through typed Laravel actions before an activation reports `completed`. The activation outcome stores bounded references and a checkpoint summary, not large research output or another agent's prompt transcript.

The harness reports the outcome to:

`POST /internal/v1/activations/{activation}/outcome`

A model saying that work is complete does not complete the task. The deterministic gate verifies the required Laravel records first.

## Minimal model-callable tools

The complete autonomous preparation catalog contains five conceptual tools. Each profile receives only its subset.

| Tool | Researcher | FDD curator | Planner |
|---|:---:|:---:|:---:|
| `search_public_sources` | Yes | Yes | No |
| `inspect_public_source` | Yes | Yes | No |
| `submit_company_profile` | Yes | No | No |
| `submit_reference_candidates` | No | Yes | No |
| `submit_onboarding_snapshot` | No | No | Yes |

### `search_public_sources`

Performs a governed public-search query through a configured provider.

Conceptual arguments:

```typescript
interface SearchPublicSources {
  query: string;
  purpose: "company_research" | "reference_fdd_discovery";
  allowedDomains?: string[];
  limit?: number;
}
```

It returns bounded titles, URLs, snippets, and provider metadata. It does not persist search snippets as evidence and does not grant arbitrary HTTP access.

### `inspect_public_source`

Fetches and safely extracts one public HTTP(S) source selected from the supplied website or prior search results.

Conceptual arguments:

```typescript
interface InspectPublicSource {
  url: string;
  purpose: "company_research" | "reference_fdd_candidate";
}
```

The handler must enforce SSRF protection, DNS/IP checks, redirect limits, content-type and size limits, download timeouts, malware/content processing policy, and bounded extraction. Successful inspection captures an immutable resource through Laravel and returns a resource/evidence reference plus bounded extracted content.

The model never receives credentials, arbitrary headers, local-network access, filesystem paths, or object-storage keys.

### `submit_company_profile`

Terminates a `company-researcher` activation after validating a profile-specific schema. It submits normalized findings, source references, industry selection, confidence, and warnings through an idempotent Laravel action.

It cannot confirm customer-provided facts or create arbitrary industry records.

### `submit_reference_candidates`

Terminates a `reference-fdd-curator` activation after validating candidate metadata, source references, and suitability rationale. Laravel reconciles each proposal with the global reusable library and returns canonical candidate references.

It does not select the final five or mark an unprocessed document as suitable.

### `submit_onboarding_snapshot`

Terminates an `onboarding-planner` activation after validating the candidate section/question manifest. Laravel commits a versioned, unfrozen candidate snapshot only if structural and policy validation succeeds.

It cannot approve/freeze the snapshot, invite the customer, create unsupported input modes, or bypass baseline requirement coverage.

## Deterministic capabilities and non-tools

The following are runner, harness, or Laravel capabilities and are not exposed to the model:

- Loading SQL projections or querying arbitrary customer data.
- Looking up and ranking already suitable reusable reference FDDs.
- Calculating the reference deficit.
- Deduplicating canonical URLs or content hashes.
- Starting or waiting for document-processing child workflows.
- Selecting and pinning the final five references.
- Creating workflow tasks or dependencies.
- Marking tasks/workflows complete, failed, waiting, or cancelled.
- Retrying activations or changing budgets.
- Freezing a snapshot, approving preparation, or sending an invitation.
- Accessing Restate control APIs, Laravel controllers, SQL, object storage, a shell, or unrestricted HTTP.
- Sending email, contacting staff/attorneys/CPAs, or starting interactive customer conversations.

## Typed Laravel actions

All effects pass through `POST /internal/v1/agent-actions`. Tool handlers and deterministic runner steps select an allowlisted action type; the model never supplies a controller or route name.

Recommended MVP action types:

| Action type | Caller | Purpose |
|---|---|---|
| `preparation.capture_public_resource` | `inspect_public_source` handler | Persist immutable source metadata/content reference and provenance. |
| `preparation.commit_company_profile` | Research submission handler | Commit normalized evidence, proposed claims, industry classification output, and warnings. |
| `reference_fdd.register_candidate` | FDD submission handler | Reconcile a discovered candidate into the reusable global reference library. |
| `preparation.start_reference_processing` | Deterministic runner | Idempotently start a child workflow for a newly captured reference document. |
| `preparation.select_reference_fdds` | Deterministic runner | Pin exactly five validated reusable references to the preparation workflow. |
| `preparation.commit_snapshot_candidate` | Planner submission handler | Commit the versioned, unfrozen section/question candidate manifest. |
| `preparation.record_gate_result` | Deterministic runner | Record validation outcomes and bounded warnings. |
| `preparation.mark_ready_for_approval` | Deterministic runner | Transition completed preparation to staff review after all gates pass. |

Example idempotency scopes:

```text
capture resource:
  workflow:<workflow_id>:source:<normalized_url_hash>:fetch-policy:<version>

company profile:
  workflow:<workflow_id>:task:research-company:proposal:<prompt_version>

reference candidate:
  workflow:<workflow_id>:candidate:<canonical_url_hash>

reference processing:
  reference:<reference_id>:processor:<processor_version>

reference selection:
  workflow:<workflow_id>:selection:<selection_policy_version>

snapshot candidate:
  workflow:<workflow_id>:snapshot:<manifest_version>:<prompt_version>

ready gate:
  workflow:<workflow_id>:ready:<projection_version>
```

A repeated action returns or reconciles the canonical result. Global `reference_fdds` additionally rely on Laravel's canonical-URL and content-hash uniqueness because two customer-scoped workflows may discover the same document concurrently.

## Reference-document child workflow

New reference FDDs are processed outside the curator's Pi activation:

```text
candidate accepted
→ governed download/capture
→ type, size, redirect, and security checks
→ immutable checksum and object-storage write
→ canonical URL/content deduplication
→ bounded PDF/text extraction
→ metadata and suitability checks
→ ready or rejected processing state
```

This is a deterministic Restate child workflow unless a later approved extraction requirement specifically needs a bounded model activation. The curator does not hold an activation open while documents process.

If a candidate fails, the runner recalculates the deficit. It may invoke one additional bounded curator activation within budget; otherwise it blocks for operator retry.

## Deterministic gates

### Company-research gate

Requires:

- at least one successfully captured authoritative company source, normally the supplied website;
- a bounded company summary linked to evidence;
- one active seeded industry selection;
- source references for material claims; and
- explicit warnings for inaccessible, conflicting, or weak sources.

If the supplied website is unavailable, the researcher may use other public sources, but the gate records a review warning.

### Reference-selection gate

Requires:

- exactly five distinct canonical reference FDDs;
- ready/accepted processing state;
- distinct content hashes when available;
- immutable pinned checksum/version;
- same-industry selection where available;
- a documented closely-related-industry rationale for every fallback; and
- no unresolved security or suitability rejection.

### Snapshot gate

Requires:

- unique stable section and question keys;
- valid ordering and parent-section references;
- required baseline FDD coverage from the versioned manifest;
- supported answer shapes and input modes;
- no unsupported widget/tool types;
- no duplicated required question coverage without rationale;
- safety flags for attorney/CPA/API-only requirements;
- no generated values where the requirement manifest prohibits model generation;
- at least one usable Operations Manual section/question group when required by product configuration; and
- complete prompt, policy, manifest, and selected-reference version metadata.

### Preparation-ready gate

Requires all prior tasks and gates to be complete, exactly five selected references, one valid candidate snapshot, no unresolved terminal errors, and a complete staff-review projection.

It transitions the customer to `awaiting_preparation_approval`; it does not freeze the snapshot or send the invitation.

## Restate durability boundaries

Restate wraps completed operations and bounded activations, not tokens, provider streams, Pi objects, or hidden reasoning.

Durable boundaries include:

- preparation workflow invocation;
- task/phase advancement;
- activation invocation result;
- child reference-processing invocation/result;
- retry/backoff timers;
- wait for operator retry or cancellation signal; and
- terminal workflow completion/cancellation.

A Node crash inside an activation loses the current in-memory model stream. Restate re-enters the bounded activation from Laravel's latest projection. The re-entry receives a new immutable activation-attempt ID and Langfuse trace. Previously committed actions reconcile through the action ledger and are not duplicated.

The runner must not assume that a completed model response means its effects committed. After every activation, it reads or validates the expected Laravel product records before advancing.

## Retry, waiting, and failure semantics

### Retry levels

1. **Tool-operation retry:** bounded retry for transient search/fetch/provider failures, honoring cancellation and timeout budgets.
2. **Activation re-entry:** Restate re-invokes an interrupted bounded activation. A new attempt/trace reconstructs from Laravel state.
3. **Semantic correction:** the runner may authorize one additional profile activation when a structurally valid model output fails a deterministic content gate.
4. **Operator retry:** a blocked workflow waits for the existing admin retry/cancel command. Retry resumes from current durable state and does not erase completed evidence or actions.

There is no unbounded autonomous retry loop.

### Waiting

A blocked preparation workflow may wait durably for either:

- an admin retry signal, which re-evaluates the current task from persisted state; or
- an admin cancellation signal.

Once preparation reaches `awaiting_preparation_approval`, the Restate preparation run completes. It does not remain open while waiting for staff approval; approval is a separate Laravel business command.

## Cancellation

Cancellation follows the cooperative mechanism in `02`:

1. Laravel records `cancellation_requested` and writes the Restate signal/outbox message.
2. Restate delivers cancellation to the preparation runner.
3. Node aborts active provider/search/fetch work with `AbortController`.
4. The harness checks control before each provider request and tool effect.
5. Laravel rejects subsequent actions for the cancelled workflow.
6. Completed immutable resources/evidence remain recorded and auditable; cancellation does not delete history.
7. The activation reports `cancelled`, and the workflow/customer preparation state becomes terminally cancelled.

## Proposed Initial budgets and stop conditions

Budgets are policy values returned by Laravel, not constants controlled by the model. Initial MVP defaults may be:

| Profile | Activation attempts | Provider turns per attempt | Search calls | Source inspections | Active timeout |
|---|---:|---:|---:|---:|---:|
| `company-researcher` | 1 + 1 correction/re-entry allowance | 6 | 8 | 12 | 120 seconds |
| `reference-fdd-curator` | Up to 2 total while a deficit remains | 6 | 12 total | 15 total | 180 seconds |
| `onboarding-planner` | 1 + 1 correction allowance | 4 | 0 | 0 | 120 seconds |

Initial workflow caps:

- at most 6 actual Pi activation attempts;
- at most 32 provider requests;
- at most 20 public-search calls;
- at most 30 inspected/captured public resources;
- at most 15 minutes of active execution, excluding durable waits and document-processing children; and
- a configurable model/search cost ceiling enforced by Laravel counters.

An activation stops when:

- its profile-specific submission tool succeeds;
- its turn/tool/time/token budget is exhausted;
- cancellation is observed;
- a policy violation occurs; or
- it cannot make progress with the permitted tools and reports `blocked`.

The harness checks remaining budget before every provider request and externally costly tool. External search/document processing costs are recorded as domain counters because they are not native Langfuse generation costs.

## Human approval boundary

Staff reviews through the existing admin customer projection:

- captured company summary and sources;
- proposed industry and warnings;
- exact selected reference FDDs, origin (`reused` or `new`), suitability rationale, and pinned versions;
- generated section/question counts and manifest versions;
- unsupported-source, legal/financial, and low-confidence warnings; and
- workflow/task/activation failure summaries with Langfuse trace links.

`POST /api/v1/admin/customers/{customer}/preparation/approve` must revalidate the ready manifest, freeze the customer-owned section/question snapshot, record the reviewer, advance lifecycle, and dispatch the invitation through Laravel's outbox.

Approval never means that agent-generated factual claims have become customer-confirmed onboarding answers. It approves the preparation structure and research seed used to begin customer onboarding.

The MVP has no generalized preparation editor or rejection workflow. An operator who cannot approve uses the existing preparation retry or cancel command.

## Security invariants

1. Every activation is tied to one customer, workflow, task, profile, permission set, projection version, and budget.
2. Each profile receives only its allowlisted tools and terminal schema.
3. External retrieval permits only public HTTP(S) sources and enforces SSRF, redirect, size, type, timeout, and content policies.
4. Model-provided URLs and identifiers are untrusted input, never authorization.
5. Node and Restate do not access application SQL.
6. All effects pass through idempotent typed Laravel actions.
7. Large content is stored as immutable resources and passed to models only as bounded authorized extracts.
8. Agents cannot approve preparation, freeze snapshots, send invitations, create arbitrary industries, or create arbitrary workflow tasks.
9. Agents do not exchange transcripts; later profiles read the latest Laravel projection.
10. Legal, financial, attorney/CPA, and unsupported-integration constraints in the requirement manifest cannot be overridden by a prompt or tool result.

## Requirements mapping

| Requirement | Design response |
|---|---|
| Research the customer's company and website | Governed search/inspection plus `company-researcher`. |
| Gather other relevant public information | Bounded public search with captured provenance and resource limits. |
| Identify/classify industry | Research proposal constrained to Laravel's active industry catalog and a deterministic evidence gate. |
| Find five similar FDDs | Reuse-first reference resolution, deficit-only curator activation, document processing, and exact-five gate. |
| Avoid repeated scraping and duplicate references | Deterministic library lookup plus canonical URL/content-hash reconciliation. |
| Store FDD metadata and retrieval date | Laravel-owned `reference_fdds` records and immutable resource metadata. |
| Generate customer sections | Versioned baseline/requirement manifest plus bounded onboarding planner. |
| Generate tailored Operations Manual questions | Customer profile and selected-reference context passed to the planner. |
| Reuse existing questions when appropriate | Versioned application-owned baseline definitions; cross-customer Question Bank authoring/promotion remains deferred. |
| Require staff approval before invitation | Workflow stops at `awaiting_preparation_approval`; Laravel approval freezes and dispatches. |
| Survive crashes and retries | Restate runner/activation boundaries plus Laravel idempotent actions and task ledger. |
| Allow cancellation and retry | Existing admin commands signal the durable runner; actions remain authoritatively gated by Laravel. |
| Preserve evidence and auditability | Immutable resources, evidence/claim provenance, action ledger, activation summaries, and trace correlation. |
| Support future acquisition methods | Requirement manifest records preferred/safe methods without granting unsupported MVP tools. |
