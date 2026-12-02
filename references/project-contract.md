# Project contract

A project contract is optional. Create one when the user requests it or when multiple surfaces, shared mutable state, or material architecture decisions need a durable handoff. For simple work, a concise design summary is enough.

Include only the sections that apply to the requested system. For example, omit synchronization when there are no shared writes, GUI selection when no GUI choice is in scope, and generated outputs when none are produced. Do not fill every section just because a template or schema supports it.

Use the minimal starter in [../assets/project-contract.template.yaml](../assets/project-contract.template.yaml) when useful. The schema at [../assets/project-contract.schema.json](../assets/project-contract.schema.json) requires only `version` and a minimal `system` description; included sections retain their own validation. The examples under [../assets/templates](../assets/templates) are optional references.
