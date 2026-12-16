---
title: VMBus
aliases: [Virtual Machine Bus, Hyper-V VMBus]
area: IT Infrastructure
tags: [topic, it-infrastructure, virtualization, hyper-v]
related: ["[[Hyper-V]]", "[[Parent Partition]]", "[[Integration Services]]", "[[Generation 2 VM]]", "[[Enhanced Session Mode]]"]
created: 2026-12-11
last_reviewed: 2026-12-11
next_review: 2026-12-12
confidence:
status: new
---

# VMBus

> **Core in one line:** Hyper-V's fast in-memory channel connecting VMs to the host's real devices.

## 1. Definition
- **Simple:** A private, super-fast "pipe" through which a virtual machine asks the host to read disks or send network data.
- **Precise:** A logical, shared-memory inter-partition communication channel in Hyper-V that connects Virtualization Service Clients (VSCs) in child partitions to Virtualization Service Providers (VSPs) in the parent partition, enabling synthetic (paravirtualized) devices.
- **Other meanings:** none common.

## 2. In a sentence
- *Everyday:* "My VM's network is fast because it uses VMBus instead of an emulated network card."
- *Professional:* "Synthetic NICs and SCSI controllers run over VMBus, avoiding the overhead of device emulation."

## 3. Area of involvement
| Field | Role of the topic there | Why it matters |
|---|---|---|
| Hyper-V I/O | Transport for storage, network, video, input | Main reason synthetic devices are fast |
| Linux on Hyper-V | `hv_vmbus` kernel module | Built into mainstream Linux kernels |
| Remote access | [[Enhanced Session Mode]] uses RDP over VMBus | Console works without guest networking |
| Azure | Same VMBus model in Azure's Hyper-V-based hosts | Azure Linux images ship VMBus drivers |

## 4. Relation map
```mermaid
graph LR
  A["VMBus"]
  P["Parent Partition"] -->|hosts VSP end of| A
  IS["Integration Services"] -->|provide VSC end of| A
  A -->|carries| SD["Synthetic devices"]
  ED["Emulated devices"] -->|slower alternative to| SD
  G2["Generation 2 VM"] -->|uses only synthetic| SD
  A -->|transport for| ESM["Enhanced Session Mode"]
  V["virtio on KVM"] -->|equivalent concept| A
  style A fill:#f9d77e,stroke:#333
```

### Related words & topics
| Term | Relation | Key difference / note |
|---|---|---|
| [[Parent Partition]] | Prerequisite | Provides the VSP side |
| [[Integration Services]] | Relative | Guest-side drivers and services that use VMBus |
| Emulated devices | Opposite | Imitate old real hardware (e.g. legacy NIC, IDE); slower |
| virtio ([[KVM]]) | Relative | KVM's equivalent paravirtual I/O standard |
| [[Generation 2 VM]] | Next step | Drops most emulated devices in favour of VMBus |
| [[Enhanced Session Mode]] | Next step | Uses VMBus for a rich console |

## 5. How it works
```mermaid
flowchart TD
  APP["App in VM writes a file"] --> VSC["Storage VSC (guest driver)"]
  VSC -->|"request via shared memory ring"| VB["VMBus channel"]
  VB --> VSP["Storage VSP in parent partition"]
  VSP --> DRV["Real storage driver"]
  DRV --> DISK["Physical disk / VHDX file"]
```
- Data moves through **shared memory ring buffers**; the hypervisor only signals "new data" events.
- Emulated devices instead cause many traps to the hypervisor and worker process for each I/O, which is much slower.

## 6. Tools & ways to work with it
- **Mental model / analogy:** A pneumatic tube system between apartments and the building office: no going outside (no network), no imitation post office (no emulation).
- **Key question to ask:** "Is this VM using synthetic (VMBus) or emulated devices?"
- **Practical methods & tools:** Device Manager in a Windows guest shows "Microsoft Hyper-V ..." devices and the VMBus; Linux: `lsmod | grep hv_`, `ls /sys/bus/vmbus/devices`.
- **Go deeper:** Microsoft Learn "Hyper-V Architecture"; Linux kernel docs on Hyper-V (`Documentation/virt/hyperv`).

## 7. Memorize the core
- **Memory hook:** Keyword — **VM-Bus** = a **bus** route that only runs between **VM**s and the host depot. Riders: disk, network, video, mouse.
- **Don't confuse with:** a hardware bus such as PCIe — VMBus is purely software and shared memory.

## 8. Self-check
<details>
<summary>Q1: What are VSPs and VSCs, and where does each live?</summary>

Virtualization Service Providers live in the parent partition and serve requests; Virtualization Service Clients are drivers in the child (VM) that send requests. They talk over VMBus.
</details>

<details>
<summary>Q2: A Linux VM on Hyper-V has slow networking with a "Legacy Network Adapter". What should you change?</summary>

Replace it with a standard (synthetic) Network Adapter that uses VMBus, and ensure the Hyper-V drivers (hv_netvsc) are loaded.
</details>

## 9. My notes
- [ ] Explained it to someone / out loud
- [ ] Used it in my own example
- 
