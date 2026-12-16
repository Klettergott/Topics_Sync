---
title: Cluster Shared Volumes
aliases: [CSV, CSVFS, Cluster Shared Volume]
area: IT Infrastructure
tags: [topic, it-infrastructure, high-availability, storage]
related: ["[[Hyper-V]]", "[[Failover Clustering]]", "[[Live Migration]]", "[[VHDX]]"]
created: 2026-12-11
last_reviewed: 2026-12-11
next_review: 2026-12-12
confidence:
status: new
---

# Cluster Shared Volumes

> **Core in one line:** One disk volume that every cluster node can read and write at once.

## 1. Definition
- **Simple:** A shared drive that all servers in a cluster can use at the same time, so any server can run any VM stored there.
- **Precise:** A Failover Clustering feature that layers a clustered file system (CSVFS) over NTFS or ReFS, giving all nodes simultaneous read/write access to the same LUN or Storage Spaces volume, with one coordinator node handling metadata changes.
- **Other meanings:** *CSV* also means "comma-separated values" (file format), unrelated.

## 2. In a sentence
- *Everyday:* "All our VM disks are in C:\ClusterStorage\Volume1, which every node sees."
- *Professional:* "We put VHDX files on CSV so live migration only has to move memory."

## 3. Area of involvement
| Field | Role of the topic there | Why it matters |
|---|---|---|
| Hyper-V clusters | Store VM files | Any node can own any VM without disk ownership changes |
| Storage Spaces Direct | Volumes are presented as CSV | Basis of hyperconverged Windows clusters |
| Scale-Out File Server | Backing store for SMB shares | Active-active file shares for VM storage |
| SQL Server FCI | Supported for database files | Faster failover than classic disks |

## 4. Relation map
```mermaid
graph LR
  A["Cluster Shared Volumes"]
  FC["Failover Clustering"] -->|feature of| A
  SAN["Shared storage: SAN, iSCSI, S2D"] -->|underlying disks of| A
  A -->|formatted| FS["NTFS or ReFS + CSVFS"]
  A -->|stores| VHDX["VHDX files"]
  A -->|simplifies| LM["Live Migration"]
  CD["Classic cluster disk: one owner"] -->|older alternative| A
  VMFS["VMware VMFS"] -->|equivalent concept| A
  style A fill:#f9d77e,stroke:#333
```

### Related words & topics
| Term | Relation | Key difference / note |
|---|---|---|
| [[Failover Clustering]] | Prerequisite | CSV exists only inside a cluster |
| Shared storage | Prerequisite | All nodes must see the same disk |
| Classic cluster disk | Opposite | Only one node may access it at a time |
| VMware VMFS | Relative | VMware's clustered file system |
| [[VHDX]] | Relative | What's typically stored on CSV |
| [[Live Migration]] | Next step | Fast because storage doesn't move |

## 5. How it works
```mermaid
flowchart TD
  N1["Node 1: VM I/O"] -->|"direct I/O"| D["Shared disk / volume"]
  N2["Node 2: VM I/O"] -->|"direct I/O"| D
  N2 -->|"metadata changes"| CO["Coordinator node"]
  CO --> D
```
- **Direct I/O:** normal reads/writes go straight from each node to storage.
- **Metadata** (create/resize/rename files) goes through the **coordinator node** over the network (SMB).
- **Redirected I/O:** if a node loses its storage path, its I/O is sent over the network via the coordinator; slower, but VMs keep running.
- Path on every node: `C:\ClusterStorage\VolumeX`.

## 6. Tools & ways to work with it
- **Mental model / analogy:** A shared Google Doc: everyone types in the same document, but one owner manages the title, folders and permissions.
- **Key question to ask:** "Which node is coordinator, and is any node in redirected mode?"
- **Practical methods & tools:** Failover Cluster Manager → Disks → *Add to Cluster Shared Volumes*; `Add-ClusterSharedVolume`, `Get-ClusterSharedVolumeState` (shows direct vs redirected); CSV block cache settings.
- **Go deeper:** Microsoft Learn "Use Cluster Shared Volumes in a failover cluster".

## 7. Memorize the core
- **Memory hook:** Image — a **round table** (the volume) where all nodes eat at once, while one **head waiter** (coordinator) changes the menu (metadata).
- **Don't confuse with:** a normal network share — CSV nodes access the disk at block level directly, not through a file server.

## 8. Self-check
<details>
<summary>Q1: What does the CSV coordinator node do?</summary>

It handles metadata operations (file creation, extension, renames) for the volume; other nodes still do data I/O directly.
</details>

<details>
<summary>Q2: One node loses its Fibre Channel path but VMs keep running slowly. What's happening?</summary>

CSV redirected I/O: that node's disk I/O goes over the cluster network through the coordinator. Fix the storage path.
</details>

## 9. My notes
- [ ] Explained it to someone / out loud
- [ ] Used it in my own example
- 
