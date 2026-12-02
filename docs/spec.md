# Ostra – Spec

Status: draft for William's review. Nothing is built yet.

Labels: **[Confirmed]** William decided it. **[Assumption]** we believe it but have not checked. **[Proposed]** our suggestion; William accepts or changes it.

## 1. Summary

1. **What:** An always-on platform. Assign an issue to a bot, and an AI agent writes the code, runs tests, gets two AI reviews, and opens a PR. A human always merges.
2. **Why:** Take routine coding work off people while a human stays in control of what ships.
3. **MVP criteria [Confirmed]:** (1) a working flow from issue to output, (2) good context management, (3) agents ask humans instead of guessing. Plus limits on token use and sub-agent spawning.
4. **Cost:** About $600/month for 10 agents [Confirmed]. Whether that includes model usage: TBD — question for William.
5. **Access needed:** Nothing to review this PR. After approval, William gives OpenCode API access and server access [Confirmed]. Full list in section 9. Where it all runs: section 10.

## 2. Problem and goal

**Problem [Assumption]:** Small, well-defined coding tasks take developer time. Existing AI coding tools need a person watching them, and they tend to guess when unsure.

**Goal:** A team can assign an issue to a bot and get back a tested PR, with no one watching. When the agent is unsure, it asks a person in Mattermost. It stays inside fixed limits on tokens, spend, retries and sub-agents.

**Open-source rule [Confirmed]:** No OPSAVOR-specific values and no secrets in the repo. Company values live in private config outside the repo.

## 3. MVP scope

**In**

- An issue assigned to the bot starts a task.
- An orchestrator picks a free agent server and hands it the task.
- The agent writes code and runs tests, lint and build. They must pass.
- Two reviewer agents review the result.
- The agent opens a PR. A human merges.
- When unsure, the agent asks a human in Mattermost and waits.
- Limits on tokens, spend, retries and sub-agents. A kill switch.
- Ansible sets up a blank Debian 13 server with no manual SSH.

**Out**

- Auto-merge. Humans always merge.
- Repos that are not on the allowlist.
- Production deploys by agents.
- A web UI. Mattermost is the interface.
- Other issue trackers, chat tools or model providers.

## 4. How it works

```
Issue assigned to bot
  → orchestrator picks a free agent server
  → agent writes code (fresh container per task)
  → tests, lint, build must pass
  → 2 reviewer agents
  → PR opened
  → human merges
```

At any step the agent can stop and ask a human in Mattermost. The task waits until someone answers. Task states and diagrams are in `architecture.md`.

## 5. Tech stack

| Part | Choice | Status |
|------|--------|--------|
| Agent | OpenCode. Hermes is not used (one or the other, not both) | [Confirmed] |
| Model | DeepSeek Flash, used through OpenCode | [Confirmed] |
| Servers | OVH VPS, blank Debian 13, 4 cores, 8 GB, one agent each | [Confirmed] |
| Chat | Mattermost | [Confirmed] |
| Orchestrator | Node/TypeScript. Temporal later only if needed | [Proposed] |
| State | Postgres | [Proposed] |
| Task isolation | A fresh Docker container per task | [Proposed] |
| Server setup | Ansible | [Proposed] |
| Issue tracker and code host | GitHub (GitHub Issues, PRs on GitHub) | [Proposed] |
| Fleet size | 2 agent servers first, 10 after a pilot | [Proposed] |

## 6. Guardrails

All values are set in `config/example.yaml`.

| Guardrail | Rule | Status |
|-----------|------|--------|
| Human merge | Agents cannot merge. The bot's permissions must not allow it. | [Proposed] |
| Ask, don't guess | If unsure, ask in Mattermost and wait. | [Confirmed] |
| Retries | Max 2 per task, then the task fails and a human is told. | [Proposed] |
| Sub-agents | Max 3 per task. | [Proposed] |
| Token cap | Per-task cap. The task stops at the cap. Value: TBD — question for William. | [Proposed] |
| Daily spend cap | New tasks pause at the cap. Value: TBD — question for William. | [Proposed] |
| Kill switch | One action stops all agents. | [Proposed] |
| Repo allowlist | Agents only work on listed repos. | [Proposed] |
| Quality gate | Tests, lint and build pass before review. | [Confirmed] |

Isolation, secrets and untrusted input are in `security.md`.

## 7. Phases

No dates. Timing: TBD — question for William.

**Phase 1 – One issue to one PR.** One agent server, orchestrator skeleton, Postgres, one test repo.
*Done when:*
- An issue assigned to the bot ends as an open PR with no manual steps.
- Tests, lint and build ran in the task and passed.
- The task and its result are stored in Postgres.
- The server was built from blank Debian 13 using only Ansible.

**Phase 2 – Safe and sensible.** Ask-a-human flow, context management, limits, kill switch, repo allowlist.
*Done when:*
- On an unclear issue the agent asks in Mattermost, stops, and continues only after a human answers.
- A task that hits the token cap, retry limit or sub-agent limit stops and says why.
- The daily spend cap stops new tasks.
- The kill switch stops all running tasks.
- A repo not on the allowlist is refused.
- The context approach is written down and tested on a task larger than one model window.

**Phase 3 – Review and pilot.** Two reviewers, a second server, a pilot on low-risk real issues chosen by William.
*Done when:*
- Every PR has two reviewer results before a human sees it.
- Two tasks run in parallel on two servers.
- Pilot metrics (section 8) are collected and shown to William.
- William decides on scaling.

**Phase 4 – Scale and open-source prep.** Up to 10 servers if approved, monitoring, repo audit, outside docs.
*Done when:*
- The agreed number of servers runs from the same Ansible code.
- Monthly cost is tracked against the budget.
- A scan finds no secrets and no OPSAVOR-specific values in the repo.
- A new person can follow the README on a blank server and get a working agent.

## 8. Success metrics

Targets are TBD — question for William. We have no baseline until the pilot.

| MVP criterion | How we measure |
|---------------|----------------|
| 1. Issue to output | Share of assigned issues that end as a PR with no manual help. |
| 2. Context management | Tokens per task. A sample of tasks reviewed for lost facts. |
| 3. Asks, doesn't guess | Questions asked. Share rated useful by humans. Merged PRs later found wrong because the agent guessed. |

Also tracked: cost per merged PR, monthly spend vs budget, tasks stopped by a limit, PRs merged as-is / changed / rejected, time from issue to PR.

## 9. Access needed to continue

Nothing is needed to review this PR. After William approves it, this is what I need, in the order I need it. Scopes and reasons are in `security.md`.

| # | Access | Used for | Needed by | Status |
|---|--------|----------|-----------|--------|
| 1 | OpenCode API access (includes the DeepSeek Flash model) | The coding agent and the model | Phase 1 | [Confirmed] |
| 2 | Server access to the OVH VPSes | Running Ansible, running agents | Phase 1 | [Confirmed]. Form (OVH account, API key or SSH key): TBD — question for William |
| 3 | GitHub bot account or app, and one test repo | Reading issues, pushing branches, opening PRs. No merge or admin rights | Phase 1 | [Proposed] |
| 4 | Mattermost bot and one channel | Questions to humans, alerts, kill switch | Phase 2 | [Assumption] |
| 5 | A shared place for the Ansible Vault password (password manager) | Server secrets | Phase 1 | [Proposed] |

Not needed: production systems, customer data, merge rights.

## 10. Where and how it is deployed

[Proposed] unless marked. More detail in `deployment.md`.

| Part | Where it runs | Status |
|------|---------------|--------|
| Agent servers | OVH VPSes, blank Debian 13, 4 cores, 8 GB, one agent each. 2 first, 10 after the pilot | [Confirmed] for the servers. Count is [Proposed] |
| Task containers | Docker on each agent server, one per task | [Proposed] |
| Orchestrator and Postgres | One more OVH VPS (a "control server"), separate from the agents. Size: TBD — question for William | [Proposed] |
| Mattermost | William's existing Mattermost. TBD — question for William | [Assumption] |
| Code, issues, PRs | GitHub (hosted) | [Proposed] |
| Model | DeepSeek Flash through OpenCode. Outbound calls only | [Confirmed] |

**How:**
- Ansible builds every server from blank Debian 13. Nobody logs in to set things up by hand.
- Secrets sit in Ansible Vault. They are never in the repo.
- To add an agent, add a host to the inventory and run Ansible again.
- To find new issues, the orchestrator polls GitHub for the first version. This avoids opening a public port. Webhooks can come later. TBD — question for William.
- The control server is an extra cost. Whether it fits in the $600/month: TBD — question for William.
