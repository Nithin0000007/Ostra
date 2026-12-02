# Architecture

## Components

| Component | Job |
|-----------|-----|
| Orchestrator (Node/TypeScript) | Receives issues, keeps task state, picks a server, enforces limits, runs the kill switch  |
| Postgres | Stores tasks, states, token and spend counts, audit log  |
| Agent server (OVH VPS, Debian 13) | One per agent. Runs the task containers |
| OpenCode | The agent. Runs the coding loop in the task container, with DeepSeek Flash. |
| DeepSeek Flash | The model |
| Task container (Docker) | A fresh one for each task, deleted afterwards  |
| Reviewer agents (2) | Review the change before the PR is shown to humans (the flow has two reviewers; how they run: TBD) |
| Mattermost | Questions to humans, alerts, kill switch |
| Issue tracker / code host | Issues in, PRs out. GitHub |
| Ansible | Builds and verifies servers  |

## Task states

```
NEW → SPEC → CODING → VERIFYING → REVIEW → PR_OPEN → DONE
```

Any working state can also go to `NEEDS_HUMAN` or `FAILED`.

| State | Meaning |
|-------|---------|
| NEW | Issue received, checked against the repo allowlist |
| SPEC | Agent reads the issue and writes a short plan. Asks a human if unclear |
| CODING | Agent writes code in the task container |
| VERIFYING | Tests, lint and build run. Failures go back to CODING (counts as a retry) |
| REVIEW | Two reviewer agents review. Requested changes go back to CODING (counts as a retry) |
| PR_OPEN | PR is open and waiting for a human to merge |
| DONE | A human merged or closed the PR |
| NEEDS_HUMAN | Agent asked a question in Mattermost and is waiting. Resumes when answered |
| FAILED | Retry, token or sub-agent limit hit, or the kill switch was used. A human is told why. Whether review changes count as retries: TBD |

## Diagram 1 – System overview

```mermaid
flowchart LR
    GH[Issue tracker / code host]
    ORCH[Orchestrator]
    DB[(Postgres)]
    MM[Mattermost]
    subgraph S1[Agent server 1]
        A1[Agent]
        C1[Task container<br/>OpenCode]
    end
    subgraph S2[Agent server 2]
        A2[Agent]
        C2[Task container<br/>OpenCode]
    end
    LLM[DeepSeek Flash]

    GH -- issue assigned --> ORCH
    ORCH <--> DB
    ORCH -- task --> A1
    ORCH -- task --> A2
    A1 --> C1
    A2 --> C2
    C1 --> LLM
    C2 --> LLM
    A1 -- PR --> GH
    A2 -- PR --> GH
    ORCH <-- questions, alerts, kill switch --> MM
```

## Diagram 2 – One issue

```mermaid
stateDiagram-v2
    [*] --> NEW: issue assigned to bot
    NEW --> SPEC: repo on allowlist
    NEW --> FAILED: repo not allowed
    SPEC --> CODING: plan ready
    SPEC --> NEEDS_HUMAN: unclear
    CODING --> VERIFYING: code written
    CODING --> NEEDS_HUMAN: unsure
    VERIFYING --> REVIEW: tests, lint, build pass
    VERIFYING --> CODING: fail (retry, max 2)
    REVIEW --> PR_OPEN: both reviewers OK
    REVIEW --> CODING: changes requested
    PR_OPEN --> DONE: human merges or closes
    NEEDS_HUMAN --> SPEC: human answered
    NEEDS_HUMAN --> CODING: human answered
    NEEDS_HUMAN --> VERIFYING: human answered
    NEEDS_HUMAN --> REVIEW: human answered
    CODING --> FAILED: limit hit or kill switch
    NEEDS_HUMAN --> FAILED: kill switch
    VERIFYING --> NEEDS_HUMAN: unsure
    VERIFYING --> FAILED: retries used up
    REVIEW --> NEEDS_HUMAN: unsure
    REVIEW --> FAILED: retries used up or kill switch
    DONE --> [*]
    FAILED --> [*]
```

## Data flow

1. The orchestrator polls GitHub and finds an issue assigned to the bot [Proposed]. This avoids opening a public port. Webhooks can come later.
2. The orchestrator writes a task row, checks the allowlist, and picks a free server.
3. The agent starts a fresh container, clones the repo, and works.
4. Token and spend use is reported to the orchestrator, which stops the task at the cap.
5. Questions go to Mattermost. The task waits in `NEEDS_HUMAN`.
6. The agent opens the PR. The container is deleted.

## Context management

MVP criterion 2 approach, to be tested in Phase 2:

- The agent keeps a short task file (the plan, decisions, open questions) outside the model window.
- Long outputs (test logs, large files) are summarized or cut before they go to the model.
- Each task starts clean. Nothing carries over from other tasks.
- Sub-agents get only the part of the context they need.
- Test: a task larger than one model window must finish with the key facts intact. Pass/fail rule: TBD.
- Model window size and OpenCode context features: TBD. We have not verified them.
