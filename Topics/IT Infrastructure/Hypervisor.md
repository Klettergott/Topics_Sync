---
title: Hypervisor
aliases: [Virtual Machine Monitor, VMM]
area: IT Infrastructure
tags: [topic, it-infrastructure, virtualization]
related: ["[[Hyper-V]]", "[[Virtualization]]", "[[Virtual Machine]]", "[[Parent Partition]]", "[[Hardware-Assisted Virtualization]]", "[[VMware ESXi]]", "[[VirtualBox]]", "[[KVM]]"]
created: 2026-12-11
last_reviewed: 2026-12-11
next_review: 2026-12-12
confidence:
status: new
---

# Hypervisor

> **Core in one line:** The software layer that creates, runs and isolates virtual machines.

## 1. Definition
- **Simple:** A program that acts as a referee, sharing one computer's parts fairly between several pretend computers.
- **Precise:** A virtual machine monitor (VMM) that multiplexes physical hardware among isolated guest operating systems, controlling their access to CPU, memory and I/O.
- **Other meanings:** In Microsoft docs, "Hyper-V" sometimes means the whole product, while "the hypervisor" means only the thin kernel layer (`hvix64.exe` / `hvax64.exe`).

## 2. In a sentence
- *Everyday:* "VirtualBox is the hypervisor I use to run Linux in a window."
- *Professional:* "We standardized on a type-1 hypervisor for production and allow type-2 only on developer laptops."

## 3. Area of involvement
| Field | Role of the topic there | Why it matters |
|---|---|---|
| Data center ops | Runs production VMs | Determines performance, licensing and tooling |
| Cloud providers | Core of every IaaS host | Azure (Hyper-V based), AWS (Nitro, KVM based), GCP (KVM based) |
| Security | Isolation boundary | A hypervisor escape is among the most severe bug classes |
| Windows client | Underpins WSL 2, Sandbox, [[Virtualization-Based Security]] | Many Windows features run on it silently |

## 4. Relation map
```mermaid
graph LR
  A["Hypervisor"]
  P["Hardware-Assisted Virtualization"] -->|required by modern| A
  V["Virtualization"] -->|concept behind| A
  A -->|runs| VM["Virtual Machine"]
  A -->|type 1 example| HV["Hyper-V"]
  A -->|type 1 example| ES["VMware ESXi"]
  A -->|type 1 inside Linux| K["KVM"]
  A -->|type 2 example| VB["VirtualBox"]
  C["Containers"] -->|no hypervisor needed| X["Shared host kernel"]
  A -->|leads to| PP["Parent Partition"]
  style A fill:#f9d77e,stroke:#333
```

### Related words & topics
| Term | Relation | Key difference / note |
|---|---|---|
| [[Virtualization]] | Prerequisite | The idea; the hypervisor is the tool |
| [[Hardware-Assisted Virtualization]] | Prerequisite | CPU features modern hypervisors depend on |
| [[Virtual Machine]] | Relative | What a hypervisor creates |
| [[Hyper-V]] | Relative | Type 1, microkernelized |
| [[VMware ESXi]] | Relative | Type 1, monolithic (drivers in hypervisor) |
| [[KVM]] | Relative | Turns the Linux kernel into a hypervisor; usually classed as type 1 |
| [[VirtualBox]] | Relative | Type 2, runs as an app on a host OS |
| [[Containers]] | Opposite / contrast | Isolation without a hypervisor |
| [[Parent Partition]] | Next step | How Hyper-V splits management from guests |

## 5. How it works
Two types, plus two internal designs:

| | Type 1 (bare metal) | Type 2 (hosted) |
|---|---|---|
| Runs on | Hardware directly | A normal OS |
| Examples | Hyper-V, ESXi, Xen | VirtualBox, VMware Workstation |
| Use | Servers, production | Desktops, labs |

- **Monolithic** (ESXi): device drivers live inside the hypervisor.
- **Microkernelized** (Hyper-V): hypervisor stays tiny; drivers live in the [[Parent Partition]].

```mermaid
flowchart TD
  subgraph T1["Type 1"]
    H1["Hardware"] --> HV1["Hypervisor"] --> G1["Guest VMs"]
  end
  subgraph T2["Type 2"]
    H2["Hardware"] --> OS2["Host OS"] --> HV2["Hypervisor app"] --> G2["Guest VMs"]
  end
```

> ⚠️ The type-1/type-2 line is blurry: Hyper-V on Windows 11 *feels* like an app but is type 1; KVM is classified differently by different authors.

## 6. Tools & ways to work with it
- **Mental model / analogy:** A hotel manager assigning rooms, keys and room service, while guests never see each other.
- **Key question to ask:** "Does it run directly on the hardware, or on top of another OS?"
- **Practical methods & tools:** Hyper-V Manager, VMware vSphere client, `virsh` (KVM/libvirt), VirtualBox GUI; check if a hypervisor is running on Windows: `systeminfo` shows "A hypervisor has been detected".
- **Go deeper:** Microsoft Learn "Hyper-V architecture"; Popek & Goldberg (1974); Xen and KVM papers.

## 7. Memorize the core
- **Memory hook:** Wordplay — *supervisor* watches users, **hyper**visor watches *supervisors* (operating system kernels). It is the boss above the boss.
- **Don't confuse with:** the *host OS* — on type 1 the host OS (e.g. Windows in the parent partition) runs **on** the hypervisor, not under it.

## 8. Self-check
<details>
<summary>Q1: Name the two hypervisor types and one example of each.</summary>

Type 1 (bare metal): Hyper-V, ESXi. Type 2 (hosted): VirtualBox, VMware Workstation.
</details>

<details>
<summary>Q2: Why does Hyper-V keep device drivers out of the hypervisor itself?</summary>

A small hypervisor has a smaller attack surface and is more stable; drivers run in the parent partition, reusing ordinary Windows drivers.
</details>

## 9. My notes
- [ ] Explained it to someone / out loud
- [ ] Used it in my own example
- 
