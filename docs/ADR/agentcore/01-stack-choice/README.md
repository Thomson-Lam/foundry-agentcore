# AgentCore Architectural Decisions 

This architecture decision record details framework choice and rationale regarding designing and building the core product revolving around Foundry's core FDD drafting product workflow.

## decisions

- Use `pi-agent-core` with `pi-ai` served with Node through Typescript and Zod for API requests.
- build a custom harness around `pi-agent-core`, treat `pi-agent-core` as a managed agent runtime under our wrapper. This custom harness is limited to:
  - A bounded runner 
  - Running agent loops and workflows tailored to our use cases while sharing the same underlying backbone runtime 
  - Action authorization & execution 
  - Deeper integration with our infrastructure 
- **abandon MCP Apps** in favor of custom widgets (see `04-interactive-agents/`)
- pin a working version of both `pi-agent-core` and `pi-ai` and use them.

`pi-agent-core` slightly compromises initial time to feature compared to other agent platforms like Mastra or LangGraph because we need to build a thin domain-specific runtime around it tailored to our use case.

With a three-week implementation window, the expected savings from adopting a broader framework do not outweigh the longer-term cost of embedding its workflow, memory, and state assumptions into the product. The additional initial work is deliberately limited to a thin Pi adapter and product-specific execution boundaries, not a general workflow platform.

We are not building a general agent framework. We simply want to own the product specific abstractions such that the agentic system can introduce value and faster and better development iteration speed and quality in production while borrowing the smallest convenient primitives, instead of being forced to use an abstraction of a general agent framework to dictate how we build our agents and automation workflows for users.

For a serious product beyond a simple demo, owning rather than importing the agent harness from a library is the right call given the easier performance optimization and the transparency gains.

## goals 

Our goal is to use the smallest practical agent abstraction, one that provides reusable model, tool, streaming and provider mechanics while leaving context construction, action authorization, evidence handling, persistence and stopping policies under direct application control. This enables us to:

1. minimize friction when product requirements differ from framework assumptions (we are very likely going to be building a framework/code around a specialized operation model with 2 different agentic interfaces anyways, so there is diminishing returns in not owning the tool we use to build it)
2. make agent behavior, cost, and performance easier to inspect and optimize by making them directly observable and optimizable rather than an imported dependency (ie. going through 5 Mastra subsystems to understand agent behavior vs reading everything in a codebase you are familiar with directly), by using the most simplest, least opinionated, and directly understandable codebase: "Consistently, the most successful implementations use simple, composable patterns rather than complex frameworks" - [Anthropic](https://www.anthropic.com/engineering/building-effective-agents)
3. decouple the infra from the agent runtime - keep the resource and action operating model independent from the execution harness (and we treat the agent runtime like a simple function we manage the lifecycle of on the backend for our use cases), such that:

> The agent loop must remain a small, direct and simple, replaceable, **highly controllable** kernel, while the product’s evidence model, action ontology, permissions, durability, and telemetry remain entirely yours.

This choice was made because this is the most composable and likely the best design when it comes to building and integrating agents into the product without requiring large refactors and overhauls down the line.

4. use the same bounded ReAct agent to support both adaptive & variable input document ingestion and interactive section and widget conversations without introducing 2 different frameworks or different execution semantics

## rationale for goals

There are 2 agentic surfaces that can share the same underlying infra.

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

Because the 23 items are not merely a static pipeline and form a changing task environment in which:

- Some requirements are already satisfied by existing evidence.
- Some can be inferred or derived.
- Some require further web research.
- Some require document extraction.
- Some produce newly discovered subtasks.
- Some depend on facts collected elsewhere.
- Some must stop and request human input.
- Some prohibit agent-generated values entirely.

This justifies the use of bounded autonomous agents with the appropriate policy based action scopes, sandboxing, guardrails and telemetry, rather than a fully static and deterministic workflow where the incoming data and schema is fully locked down and almost always guaranteed to be the same.

## runtime rationale 

Building a low maintenance cost agent framework in PHP to serve is out of scope for us, so our viable options are between Node and Python for an agent runtime. Node was chosen over Python because:

1. Node supports high-concurrency, non-blocking I/O for agent harnesses which are 99% I/O bound, vs. Python which due to the GIL, needs `asyncio`.
2. Native JSON support with mature E2E compile-time and runtime type safety (Typescript + Zod).
3. Both the frontend and agent runtime can use the same language and runtime, which reduces unknowns.

## framework rationale 

- core OpenAI, Anthropic SDKs and Google ADK are ruled out as the common runtime because they would require us to implement and maintain provider-specific streaming, tool call, reasoning, error, and message-commpatibility behavior Pi-AI already normalizes.
- Langchain, Railtown, Mastra and CrewAI are ruled out due to strong abstractions and assumptions regarding the operation model; committing to a framework with strong opinions makes it hard to build the product further at the cost of faster MVP time.
- Vercel AI SDK was considered but ultimately not chosen because they introduce their own streaming protocol, and is geared towards quick time to feature for single session AI agents rather than long running agents with custom widgets.

## Pi vs LangGraph

Pi fits better than Langgraph because the workflow is data-driven rather than topology-driven:

1) A LangGraph implementation would likely turn the FDD requirements into some combination of:

- Nodes representing item processors.
- Conditional edges for acquisition methods.
- Subgraphs for document processing.
- Reducers for shared evidence.
- Interrupt nodes for founder or attorney input.
- Supervisor nodes around ReAct agents.

Which will definitely work out of the box initially. But the graph eventually becomes a second representation of the product’s domain state.

The best abstraction for our use case should instead be:

```text
FDD requirement manifest
        ↓
persistent task/evidence ledger
        ↓
work allocation
        ↓
bounded agent investigates using tools
        ↓
evidence and claims are validated
        ↓
ledger is updated
        ↓
supervisor replans
```

The workflow structure emerges from the current evidence, unmet requirements, dependencies, and policy constraints. We do not need 23 hardcoded nodes or a graph migration whenever the FDD ingestion policy changes.

2) While LangGraph would save some initial bootstrapping work with some primitives like checkpointing, interrupt and resumption, state transitions, streaming, retry integration, HITL support, and durable execution semantics, we would still need to build the core product specific parts and additionally build around LangGraph's execution and state management model:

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

LangGraph would get us to an initial checkpointed demo faster, but we would eventually place most of the intelligence inside agent nodes and most of the real state inside our own evidence model or data storage. At that point, LangGraph becomes a control-flow shell we have to accommodate rather than the architecture doing the important work.

3) Pi actually provides the agentic mechanics we need. `pi-agent-core` provides:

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
- AgentHarness hooks and save points with open durable recovery extensions.

which are the mechanics needed for both the interactive and autonomous agents. We can build the domain runtime around those mechanics without forcefully adopting 2 unrelated application models.

4) Thus, we can apply the `pi-agent-core` in the following manner:

Both the chat agent and the autonomous agentic workflows should be built on the same backbone which is `pi-agent-core`. Beyond simply sharing the same provider LLM SDK, they should also share:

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

And we can represent the 23 items as data rather than workflow source code, and run bounded autonomous runs rather than one giant autonomous background agent.

The only tradeoff is that Pi's `AgentHarness` is not currently a production-grade durable workflow runtime. Pi agent core can supply the execution kernel but not the production workflow durability. Its own documentation states:

- Fully durable AgentHarness operation is currently not implemented and not realistic in the open source version of Pi coding agent.
- Durable restoration is a future builder/factory.
- Queues, operation boundaries, provider requests, and tool-call recovery are not yet journaled.
- Semi-durable recovery is still planned.
- Lifecycle and settlement semantics are still being hardened.
- The OpenTelemetry design is a design document, not an implemented integration.

Thus, we must own the following if we reject Langgraph and other holistic agent frameworks:

1. Durable task and attempt state - tailored to our infra.
2. Checkpoint and resume logic - intended effect.
4. Idempotency keys for side-effecting tools - intended effect.
5. Before/after tool-call journaling - intended effect.
6. Retry classification and backoff - fully managed by our orchestration and runtime.
7. Human-input suspension and resumption - intended effect.
8. Workflow and prompt versioning - which will be simplified and fully owned by us, and is the intended goal.
9. Concurrency and budget limits - this is a governance and runtime problem which our workflow will wrap around and manage. 
10. Failure recovery after partial tool execution - durable execution which we can tailor to our infra.
11. OTel span generation and propagation - completely fine, we can intergate with the admin dashboard for reviewing and handling client outputs and documents.
12. Evaluation and replay fixtures - we can integrate our custom agents for that.

And that actually works in our favor to build our owned agent loop on top of it by:

- Using Pi Agent Core for the agent loop.
- Reusing appropriate AgentHarness session facilities for interactive conversations.
- Not assuming AgentHarness persistence provides autonomous workflow durability.
- Putting workflow checkpoints and side-effect journaling in our runtime.
- Wrapping Pi behind our own interfaces and pin its version.

Since Pi coding agent is fully open and designed to be extensible, we can wrap around `pi-agent-core` with runtime governance and durable execution.

For autonomous activations, we would likely use the lower-level `runAgentLoop`/`Agent` APIs rather than treating a long-lived `AgentHarness` instance as the durable unit. That still means the product is built on Pi Agent Core and not Pi-AI alone.
