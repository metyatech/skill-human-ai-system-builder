# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

- Make system design adaptive to the requested scope, with contracts, GUI choices, synchronization, validation, launch flows, and detailed deliverables only when relevant.
- Keep canonical-source and stale/conflict protections for shared mutable data while removing default synchronization machinery from single-writer workflows.
- Make the contract schema and starter accept a minimal system description while retaining validation for included sections.

## [0.1.0] - Initial release

- Added the initial `human-ai-system-builder` skill.
- Added project contract, GUI selection, and pattern references.
- Added deeper guidance for canonical store selection, sync/conflict, validation/launch, and minimal questions.
- Added reusable example contracts for native GUI reuse, custom GUI, and hybrid GUI patterns.
