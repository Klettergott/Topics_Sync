---
title: Virtual Machine
aliases: [VM, Guest, Guest VM]
area: IT Infrastructure
tags: [topic, it-infrastructure, virtualization]
related: ["[[Hyper-V]]", "[[Hypervisor]]", "[[Virtualization]]", "[[Generation 2 VM]]", "[[VHDX]]", "[[Checkpoint]]", "[[Containers]]", "[[Bare-Metal Server]]"]
created: 2026-12-11
last_reviewed: 2026-12-11
next_review: 2026-12-12
confidence:
status: new
---

# Virtual Machine

> **Core in one line:** A complete computer made of software, running its own OS on shared hardware.

## 1. Definition
- **Simple:** A pretend computer that lives inside a real one and behaves just like its own separate machine.
- **Precise:** An isolated execution environment created by a [[Hypervisor]], with virtual CPU, memory, disks and NICs, on which an unmodified guest operating system runs.
- **Other meanings:** *Process/language VM* such as the Java Virtual Machine (JVM) or .NET CLR, which runs bytecode, not a full OS.

## 2. In a sentence
- *Everyday:* "I tested the dodgy download in a virtual machine first."
- *Professional:* "Each tenant gets a dedicated VM with 4 vCPUs, 16 GB RAM and a 200 GB VHDX."

## 3. Area of involvement
| Field | Role of the topic there | Why it matters |
|---|---|---|
| Servers / data center | Unit of deployment | One workload per VM simplifies backup and moves |
| Cloud | What you rent (Azure VM, EC2) | Billing and sizing are per VM |
| Development | Reproducible test machines | Snap back to a known state with a [[Checkpoint]] |
| Security | Sandbox for risky code | Isolation from the host |

## 4. Relation map
```mermaid
graph LR
  A["Virtual Machine"]
  H["Hypervisor"] -->|creates and runs| A
  V["Virtualization"] -->|concept behind| A
  A -->|stores disks as| D["VHDX"]
  A -->|saved state via| C["Checkpoint"]
  A -->|modern type| G["Generation 2 VM"]
  CT["Containers"] -->|lighter alternative to| A
  B["Bare-Metal Server"] -->|opposite of| A
  A -->|moves with| LM["Live Migration"]
  style A fill:#f9d77e,stroke:#333
```

### Related words & topics
| Term | Relation | Key difference / note |
|---|---|---|
| [[Hypervisor]] | Prerequisite | The layer that runs VMs |
| [[Virtualization]] | Prerequisite | The overall concept |
| [[VHDX]] | Relative | A VM's disk is a file |
| [[Generation 2 VM]] | Relative | The modern Hyper-V VM type (UEFI) |
| [[Containers]] | Relative / contrast | Share the host kernel; start in seconds |
| [[Bare-Metal Server]] | Opposite | OS installed straight on the hardware |
| [[Checkpoint]] | Next step | Point-in-time state of a VM |
| [[Live Migration]] | Next step | Move a running VM to another host |

## 5. How it works
A Hyper-V VM is mostly **files plus a running worker process**:

| Part | File / component |
|---|---|
| Configuration | `.vmcx` (binary, since Windows Server 2016; older: `.xml`) |
| Runtime state | `.vmrs` |
| Virtual disks | `.vhdx` / `.vhd` |
| Checkpoint differencing disks | `.avhdx` |
| Running process on host | `vmwp.exe` (one VM worker process per VM) |

```mermaid
flowchart TD
  CFG["Config file (.vmcx)"] --> W["VM worker process (vmwp.exe)"]
  DISK["Virtual disk (.vhdx)"] --> W
  W --> HV["Hypervisor schedules vCPUs on real cores"]
  HV --> G["Guest OS boots and runs apps"]
```

## 6. Tools & ways to work with it
- **Mental model / analogy:** A ship in a bottle: a full, working thing sealed inside another thing.
- **Key question to ask:** "How many vCPUs, how much RAM, which disk and which network does this VM get?"
- **Practical methods & tools:** Hyper-V Manager, PowerShell (`New-VM`, `Start-VM`, `Get-VM`), Windows Admin Center; size VMs from measured usage, not guesses.
- **Go deeper:** Microsoft Learn "Create a virtual machine in Hyper-V"; cloud VM sizing guides.

## 7. Memorize the core
- **Memory hook:** Chunking — a VM = **4 virtual parts**: **C**PU, **R**AM, **D**isk, **N**IC ("**C**an **R**obots **D**ream **N**aturally?").
- **Don't confuse with:** a JVM (runs Java bytecode inside one OS) or a container (no own kernel).

## 8. Self-check
<details>
<summary>Q1: What files make up a Hyper-V VM on disk?</summary>

Configuration (`.vmcx`), runtime state (`.vmrs`), virtual disks (`.vhdx`) and, if checkpoints exist, differencing disks (`.avhdx`).
</details>

<details>
<summary>Q2: You need to run a Windows-only legacy app on a Linux host. VM or container, and why?</summary>

A VM: the app needs a Windows kernel, and containers share the host's (Linux) kernel.
</details>

## 9. My notes
- [ ] Explained it to someone / out loud
- [ ] Used it in my own example
- 
