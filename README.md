# skill-human-ai-system-builder

Agent skill for designing and implementing systems that humans and AI agents both operate, edit, or maintain when architecture boundaries materially affect the outcome, safety, cost, or human workflow. It adapts the design depth to the request: simple single-surface work can use the existing approach without a contract, extra GUI, synchronization policy, launcher, or full deliverable set.

## Supported environments

- Agent Skills-compatible runners such as Codex and Claude Code
- Any operating system supported by the runner

## Installation

```sh
npx skills add metyatech/skill-human-ai-system-builder --yes --global
```

## Usage

### Claude Code

```text
/human-ai-system-builder
```

### Codex

```text
$human-ai-system-builder
```

## Design approach

The skill first checks whether architecture choices materially affect the requested outcome. It then addresses only relevant boundaries, including shared mutable data, human interface choices, validation, generated outputs, and launch flow. When multiple writers or surfaces can edit the same data, it calls for one canonical source and stale/conflict handling that never silently overwrites work.

## Optional design assets

- Minimal project-contract starter and JSON schema, for requested or useful contracts
- GUI selection guidance and optional native, custom, and hybrid pattern references
- Optional example contracts under `assets/templates/`
- Conditional guidance for canonical stores, synchronization and conflicts, validation and launch, and architectural questions

These assets support relevant decisions; they are not a required artifact bundle.

## Development

Required tools:

- `markdownlint-cli`
- `compose-agentsmd`
- PowerShell 7+

Verification:

```sh
pwsh -File scripts/verify.ps1
```

Regenerate agent guidance:

```sh
compose-agentsmd
```

## Release and publish

This repository is published as a GitHub-hosted skill. Update `SKILL.md`, relevant references, and assets together, run verification, then follow the applicable release process.

## Related documents

- [CONTRIBUTING.md](CONTRIBUTING.md)
- [CHANGELOG.md](CHANGELOG.md)
- [LICENSE](LICENSE)
