---
title: Failover Clustering
aliases: [Windows Server Failover Clustering, WSFC, Hyper-V Cluster, High Availability Cluster]
area: IT Infrastructure
tags: [topic, it-infrastructure, high-availability, windows-server]
related: ["[[Hyper-V]]", "[[Live Migration]]", "[[Cluster Shared Volumes]]", "[[Hyper-V Replica]]", "[[Virtual Machine]]"]
created: 2026-12-11
last_reviewed: 2026-12-11
next_review: 2026-12-12
confidence:
status: new
---

# Failover Clustering

> **Core in one line:** A group of servers that restarts workloads on a healthy node when one fails.

## 1. Definition
- **Simple:** Several servers watch each other; if one breaks, another takes over its jobs.
- **Precise:** Windows Server Failover Clustering (WSFC) is a Windows Server feature that groups nodes with shared or replicated storage, monitors health via heartbeats and quorum, and automatically fails over clustered roles (e.g. Hyper-V VMs, SQL instances, file servers) to surviving nodes.
- **Other meanings:** Generic *HA clustering* exists on Linux (Pacemaker/Corosync) and VMware (vSphere HA).

## 2. In a sentence
- *Everyday:* "When the server's power supply died, the cluster restarted our VMs on the other node."
- *Professional:* "Our 4-node Hyper-V failover cluster uses a cloud witness and CSV on Storage Spaces Direct."

## 3. Area of involvement
| Field | Role of the topic there | Why it matters |
|---|---|---|
| Hyper-V | Highly available VMs | Host failure ≠ long outage |
| Databases | SQL Server Failover Cluster Instances, Always On AGs | Database availability |
| File services | Scale-Out File Server, clustered file shares | Continuous file access |
| Hyperconverged | Storage Spaces Direct / Azure Local | Compute + storage in one cluster |

## 4. Relation map
```mermaid
graph LR
  A["Failover Clustering"]
  N["Multiple servers: nodes"] -->|required by| A
  ST["Shared or replicated storage"] -->|required by| A
  A -->|uses| CSV["Cluster Shared Volumes"]
  A -->|uses| Q["Quorum and witness"]
  A -->|enables planned| LM["Live Migration"]
  A -->|unplanned| FO["Failover: VM restart"]
  HR["Hyper-V Replica"] -->|site DR complement| A
  SN["Standalone host"] -->|opposite of| A
  style A fill:#f9d77e,stroke:#333
```

### Related words & topics
| Term | Relation | Key difference / note |
|---|---|---|
| Shared storage (SAN, SMB 3, S2D) | Prerequisite | All nodes must reach the VM files |
| [[Cluster Shared Volumes]] | Relative | Lets all nodes use the same volume at once |
| [[Live Migration]] | Relative | Planned moves within the cluster |
| Standalone host | Opposite | Single point of failure |
| [[Hyper-V Replica]] | Next step | Disaster recovery to another site |

## 5. How it works
```mermaid
flowchart TD
  HB["Nodes exchange heartbeats"] --> F{"Node stops responding?"}
  F -->|"No"| HB
  F -->|"Yes"| QC{"Remaining nodes have quorum?"}
  QC -->|"Yes"| RS["Restart failed node's VMs on surviving nodes"]
  QC -->|"No"| STOP["Cluster stops to avoid split-brain"]
```
- **Quorum:** majority vote of nodes (+ a witness: disk, file share, or cloud witness) decides who keeps running; prevents *split-brain*.
- **Failover ≠ zero downtime:** VMs **restart** on another node (like a power loss), typically back within a minute or two.
- **Validation:** run *Validate Configuration* before creating the cluster; Microsoft support expects a passing report.

> ⚠️ Time-sensitive: limits (e.g. 64 nodes and 8,000 VMs per cluster as of Windows Server 2016–2025) and names (Azure Stack HCI → *Azure Local*) change; check current docs.

## 6. Tools & ways to work with it
- **Mental model / analogy:** A relay team: if a runner collapses, another runner picks up the baton (but restarts from a standstill).
- **Key question to ask:** "What is the single point of failure left: storage, network, or quorum?"
- **Practical methods & tools:** Failover Cluster Manager; `Install-WindowsFeature Failover-Clustering -IncludeManagementTools`, `Test-Cluster`, `New-Cluster`, `Add-ClusterVirtualMachineRole`; Cluster-Aware Updating for patching; Windows Admin Center.
- **Go deeper:** Microsoft Learn "Failover Clustering in Windows Server"; Windows Server Hyper-V/HA certification material.

## 7. Memorize the core
- **Memory hook:** Acronym **"HQ-R"**: **H**eartbeat detects, **Q**uorum decides, **R**estart recovers.
- **Don't confuse with:** load balancing (NLB) — NLB spreads traffic across active servers; failover clustering moves a role to a standby when one fails.

## 8. Self-check
<details>
<summary>Q1: What is quorum and what problem does it prevent?</summary>

A voting mechanism among nodes and a witness that decides whether the cluster may keep running. It prevents split-brain, where two halves both think they own the same workloads.
</details>

<details>
<summary>Q2: A node crashes. Will its VMs keep running without interruption?</summary>

No. They restart on surviving nodes (brief outage). Zero-downtime moves are only possible with planned live migration.
</details>

## 9. My notes
- [ ] Explained it to someone / out loud
- [ ] Used it in my own example
- 
