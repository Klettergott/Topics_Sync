---
title: Live Migration
aliases: [Hyper-V Live Migration, vMotion (VMware equivalent), Shared-Nothing Live Migration, Storage Migration]
area: IT Infrastructure
tags: [topic, it-infrastructure, virtualization, high-availability]
related: ["[[Hyper-V]]", "[[Failover Clustering]]", "[[Cluster Shared Volumes]]", "[[Virtual Machine]]", "[[Virtual Switch]]", "[[Hyper-V Replica]]"]
created: 2026-12-11
last_reviewed: 2026-12-11
next_review: 2026-12-12
confidence:
status: new
---

# Live Migration

> **Core in one line:** Moving a running VM to another host with no noticeable downtime.

## 1. Definition
- **Simple:** Picking up a running virtual computer and moving it to another physical server without turning it off.
- **Precise:** A Hyper-V operation that transfers a running VM's memory, device state (and optionally storage) between hosts by iteratively copying memory pages, then briefly pausing to transfer the final dirty pages and switching ownership, typically without dropping client connections.
- **Other meanings:** *Quick migration* (older): saves the VM state, moves, resumes, with seconds-to-minutes of downtime.

## 2. In a sentence
- *Everyday:* "We live-migrated the VMs off that server, then patched and rebooted it during business hours."
- *Professional:* "Live migration uses the SMB transport over RDMA on a dedicated 25 GbE network."

## 3. Area of involvement
| Field | Role of the topic there | Why it matters |
|---|---|---|
| Maintenance | Evacuate a host before patching | Zero-downtime patching (Cluster-Aware Updating) |
| Load balancing | Move VMs off hot hosts | Better resource use |
| Hardware refresh | Move VMs to new servers | No outage |
| Clouds | Host maintenance under customer VMs | Invisible to tenants (mostly) |

## 4. Relation map
```mermaid
graph LR
  A["Live Migration"]
  VM["Virtual Machine"] -->|object moved by| A
  FC["Failover Clustering"] -->|common platform for| A
  CSV["Cluster Shared Volumes"] -->|shared storage for| A
  A -->|variant| SN["Shared-nothing live migration"]
  A -->|variant| SM["Storage migration"]
  VS["Virtual Switch"] -->|same name required on both hosts| A
  QM["Quick migration"] -->|downtime alternative| A
  HR["Hyper-V Replica"] -->|DR alternative| A
  VMO["VMware vMotion"] -->|equivalent in VMware| A
  style A fill:#f9d77e,stroke:#333
```

### Related words & topics
| Term | Relation | Key difference / note |
|---|---|---|
| [[Virtual Machine]] | Prerequisite | What gets moved |
| [[Virtual Switch]] | Prerequisite | Destination must have a switch with the same name |
| [[Cluster Shared Volumes]] | Relative | Shared storage means only memory moves |
| VMware vMotion | Relative | Same concept in vSphere |
| Quick migration | Opposite | Pauses VM; noticeable downtime |
| [[Failover Clustering]] | Next step | Restart VMs automatically if a host dies |
| [[Hyper-V Replica]] | Next step | For site failure, not planned moves |

## 5. How it works
```mermaid
flowchart TD
  S["Start: destination VM shell created"] --> C1["Copy all memory pages while VM runs"]
  C1 --> C2["Re-copy pages changed meanwhile, repeat"]
  C2 --> P["Brief pause: copy last dirty pages and device state"]
  P --> SW["Destination takes ownership, VM resumes"]
  SW --> ARP["Network switches update: VM reachable at new host"]
```

| Option | Notes |
|---|---|
| **Compression** | Default since Windows Server 2012 R2; uses spare CPU |
| **SMB** | Uses SMB Direct (RDMA) / multichannel; fastest on fast networks |
| **TCP/IP** | Plain transfer |
| **Authentication** | CredSSP (must be signed in to source host) or Kerberos with constrained delegation |
| **CPU differences** | Same CPU vendor required; enable *processor compatibility* for different generations |

> ⚠️ Live migration moves a VM on a **planned** basis. If a host crashes, nothing can be "migrated"; clustering *restarts* VMs elsewhere instead.

## 6. Tools & ways to work with it
- **Mental model / analogy:** Moving house while still living there: carry most furniture over during the day, then one quick hop for the last few items.
- **Key question to ask:** "Is storage shared (move memory only) or do disks move too (shared-nothing)?"
- **Practical methods & tools:** Failover Cluster Manager → Move → Live Migration; `Move-VM -Name X -DestinationHost H2` (add `-IncludeStorage -DestinationStoragePath` for shared-nothing); `Set-VMHost -VirtualMachineMigrationPerformanceOption SMB`.
- **Go deeper:** Microsoft Learn "Live Migration Overview"; "Set up hosts for live migration without Failover Clustering".

## 7. Memorize the core
- **Memory hook:** Story — "**Copy, re-copy, pause, switch**": a mover repeatedly copying a whiteboard while someone keeps writing, then saying "freeze!" for one second to copy the last lines.
- **Don't confuse with:** failover — live migration is planned and the VM keeps running; failover after a crash means a restart.

## 8. Self-check
<details>
<summary>Q1: Why is there almost no downtime during live migration?</summary>

Memory is copied while the VM runs, repeatedly re-copying changed pages; only the last small set of dirty pages is copied during a very brief pause.
</details>

<details>
<summary>Q2: You need to move a VM between two standalone hosts with only local disks. What feature do you use?</summary>

Shared-nothing live migration (`Move-VM -IncludeStorage`), which moves the VHDX files and the running state.
</details>

## 9. My notes
- [ ] Explained it to someone / out loud
- [ ] Used it in my own example
- 
