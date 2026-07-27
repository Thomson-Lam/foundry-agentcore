I agree with the concern, with one qualification:

> Fewer abstractions are better only when you keep the replacement small and product-specific—not when you rebuild a general framework yourself.

## Why the concern is legitimate

Mastra is open source, so it is not literally a black box. But its effective execution path has more layers:

```text
Mastra Agent
→ processors and memory
→ tool wrappers and approval handling
→ AI SDK compatibility layer
→ optional durable-agent workflow
→ snapshot/PubSub/cache machinery
→ storage or Inngest execution
```

That gives Mastra capabilities, but it also means answering apparently simple questions can require understanding multiple subsystems:

- Exactly which messages reached the provider?
- Why was a tool visible during this iteration?
- Which processor changed the context?
- Was a tool skipped, approved, suspended, or replayed?
- Which behavior survived cross-process serialization?
- Did the agent stop because of the model, `stopWhen`, `maxSteps`, a processor, or workflow state?
- Which state belongs to memory versus workflow snapshots versus application storage?

Mastra’s observability can show what happened, but observability is not the same as having a simple execution model.

Pi’s core path is substantially easier to explain:

```text
runAgentLoop
→ transformContext
→ convertToLlm
→ streamFn / Pi-AI provider
→ assistant tool calls
→ validate arguments
→ beforeToolCall
→ execute tools
→ afterToolCall
→ append results
→ shouldStopAfterTurn or repeat
```

That is close to the conceptual ReAct loop and can be read directly in `agent-loop.ts`.

## Why this matters for coding-agent development

Coding agents work best when:

- Control flow is locally inspectable.
- Types are narrow.
- State ownership is explicit.
- There is one obvious execution path.
- Side effects pass through a small number of boundaries.
- Behavior can be changed without understanding a framework’s internal lifecycle.
- Tests can characterize the complete runtime semantics.

A coding agent can reason about a 700–800-line loop and a few product interfaces much more reliably than a platform containing agents, workflows, processors, memory, storage, approval, PubSub, cache, and several AI SDK compatibility generations.

That does not make Mastra poorly designed. It means it optimizes for **capability coverage and time-to-feature**, whereas you are optimizing for **local comprehensibility and semantic control**.

## Pi appears close to the appropriate abstraction floor

Going directly to provider SDKs would give even more control, but then you would own:

- Streaming event normalization.
- Partial tool-argument handling.
- Provider-specific tool-call IDs.
- Assistant/tool-result sequencing.
- Reasoning-block compatibility.
- Model switching.
- Abort and error normalization.
- Usage accounting.
- Cross-provider history conversion.

Those are generic mechanics with little product differentiation. Pi-AI and Pi Agent Core abstract them while leaving the important decisions visible.

That makes Pi a reasonable middle point:

| Layer | Who should own it? |
|---|---|
| Provider wire-protocol differences | Pi-AI |
| Basic model/tool/event loop | Pi Agent Core |
| Context projection | Your Pi adapter |
| Allowed actions | Your policy code |
| Action authorization and effects | Your `ActionExecutor` |
| Evidence, claims, requirements | Your domain |
| Idempotency and action journal | Your runtime |
| Scheduling, leases, retries | Generic infrastructure behind your interface |
| Product completion rules | Your domain |

## The key is not to recreate Mastra around Pi

The wrong outcome would be:

```text
Custom generic workflow DSL
+ custom generic memory framework
+ generic agent registry
+ generic plugin system
+ generic event sourcing engine
+ generic observability abstraction
```

At that point, you would have built a less mature Mastra.

The right runtime can remain much smaller:

```text
InteractiveCoordinator ─┐
                        ├─ AgentActivationPort
IngestionCoordinator  ──┘          │
                                   ▼
                          PiAgentCoreAdapter
                                   │
                     bounded runAgentLoop invocation
                                   │
                           domain ActionExecutor
                                   │
                       evidence/action/task ledger
```

`AgentActivationPort` may need only one principal method:

```typescript
interface AgentActivationPort {
  run(input: ActivationInput): AsyncIterable<ActivationEvent>;
}
```

That is an ownership boundary, not a second agent framework.

## “Control” must be made concrete

To receive the benefit, each activation should make the following inspectable:

- Activation and attempt IDs.
- Exact model and provider.
- Prompt and policy versions.
- Context projection or its redacted snapshot/hash.
- Active tools and schema versions.
- Turn and tool-call budgets.
- Pi lifecycle events.
- Domain action events.
- Evidence and claims produced.
- Stop reason.
- Token usage and cost.
- Failure and retry classification.

Then debugging becomes:

```text
Why did this claim exist?
→ action_completed
→ proposed by activation A
→ based on evidence E1 and E2
→ tool catalog version V
→ policy version P
→ context projection C
```

rather than “the framework resumed a run with some memory.”

## Conditions I would impose on the Pi approach

1. **Use `runAgentLoop` as the principal kernel**, not `AgentHarness` as your workflow runtime.
2. **Keep all Pi imports inside one integration package.**
3. **Pin the exact Pi revision** and upgrade intentionally.
4. **Write behavioral tests against Pi**, including event ordering, blocked tools, aborts, malformed calls, and turn termination.
5. **Persist domain outcomes, not Pi internal state.**
6. **Make tools thin wrappers over `ActionExecutor`.**
7. **Default tool execution to sequential.**
8. **Use deterministic code for scheduling, calculations, approvals, and completion.**
9. **Use agents only where the next action is genuinely uncertain.**
10. **Borrow generic job/lease/storage infrastructure rather than implementing distributed execution from first principles.**

## Bottom line

Your preference is technically defensible and, for this particular product, likely correct.

The strongest argument is not simply “Mastra is too large.” It is:

> Your product’s differentiation lies in context construction, evidence provenance, allowed actions, legal and financial policy, confirmation semantics, and cross-flow knowledge state. A framework cannot own those without becoming entangled with the most important parts of the product.

Pi abstracts the repetitive model/tool mechanics while leaving those decisions exposed. That is likely a better long-term boundary for you than adopting Mastra’s broader execution, memory, workflow, and storage model.

Mastra would be the better choice if your highest priority were shipping durable workflows and approval mechanics quickly. Pi is the better choice if your highest priority is being able to explain, test, alter, and debug the complete agent execution path without negotiating with a platform abstraction.
