---
title: Checkpoint
aliases: [Hyper-V Checkpoint, VM Snapshot, Snapshot, Production Checkpoint, Standard Checkpoint]
area: IT Infrastructure
tags: [topic, it-infrastructure, virtualization, hyper-v]
related: ["[[Hyper-V]]", "[[Virtual Machine]]", "[[VHDX]]", "[[Integration Services]]", "[[Hyper-V Replica]]"]
created: 2026-12-11
last_reviewed: 2026-12-11
next_review: 2026-12-12
confidence:
status: new
---

# Checkpoint

> **Core in one line:** A saved point-in-time state of a VM you can roll back to.

## 1. Definition
- **Simple:** A "save game" for a virtual machine: you can jump back to exactly how it was.
- **Precise:** A Hyper-V point-in-time capture of a VM's configuration, disk state (via AVHDX differencing disks) and optionally memory, enabling revert to that state; called "snapshot" before Windows Server 2012 R2 / Windows 8.1.
- **Other meanings:** In VMware the same thing is called a *snapshot*; in storage arrays, a *snapshot* is an array-level copy of a volume.

## 2. In a sentence
- *Everyday:* "I took a checkpoint before the update and rolled back when it broke."
- *Professional:* "Production checkpoints are fine for change windows, but delete them afterwards; they are not backups."

## 3. Area of involvement
| Field | Role of the topic there | Why it matters |
|---|---|---|
| Change management | Safety net before patches | Quick rollback |
| Dev & test | Reset test machines | Repeatable clean state |
| Training & labs | Reset student VMs | Same start for everyone |
| Backup software | Uses checkpoints internally | Consistent point-in-time read of VM disks |

## 4. Relation map
```mermaid
graph LR
  A["Checkpoint"]
  VM["Virtual Machine"] -->|has| A
  A -->|creates| AV["AVHDX differencing disk"]
  AV -->|child of| VHDX["VHDX"]
  A -->|type| PC["Production: app-consistent"]
  A -->|type| SC["Standard: includes memory"]
  PC -->|needs| IS["Integration Services: Backup"]
  BK["Backup"] -->|not replaced by| A
  A -->|related| HR["Hyper-V Replica recovery points"]
  style A fill:#f9d77e,stroke:#333
```

### Related words & topics
| Term | Relation | Key difference / note |
|---|---|---|
| [[VHDX]] | Prerequisite | Checkpoints use differencing VHDX (AVHDX) |
| [[Integration Services]] | Prerequisite | Backup service needed for production checkpoints |
| [[Virtual Machine]] | Relative | The thing being captured |
| Backup | Opposite / contrast | Independent copy on other storage; a checkpoint depends on the original disks |
| [[Hyper-V Replica]] | Next step | Recovery points on another host |

## 5. How it works
| | Production checkpoint | Standard checkpoint |
|---|---|---|
| Method | VSS in Windows guest / file-system freeze in Linux | Captures disk **and** memory state |
| Consistency | Application-consistent | Crash-consistent + memory; apps may misbehave on restore |
| Restore result | VM boots fresh (like after clean shutdown) | VM resumes exactly where it was |
| Default | ✅ since Windows 10 / Server 2016 | Optional |

```mermaid
flowchart TD
  T["Take checkpoint"] --> F["Current VHDX frozen as read-only parent"]
  F --> N["New AVHDX receives all new writes"]
  N --> Q{"Apply or delete?"}
  Q -->|"Apply / revert"| R["Discard changes, return to frozen state"]
  Q -->|"Delete checkpoint"| M["AVHDX merged back into parent"]
```

> ⚠️ Long checkpoint chains slow disk I/O and fill storage; applications with their own replication (e.g. domain controllers, databases) need care. Domain controllers on Windows Server 2012+ with VM-GenerationID are protected against USN rollback.

## 6. Tools & ways to work with it
- **Mental model / analogy:** Tracing paper laid over a drawing: you draw on the new sheet; tear it off to go back, or press it down to merge.
- **Key question to ask:** "Do I need app consistency (production) or exact running state (standard)?"
- **Practical methods & tools:** `Checkpoint-VM -Name X -SnapshotName "pre-patch"`, `Get-VMCheckpoint`, `Restore-VMCheckpoint`, `Remove-VMCheckpoint`; `Set-VM -CheckpointType Production|ProductionOnly|Standard|Disabled`.
- **Go deeper:** Microsoft Learn "Choose between standard or production checkpoints in Hyper-V".

## 7. Memorize the core
- **Memory hook:** Image — a **video game checkpoint flag**: it lets you retry from that spot, but if the game cartridge (the base disk) breaks, the flag is useless. That's why it's not a backup.
- **Don't confuse with:** a backup — a checkpoint lives on the same storage and depends on the parent disk.

## 8. Self-check
<details>
<summary>Q1: What file appears when you take a checkpoint, and what happens to it when you delete the checkpoint?</summary>

An AVHDX differencing disk. On delete, its changes are merged into the parent VHDX.
</details>

<details>
<summary>Q2: You need to roll back a database VM after a failed update without the DB thinking it crashed. Which checkpoint type?</summary>

Production checkpoint: it uses VSS (application-consistent), so the database restores from a clean, consistent state.
</details>

## 9. My notes
- [ ] Explained it to someone / out loud
- [ ] Used it in my own example
- 
