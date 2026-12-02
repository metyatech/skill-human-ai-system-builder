# Domain heuristic: structured documents

Use this guidance for syllabi, forms, spreadsheet-backed documents, and layout-sensitive records when it applies to the request. Do not assume every such task needs a new data store, GUI, validation layer, or generated output.

- Reuse the existing document or spreadsheet application when people must edit or validate layout-sensitive details there.
- Choose a separate structured canonical store only when multiple representations, writers, or persistence needs make it materially useful.
- Keep generated files separate from canonical data only when the system generates them.
- Select `native-gui-reuse` only when that existing application is the truthful human editing or validation surface. Add a custom or hybrid surface only for a distinct workflow need.
