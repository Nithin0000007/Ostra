# Risks and questions

## Risks

| Risk | Impact | Mitigation |
|------|--------|------------|
| Prompt injection through issue text or repo files | Agent does something it should not | Treat input as untrusted. Container per task, no sudo, repo allowlist, no merge rights. Human reads every PR |
| Agent guesses instead of asking | Wrong code that looks right | Ask-a-human rule. Measure guesses found later. Reviewers check against the issue |
| Cost goes over budget | Unexpected bill | Token cap per task, daily spend cap, spend tracking, kill switch |
| Runaway loops or too many sub-agents | Wasted tokens and time | Max 2 retries, max 3 sub-agents, task time limit (value TBD) |
| Context gets lost on big tasks | Poor or inconsistent code | Task file outside the window, summarized logs, tested in Phase 2 |
| Weak model output (DeepSeek Flash quality on real code) | Many failed or bad PRs | Pilot on low-risk issues first. Measure. Model choice is configurable |
| Secret leak | Access to repos, servers or APIs | Ansible Vault, least access, masked logs, limited tokens, rotation plan |
| Reviewer agents miss problems, or reviewers and coder share blind spots | Bad code reaches a human | Human always merges. Reviewers get different instructions. Measure rejected PRs |
| Human reviewers get tired and approve too fast | Bad code merged | Keep PRs small. Show test and review results on the PR. Track merge-as-is rate |
| One server fails | One agent is lost | Orchestrator reassigns tasks. Servers are rebuilt from Ansible |
| OpenCode changes or breaks | Flow stops | Pin versions. Upgrade on one server first |
| Wrong open-source release (company values or secrets leak) | Exposure | No such values in the repo from day one. Scan in Phase 4 |
| Provider rate limits or outages | Tasks stall | Retry with backoff inside the limits. Alert a human |
| Ansible untested until server access | Setup fails on first real run | Lint and review now. Run on one server first |

## Questions for William

**Money and limits**

1. Does the ~$600/month for 10 agents include model usage, or only the servers? If it includes both, what split did you assume?
2. What is the per-task token cap?
3. What is the daily spend cap?
4. What is the task time limit?

**Access**

5. Please confirm we use OpenCode and not Hermes. Which of the two do you want? If OpenCode alone cannot do the always-on loop, Mattermost questions, sub-agent limits and token reporting, the orchestrator will do those.
6. What exactly does "OpenCode API access" mean: an OpenCode account, or a model key that OpenCode uses?
7. Is the DeepSeek Flash key separate from the OpenCode access?
8. What form does server access take: an OVH account, an API key, or SSH keys on existing servers?
9. Where does Postgres and the orchestrator run?

**Flow**

10. Is the issue tracker and code host GitHub? If not, which?
11. How do issues reach the orchestrator: webhook or polling?
12. Which users can assign the bot?
13. Do reviewer-requested changes count as retries?
14. How do the 2 reviewers differ (different model, different instructions, or both)?
15. Which repos go on the allowlist for the pilot, and which one is the test repo?
16. Which Mattermost channel or channels should the bot use?

**Quality and rollout**

17. What are the targets for the success metrics?
18. What counts as passing the context management test?
19. What are the phase dates?
20. How long should audit logs be kept?
21. Who is the contact if a secret leaks?
22. Which Ansible and ansible-lint versions should we use?
23. What licence for the open-source release?
