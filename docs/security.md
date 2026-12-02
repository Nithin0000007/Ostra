# Security

Status: draft. Nothing is built yet. Everything here is [Proposed] unless marked.

## Isolation

- One agent per server [Confirmed]. A fresh Docker container per task, deleted afterwards.
- The container runs as a non-root user, not privileged, with no Docker socket mounted.
- CPU and memory limits per container. Values: TBD.
- The container may only reach allowed hosts (the model API, the git host). List: TBD.
- The agent user on the server has no sudo.
- Nothing carries over between tasks.

## Secrets

- Secrets are never in the repo. Server secrets live in Ansible Vault. The vault password is in the team password manager.
- Config holds only the names of environment variables, not the values (see `config/example.yaml`).
- The task container gets only what that task needs: a repo-scoped git token and the model key. It gets no vault, no other repos and no company credentials.
- Logs and Mattermost messages must not print secrets.

## Untrusted input

Issue text, comments, repo files and web pages can contain instructions meant to trick the agent. Treat them as data, not commands.

- The agent only works on repos on the allowlist. Only listed users can assign the bot.
- The bot's git token cannot merge, change branch protection or push to the default branch. A human merges.
- The agent cannot deploy or touch production.
- Network limits above reduce what a tricked agent can send out.
- When an instruction in an issue looks odd or goes beyond the task, the agent asks a human in Mattermost.

## Limits and kill switch

Token cap, daily spend cap, retries and sub-agent limits stop a runaway task. A kill switch, usable by listed users in Mattermost, stops all agents. Details in `spec.md` section 6.

## Audit logs

Every task records: who assigned it, the repo, state changes, commands run, tokens and spend, questions and answers, and the PR link. Logs go in Postgres. Agents cannot edit them. How long to keep them: TBD.

## Access we ask for

The scopes are in `access_list.md`. Least privilege: no merge rights, no production, no customer data.
