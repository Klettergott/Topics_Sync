---
title: Dynamic Memory
aliases: [Hyper-V Dynamic Memory, Memory ballooning (Hyper-V)]
area: IT Infrastructure
tags: [topic, it-infrastructure, virtualization, hyper-v]
related: ["[[Hyper-V]]", "[[Virtual Machine]]", "[[Integration Services]]", "[[Nested Virtualization]]"]
created: 2026-12-11
last_reviewed: 2026-12-11
next_review: 2026-12-12
confidence:
status: new
---

# Dynamic Memory

> **Core in one line:** Hyper-V moves RAM between running VMs based on what each actually needs.

## 1. Definition
- **Simple:** Instead of giving each VM a fixed amount of memory, Hyper-V lends more to busy VMs and takes some back from idle ones.
- **Precise:** A Hyper-V feature (since Windows Server 2008 R2 SP1) that adjusts a running VM's assigned memory between configured Minimum and Maximum values using hot-add and guest ballooning, guided by memory demand, buffer and weight.
- **Other meanings:** *Runtime memory resize* (Windows Server 2016+) lets you change memory of a VM with **static** memory while it runs; that is a different feature.

## 2. In a sentence
- *Everyday:* "With Dynamic Memory, my three lab VMs fit into 16 GB of RAM."
- *Professional:* "We use Dynamic Memory for VDI desktops but static memory for SQL Server."

## 3. Area of involvement
| Field | Role of the topic there | Why it matters |
|---|---|---|
| Consolidation | Higher VM density | Use RAM where needed, not where reserved |
| VDI | Many idle desktops | Big savings on memory |
| Databases / some apps | Often unsupported or discouraged | Apps like SQL or Exchange size caches at startup; check vendor guidance |
| Capacity planning | Changes how RAM is counted | Watch "Memory demand" vs "Assigned memory" |

## 4. Relation map
```mermaid
graph LR
  A["Dynamic Memory"]
  IS["Integration Services"] -->|guest driver required| A
  VM["Virtual Machine"] -->|configured on| A
  A -->|adds RAM via| HA["Hot-add"]
  A -->|removes RAM via| BL["Ballooning"]
  SM["Static memory"] -->|opposite of| A
  RR["Runtime memory resize"] -->|related but separate| SM
  A -->|incompatible with| NV["Nested Virtualization"]
  OC["Memory overcommit in ESXi"] -->|similar goal| A
  style A fill:#f9d77e,stroke:#333
```

### Related words & topics
| Term | Relation | Key difference / note |
|---|---|---|
| [[Integration Services]] | Prerequisite | Guest needs the Dynamic Memory driver |
| [[Virtual Machine]] | Relative | Setting is per VM |
| Static memory | Opposite | Fixed amount, reserved at start |
| VMware memory overcommit | Relative | Similar idea, different techniques |
| [[Nested Virtualization]] | Next step / caveat | ⚠️ Microsoft docs list Dynamic Memory as not supported for VMs hosting nested VMs |

## 5. How it works
| Setting | Meaning |
|---|---|
| **Startup RAM** | Memory the VM gets to boot |
| **Minimum RAM** | Floor Hyper-V can reclaim down to |
| **Maximum RAM** | Ceiling it can grow to |
| **Memory buffer** (%) | Extra above demand kept as headroom |
| **Memory weight** | Priority when the host runs short |

```mermaid
flowchart TD
  D["Guest reports memory demand"] --> C{"Demand + buffer vs assigned?"}
  C -->|"Higher"| ADD["Hot-add RAM up to Maximum"]
  C -->|"Lower"| BAL["Balloon driver returns RAM down to Minimum"]
  ADD --> H["Host pool rebalanced by weight"]
  BAL --> H
```

## 6. Tools & ways to work with it
- **Mental model / analogy:** A shared office printer paper stack: each desk gets a few sheets, and refills come from the pile when someone prints a lot.
- **Key question to ask:** "Does the guest app support Dynamic Memory, and are Min/Max sensible?"
- **Practical methods & tools:** `Set-VMMemory -VMName X -DynamicMemoryEnabled $true -MinimumBytes 1GB -StartupBytes 2GB -MaximumBytes 8GB -Buffer 20`; Hyper-V Manager Memory tab shows Assigned, Demand, Status.
- **Go deeper:** Microsoft Learn "Hyper-V Dynamic Memory Overview"; vendor support statements for each app.

## 7. Memorize the core
- **Memory hook:** Image — a **balloon** inside the VM: inflate it to squeeze RAM back to the host, deflate (or hot-add) to give it more.
- **Don't confuse with:** runtime memory resize — that changes a *static* VM's RAM on request; Dynamic Memory adjusts automatically.

## 8. Self-check
<details>
<summary>Q1: Which five values control Dynamic Memory?</summary>

Startup RAM, Minimum RAM, Maximum RAM, memory buffer and memory weight.
</details>

<details>
<summary>Q2: A host runs 40 mostly idle VDI desktops and two SQL Servers. How do you configure memory?</summary>

Dynamic Memory for the VDI desktops to boost density; static memory (sized properly) for the SQL Servers, which manage their own memory cache.
</details>

## 9. My notes
- [ ] Explained it to someone / out loud
- [ ] Used it in my own example
- 
