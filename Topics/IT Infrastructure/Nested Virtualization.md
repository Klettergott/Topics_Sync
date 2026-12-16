---
title: Nested Virtualization
aliases: [Nested Hyper-V, VM inside a VM, Nested VMs]
area: IT Infrastructure
tags: [topic, it-infrastructure, virtualization, hyper-v]
related: ["[[Hyper-V]]", "[[Hardware-Assisted Virtualization]]", "[[Virtual Machine]]", "[[Dynamic Memory]]", "[[Virtual Switch]]", "[[Containers]]"]
created: 2026-12-11
last_reviewed: 2026-12-11
next_review: 2026-12-12
confidence:
status: new
---

# Nested Virtualization

> **Core in one line:** Running a hypervisor, and its VMs, inside a virtual machine.

## 1. Definition
- **Simple:** Putting a virtual computer inside another virtual computer, like a box inside a box.
- **Precise:** Exposing hardware virtualization extensions (VT-x / AMD-V) to a guest so it can run its own hypervisor (e.g. Hyper-V, WSL 2, Docker with Hyper-V isolation) and nested guest VMs.
- **Other meanings:** none common.

## 2. In a sentence
- *Everyday:* "I built a whole Hyper-V cluster lab on my laptop with nested virtualization."
- *Professional:* "Our Azure build agents need nested virtualization to run Android emulators and Hyper-V containers."

## 3. Area of involvement
| Field | Role of the topic there | Why it matters |
|---|---|---|
| Labs & training | Full clusters on one machine | Learn [[Failover Clustering]] without spare servers |
| Cloud | Hyper-V/WSL inside Azure VMs | Only on VM sizes that support it ⚠️ |
| Containers | Hyper-V isolated containers inside a VM | Extra isolation layer |
| Dev tools | Emulators, Docker Desktop in a VM | Common for CI agents |

## 4. Relation map
```mermaid
graph LR
  A["Nested Virtualization"]
  HAV["Hardware-Assisted Virtualization"] -->|exposed to guest for| A
  VM["Virtual Machine"] -->|becomes host in| A
  A -->|lets guest run| HV["Hyper-V inside VM"]
  A -->|enables| CT["Hyper-V isolated Containers"]
  A -->|needs network option| VS["Virtual Switch: MAC spoofing or NAT"]
  DM["Dynamic Memory"] -->|not supported with| A
  A -->|used for| LAB["Cluster labs"]
  style A fill:#f9d77e,stroke:#333
```

### Related words & topics
| Term | Relation | Key difference / note |
|---|---|---|
| [[Hardware-Assisted Virtualization]] | Prerequisite | The CPU features passed into the guest |
| [[Virtual Machine]] | Prerequisite | The L1 guest that becomes a host |
| [[Dynamic Memory]] | Opposite / conflict | Must be off on the VM that hosts nested VMs |
| [[Virtual Switch]] | Relative | Inner VMs need MAC spoofing or NAT for network |
| [[Containers]] | Next step | Hyper-V isolation inside a VM |

## 5. How it works
Levels: **L0** = physical host, **L1** = VM running a hypervisor, **L2** = VM inside that VM.

```mermaid
flowchart TD
  L0["L0: Physical host with Hyper-V"] --> L1["L1: VM with VT-x/AMD-V exposed, runs Hyper-V"]
  L1 --> L2A["L2: nested VM 1"]
  L1 --> L2B["L2: nested VM 2"]
```

Setup steps (VM must be **off**):
1. `Set-VMProcessor -VMName X -ExposeVirtualizationExtensions $true`
2. Disable Dynamic Memory; give it enough static RAM.
3. Networking: `Set-VMNetworkAdapter -VMName X -MacAddressSpoofing On` (or use NAT inside L1).
4. Install Hyper-V inside the L1 guest.

> ⚠️ Time-sensitive: Intel VT-x support arrived with Windows Server 2016 / Windows 10 (1511). AMD support came later (Windows 11 and Windows Server 2022 onward). Performance overhead is significant; not generally supported for production workloads. Check current Microsoft docs.

## 6. Tools & ways to work with it
- **Mental model / analogy:** Russian nesting dolls (matryoshka): each doll can hold another doll.
- **Key question to ask:** "Does the L0 host's CPU and OS version support exposing extensions for this vendor?"
- **Practical methods & tools:** `Get-VMProcessor -VMName X | Select ExposeVirtualizationExtensions`; Azure: choose a VM size listed as supporting nested virtualization.
- **Go deeper:** Microsoft Learn "Run Hyper-V in a Virtual Machine with Nested Virtualization".

## 7. Memorize the core
- **Memory hook:** Image — **matryoshka dolls** labelled L0, L1, L2. The middle doll needs a "key" (exposed VT-x) to open its own lid.
- **Don't confuse with:** running containers in a VM — normal (process-isolated) containers don't need nested virtualization; Hyper-V isolated ones do.

## 8. Self-check
<details>
<summary>Q1: Which PowerShell setting enables nested virtualization for a VM?</summary>

`Set-VMProcessor -VMName X -ExposeVirtualizationExtensions $true`, with the VM turned off.
</details>

<details>
<summary>Q2: Your nested L2 VMs have no network although L1 does. What's a likely fix?</summary>

Enable MAC address spoofing on L1's network adapter on the L0 host (or set up NAT inside L1).
</details>

## 9. My notes
- [ ] Explained it to someone / out loud
- [ ] Used it in my own example
- 
