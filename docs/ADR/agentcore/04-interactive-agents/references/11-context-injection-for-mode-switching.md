## Recommendation

**No: `/tree` is not needed for the MVP’s section management, and it should not be the Pi↔Vapi context bridge.**

Pi may retain its underlying tree-capable session format, but branching should remain an internal Pi capability rather than a product-level architecture.

## Why sections are not branches

`spec.md` requires:

- One independent conversation thread per section.
- Returning to a section exactly where the user left it.
- Shared confirmed customer knowledge across sections.
- More proactive cross-section knowledge for Operations Manual sections.

That maps naturally to:

```text
Section A → conversation/session A
Section B → conversation/session B
Section C → conversation/session C
```

It does not map naturally to:

```text
One session
├── branch for Section A
├── branch for Section B
└── branch for Section C
```

Pi `/tree` represents **alternative histories from a common earlier point**. Sections are concurrent product conversations, not mutually exclusive alternatives.

Using branches for sections would create avoidable questions:

- Which branch is authoritative?
- Does navigating to Section B abandon Section A?
- Should branch summaries leak Section A’s transcript into Section B?
- How does Vapi identify or reproduce a Pi branch?
- What happens when two section branches update shared knowledge?
- How does Laravel progress reporting interpret the active leaf?

Separate section sessions avoid all of these.

Also, the specification requires corrections to append a new interaction/widget containing prior values. It does not require rewinding and replacing conversation history.

## What `/tree` actually provides

Pi’s current implementation stores JSONL entries with `id` and `parentId`. `/tree`:

- Moves the active leaf to an earlier entry.
- Creates an alternative continuation.
- Preserves abandoned branches.
- Can summarize the branch being left.
- Reconstructs context only from the selected root-to-leaf path.

The current SDK does not expose a separate `TreeManager`. Tree operations belong to:

- `SessionManager`
- `AgentSession.navigateTree()`

Relevant APIs include:

```typescript
sessionManager.getBranch()
sessionManager.getTree()
sessionManager.branch(entryId)
sessionManager.branchWithSummary(entryId, summary)
sessionManager.buildSessionContext()
session.navigateTree(entryId)
```

Creating a separate `TreeManager` would likely duplicate existing Pi behavior.

## Recommended session topology

```text
Customer
├── SectionConversation A
│   ├── Pi session artifact
│   ├── Vapi call artifacts
│   └── current context handoff cursor
│
├── SectionConversation B
│   ├── Pi session artifact
│   ├── Vapi call artifacts
│   └── current context handoff cursor
│
└── Shared confirmed customer knowledge
    └── Laravel projection available to every section
```

Each section uses the same Pi/Vapi harness implementations with different:

- Section identity.
- Instructions and questions.
- Conversation/session IDs.
- Relevant customer knowledge.
- Current progress.

The specification requires distinct conversation state, not necessarily a separately implemented agent class for every section.

## Pi↔Vapi context management

Use a provider-neutral **section context projection**, not the Pi tree.

For example:

```typescript
interface SectionAgentContext {
  sectionId: string;
  conversationId: string;
  contextVersion: number;

  sectionInstructions: string;
  currentObjective: string;
  conversationSummary: string;
  recentMessages: NormalizedMessage[];

  confirmedKnowledge: ConfirmedFact[];
  completedDomainResults: DomainResult[];

  piSessionId?: string;
  piLeafId?: string;
  vapiCallId?: string;
}
```

The Pi leaf and Vapi call IDs are cursors/provenance, not the context itself.

### Pi → Vapi

1. Finish and checkpoint the active Pi turn.
2. Read the current Pi active path—not every branch.
3. Normalize recent user/assistant messages.
4. Flatten relevant tool outcomes into semantic facts/results.
5. Include the rolling section summary.
6. Add confirmed Laravel knowledge.
7. Start Vapi with that bounded context.

Do not send Vapi:

- Abandoned Pi branches.
- Raw Pi tool-call pairing.
- Compaction implementation details.
- Internal reasoning.
- The entire unbounded JSONL file.

### Vapi → Pi

1. Reach a stable Vapi speech/tool boundary.
2. Capture finalized Vapi messages or transcript.
3. Update the section summary/context projection.
4. Append the normalized voice interaction to the current Pi leaf.
5. Append any authoritative Laravel widget result.
6. Start the next Pi turn.

If using Pi session entries, use a message type that participates in model context—such as an application/custom message. Pi `custom` entries alone do **not** enter LLM context; `custom_message` entries do.

## Where Pi’s tree remains useful

The underlying tree can still help internally:

| Use case | Use tree? |
|---|---|
| Separate product sections | No |
| Pi↔Vapi mode switching | No |
| User correction to confirmed information | No; append a correction/version |
| Shared knowledge across sections | No; use Laravel projection |
| Context-window management | Use compaction/rolling summaries |
| Internal retry from last completed Pi turn | Potentially |
| Debugging alternative agent responses | Potentially |
| Admin/developer replay and inspection | Potentially |
| User-facing navigation between branches | Not for MVP |

For a failed or retried Pi turn, the JSONL tree can preserve an abandoned attempt while the application selects one active continuation. That is an internal recovery/audit detail; it does not justify exposing `/tree` or making branches domain state.

## Bottom line

- **One Pi session/conversation per section:** yes.
- **Reuse Pi’s normal `SessionManager`:** yes.
- **Implement product-facing `/tree`:** no.
- **Create a custom `TreeManager`:** no.
- **Use the Pi tree to bridge Pi and Vapi:** no.
- **Use a normalized section-context projection:** yes.
- **Allow the Pi artifact to remain tree-capable internally:** yes.

The note in `02-agentcore-durable-architecture/README.md` suggesting `/tree` for “controlled section management” should therefore be reconsidered: `/tree` is useful for alternative histories, not for modeling independent product sections or cross-runtime voice/text continuity.
