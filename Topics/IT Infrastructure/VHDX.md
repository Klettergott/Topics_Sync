---
title: VHDX
aliases: [Hyper-V Virtual Hard Disk, VHD, Virtual Hard Disk v2, AVHDX]
area: IT Infrastructure
tags: [topic, it-infrastructure, virtualization, storage]
related: ["[[Hyper-V]]", "[[Virtual Machine]]", "[[Checkpoint]]", "[[Generation 2 VM]]", "[[Cluster Shared Volumes]]"]
created: 2026-12-11
last_reviewed: 2026-12-11
next_review: 2026-12-12
confidence:
status: new
---

# VHDX

> **Core in one line:** Hyper-V's virtual disk file format: one file that acts as a VM's hard drive.

## 1. Definition
- **Simple:** A single file on the host that the virtual machine sees as its whole hard drive.
- **Precise:** The Virtual Hard Disk v2 format (introduced with Windows Server 2012) supporting disks up to 64 TB, 4 KB logical sectors, a metadata log for power-failure resilience, and fixed, dynamically expanding or differencing layouts.
- **Other meanings:** *VHD* = the older format (max ~2 TB); *AVHDX* = differencing disk created by a [[Checkpoint]].

## 2. In a sentence
- *Everyday:* "I copied the VHDX file to a USB drive to back up the whole VM."
- *Professional:* "Use fixed-size VHDX on CSV for the SQL data disk and dynamic VHDX for the OS disk."

## 3. Area of involvement
| Field | Role of the topic there | Why it matters |
|---|---|---|
| Hyper-V VMs | Default disk format | Every VM disk lives in one |
| Windows | Mount VHDX in Explorer; native VHD boot | Use outside VMs, too |
| Backup & DR | Disks are just files | Easy copy, replicate, restore |
| Desktop virtualization | FSLogix profile containers use VHD(X) | User profiles stored as disk files |
| Cloud | Azure uses **VHD** (fixed) for uploads | ⚠️ Convert VHDX → fixed VHD before uploading to Azure |

## 4. Relation map
```mermaid
graph LR
  A["VHDX"]
  VHD["VHD (older)"] -->|predecessor of| A
  A -->|type| F["Fixed"]
  A -->|type| D["Dynamically expanding"]
  A -->|type| DF["Differencing"]
  DF -->|used by| CP["Checkpoint (AVHDX)"]
  VM["Virtual Machine"] -->|stores disk in| A
  G2["Generation 2 VM"] -->|requires| A
  VMDK["VMDK (VMware)"] -->|equivalent in VMware| A
  A -->|stored on| CSV["Cluster Shared Volumes"]
  style A fill:#f9d77e,stroke:#333
```

### Related words & topics
| Term | Relation | Key difference / note |
|---|---|---|
| [[Virtual Machine]] | Prerequisite | VMs use VHDX as their disks |
| VHD | Relative | Older, ~2 TB max, no metadata log |
| VMDK / qcow2 | Relative | VMware / KVM disk formats |
| [[Checkpoint]] | Next step | Creates AVHDX differencing children |
| [[Generation 2 VM]] | Next step | Boots only from VHDX (SCSI) |
| [[Cluster Shared Volumes]] | Next step | Where clustered VHDX files live |

## 5. How it works
| Layout | Behaviour | Good for |
|---|---|---|
| **Fixed** | Full size allocated at creation | Predictable performance, production data |
| **Dynamically expanding** | Grows as data is written | Saves space; most general use (Microsoft's default) |
| **Differencing** | Stores only changes vs. a parent disk | Checkpoints, quick clones from a golden image |

```mermaid
flowchart TD
  P["Parent VHDX (read-only base)"] --> C1["Differencing AVHDX: checkpoint 1"]
  C1 --> C2["Differencing AVHDX: checkpoint 2"]
  C2 --> R["VM reads: newest layer first, then parents"]
```
- ⚠️ Never edit or move the parent of a differencing chain manually: the children break.

## 6. Tools & ways to work with it
- **Mental model / analogy:** A shipping container: everything a disk holds, sealed in one movable box.
- **Key question to ask:** "Fixed, dynamic or differencing, and what's its parent if any?"
- **Practical methods & tools:** `New-VHD -Path D:\vm.vhdx -SizeBytes 100GB -Dynamic`, `Resize-VHD`, `Optimize-VHD` (compact), `Convert-VHD` (VHD ↔ VHDX, fixed ↔ dynamic), `Mount-VHD`; Disk Management → Attach VHD.
- **Go deeper:** Microsoft "VHDX Format Specification" (open spec); Microsoft Learn Hyper-V storage docs.

## 7. Memorize the core
- **Memory hook:** Keyword — **VHD + X = eXtended**: bigger (64 TB), bigger sectors (4 KB), and eXtra safety (log).
- **Don't confuse with:** a pass-through disk — that hands a whole physical disk to the VM, with no file in between.

## 8. Self-check
<details>
<summary>Q1: Name the three VHDX layouts and when you'd pick a fixed disk.</summary>

Fixed, dynamically expanding, differencing. Pick fixed when you want guaranteed space and consistent performance, e.g. database disks.
</details>

<details>
<summary>Q2: You want to upload a VM disk to Azure. What format issue must you handle?</summary>

Azure expects a fixed-size VHD, so convert the VHDX with `Convert-VHD` to VHD with fixed type (check current Azure docs).
</details>

## 9. My notes
- [ ] Explained it to someone / out loud
- [ ] Used it in my own example
- 
