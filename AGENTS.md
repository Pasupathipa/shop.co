# AGENTS.md

Guidance for AI agents working in this repository.

## Repository Status

This repository is in an early/scaffolding state. There is no application
source code yet — no `package.json`, build config, test suite, lint config,
or CI workflows exist. The sections below reflect what is actually present
today. Expand them as the project grows; do not invent commands that don't
exist.

## Directory Overview

| Path             | Description                                                                                          |
|-------------------|-------------------------------------------------------------------------------------------------------|
| `.devcontainer/`  | Dev container definition (`devcontainer.json` + `Dockerfile`) based on `mcr.microsoft.com/devcontainers/base:2.0.4-noble`. No extra tooling installed yet. |

## Setup

No install/build/dev-server commands exist yet (no package manager manifest
or Makefile is present). Once a stack is chosen (e.g. Node/npm, Python, Go),
add the real commands here.

The only environment setup currently defined is the dev container. To work
in a matching environment locally, use any [Dev Containers](https://containers.dev/)
compatible tool to build `.devcontainer/Dockerfile`.

## Tests

No test framework or test files exist yet. Add this section — including the
full-suite command and an example of running a single test — once tests are
introduced.

## Lint / Format

No linter or formatter is configured yet. Add this section once one is
introduced (e.g. ESLint/Prettier, Black/Ruff, gofmt).

## Pull Requests

No CI workflows or PR template exist in this repository yet. Until they are
added, follow standard practice:
- Branch off `main`.
- Keep commit messages short and descriptive of what changed and why.
- Open a PR against `main` and ensure it describes the change clearly.

Update this section with real branch-naming conventions, commit format, and
required CI checks once they are established.
