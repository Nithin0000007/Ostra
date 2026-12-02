# Security

Labels: **[Confirmed]**, **[Assumption]**, **[Proposed]**.

## Isolation

- **Agent user without sudo [Proposed].** Agents run as a normal user. It has no sudo and cannot change the server. Only Ansible does that.
- **A Docker container per task [Proposed].** Fresh for each task and deleted afterwards. Nothing carries over between tasks.
- **Container limits [Proposed].** CPU and memory limits, no privileged mode, no Docker socket inside, a non-root user. Exact values: TBD — question for William.
- **Network [Proposed].** The container may reach only what it needs (the git host, the model API, package registries). A full list: TBD — question for William.
- **One agent per server [Confirmed].** A problem on one server does not touch the others.

## Secrets

- **Never in the repo [Confirmed].**
- **Ansible Vault [Proposed].** Server secrets are stored in an encrypted vault file kept outside the repo. The vault password is shared with the team through a password manager, not through chat or git.
- **Least access.** A task container only gets the secrets that task needs. The model key stays on the server and is not given to untrusted code where that can be avoided. How: TBD — question for William.
- **Bot tokens are limited [Proposed].** The git token can push branches and open PRs. It cannot merge, change branch protection, or reach repos off the allowlist.
- **Logs must not contain secrets.** Secrets are masked before logging.
- **Leak plan:** rotate the secret, check the audit log, and tell William. TBD — question for William: who is the contact.

## Untrusted input

Issue text, comments, repo files, test output and web pages can all contain instructions meant to trick the agent (prompt injection).

- **Issue text is data, not instructions [Proposed].** The agent treats it as a request to evaluate. It never treats it as commands for the system.
- **Who can assign the bot [Proposed].** Only listed users. The list is TBD — question for William.
- **The agent cannot reach what it should not.** Even a tricked agent is boxed in: no sudo, a throwaway container, a repo allowlist, no merge rights, and token and spend caps.
- **Humans are the last gate [Confirmed].** A person reads the PR before merging. Reviewers should watch for changes to CI files, dependencies, and scripts.
- **Suspicious tasks [Proposed].** If the agent sees instructions that don't fit the issue, it stops and asks a human in Mattermost.

## Audit logs

[Proposed] Every task records: who assigned it, the repo, state changes, commands run, tokens and spend, questions and answers, and the PR link. Logs go in Postgres. They are not editable by agents. How long to keep them: TBD — question for William.

## Access list

Nothing is needed to review the spec PR. After William approves, I need the items below [Confirmed for 1 and 2]. Same list as `spec.md` section 9.

| # | Access | Scope | Why | Needed by | Status |
|---|--------|-------|-----|-----------|--------|
| 1 | OpenCode API access | Includes the DeepSeek Flash model. Spend limit on the provider side if possible | Coding agent and model | Phase 1 | [Confirmed] |
| 2 | Server access to the OVH VPSes | Form: TBD — question for William. Ansible needs a way in that is not a person's manual SSH | Run Ansible, run agents | Phase 1 | [Confirmed] |
| 3 | GitHub bot account or app, and a test repo | Read repos on the allowlist, read issues, push branches, open PRs. No merge, no admin | Issues in, PRs out | Phase 1 | [Proposed] |
| 4 | Mattermost bot and one channel | Post and read in that channel | Questions, alerts | Phase 2 | [Assumption] |
| 5 | Password manager entry for the vault password | Team access only | Ansible Vault | Phase 1 | [Proposed] |

I do not need: access to production systems, customer data, or merge rights.
