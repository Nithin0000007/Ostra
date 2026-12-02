# Deployment

How Ansible sets up a blank Debian 13 server with no manual SSH. Nobody logs in to configure it by hand. If a server is wrong, fix the code and re-run it.

> **Status:** `deploy/ansible/` is not in this repo yet, and nothing here has been run. File names below follow the plan (`site.yml`, `verify.yml`, an inventory, a vault) and must be checked against the real files once they are added. Anything marked TBD is a question for William. The first real run happens after William gives server access.

## Where everything runs [Proposed]

```mermaid
flowchart LR
    ME[Control machine<br/>runs Ansible]
    subgraph OVH[OVH, Debian 13]
        CTL[Control server<br/>orchestrator + Postgres]
        A1[Agent server 1<br/>OpenCode + task containers]
        A2[Agent server 2<br/>OpenCode + task containers]
    end
    GH[GitHub]
    MM[Mattermost]
    LLM[DeepSeek Flash via OpenCode]

    ME -- Ansible --> CTL
    ME -- Ansible --> A1
    ME -- Ansible --> A2
    CTL -- polls issues --> GH
    A1 -- PRs --> GH
    A2 -- PRs --> GH
    CTL <--> MM
    A1 --> LLM
    A2 --> LLM
    CTL -- tasks --> A1
    CTL -- tasks --> A2
```

- Agent servers: 4 cores, 8 GB, one agent each [Confirmed]. 2 first, up to 10 later [Proposed].
- Control server: runs the orchestrator and Postgres, separate from the agents. Size and cost: TBD — question for William.
- Mattermost and GitHub are not deployed by us. We connect to them.
- Postgres backups: TBD — question for William.

## What you need

- A machine to run Ansible from (the control machine).
- Ansible and ansible-lint installed there. Versions: TBD — question for William.
- A blank Debian 13 server, reachable by the way William sets up. First-contact access (OVH-provided key or user): TBD — question for William.
- The vault password, from the team password manager.

## 1. Install

```bash
cd deploy/ansible
python3 -m venv .venv && . .venv/bin/activate
pip install ansible ansible-lint
# If the repo has a requirements file for Ansible collections, install it too:
# ansible-galaxy collection install -r requirements.yml   (TBD — check if this file exists)
```

## 2. Inventory

The inventory lists the agent servers. Copy the example inventory (name TBD — check `deploy/ansible/`), then add your servers. Use your own hostnames and addresses. Don't commit real ones.

[Proposed] Start with 2 agent servers. To scale up, add hosts to the inventory and re-run. No other change.

## 3. Vault

Secrets live in an Ansible Vault file. They are never in git as plain text.

```bash
ansible-vault create group_vars/all/vault.yml     # first time (path TBD — check real layout)
ansible-vault edit   group_vars/all/vault.yml     # later changes
```

Run playbooks with `--ask-vault-pass` or a vault password file kept outside the repo. Secret names: TBD — check `config/example.yaml` and the roles.

## 4. Set up servers: `site.yml`

```bash
ansible-playbook -i <inventory> site.yml --ask-vault-pass
```

Expected to do [Proposed]: update the base system, create the agent user without sudo, install Docker, set up the firewall, install OpenCode, install the agent config. The real list is whatever the roles in `deploy/ansible/` do.

It must be safe to run again and change nothing the second time.

## 5. Check servers: `verify.yml`

```bash
ansible-playbook -i <inventory> verify.yml --ask-vault-pass
```

Checks that the server is as expected: the agent user has no sudo, Docker works, the firewall is on, the agent service is running. The real list is whatever `verify.yml` checks.

## 6. Rebuild from scratch

If a server is broken or you don't trust it:

1. Reinstall the server to blank Debian 13 (OVH panel or API). This needs OVH access.
2. Run `site.yml` on it.
3. Run `verify.yml` on it.

No data should live only on the agent server. The orchestrator database is separate. Where Postgres runs: TBD — question for William.

## 7. Before you push

```bash
cd deploy/ansible
ansible-lint
```

`ansible-lint` must pass. It was not run when this doc was written, because the playbooks were not in the repo and Ansible is not installed on the author's machine.
