---
title: Parent Partition
aliases: [Root Partition, Management OS, Host OS (Hyper-V), Child Partition]
area: IT Infrastructure
tags: [topic, it-infrastructure, virtualization, hyper-v]
related: ["[[Hyper-V]]", "[[Hypervisor]]", "[[VMBus]]", "[[Integration Services]]", "[[Virtual Machine]]"]
created: 2026-12-11
last_reviewed: 2026-12-11
next_review: 2026-12-12
confidence:
status: new
---

# Parent Partition

> **Core in one line:** The privileged Windows instance that manages Hyper-V and owns the real hardware.

## 1. Definition
- **Simple:** The "boss" copy of Windows that controls the real hardware and creates all the virtual machines.
- **Precise:** In Hyper-V's microkernelized design, the root partition runs the management OS, holds physical device drivers and Virtualization Service Providers (VSPs), and creates child partitions (VMs) through the hypervisor's hypercall interface.
- **Other meanings:** *Child partition* = every VM; it has no direct hardware access and uses the parent via [[VMBus]] or emulated devices.

## 2. In a sentence
- *Everyday:* "When Hyper-V is on, my normal Windows desktop is actually the parent partition."
- *Professional:* "Keep the parent partition lean: no extra roles, apps or browsing on the Hyper-V host."

## 3. Area of involvement
| Field | Role of the topic there | Why it matters |
|---|---|---|
| Hyper-V architecture | Hosts management stack and drivers | Every VM's I/O flows through it |
| Operations | Where admins log on and patch | Rebooting it reboots the whole host |
| Security | Highest-value target on the host | Compromise of the parent = control over all VMs |
| Performance | Has its own CPU/RAM reservation | Overloading it slows every VM |

## 4. Relation map
```mermaid
graph LR
  A["Parent Partition"]
  H["Hypervisor"] -->|creates first| A
  A -->|creates| C["Child Partitions (VMs)"]
  A -->|hosts| VSP["Virtualization Service Providers"]
  VSP -->|talk over| VB["VMBus"]
  C -->|use| IS["Integration Services"]
  IS -->|connect to| VB
  A -->|runs| M["vmms.exe and vmwp.exe"]
  ES["ESXi monolithic design"] -->|contrasts with| A
  style A fill:#f9d77e,stroke:#333
```

### Related words & topics
| Term | Relation | Key difference / note |
|---|---|---|
| [[Hypervisor]] | Prerequisite | Thin layer below all partitions |
| [[Virtual Machine]] | Relative | Child partition in Hyper-V terms |
| [[VMBus]] | Relative | Channel between child and parent |
| [[Integration Services]] | Relative | Child-side components that use VMBus |
| [[VMware ESXi]] | Opposite (design) | Drivers inside the hypervisor, no parent OS |
| [[Hyper-V]] | Next step | Full product built around this model |

## 5. How it works
Key processes inside the parent partition:

| Component | Job |
|---|---|
| `vmms.exe` (Virtual Machine Management Service) | Creates, configures, starts/stops VMs |
| `vmwp.exe` (VM worker process) | One per running VM; emulated devices and state |
| VSPs (storage, network, video, input) | Serve synthetic device requests from VMs |
| Physical drivers | Ordinary Windows drivers talk to the hardware |

```mermaid
flowchart TD
  HW["Physical hardware"] --> HV["Hyper-V hypervisor"]
  HV --> P["Parent partition: Windows, drivers, VSPs, vmms.exe"]
  HV --> C1["Child partition: VM 1"]
  HV --> C2["Child partition: VM 2"]
  C1 -->|"VSC over VMBus"| P
  C2 -->|"VSC over VMBus"| P
  P -->|"real drivers"| HW
```

## 6. Tools & ways to work with it
- **Mental model / analogy:** The building's management office: it holds the master keys and the boiler room; tenants (VMs) call it for services.
- **Key question to ask:** "Is this setting about the host (parent) or a guest (child)?"
- **Practical methods & tools:** Server Core install for a smaller parent; `Get-VMHost` / `Set-VMHost` for host settings; keep antivirus exclusions for Hyper-V files per Microsoft guidance.
- **Go deeper:** Microsoft Learn "Hyper-V Architecture"; Windows Internals book (virtualization chapter).

## 7. Memorize the core
- **Memory hook:** Image — a **parent** holding the house keys while the **children** (VMs) ask for everything through the intercom (VMBus).
- **Don't confuse with:** a type-2 host OS — the parent partition runs *on top of* the hypervisor, not below it.

## 8. Self-check
<details>
<summary>Q1: Where do physical device drivers live in Hyper-V?</summary>

In the parent (root) partition, not inside the hypervisor.
</details>

<details>
<summary>Q2: Why should you avoid installing extra software on a Hyper-V host?</summary>

The parent partition serves I/O for all VMs and controls them; extra software adds attack surface, resource use and reboot needs that affect every VM.
</details>

## 9. My notes
- [ ] Explained it to someone / out loud
- [ ] Used it in my own example
- 
