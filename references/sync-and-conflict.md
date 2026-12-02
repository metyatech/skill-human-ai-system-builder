# Sync and conflict

Synchronization decisions apply only when humans, AI agents, or multiple surfaces can modify the same mutable data. With one writer and one surface, use the existing direct workflow; do not add a sync service, refresh protocol, or conflict machinery.

For shared mutable data, define only what the workflow needs:

- Identify one canonical source of truth.
- Specify when each writer's changes reach that source and when other surfaces refresh, if applicable.
- Detect stale state before applying a change based on an older version. A base hash, editor version, or revision identifier can help when appropriate.
- Resolve conflicts without silently overwriting either human or AI work. Make the resolution owner or process explicit when it affects the workflow.
- Regenerate projections or generated outputs only when they exist and are derived from canonical data.
