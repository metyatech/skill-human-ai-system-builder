# Canonical store selection

Choose and document a canonical store when multiple representations, writers, or persistence boundaries make it necessary to keep data consistent. If a task has one surface and no shared mutable state, keep the existing storage approach and do not force a separate store decision.

When a choice is in scope, consider:

- Text-first structured data when direct AI edits, version-control review, or generated outputs make it a good fit.
- A database when records, querying, permissions, or state transitions dominate the human workflow.
- An existing office format when it is itself the required source of truth or an unavoidable external constraint; otherwise treat it as an editing surface or generated output as appropriate.

Map the AI surface, human surface, and any generated outputs to the chosen source only where those surfaces or outputs exist. Do not invent projections or generated artifacts.
