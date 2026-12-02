# Access list

Nothing is needed to review the spec PR. After William approves, I need the items below. Same list as `spec.md` section 9. Scopes and reasons are in `security.md`.

| # | Access | Scope | Why | Needed by | Status |
|---|--------|-------|-----|-----------|--------|
| 1 | OpenCode API access | Includes the DeepSeek Flash model. Spend limit on the provider side if possible | Coding agent and model | Phase 1 | [Confirmed] |
| 2 | Server access to the OVH VPSes | Form: TBD — question for William (Q3). Ansible needs a way in that is not a person's manual SSH | Run Ansible, run agents | Phase 1 | [Confirmed] |
| 3 | GitHub bot account or app, and one test repo | Read issues, push branches, open PRs. No merge or admin rights | Issues in, PRs out | Phase 1 | [Proposed] |
| 4 | Mattermost bot and one channel | Post and read in that channel | Questions, alerts, kill switch | Phase 2 | [Assumption] |
| 5 | Password manager entry for the vault password | Team access only | Ansible Vault | Phase 1 | [Proposed] |

Not needed: production systems, customer data, merge rights.
