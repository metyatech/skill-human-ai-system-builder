# Core principles

Apply these principles when they fit the system and the requested scope:

- When multiple representations or writers share mutable data, identify one canonical source of truth.
- Prefer machine-readable, diff-friendly data for AI edits when it fits the workflow.
- Match the human surface to the real work. Reuse an existing GUI when it truthfully represents layout or other constraints the human must validate.
- Place validation and diagnostics in the active human work surface when practical and useful.
- Make synchronization and stale-write handling explicit only when shared mutable data can be changed through multiple writers or surfaces.
- Keep generated outputs separate from canonical data when outputs are generated.
- Choose a human entrypoint that fits the real workflow; do not add a launcher by default.
