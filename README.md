# Ostra

An always-on AI agent platform. Assign an issue to a bot. An agent on its own server writes the code, tests it, gets two AI reviews, and opens a PR. A human always merges. If the agent is unsure, it asks a human in Mattermost instead of guessing.

## Status

**Draft. Nothing is built yet.** This repo currently holds the spec and docs for review. Work that needs servers or API access starts after the spec is approved.

## Docs

| Doc | What it covers |
|-----|----------------|
| [docs/spec.md](docs/spec.md) | Start here. Scope, decisions, phases, guardrails |
| [docs/architecture.md](docs/architecture.md) | Components, task states, diagrams |
| [docs/security.md](docs/security.md) | Isolation, secrets, untrusted input, access list |
| [docs/deployment.md](docs/deployment.md) | Setting up a server with Ansible |
| [docs/risks-and-questions.md](docs/risks-and-questions.md) | Risks and open questions |
| [config/example.yaml](config/example.yaml) | Example config (no secrets) |
