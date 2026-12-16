---
title: Integration Services
aliases: [Hyper-V Integration Services, Integration Components, IC, Linux Integration Services, LIS]
area: IT Infrastructure
tags: [topic, it-infrastructure, virtualization, hyper-v]
related: ["[[Hyper-V]]", "[[VMBus]]", "[[Parent Partition]]", "[[Dynamic Memory]]", "[[Checkpoint]]", "[[Enhanced Session Mode]]"]
created: 2026-12-11
last_reviewed: 2026-12-11
next_review: 2026-12-12
confidence:
status: new
---

# Integration Services

> **Core in one line:** Guest-side drivers and services that let a VM cooperate with its Hyper-V host.

## 1. Definition
- **Simple:** Little helper programs inside a VM that let it talk to the host, for things like shutting down nicely or syncing the clock.
- **Precise:** A set of Hyper-V guest components (synthetic device drivers plus services such as heartbeat, shutdown, time sync, KVP data exchange, VSS backup and guest services) that communicate with the host over [[VMBus]].
- **Other meanings:** In VMware the equivalent is *VMware Tools*; in KVM, *QEMU guest agent* and virtio drivers.

## 2. In a sentence
- *Everyday:* "The host could shut down my VM cleanly because Integration Services were running."
- *Professional:* "Enable the Backup (VSS) integration service so host-level backups are application-consistent."

## 3. Area of involvement
| Field | Role of the topic there | Why it matters |
|---|---|---|
| VM operations | Graceful shutdown, heartbeat monitoring | Clusters and scripts know if a guest is alive |
| Backup | VSS integration | Consistent backups and production [[Checkpoint]]s |
| Performance | Synthetic drivers, [[Dynamic Memory]] | Fast I/O and memory balancing |
| Automation | KVP exchange, `Copy-VMFile` | Pass data/files without networking |

## 4. Relation map
```mermaid
graph LR
  A["Integration Services"]
  VB["VMBus"] -->|transport for| A
  P["Parent Partition"] -->|counterpart of| A
  A -->|enables| DM["Dynamic Memory"]
  A -->|enables| PC["Production Checkpoints"]
  A -->|enables| ESM["Enhanced Session Mode"]
  VT["VMware Tools"] -->|equivalent in ESXi| A
  ND["No integration: emulated only"] -->|opposite of| A
  style A fill:#f9d77e,stroke:#333
```

### Related words & topics
| Term | Relation | Key difference / note |
|---|---|---|
| [[VMBus]] | Prerequisite | The channel these services use |
| [[Parent Partition]] | Relative | Host side of each service |
| VMware Tools | Relative | Same role in VMware |
| [[Dynamic Memory]] | Next step | Needs the memory integration driver in the guest |
| [[Checkpoint]] | Next step | Production checkpoints need the Backup (VSS) service |
| [[Enhanced Session Mode]] | Next step | Rich console via VMBus |

## 5. How it works
| Service (Hyper-V Manager name) | What it does |
|---|---|
| Operating system shutdown | Host asks guest to shut down cleanly |
| Time synchronization | Guest clock syncs with host |
| Data Exchange (KVP) | Key-value pairs between host and guest (e.g. guest IP, OS version) |
| Heartbeat | Host sees whether the guest OS is responsive |
| Backup (volume shadow copy) | App-consistent backups via VSS (Linux: filesystem freeze) |
| Guest services | Host-to-guest file copy (`Copy-VMFile`); off by default |

> ⚠️ Time-sensitive: since Windows Server 2016 / Windows 10, Windows guests get Integration Services via **Windows Update**, not the old "Insert Integration Services Setup Disk" ISO. Modern Linux kernels include the drivers built in (separate LIS downloads were for older distros).

## 6. Tools & ways to work with it
- **Mental model / analogy:** A phone line plus a translator between tenant (guest) and landlord (host).
- **Key question to ask:** "Is the service enabled on the host **and** running in the guest?"
- **Practical methods & tools:** `Get-VMIntegrationService -VMName X`, `Enable-VMIntegrationService`; VM Settings → Integration Services; Windows guest: services named "Hyper-V ..."; Linux: `hv_kvp_daemon`, `hv_vss_daemon`.
- **Go deeper:** Microsoft Learn "Manage Hyper-V Integration Services"; Microsoft "Supported Linux and FreeBSD VMs for Hyper-V".

## 7. Memorize the core
- **Memory hook:** Acronym **"S-T-D-H-B-G"** → "**S**ome **T**easpoons **D**on't **H**old **B**oiling **G**ravy": Shutdown, Time sync, Data exchange, Heartbeat, Backup, Guest services.
- **Don't confuse with:** *Windows Integration* features like clipboard sharing, which come from [[Enhanced Session Mode]], not the core services list.

## 8. Self-check
<details>
<summary>Q1: Which integration service tells the host a guest OS is still responsive?</summary>

Heartbeat.
</details>

<details>
<summary>Q2: A production checkpoint fails and falls back to a standard one. Which integration service do you check first?</summary>

Backup (volume shadow copy). It must be enabled on the VM and working in the guest (VSS on Windows, freeze daemon on Linux).
</details>

## 9. My notes
- [ ] Explained it to someone / out loud
- [ ] Used it in my own example
- 
