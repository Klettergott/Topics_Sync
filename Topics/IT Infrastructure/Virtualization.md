---
title: Virtualization
aliases: [Virtualisation, Hardware Virtualization, Server Virtualization]
area: IT Infrastructure
tags: [topic, it-infrastructure, virtualization]
related: ["[[Hyper-V]]", "[[Hypervisor]]", "[[Virtual Machine]]", "[[Hardware-Assisted Virtualization]]", "[[Containers]]", "[[Bare-Metal Server]]", "[[Nested Virtualization]]"]
created: 2026-12-11
last_reviewed: 2026-12-11
next_review: 2026-12-12
confidence:
status: new
---

# Virtualization

> **Core in one line:** Software pretends to be hardware, so one physical machine serves many isolated systems.

## 1. Definition
- **Simple:** Making one real computer behave like several separate computers by using software to fake the hardware.
- **Precise:** The abstraction of physical resources (CPU, memory, storage, network) into logical instances, typically managed by a [[Hypervisor]], so multiple isolated workloads share one host.
- **Other meanings:** *Storage virtualization* (pooling disks into one logical store); *network virtualization* (software-defined networks); *application virtualization* (apps packaged to run without installation).

## 2. In a sentence
- *Everyday:* "Thanks to virtualization I run Linux and Windows on the same laptop at once."
- *Professional:* "Server virtualization raised our hardware utilization from roughly 15% to over 60%." (illustrative figure)

## 3. Area of involvement
| Field | Role of the topic there | Why it matters |
|---|---|---|
| Data centers | Server consolidation | Fewer machines, less power, faster provisioning |
| Cloud computing | Foundation of IaaS (rented VMs) | Every cloud VM is a virtualized slice of a host |
| Development & testing | Disposable environments | Test many OS versions on one box |
| Security | Isolation and sandboxing | A compromised guest stays contained |
| Desktop IT (VDI) | Virtual desktops hosted centrally | Central management of user desktops |

## 4. Relation map
```mermaid
graph LR
  A["Virtualization"]
  P["Hardware-Assisted Virtualization"] -->|enables efficient| A
  A -->|implemented by| H["Hypervisor"]
  H -->|creates| VM["Virtual Machine"]
  H -->|example| HV["Hyper-V"]
  C["Containers"] -->|OS-level variant of| A
  B["Bare-Metal Server"] -->|opposite of| A
  A -->|leads to| N["Nested Virtualization"]
  A -->|leads to| CL["Cloud computing"]
  style A fill:#f9d77e,stroke:#333
```

### Related words & topics
| Term | Relation | Key difference / note |
|---|---|---|
| [[Hardware-Assisted Virtualization]] | Prerequisite | CPU features that make virtualization fast |
| [[Hypervisor]] | Relative | The software that actually performs virtualization |
| [[Virtual Machine]] | Relative | The product of hardware virtualization |
| [[Containers]] | Relative | Virtualize the OS, not the hardware |
| [[Bare-Metal Server]] | Opposite | One OS directly on the hardware |
| [[Hyper-V]] | Next step | Microsoft's concrete implementation |
| [[Nested Virtualization]] | Next step | Virtualization inside a virtual machine |

## 5. How it works
Three classic techniques, often mixed in practice:

| Technique | Idea | Example |
|---|---|---|
| Full virtualization | Guest OS runs unmodified; hardware is emulated or trapped | Early VMware with binary translation |
| Paravirtualization | Guest knows it is virtual and calls the hypervisor directly | Xen PV, Hyper-V synthetic drivers via [[VMBus]] |
| Hardware-assisted | CPU has special modes for guests (VT-x / AMD-V) | Hyper-V, KVM, ESXi today |

```mermaid
flowchart TD
  HW["Physical hardware"] --> L["Virtualization layer (hypervisor)"]
  L --> V1["Guest 1: own OS + apps"]
  L --> V2["Guest 2: own OS + apps"]
  L --> V3["Guest 3: own OS + apps"]
```

## 6. Tools & ways to work with it
- **Mental model / analogy:** An apartment building: one structure, many sealed units with their own front doors.
- **Key question to ask:** "What layer is being abstracted: hardware, OS, storage, or network?"
- **Practical methods & tools:** [[Hyper-V]], VMware ESXi / Workstation, VirtualBox, KVM/Proxmox; check CPU support with `systeminfo` (Windows) or `lscpu` (Linux).
- **Go deeper:** Popek & Goldberg virtualization requirements (1974 paper); vendor docs (Microsoft Learn, VMware docs); operating-systems textbooks.

## 7. Memorize the core
- **Memory hook:** Analogy — **"virtual" = "in effect, but not physically"**. A virtual machine is *in effect* a computer, but not physically one.
- **Don't confuse with:** *emulation* — emulation imitates a different CPU architecture (slow); virtualization runs the guest on the same architecture (near-native speed).

## 8. Self-check
<details>
<summary>Q1: What is the difference between virtualization and emulation?</summary>

Virtualization runs guest code directly on the same CPU architecture, with the hypervisor stepping in only for privileged operations. Emulation translates instructions for a different architecture, which is much slower.
</details>

<details>
<summary>Q2: A company has 20 servers each running at 10% CPU. What does virtualization offer them?</summary>

Consolidation: run those 20 workloads as VMs on a few hosts, cutting hardware, power and cooling costs while keeping workloads isolated.
</details>

## 9. My notes
- [ ] Explained it to someone / out loud
- [ ] Used it in my own example
- 
