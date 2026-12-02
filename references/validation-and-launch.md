# Validation and launch

Choose validation layers that catch distinct risks in the requested workflow. Do not require live, save-time, build-time, and commit-time checks as a bundle. Prefer useful feedback in the active human work surface when practical; use other locations when they fit the actual task.

Add a validation point only when it prevents or detects a relevant failure, for example:

- while editing, when immediate feedback materially helps;
- before saving or applying changes, when invalid changes must not be accepted;
- during generation or build, when outputs need validation;
- before commit, when repository changes need a distinct gate.

Choose the simplest launch entrypoint that fits the human workflow. Keep the existing editor, command, or application when it works. Add a launcher or double-click flow only when it solves a concrete workflow need. AI can work through its normal request and editing surface unless the task is inherently visual.
