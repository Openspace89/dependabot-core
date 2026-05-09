# Dependabot Core AI Agent Instructions

## Purpose

This repo is the open-source Dependabot-Core library. It implements dependency update logic across many ecosystems as a collection of Ruby gems and Docker-powered ecosystem runtimes.

As an AI assistant in this workspace, use the repo's own docs as the authoritative source for build/test workflows, conventions, and review guidance.

## Key Workspace Guidance

- Prefer `README.md`, `CONTRIBUTING.md`, and `NEW_ECOSYSTEMS.md` for workflow, development, and contribution rules.
- This repository is tested and developed inside Docker; do not assume host-native package managers are the right environment.
- For ecosystem work, each top-level directory is a standalone gem with its own `lib/`, `spec/`, and optionally `helpers/`.
- The `common/` directory contains shared abstractions used by all ecosystems.
- The `updater/` directory contains the service layer orchestrator and has its own integration-focused tests.

## How to Run Code and Tests

### Development shell

Use the Docker-based development shell for all runtime work:

```shell
$ bin/docker-dev-shell <ecosystem>
```

Example:

```shell
$ bin/docker-dev-shell go_modules
```

### Run tests for a specific ecosystem

From inside the dev shell:

```shell
[dependabot-core-dev] ~ $ cd <ecosystem> && rspec
```

Example:

```shell
[dependabot-core-dev] ~ $ cd bundler && rspec
```

### Run updater tests

The updater package is tested separately:

```shell
[dependabot-core-dev] ~ $ cd updater && bundle exec rspec
```

### Rebuild Docker images

If you change Dockerfiles or native helpers, rebuild locally using the repo scripts. The root README and ecosystem READMEs document the exact commands.

## Architecture Overview

Dependabot Core is a modular Ruby gem collection that updates dependencies across 20+ ecosystems. Each ecosystem implements the same core interfaces.

### Core Components

Each ecosystem typically provides these classes:
- **FileFetcher**: Downloads dependency files (e.g., `go.mod`, `package.json`)
- **FileParser**: Extracts dependencies from manifest files
- **UpdateChecker**: Determines if updates are available
- **FileUpdater**: Generates updated dependency files
- **MetadataFinder**: Retrieves dependency metadata (GitHub URLs, changelogs)
- **Version**: Handles version comparison logic
- **Requirement**: Parses dependency requirement formats

### Monorepo Structure

- `common/` - Shared base classes and utilities used by all ecosystems
- `{ecosystem}/` - Each directory contains a complete gem (e.g., `go_modules/`, `bundler/`)
- `omnibus/` - Meta-gem that includes all ecosystem gems
- `updater/` - Service layer that orchestrates the update process
- `script/` - Build and development scripts

## Project Conventions

### Error Handling

- Use ecosystem-specific error classes inheriting from `Dependabot::DependabotError`
- Catch native helper failures and wrap them in Ruby exceptions
- Network timeouts and rate limits are handled by shared layers when possible

### File Handling

- Use `Dependabot::DependencyFile` objects rather than raw file content
- Dependency files include `name`, `content`, `directory`, and `type`
- Support both manifests and lockfiles

### Version Comparison

- Implement ecosystem-specific `Version` classes for pre-releases, build metadata, and ecosystem quirks
- Example: `Dependabot::GoModules::Version` handles Go semver with `+incompatible`

### Docker Architecture

Each ecosystem runs in a Docker image layered on top of the updater core image:

```text
dependabot-updater-{ecosystem}
└── dependabot-updater-core
```

All testing and native helper execution should happen inside the Docker development environment.

## Common File Layout

- Main class files: `{ecosystem}/lib/dependabot/{ecosystem}/...`
- Tests: `{ecosystem}/spec/dependabot/{ecosystem}/...`
- Fixtures: `{ecosystem}/spec/fixtures/`
- Native helpers: `{ecosystem}/helpers/`

## Contribution Notes

- Follow the repo's `README.md` and `CONTRIBUTING.md` for PR workflow and test expectations.
- When you update an ecosystem or add new functionality, include or update tests in the appropriate `spec/` tree.
- For new ecosystems, follow `NEW_ECOSYSTEMS.md`.
- After fixing review feedback, resolve review threads on the PR.

## Useful Links

- `README.md` — primary project guide
- `CONTRIBUTING.md` — contribution workflow and commit guidance
- `NEW_ECOSYSTEMS.md` — how to add new ecosystem support
- `updater/README.md` — updater-specific development and testing
