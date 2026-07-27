You are right to challenge me. My previous verdict was too categorical and mirrored your framing too closely.

**Pi is not uniquely implied by the product requirements.** The architecture pattern is much clearer than the framework choice. I would not lock in Pi until it wins a focused bake-off.

## The more accurate architectural conclusion

The best fit is not simply:

> ReAct agent + workflow ledger

It is:

> **A resource-first blackboard/evidence system with policy-constrained, bounded agents. ReAct is one execution strategy inside that system—not the global workflow model.**

That distinction matters.

Your inputs are unknown in advance:

- Zero or many documents.
- Scanned or digital PDFs.
- Complete or partial FDDs.
- Contracts, invoices, resumes, financial statements, menus, spreadsheets, or irrelevant files.
- Conflicting versions.
- Missing provenance.
- Malicious or instruction-like content embedded in documents.
- Facts spread across several sources.
- Requirements that cannot be satisfied without API research or human input.

That does not fit a fixed graph well. But it also should not be handed wholesale to one unconstrained ReAct loop.

## Recommended control model

```text
Resource arrives
    ↓
Normalize and identify resource
    ↓
Create observations, evidence, and candidate claims
    ↓
Update shared knowledge blackboard
    ↓
Determine unsatisfied FDD requirements
    ↓
Compute currently permitted actions
    ↓
Agent selects and performs bounded actions
    ↓
Validate effects and evidence
    ↓
Commit results to ledger
    ↓
Re-evaluate gaps and continue, pause, or escalate
```

The agent is making real autonomous decisions:

- What kind of document is this?
- Which FDD requirements could it satisfy?
- Does it need OCR, table extraction, or visual analysis?
- Are there related documents?
- Which claims conflict?
- Is public research necessary?
- Which source should take precedence?
- Is the information sufficient?
- Should it ask for another document?
- Should it escalate to the founder, attorney, or CPA?
- What should it investigate next?

The surrounding runtime makes those decisions safe, resumable, and auditable.

# Is an action/ontology-based permission system reasonable?

**Yes. I think it is one of the strongest ideas for this product.**

I would call it an **ontology-driven affordance and policy system** rather than merely “tool permissions.”

The runtime should derive which actions are presently available from:

- Agent role.
- Current resource type.
- FDD requirement.
- Existing evidence.
- Provenance.
- Verification status.
- Human approvals.
- Risk category.
- Side-effect classification.
- Budget.
- Tenant/customer scope.

The model should not receive every tool and be instructed to behave. It should only see the actions presently allowed.

## Separate actions from tools

A domain action expresses intent:

```text
classify_resource
extract_claims
investigate_claim
query_business_registry
compare_financial_statements
request_missing_document
request_founder_confirmation
propose_verified_fact
mark_requirement_complete
send_customer_invitation
```

A tool is an implementation mechanism:

```text
PDF parser
OCR service
browser/search provider
USPTO API
registry API
database operation
email provider
```

This separation lets policies operate on stable domain semantics even if implementations change.

For example, `investigate_claim` could use web search, a registry API, or an internal FDD corpus without the supervisor needing to understand the implementation.

## Action definition

A useful initial shape would be:

```typescript
interface ActionDefinition {
  name: string;
  allowedAgentRoles: string[];

  inputSchema: unknown;
  outputSchema: unknown;

  preconditions: PolicyCondition[];
  expectedEffects: EffectDefinition[];
  requiredEvidence?: EvidencePolicy;

  risk: "read" | "propose" | "commit" | "external_side_effect";
  approval?: "none" | "founder" | "internal" | "attorney" | "cpa";

  idempotency: "read_only" | "idempotent" | "non_idempotent";
  retryPolicy: RetryPolicy;

  resourceScopes?: string[];
  requirementScopes?: string[];
  budget?: ActionBudget;
}
```

The execution contract becomes:

```text
Agent proposes action
    ↓
Policy engine authorizes action
    ↓
Runtime records action_started
    ↓
Executor performs action
    ↓
Validator checks postconditions
    ↓
Runtime records action_completed or action_failed
    ↓
Effects are committed to blackboard
```

The model never authorizes itself.

## Use multiple enforcement layers

### 1. Static capabilities

A document-analysis agent cannot send email or alter verified financial records.

### 2. State-dependent preconditions

`mark_requirement_complete` might require:

- Every mandatory claim to exist.
- Every claim to have qualifying evidence.
- No unresolved contradictions.
- Required confirmation to be present.
- Item-specific validation to have passed.

### 3. Provenance constraints

Item 19 figures can only originate from:

```text
source.type = financial_snapshot
source.verified = true
```

The model cannot bypass that with a convincing explanation.

### 4. Approval constraints

A litigation disclosure can be collected and packaged but not finalized without attorney review.

### 5. Scope and budget constraints

A research agent can only investigate the current customer and requirement, with bounded queries, tokens, cost, and elapsed time.

## Avoid building a full semantic reasoner initially

I would not begin with OWL, RDF inference, or a general ontology engine.

Start with typed domain objects and explicit relationships:

```text
Resource
Artifact
Document
DocumentRegion
Entity
Claim
Evidence
Requirement
Task
Action
Decision
Contradiction
Confirmation
Approval
```

Relationships might include:

```text
Evidence SUPPORTS Claim
Evidence CONTRADICTS Claim
Claim SATISFIES Requirement
Claim DERIVED_FROM Claim
Artifact EXTRACTED_FROM Resource
Action PRODUCED Evidence
Confirmation APPROVES Claim
Requirement DEPENDS_ON Requirement
```

That is enough to derive useful affordances without creating an ontology research project.

# Is ReAct actually the right strategy?

**For some parts, yes. For the entire ingestion lifecycle, no.**

Use ReAct where the next action genuinely depends on observations:

- Open-ended public research.
- Understanding unfamiliar documents.
- Discovering related entities.
- Resolving contradictory sources.
- Determining which missing evidence to pursue.
- Following references between documents.
- Deciding when to request human input.
- Repairing failed extraction attempts.

Do not use a ReAct loop where the action is already known:

- OCR a scanned document.
- Split pages.
- Calculate a formula.
- Validate JSON.
- Deduplicate by hash.
- Query a known registry endpoint.
- Verify that Item 19 figures came from approved records.
- Apply deterministic completion criteria.

A good autonomous activation might therefore be:

```text
1. Runtime presents current resources, requirements, and allowed actions.
2. Agent reasons and selects an action.
3. Policy engine authorizes it.
4. Action executes and records evidence.
5. Agent observes the result.
6. Agent selects another action or yields.
7. Runtime checkpoints after a bounded number of turns/actions.
```

This is ReAct, but it is:

- Bounded.
- Policy-constrained.
- Resource-scoped.
- Evidence-producing.
- Externally checkpointed.
- Unable to declare success without validation.

## Prefer a blackboard over agent-to-agent conversation

I would avoid a swarm of agents talking to one another.

Use a shared blackboard:

```text
Resources
Evidence
Claims
Requirements
Contradictions
Tasks
Actions
Approvals
```

Specialized agent activations read a projection of that blackboard and write structured proposals back to it.

This prevents hidden knowledge from becoming trapped inside agent transcripts.

# Why Pi specifically?

The honest answer is:

**Pi is a plausible agent execution kernel, not an obviously superior product platform.**

Its fit comes from a particular combination of properties.

## Where Pi is genuinely strong

From the attached source:

- Very small and understandable ReAct loop.
- Direct control over model context.
- Custom application message types.
- Dynamic context transformation.
- Validated tool calls.
- Parallel and sequential execution.
- Tool-call preflight and postprocessing.
- Steering and follow-up.
- Fine-grained lifecycle events.
- Provider abstraction through Pi-AI.
- Support for proprietary and OpenAI-compatible/self-hosted providers.
- Ability to use the low-level loop without adopting the entire coding-agent application.
- Source is straightforward enough to audit and wrap.

This maps well to the affordance system:

```text
Action catalog        → Pi AgentTool definitions
Permitted actions     → active tools for the current turn
Policy authorization  → beforeToolCall
Effect validation     → afterToolCall
Blackboard projection → transformContext
Action streaming      → Pi lifecycle events
Provider portability  → Pi-AI Models
```

That is a legitimate reason to choose Pi.

## Where Pi is weak

The attached code also shows substantial risk:

- Durable recovery is not implemented.
- The session system is transcript-oriented rather than domain-evidence-oriented.
- Queues and active operations are not durably restored.
- Tool side-effect recovery is still a design proposal.
- AgentHarness lifecycle semantics are still being hardened.
- OTel support is documented as a design, not implemented.
- The API is evolving.
- The ecosystem is much smaller than LangChain/LangGraph.
- You may need to understand and occasionally patch the source.
- There is less existing infrastructure for evaluations, deployment, tracing adapters, and production support.

Therefore, choosing Pi means intentionally accepting ownership of the runtime around the loop.

## When Pi is the correct choice

Choose it if all of these are true:

- Exact control over context and tool exposure is strategically important.
- Provider and self-hosted-model flexibility matter.
- You expect to build a custom policy/evidence runtime regardless of framework.
- You are comfortable pinning versions and wrapping Pi behind your interfaces.
- You do not expect Pi AgentHarness to provide production durability for you.
- Your team can maintain the relatively small integration surface.

## When Pi is not the correct choice

Do not choose it if:

- Minimizing custom execution infrastructure is the highest priority.
- Your team does not want source-level ownership of the agent loop.
- Framework ecosystem and operational tooling matter more than control.
- You want a supported platform rather than an execution kernel.

# Serious alternatives

| Choice | Strongest quality | Main concern here |
|---|---|---|
| **Pi Agent Core + Pi-AI** | Minimal, controllable agent kernel with broad providers | You own durability, policy runtime, and much of observability |
| **LangGraph Functional API** | Checkpointing, interrupts, recovery, ecosystem | State/checkpoint model can still become a control-flow shell around your real evidence model |
| **PydanticAI** | Typed tools, outputs, dependency injection, validation | Python-centric and still needs a durable resource workflow around it |
| **Vercel AI SDK** | Provider abstraction, streaming, UI integration, tool loops | Less suitable as the core of a durable autonomous ingestion system |
| **Mastra** | Integrated TypeScript agent/workflow/observability stack | More framework conventions and abstractions to accept |
| **Temporal + an agent library** | Strongest durable execution semantics | Significant operational/runtime commitment; not itself an agent framework |
| **Direct provider SDKs** | Maximum control and few dependencies | Rebuilding provider normalization and agent mechanics unnecessarily |

LangGraph’s **Functional API** deserves a real comparison. It weakens the objection that everything must be designed as a visible `StateGraph`. It could serve as the durable activation layer while the evidence model remains independent.

That does not automatically make it the winner, but it means “LangGraph forces 23 graph nodes” would be an unfair evaluation.

# My revised recommendation

Do not lock the architecture to “Pi-based workflow engine” yet.

Lock these decisions first:

1. **Resource-first blackboard architecture.**
2. **Evidence and claims are the durable source of truth.**
3. **Append-only action ledger and derived current-state projections.**
4. **Ontology-driven action affordances.**
5. **External policy authorization for every agent action.**
6. **Bounded autonomous activations.**
7. **ReAct only for genuinely adaptive portions.**
8. **Provider-independent agent interface.**
9. **Agent transcripts are not workflow state.**
10. **Framework-specific code sits behind an execution adapter.**

Then compare at least:

- Pi Agent Core + Pi-AI.
- LangGraph Functional API.
- One typed alternative such as PydanticAI if Python is viable.

## Representative bake-off

Use an intentionally hostile ingestion packet:

- One normal searchable FDD.
- One scanned document.
- One vendor contract.
- One spreadsheet.
- One irrelevant document.
- Two documents with conflicting facts.
- One document containing prompt-injection instructions.
- Missing financial evidence.
- One fact requiring public research.
- One requirement requiring human confirmation.

Ask each implementation to:

1. Classify the resources.
2. Discover applicable FDD requirements.
3. Extract cited evidence.
4. Resolve or surface contradictions.
5. Identify missing evidence.
6. Conduct bounded research.
7. Respect Item 19 restrictions.
8. Request human input where necessary.
9. Survive termination after any tool action.
10. Resume without duplicate side effects.

Measure:

- Correct claims and citations.
- Prohibited-action rate.
- Recovery correctness.
- Trace completeness.
- Provider portability.
- Framework-specific state required.
- Amount of custom runtime code.
- Ease of explaining why an action occurred.

## Bottom line

I am confident about **resource-first blackboard + action policy + bounded autonomous agents**.

I am **not** confident enough to say Pi is automatically the correct framework without a bake-off. My previous answer overstated that conclusion.

Pi should win only if you decide that:

> The agent loop must remain a small, replaceable, highly controllable kernel, while the product’s evidence model, action ontology, permissions, durability, and telemetry remain entirely yours.

If that is your desired ownership boundary, Pi is unusually well aligned. If you want the framework to own durable execution and interruptions, LangGraph Functional API or a durable execution system around another agent library may be the more responsible choice.
