# homelab-infra

[![ci](https://github.com/ssaav5-ai-labs/homelab-infra/actions/workflows/ci.yml/badge.svg)](https://github.com/ssaav5-ai-labs/homelab-infra/actions/workflows/ci.yml) ![last commit](https://img.shields.io/github/last-commit/ssaav5-ai-labs/homelab-infra) [![handbook](https://img.shields.io/badge/docs-handbook-0b7285)](https://ssaav5-ai-labs.github.io/handbook/)

**The machines under the platform: a three-node Proxmox cluster and a highly available k3s cluster, provisioned as code.**

Part of [ssaav5-ai-labs](https://github.com/ssaav5-ai-labs): an AI-native platform engineering lab, production-inspired, where AI agents operate Kubernetes behind human approval gates.

![Proxmox datacenter summary: three nodes online, cluster quorate, four VMs running](docs/assets/proxmox-cluster.png)

## What this shows

- **HA Kubernetes on small, mixed hardware.** Three k3s servers with embedded etcd behind a kube-vip virtual IP, spread over three Proxmox nodes, two of them with 8 GB of RAM. Losing a node keeps quorum and the API address.
- **Everything reproducible.** VMs come from a cloud-init template through OpenTofu; k3s is installed by pinned, idempotent scripts; a smoke test checks storage, DNS and scheduling.
- **Squeezing capacity honestly.** zram swap with `LimitedSwap` for pods and heavy stateful apps pinned to the larger node, with the trade-offs written down.
- **Checked on every PR.** gitleaks, `tofu fmt` and `tofu validate`, shellcheck and YAML validation.

## Where this sits

This repo is the highlighted layer.

```mermaid
flowchart TB
    HB["<b>handbook</b><br/>40+ ADRs · 14 playbooks · runbooks<br/>written for engineers and AI agents"]

    subgraph AI["AI operations · homelab-agents"]
        direction LR
        H["Hermes<br/>triages alerts in Slack"] --> C["CrewAI SRE crews<br/>read-only MCP tools"]
        H --> R["lab-remediate<br/>allow-listed fixes,<br/>rate limits + breaker"]
        X["Chaos runner<br/>scores every incident"]
    end

    subgraph PL["Platform · homelab-gitops"]
        direction LR
        A["Argo CD app-of-apps<br/>SOPS-encrypted secrets"]
        G["LLM gateway<br/>fast · code · reason"]
        M["Grafana Cloud<br/>alert rules as code"]
    end

    subgraph IN["Infrastructure · homelab-infra"]
        direction LR
        K["k3s HA<br/>3 etcd servers + kube-vip"]
        P["Proxmox<br/>3 nodes, OpenTofu"]
    end

    HB -. "decisions and playbooks" .-> AI
    AI -->|"pull requests"| PL
    PL -->|"Argo CD sync"| IN

    style IN fill:#fff4d6,stroke:#e8590c,stroke-width:3px
```

## Key design choices

| Choice | Why | Decision |
|---|---|---|
| Three-node Proxmox cluster, normal quorum, no Proxmox HA | Real quorum without paying for HA storage; Kubernetes handles workload failover | [ADR-0030](https://github.com/ssaav5-ai-labs/handbook/blob/main/docs/decisions/0030-three-node-proxmox-cluster.md) |
| VMs from OpenTofu (bpg/proxmox) and a cloud-init template | Rebuild any node from code | [ADR-0014](https://github.com/ssaav5-ai-labs/handbook/blob/main/docs/decisions/0014-provision-proxmox-vms-opentofu-bpg-provider.md) |
| Three k3s servers with embedded etcd behind kube-vip | HA control plane with no external load balancer or database | [ADR-0031](https://github.com/ssaav5-ai-labs/handbook/blob/main/docs/decisions/0031-k3s-three-servers-behind-kube-vip.md) |
| zram swap and `LimitedSwap` | More headroom on 8 GB nodes without OOM storms | [ADR-0016](https://github.com/ssaav5-ai-labs/handbook/blob/main/docs/decisions/0016-zram-swap-on-k3s-nodes.md) |
| Dev containers on a devbox VM | Keeps an 8 GB laptop a thin client; agents get a safe place to work | [ADR-0033](https://github.com/ssaav5-ai-labs/handbook/blob/main/docs/decisions/0033-dev-containers-on-a-devbox-vm.md) |

## How it's run

Built through AI-first playbooks: [02 Proxmox](https://github.com/ssaav5-ai-labs/handbook/blob/main/playbooks/02-proxmox/PLAYBOOK.md), [02b third node](https://github.com/ssaav5-ai-labs/handbook/blob/main/playbooks/02b-third-node/PLAYBOOK.md), [02c devbox](https://github.com/ssaav5-ai-labs/handbook/blob/main/playbooks/02c-devbox/PLAYBOOK.md) and [03 k3s](https://github.com/ssaav5-ai-labs/handbook/blob/main/playbooks/03-k3s/PLAYBOOK.md). Day-two operations: [node maintenance](https://ssaav5-ai-labs.github.io/handbook/domains/k3s/runbook-node-maintenance/), [etcd restore](https://ssaav5-ai-labs.github.io/handbook/domains/k3s/runbook-etcd-restore/) and [Proxmox backup and restore](https://ssaav5-ai-labs.github.io/handbook/domains/proxmox/runbook-backup-restore/).

## Layout

```
tofu/     OpenTofu for the k3s and devbox VMs (copy terraform.auto.tfvars.example to start)
k3s/      install.sh, node prep, kube-vip, Traefik config, pinned versions, smoke tests
devbox/   prepare.sh for the devbox VM
```

## What I'd do next

- Move the remaining local `.env` values into SOPS, like the GitOps repo.
- Run a timed etcd restore drill and record the result next to the runbook.

## For AI agents

Read [the handbook](https://github.com/ssaav5-ai-labs/handbook) first, then `AGENTS.md`.
