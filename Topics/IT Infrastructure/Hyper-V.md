---
title: Hyper-V
aliases: [Microsoft Hyper-V, Windows Server Virtualization]
area: IT Infrastructure
tags: [topic, it-infrastructure, virtualization]
related: ["[[Virtualization]]", "[[Hypervisor]]", "[[Virtual Machine]]", "[[VMware ESXi]]", "[[VirtualBox]]", "[[Containers]]", "[[Live Migration]]", "[[Failover Clustering]]"]
created: 2026-12-11
last_reviewed: 2026-12-11
next_review: 2026-12-12
confidence:
status: new
---

# Hyper-V

> **Core in one line:** Microsoft's bare-metal hypervisor that slices one machine into many isolated VMs.

## 1. Definition
- **Simple:** Software from Microsoft that lets one real computer act like several separate pretend computers at once.
- **Precise:** A type-1 (bare-metal) hypervisor that runs directly on the hardware and partitions CPU, memory, storage and network into isolated virtual machines, each with its own guest OS.
- **Other meanings:** none common.

## 2. In a sentence
- *Everyday:* "I turned on Hyper-V so I can try Linux without wiping my Windows laptop."
- *Professional:* "We consolidated twelve physical servers onto a three-node Hyper-V failover cluster with live migration."

## 3. Area of involvement
| Field | Role of the topic there | Why it matters |
|---|---|---|
| IT infrastructure / sysadmin (most central) | Hosts production server VMs | Fewer physical servers, easy backup, restore and moving of workloads |
| Software development & testing | Throwaway test environments | Test on many OS versions without extra hardware |
| Cybersecurity | Isolated labs, malware analysis | A broken VM can't harm the host; roll back with checkpoints |
| Windows itself | Base for WSL 2, Windows Sandbox, VBS | Many modern Windows features quietly run on it |
| Cloud | Azure's hypervisor derives from Hyper-V | Same concepts scale up to the public cloud |

> ⚠️ Time-sensitive: included in Windows Server and Windows 10/11 **Pro, Enterprise, Education** — **not Home**. The free standalone "Hyper-V Server" ended with version 2019.

## 4. Relation map
```mermaid
graph LR
  A["Hyper-V"]
  P1["Virtualization"] -->|prerequisite for| A
  P2["CPU virtualization (Intel VT-x / AMD-V)"] -->|required by| A
  A -->|is a| H["Type-1 hypervisor"]
  A -->|runs| VM["Virtual Machines"]
  R1["VMware ESXi"] -->|competitor of| A
  R2["KVM / Proxmox"] -->|Linux alternative to| A
  T2["VirtualBox (type-2)"] -->|contrasts with| A
  C["Containers (Docker)"] -->|lighter alternative to| VM
  O["Bare-metal server"] -->|opposite of| A
  A -->|leads to| N1["Live Migration & Clustering"]
  A -->|leads to| N2["Azure / cloud"]
  style A fill:#f9d77e,stroke:#333
```

### Related words & topics
| Term | Relation | Key difference / note |
|---|---|---|
| [[Virtualization]] | Prerequisite | The general idea; Hyper-V is one implementation |
| [[Hypervisor]] | Prerequisite | The software layer that runs VMs |
| [[VMware ESXi]] | Relative | Also type-1, strong in enterprises |
| [[VirtualBox]] | Relative | Type-2: runs as an app on top of an OS |
| [[KVM]] | Relative | Linux kernel-based hypervisor (used by Proxmox) |
| [[Containers]] | Relative / contrast | Share the host kernel; a VM has its own full OS |
| [[Bare-Metal Server]] | Opposite | One OS directly on one physical machine |
| [[Live Migration]] | Next step | Move a running VM between hosts without downtime |
| [[Failover Clustering]] | Next step | Restart VMs on another host if one fails |

## 5. How it works
Once enabled, Hyper-V loads **beneath** Windows. Windows itself becomes the privileged *parent (root) partition*; each VM is a *child partition*. Child partitions reach hardware via the parent through the fast **VMBus**.

```mermaid
flowchart TD
  HW["Physical hardware (CPU, RAM, disk, NIC)"] --> HV["Hyper-V hypervisor"]
  HV --> PP["Parent partition (Windows host, management)"]
  HV --> C1["Child partition: VM 1 (e.g. Linux)"]
  HV --> C2["Child partition: VM 2 (e.g. Windows Server)"]
  C1 -->|"VMBus"| PP
  C2 -->|"VMBus"| PP
  PP -->|"drivers"| HW
```

## 6. Tools & ways to work with it
- **Mental model / analogy:** A landlord (hypervisor) splits one building (hardware) into sealed apartments (VMs).
- **Key question to ask:** "What does each VM get on its own, and what is shared?"
- **Practical methods & tools:**
  - Enable via *Turn Windows features on or off* (virtualization on in BIOS/UEFI)
  - Hyper-V Manager, PowerShell (`Get-VM`, `New-VM`, `Checkpoint-VM`), Windows Admin Center, System Center VMM
  - Exercise: build a VM → take a checkpoint → break something → roll back
- **Go deeper:** Microsoft Learn official Hyper-V docs; Windows Server certification paths; home-lab tutorials.

## 7. Memorize the core
- **Memory hook:** Keyword method — "**Hyper**" = above, "**V**" = virtual. Picture a supervisor floating *above* the hardware, handing slices to many mini-computers.
- **Don't confuse with:** a container — a VM virtualizes hardware; a container shares the host OS kernel.

## 8. Self-check
<details>
<summary>Q1: Why is Hyper-V called "type-1", and name a type-2 hypervisor.</summary>

It runs directly on the hardware, not as an app on an OS. Type-2 example: VirtualBox or VMware Workstation.
</details>

<details>
<summary>Q2: Your team needs to run an old Windows Server 2012 app and a modern Linux service on one box, fully isolated. VMs or containers — and why?</summary>

VMs (e.g. on Hyper-V): different OS kernels need full isolation; containers share one host kernel.
</details>

## 9. My notes
- [ ] Explained it to someone / out loud
- [ ] Used it in my own example
- 
