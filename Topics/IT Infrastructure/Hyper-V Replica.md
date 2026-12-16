---
title: Hyper-V Replica
aliases: [Replica, VM Replication, Hyper-V Replica Broker]
area: IT Infrastructure
tags: [topic, it-infrastructure, disaster-recovery, hyper-v]
related: ["[[Hyper-V]]", "[[Failover Clustering]]", "[[Live Migration]]", "[[Checkpoint]]", "[[VHDX]]"]
created: 2026-12-11
last_reviewed: 2026-12-11
next_review: 2026-12-12
confidence:
status: new
---

# Hyper-V Replica

> **Core in one line:** Built-in asynchronous copying of VMs to another host for disaster recovery.

## 1. Definition
- **Simple:** Hyper-V keeps a spare copy of your VM on another server, updated every few minutes, so you can switch over if the main site fails.
- **Precise:** A Hyper-V feature (since Windows Server 2012) that asynchronously replicates VM virtual-disk changes from a primary host or cluster to a replica server, at 30-second, 5-minute or 15-minute intervals, with optional additional recovery points and extended (chained) replication.
- **Other meanings:** none common.

## 2. In a sentence
- *Everyday:* "When the office server room flooded, we started the replica VMs at the branch."
- *Professional:* "Hyper-V Replica gives us an RPO of about five minutes for tier-2 VMs at our DR site."

## 3. Area of involvement
| Field | Role of the topic there | Why it matters |
|---|---|---|
| Disaster recovery | Second-site VM copies | Survive site loss |
| Small business | Built-in, no SAN needed | Cheap DR between two hosts |
| Migration | Seed then fail over | Planned moves with minimal downtime |
| Testing | Test failover | Verify DR without hurting production |

## 4. Relation map
```mermaid
graph LR
  A["Hyper-V Replica"]
  P["Primary host or cluster"] -->|sends changes via| A
  A -->|to| R["Replica server at DR site"]
  FC["Failover Clustering"] -->|local HA, complements| A
  RB["Replica Broker"] -->|cluster role for| A
  A -->|keeps| RP["Recovery points"]
  CP["Checkpoint"] -->|similar point-in-time idea| RP
  LM["Live Migration"] -->|planned move, not DR| A
  ASR["Azure Site Recovery"] -->|cloud DR option| A
  style A fill:#f9d77e,stroke:#333
```

### Related words & topics
| Term | Relation | Key difference / note |
|---|---|---|
| [[Failover Clustering]] | Relative | Local HA (same site); Replica is cross-site DR |
| [[Live Migration]] | Relative | Planned, zero-downtime; Replica failover loses a few minutes of data |
| [[Checkpoint]] | Relative | Recovery points resemble checkpoints on the replica |
| Synchronous replication (e.g. Storage Replica sync) | Opposite | Zero data loss but needs low latency |
| Azure Site Recovery | Next step | Orchestrated DR to Azure or another site |

## 5. How it works
```mermaid
flowchart TD
  W["VM writes to VHDX on primary"] --> T["Changes tracked in log file (.hrl)"]
  T --> S["Every 30 s, 5 min or 15 min: log sent over HTTP or HTTPS"]
  S --> AP["Replica server applies changes to its VHDX copy"]
  AP --> RP["Optional recovery points kept (up to 24 h)"]
```

| Failover type | When | Data loss |
|---|---|---|
| **Test failover** | DR drill; creates a test copy | None (production untouched) |
| **Planned failover** | Known outage; primary is shut down first | None |
| **Unplanned failover** | Primary site lost | Changes since the last replication cycle |

- Auth: Kerberos (HTTP, port 80 by default) or certificate (HTTPS, port 443 by default).
- In a cluster, the **Hyper-V Replica Broker** role gives the replica side a stable name.

> ⚠️ Asynchronous = some data loss on unplanned failover (RPO = replication interval). Check current docs for limits.

## 6. Tools & ways to work with it
- **Mental model / analogy:** A photocopier at a second office that receives a fax of your changed pages every few minutes.
- **Key question to ask:** "How much data can we lose (RPO) and how fast must we be back (RTO)?"
- **Practical methods & tools:** Hyper-V Manager → *Enable Replication*; `Set-VMReplicationServer`, `Enable-VMReplication`, `Start-VMInitialReplication`, `Start-VMFailover`, `Measure-VMReplication`.
- **Go deeper:** Microsoft Learn "Set up Hyper-V Replica"; DR planning guides (RPO/RTO).

## 7. Memorize the core
- **Memory hook:** Rhyme — "**30, 5, 15**: Replica keeps the backup site keen." Those are the three allowed intervals: 30 seconds, 5 minutes, 15 minutes.
- **Don't confuse with:** backup — a replica mirrors recent state (including corruption or ransomware after it replicates); you still need backups.

## 8. Self-check
<details>
<summary>Q1: What replication intervals does Hyper-V Replica offer?</summary>

30 seconds, 5 minutes, 15 minutes.
</details>

<details>
<summary>Q2: Your main site burns down. Which failover type do you run, and what do you lose?</summary>

Unplanned failover on the replica server. You lose changes made since the last successful replication cycle.
</details>

## 9. My notes
- [ ] Explained it to someone / out loud
- [ ] Used it in my own example
- 
