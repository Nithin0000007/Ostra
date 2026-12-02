

## Audit logs

[Proposed] Every task records: who assigned it, the repo, state changes, commands run, tokens and spend, questions and answers, and the PR link. Logs go in Postgres. They are not editable by agents. How long to keep them: TBD — question for William.

## Access list

Nothing is needed to review the spec PR. After William approves, I need the items below [Confirmed for 1 and 2]. Same list as `spec.md` section 9.

| # | Access | Scope | Why | Needed by | Status |
|---|--------|-------|-----|-----------|--------|
| 1 | OpenCode API access | Includes the DeepSeek Flash model. Spend limit on the provider side if possible | Coding agent and model | Phase 1 | [Confirmed] |
| 2 | Server access to the OVH VPSes | Form: TBD — question for William. Ansible needs a way in that is not a person's manual SSH | Run Ansible, run agents | Phase 1 | [Confirmed] |
| 3 | Mattermost bot and one channel | Post and read in that channel | Questions, alerts | Phase 2 | [Assumption] |
| 4 | Password manager entry for the vault password | Team access only | Ansible Vault | Phase 1 | [Proposed] |

