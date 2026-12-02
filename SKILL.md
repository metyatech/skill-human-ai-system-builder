---
name: human-ai-system-builder
description: Design or implement systems that humans and AI agents both operate, edit, or maintain when architecture boundaries materially affect the outcome, safety, cost, or human workflow.
---

# Human/AI system builder

Use this skill when a system is shared between human and AI operators and its architecture needs deliberate design. Match the depth of design to the request. Do not turn a simple task on one surface into a system-design exercise.

## Workflow

1. Understand the goal, actors, requested scope, and actual constraints.
2. Decide whether architecture choices materially affect the outcome, safety, cost, or human workflow.
   - If not, use the simplest suitable existing approach. Do not add a contract or extra surfaces.
   - If so, identify only the relevant architecture boundaries.
3. If multiple writers or surfaces can change the same mutable data, choose one canonical source and define the needed stale-state and conflict handling. Never silently overwrite either party's work. If they cannot, do not invent synchronization or conflict machinery.
4. Decide whether a human GUI choice is material. If it is, select native reuse, custom, or hybrid from the real workflow using [references/gui-selection.md](references/gui-selection.md). Otherwise keep the existing surface and do not create a GUI.
5. Add only distinct validation, output, and launch decisions required by the actual workflow. Consult [references/validation-and-launch.md](references/validation-and-launch.md) and other references only when relevant.
6. Create a project contract or other artifact only when requested or materially useful. Include only relevant sections. Otherwise provide a concise design summary.
7. Ask one narrow question only if a material architecture choice remains unresolved. Otherwise state a reasonable assumption and proceed at the requested scope.
8. For implementation requests, produce only the implementation steps or code requested. Do not add scaffolding or features because an example exists.

## Conditional principles

- When multiple representations or writers share mutable data, identify a canonical source and protect changes from stale or conflicting writes.
- Prefer machine-readable, diff-friendly data when it serves the AI workflow and fits the system.
- Reuse the human's existing work surface when it truthfully represents the constraints they need to edit or validate.
- Put validation and diagnostics in the active human work surface when practical and useful.
- Separate generated outputs from canonical data when the system generates outputs.
- Choose a launch entrypoint that fits the actual workflow; a launcher or double-click flow is not a universal default.

## References and assets

Use only the references that apply to the decisions in scope. The [project contract guide](references/project-contract.md), [deliverables guide](references/deliverables.md), [GUI patterns](references/gui-selection.md), and [architecture references](references) are optional design aids.

Use [assets/project-contract.schema.json](assets/project-contract.schema.json) to validate a requested or useful machine-readable contract. Start from [assets/project-contract.template.yaml](assets/project-contract.template.yaml) when helpful; both are optional. The examples under [assets/templates](assets/templates) are optional patterns, not required starting points.
