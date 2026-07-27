You are right. I over-focused on conventional orchestration and failed to address the architecture you actually asked about. I also agree that adopting Pi-AI without Pi Agent Core would make little sense here.

## My recommendation

**Use Pi Agent Core and Pi-AI as the common agent runtime for both chat and autonomous ingestion. Build a product-specific durable agent runtime around it. Do not use LangGraph as the primary abstraction.**

That means:

- **Pi-AI** for provider/model abstraction.
- **Pi Agent Core** for ReAct loops, tool execution, streaming, steering, context transformation, and agent lifecycle events.
- **Your own persistent workflow state and execution journal** around Pi.
- **OpenTelemetry** for traces, metrics, and failure signals.
- **Domain-specific agents and tools** for gathering and ingesting FDD knowledge.
- LangGraph is not part of the main stack.

This is not “use Pi-AI as an LLM wrapper inside a deterministic job runner.” The autonomous workflow should genuinely be agent-driven: planning, selecting tools, investigating sources, decomposing requirements, resolving conflicting evidence, and deciding what to attempt next.

## How I understand the product

There are two agentic surfaces sharing the same underlying infrastructure.

### 1. Interactive agents

These include:

- One independent conversation per FDD section.
- Shared structured customer knowledge across section conversations.
- Widget-level child conversations.
- Document upload, form, and voice interactions.
- Explicit user confirmation before proposed data becomes authoritative.
- Operations Manual conversations with substantially more shared context.
- Follow-up questioning based on previously collected evidence.

### 2. Autonomous knowledge-ingestion workflows

The system must autonomously work through the information required by the 23 FDD items, using heterogeneous acquisition methods:

- Public web research.
- Registry and USPTO APIs.
- Existing FDD discovery and analysis.
- Uploaded-document extraction.
- Voice transcript processing.
- Benchmark and clause retrieval.
- Financial integrations.
- Entity and employment-history research.
- Cross-document reconciliation.
- Derivation of system-generated items.
- Identification of missing information.
- Escalation to founder, attorney, or CPA when appropriate.

The 23 items are not merely a static pipeline. They form a changing task environment in which:

- Some requirements are already satisfied by existing evidence.
- Some can be inferred or derived.
- Some require further web research.
- Some require document extraction.
- Some produce newly discovered subtasks.
- Some depend on facts collected elsewhere.
- Some must stop and request human input.
- Some prohibit agent-generated values entirely.

That is an appropriate use of autonomous agents.

## Why Pi fits better than LangGraph

### 1. The workflow is data-driven, not topology-driven

A LangGraph implementation would likely turn the FDD requirements into some combination of:

- Nodes representing item processors.
- Conditional edges for acquisition methods.
- Subgraphs for document processing.
- Reducers for shared evidence.
- Interrupt nodes for founder or attorney input.
- Supervisor nodes around ReAct agents.

That can work, but the graph eventually becomes a second representation of the product’s domain state.

The natural abstraction here is instead:

```text
FDD requirement manifest
        ↓
persistent task/evidence ledger
        ↓
supervisor agent selects work
        ↓
specialized agent investigates using tools
        ↓
evidence and claims are validated
        ↓
ledger is updated
        ↓
supervisor replans
```

The workflow structure emerges from the current evidence, unmet requirements, dependencies, and policy constraints. You do not need 23 hardcoded nodes or a graph migration whenever the FDD ingestion policy changes.

### 2. LangGraph saves less than it initially appears to

LangGraph would give you useful primitives:

- Checkpointing.
- Interrupt/resume.
- State transitions.
- Streaming.
- Retry integration.
- Human-in-the-loop support.
- Durable execution semantics.

But you would still need to build the important product-specific parts:

- FDD requirement state.
- Evidence provenance.
- Document lineage.
- Claim confidence.
- Contradiction detection.
- Human confirmation state.
- Legal/financial safety policies.
- Tool idempotency.
- Model evaluation.
- Extraction validation.
- Item completion criteria.
- Domain telemetry.
- Audit reconstruction.

LangGraph saves work primarily in the **generic execution control plane**. It does not solve the difficult FDD ingestion model.

You would then pay for that saving through graph state, reducers, node contracts, checkpoint semantics, and framework-specific control flow.

### 3. Pi provides the agent mechanics you actually need

The attached Pi Agent Core already provides:

- A proper model/tool/response loop.
- Sequential or parallel tool execution.
- Tool argument validation.
- `beforeToolCall` and `afterToolCall` interception.
- Streaming lifecycle events.
- Steering and follow-up queues.
- Custom application message types.
- Context transformation before each provider call.
- Provider switching through Pi-AI.
- Thinking-level configuration.
- Early tool-loop termination.
- Session transcripts and compaction support.
- AgentHarness hooks and save points.

Those are the mechanics needed for both the interactive and autonomous agents. You can build the domain runtime around those mechanics without adopting an unrelated application model.

### 4. One backbone genuinely matters here

Your draft is correct that the chat agent and autonomous agents can share an underlying backbone.

They should share:

- Model registry and provider policy.
- Tool definitions.
- Tool authorization.
- Context construction.
- Evidence retrieval.
- Prompt and policy versioning.
- Agent event model.
- OTel instrumentation.
- Cost and token accounting.
- Evaluation infrastructure.
- Content redaction.
- Failure classification.

The wrappers differ:

```text
Pi Agent Core
├── InteractiveAgentRuntime
│   ├── section sessions
│   ├── widget child sessions
│   └── shared customer knowledge injection
└── AutonomousWorkflowRuntime
    ├── persistent task ledger
    ├── supervisor planning
    ├── specialized workers
    ├── checkpoint/resume
    └── validation and escalation
```

That is meaningful reuse, not merely sharing an LLM SDK.

## The autonomous runtime I would build

### Supervisor agent

The supervisor receives a compact projection of:

- Outstanding FDD requirements.
- Available evidence.
- Failed and attempted actions.
- Dependencies.
- Human-input blockers.
- Confidence and verification state.
- Current budgets and limits.

It decides:

- Which requirement to work on next.
- Whether tasks can run concurrently.
- Which specialized agent profile to invoke.
- Whether existing evidence is sufficient.
- Whether conflicting evidence needs reconciliation.
- Whether to request human input.
- Whether an item can be marked complete.

### Specialized agent profiles

Do not create 23 independent agent implementations. Use a small number of capability profiles:

1. **Research agent**
   - Website traversal.
   - Public-source search.
   - Industry classification.
   - Similar-company and FDD discovery.
   - Registry and trademark research.

2. **Document-ingestion agent**
   - Document classification.
   - Section detection.
   - Extraction.
   - Table processing.
   - Citation and page anchoring.
   - Missing-page and quality checks.

3. **Reconciliation agent**
   - Deduplication.
   - Conflicting-claim analysis.
   - Source precedence.
   - Cross-item consistency checks.
   - Confidence assignment.

4. **Quant agent**
   - Restricted to verified financial sources.
   - Deterministic calculations.
   - No invented or manually entered Item 19 figures.
   - Produces machine-verifiable outputs.

5. **Interactive collection agent**
   - Decides whether chat, form, voice, or document upload is appropriate.
   - Generates follow-up questions.
   - Proposes widget interactions.
   - Waits for explicit confirmation.

Each invocation gets only the tools and policies appropriate to its task.

### Requirement manifest

Represent the 23 items as data rather than workflow source code:

```typescript
interface RequirementDefinition {
  id: string;
  item: number;
  requiredClaims: ClaimDefinition[];
  allowedAcquisitionMethods: AcquisitionMethod[];
  completionPolicy: CompletionPolicy;
  verificationPolicy: VerificationPolicy;
  humanGate?: HumanGate;
  dependencies?: string[];
  prohibitedActions?: string[];
}
```

For example, Item 19 can encode:

- Figures must originate from verified financial snapshots.
- No model-generated numbers.
- No manual numeric claims.
- Methodology text may be model-generated.
- Every statement must reference a specific verified snapshot.

The agent remains autonomous within that policy envelope.

### Persistent runtime state

The transcript must not be the workflow state. Persist at least:

```text
WorkflowRun
RequirementInstance
Task
Attempt
ToolInvocation
Artifact
Evidence
Claim
ClaimSource
Contradiction
HumanInputRequest
Approval
Checkpoint
```

A requirement could move through states such as:

```text
unstarted
collecting
blocked_on_source
blocked_on_human
validating
needs_reconciliation
complete
failed
```

Agents decide how to advance the work. The runtime guarantees that the decisions and resulting side effects survive interruption.

### Bounded activations

Do not run one enormous Pi prompt until all 23 items finish.

Run bounded autonomous activations:

1. Load the current workflow projection.
2. Invoke the supervisor or worker through Pi Agent Core.
3. Permit a bounded number of turns/tool calls.
4. Persist tool results and agent decisions.
5. Validate resulting claims.
6. Checkpoint.
7. Yield or schedule the next activation.

This retains ReAct behavior while making crash recovery and observability manageable.

## The major Pi caveat

The attached `AgentHarness` is **not currently a production-grade durable workflow runtime**.

Its own documentation says:

- Fully durable AgentHarness operation is not currently realistic.
- Durable restoration is a future builder/factory.
- Queues, operation boundaries, provider requests, and tool-call recovery are not yet journaled.
- Semi-durable recovery is still planned.
- Lifecycle and settlement semantics are still being hardened.
- The OpenTelemetry design is a design document, not an implemented integration.

Therefore:

- Use Pi Agent Core for the agent loop.
- Reuse appropriate AgentHarness session facilities for interactive conversations.
- Do not assume AgentHarness persistence provides autonomous workflow durability.
- Put workflow checkpoints and side-effect journaling in your runtime.
- Wrap Pi behind your own interfaces and pin its version.

For autonomous activations, I would likely use the lower-level `runAgentLoop`/`Agent` APIs rather than treating a long-lived `AgentHarness` instance as the durable unit. That still means the product is built on Pi Agent Core—not Pi-AI alone.

## What you must own if you reject LangGraph

This is the unavoidable list:

1. Durable task and attempt state.
2. Checkpoint and resume logic.
3. Worker ownership or leases.
4. Idempotency keys for side-effecting tools.
5. Before/after tool-call journaling.
6. Retry classification and backoff.
7. Human-input suspension and resumption.
8. Workflow and prompt versioning.
9. Concurrency and budget limits.
10. Failure recovery after partial tool execution.
11. OTel span generation and propagation.
12. Evaluation and replay fixtures.

This is substantial, but it is also a relatively stable set of primitives. You do not need to build a general-purpose LangGraph competitor. Build exactly the execution semantics this product needs.

## OpenTelemetry shape

I would instrument this hierarchy:

```text
fdd.workflow.run
├── fdd.workflow.activation
│   ├── fdd.agent.turn
│   │   └── llm.provider.request
│   ├── fdd.tool.call
│   ├── fdd.document.extract
│   ├── fdd.claim.validate
│   └── fdd.checkpoint.commit
└── fdd.human_input.wait
```

Useful attributes include:

- Workflow and requirement IDs.
- FDD item.
- Document and artifact IDs.
- Agent profile.
- Tool name.
- Provider and model.
- Prompt/policy version.
- Attempt number.
- Token and cost usage.
- Evidence count.
- Validation outcome.
- Failure category.

Prompts, documents, tool arguments, and extracted legal content should remain excluded or redacted by default.

LangSmith and Langfuse are not prerequisites for LangGraph, so that sentence in the draft should be corrected. LangGraph can be instrumented independently. The real argument for your own OTel is control over the **domain span model**, not that LangGraph technically forces LangSmith.

## Chat and widget architecture with Pi

Pi’s custom messages and context conversion are a good match:

- Each section gets its own persisted agent session.
- Each widget sub-chat gets a child session.
- Submitted widget data becomes an immutable structured event.
- Unsubmitted widget chat remains outside the section transcript.
- Shared customer claims are retrieved and injected during context construction.
- Entire unrelated section histories are not copied into each prompt.
- Widget rendering can be represented as a custom agent message or structured tool result.

I would not make MCP Apps mandatory for the widget system. Use MCP where external tool portability is valuable, but Pi custom messages plus typed domain tools are already enough for first-party widget interactions. Otherwise, MCP becomes another abstraction layer you may end up fighting.

## Corrections I would make to `agentcore-draft.md`

### Keep

- Pi Agent Core plus Pi-AI as the shared foundation.
- Provider flexibility.
- Maximum control over context and tool exposure.
- Product-specific telemetry.
- Shared infrastructure between interactive and autonomous agents.
- Avoiding LangChain’s broad abstraction stack.

### Change

Replace “custom coding harness” with:

> A domain-specific agent runtime built on Pi Agent Core and Pi-AI, supporting interactive sessions and durable autonomous knowledge-ingestion workflows.

Replace “deterministic workflows” with:

> Autonomous workflows operating inside deterministic safety, persistence, validation, and audit boundaries.

Replace the telemetry argument with:

> OpenTelemetry is used directly so traces and failure signals reflect FDD requirements, evidence, document processing, claims, and human review rather than generic LLM chains.

Explicitly acknowledge:

> Pi Agent Core supplies agent-loop mechanics but does not currently supply all required durable workflow recovery semantics. The product will implement a persistent task/evidence ledger, bounded agent activations, idempotent tools, checkpointing, and recovery around Pi.

## Final verdict

If your only two choices are:

1. LangGraph, or
2. A Pi Agent Core/Pi-AI autonomous runtime with custom state and OTel,

**I would choose Pi.**

LangGraph would get you to an initial checkpointed demo faster, but I expect you would eventually place most of the intelligence inside agent nodes and most of the real state inside your own evidence model. At that point, LangGraph becomes a control-flow shell you have to accommodate rather than the architecture doing the important work.

The decisive requirement is not simply “23 steps.” It is **23 evolving categories of information gathered through heterogeneous, adaptive, evidence-sensitive processes**. A persistent task/evidence ledger plus bounded ReAct agents is a better conceptual fit than encoding the domain as a graph.
