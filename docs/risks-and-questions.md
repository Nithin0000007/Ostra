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

Already decided, so not asked: we use OpenCode (not Hermes), DeepSeek Flash comes through OpenCode, and GitHub is the plan for issues and PRs. Tell us if any of these is wrong.

**Money and limits**

1. Does the ~$600/month for 10 agents include model usage, or only the servers?
2. Does it include the control server for the orchestrator and Postgres? If not, is one extra server OK?
3. What is the per-task token cap?
4. What is the daily spend cap?
5. What is the task time limit?

**Access and deployment**

6. What form does server access take: an OVH account, an API key, or SSH keys on existing servers?
7. Does OpenCode API access need a separate model key, or does it cover DeepSeek Flash?
8. Is the orchestrator on its own control server, or on one of the agent servers? What size?
9. Is there an existing Mattermost we can use? Which channel?
10. Issues: polling (no public port) or webhooks (needs a public HTTPS endpoint)? We propose polling first.
11. Who backs up Postgres, and how?
12. Which GitHub repos go on the allowlist, and which one is the test repo?
13. Which GitHub users can assign the bot?

**Flow**

14. Do reviewer-requested changes count as retries?
15. How do the 2 reviewers differ (different model, different instructions, or both)?

**Quality and rollout**

16. What are the targets for the success metrics?
17. What counts as passing the context management test?
18. What are the phase dates?
19. How long should audit logs be kept?
20. Who is the contact if a secret leaks?
21. Which Ansible and ansible-lint versions should we use?
22. What licence for the open-source release?
