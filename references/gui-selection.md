# GUI selection

Choose a GUI pattern only when the human-facing interface is a material design decision. If the request can use the existing human surface, keep it; do not introduce a GUI or select a pattern just to complete a checklist.

When a choice is needed, assess the human's actual editing and review workflow:

- Choose `native-gui-reuse` when an existing application is the truthful place to edit or validate important constraints such as layout, wrapping, print, or spreadsheet behavior.
- Choose `custom-gui` when the task centers on search, filtering, approvals, records, or workflow and no existing application is a natural human surface.
- Choose `hybrid-gui` when both an existing editing surface and a separate management view serve distinct, material needs.

Do not add a dashboard, launcher, or conflict resolver unless the workflow needs it. The optional pattern references are [native GUI reuse](pattern-native-gui-reuse.md), [custom GUI](pattern-custom-gui.md), and [hybrid GUI](pattern-hybrid-gui.md).
