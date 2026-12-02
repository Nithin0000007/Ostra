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

For William to provide after he approves the spec [Confirmed]: OpenCode API access and server access. The rest is [Assumption] until William confirms.

| Access | Scope | Why | Status |
|--------|-------|-----|--------|
| OpenCode API access | Minimum needed to run the coding agent | Coding agent | [Confirmed] |
| Server access to the OVH VPSes | Exact form: TBD — question for William. Ansible needs a way in that does not use a person's manual SSH | Run Ansible, run agents | [Confirmed] |
| DeepSeek Flash API key | Spend limit set on the provider side if possible | Model | TBD — question for William (may be covered by the OpenCode access) |
| Git host bot identity | Read repos on the allowlist, push branches, open PRs. No merge, no admin | Issues in, PRs out | [Assumption] |
| A test repo | A repo where agents can be tried safely | Phases 1–2 | [Assumption] |
| Mattermost bot and a channel | Post and read in one channel | Questions, alerts | [Assumption] |
| Place for the vault password | Password manager | Ansible Vault | [Proposed] |

I do not need: access to production systems, customer data, or merge rights.
