## current proposed structure 

1. A user turn is created in SQL with its initiating user/application event.
2. At completion, Node cooperatively checkpoints finalized assistant messages, tool calls/results, and turn status into ordered SQL `conversation_events`.
3. When the conversation closes, a Laravel worker reads events through a fixed sequence, builds an immutable JSON/JSONL artifact, uploads it to object storage, and records its checksum/locator in SQL.

However, **the current ADR does not support immediately deleting those SQL events**. SQL remains authoritative for history, widget reload, recovery, and querying; the blob is a derived archive/export.

You could later add archival pruning:

```text
close conversation
→ generate snapshot through sequence N
→ verify upload/checksum/readability
→ mark artifact complete
→ wait for retention period
→ archive/prune eligible SQL payloads
→ retain IDs, sequence metadata, correlations, and domain audit records
```

Doing so changes the contract: cold history would need to load from object storage rather than SQL. For the initial system, I recommend retaining normalized conversation events in SQL and pruning only telemetry, temporary snapshot jobs, or oversized content already represented by object references. Context compaction for the model is separate from deleting historical records.

We are currently using SQL for:

- Finalized user/assistant messages.
- Tool calls and results.
- Widget payloads.
- Turn status and ordering.
- Conversation recovery and history.

Avoid persisting token deltas, hidden reasoning, or large binary content. Documents, recordings, and oversized outputs still belong in object storage if those features ship.

Later, introduce an archival policy:

```text
closed conversation
→ retention period expires
→ build and verify immutable JSON snapshot
→ record object locator/checksum
→ prune or archive eligible SQL event payloads
```

Do not apply a simple SQL TTL without first producing and validating the archive. Preserve minimal SQL metadata, correlations, and legally required domain/audit records.

For MVP session persistence specifically: **skip blob storage, keep normalized events in SQL, and add archival only when storage volume or retention requirements justify it.**

