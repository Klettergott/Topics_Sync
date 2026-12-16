---
title: Virtual Switch
aliases: [vSwitch, Hyper-V Virtual Switch, Hyper-V Extensible Switch, VM Switch]
area: IT Infrastructure
tags: [topic, it-infrastructure, virtualization, networking]
related: ["[[Hyper-V]]", "[[Virtual Machine]]", "[[VMBus]]", "[[Nested Virtualization]]", "[[Live Migration]]"]
created: 2026-12-11
last_reviewed: 2026-12-11
next_review: 2026-12-12
confidence:
status: new
---

# Virtual Switch

> **Core in one line:** A software network switch that connects VMs to each other, the host, and outside.

## 1. Definition
- **Simple:** A pretend network switch inside the computer that plugs virtual machines into a network.
- **Precise:** A software layer-2 Ethernet switch in the Hyper-V host that forwards frames between VM network adapters, the management OS and (optionally) a physical NIC, with support for VLANs, QoS, port ACLs and extensions.
- **Other meanings:** VMware's *vSwitch* / *Distributed Switch* and Linux *bridge* / *Open vSwitch* serve the same role elsewhere.

## 2. In a sentence
- *Everyday:* "My VM had no internet until I connected it to the external virtual switch."
- *Professional:* "We use a SET-teamed external switch with VLAN tagging per tenant VM."

## 3. Area of involvement
| Field | Role of the topic there | Why it matters |
|---|---|---|
| VM networking | Every VM NIC plugs into one | No switch = no network for the VM |
| Lab building | Isolated private networks | Safe test labs, malware analysis |
| Data center | VLANs, QoS, SR-IOV, teaming | Multi-tenant traffic separation |
| Software-defined networking | Base for Hyper-V SDN / network virtualization | Overlay networks in large deployments |

## 4. Relation map
```mermaid
graph LR
  A["Virtual Switch"]
  NIC["Physical NIC"] -->|uplink for external| A
  VM["Virtual Machine"] -->|vNIC plugs into| A
  A -->|type| E["External"]
  A -->|type| I["Internal"]
  A -->|type| PR["Private"]
  A -->|client default| DS["Default Switch with NAT"]
  A -->|teaming| SET["Switch Embedded Teaming"]
  PS["Physical switch"] -->|hardware counterpart| A
  A -->|leads to| LM["Live Migration networks"]
  style A fill:#f9d77e,stroke:#333
```

### Related words & topics
| Term | Relation | Key difference / note |
|---|---|---|
| [[Virtual Machine]] | Prerequisite | Owns the virtual NIC that connects |
| Physical switch | Relative | Same layer-2 job, in hardware |
| [[VMBus]] | Relative | Synthetic NIC traffic travels over VMBus to the switch |
| [[Nested Virtualization]] | Next step | Needs MAC address spoofing or NAT for inner VMs |
| [[Live Migration]] | Next step | Switch names must match on both hosts |

## 5. How it works
| Type | VM ↔ VM | VM ↔ Host | VM ↔ Physical network |
|---|---|---|---|
| **External** | ✅ | ✅ (if "Allow management OS to share" is on) | ✅ |
| **Internal** | ✅ | ✅ | ❌ (unless you add NAT/routing) |
| **Private** | ✅ | ❌ | ❌ |
| **Default Switch** (Windows 10 1709+ client) | ✅ | ✅ | ✅ via NAT, automatic DHCP |

```mermaid
flowchart TD
  V1["VM 1 vNIC"] --> SW["External virtual switch"]
  V2["VM 2 vNIC"] --> SW
  H["Host management vNIC"] --> SW
  SW --> PN["Physical NIC"]
  PN --> LAN["Physical LAN / internet"]
```

> ⚠️ Time-sensitive: Default Switch exists on Windows client Hyper-V, not on Windows Server. Switch Embedded Teaming (SET) replaced LBFO teaming for Hyper-V switches from Windows Server 2016 on; check current docs.

## 6. Tools & ways to work with it
- **Mental model / analogy:** A power strip for network cables inside the PC: external has a cord to the wall, internal powers only the desk, private connects only gadgets to each other.
- **Key question to ask:** "Who must this VM reach: other VMs, the host, or the outside world?"
- **Practical methods & tools:** Hyper-V Manager → Virtual Switch Manager; `New-VMSwitch -Name Ext -NetAdapterName "Ethernet"`, `New-VMSwitch -Name Lab -SwitchType Private`; `Set-VMNetworkAdapterVlan` for VLANs.
- **Go deeper:** Microsoft Learn "Hyper-V Virtual Switch"; "Create a virtual switch for Hyper-V VMs".

## 7. Memorize the core
- **Memory hook:** Rhyme — "**External** reaches the world, **Internal** stays in the house, **Private** is a secret between VMs only."
- **Don't confuse with:** a virtual network adapter (vNIC) — the vNIC is the VM's port; the switch is what it plugs into.

## 8. Self-check
<details>
<summary>Q1: Which switch type lets VMs talk to each other and the host, but not the physical LAN?</summary>

Internal.
</details>

<details>
<summary>Q2: You build an isolated malware lab where VMs must never reach the host or network. Which switch type?</summary>

Private: VMs can only reach other VMs on the same switch.
</details>

## 9. My notes
- [ ] Explained it to someone / out loud
- [ ] Used it in my own example
- 
