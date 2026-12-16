---
title: Hardware-Assisted Virtualization
aliases: [VT-x, AMD-V, Intel VT, SVM, SLAT, EPT, RVI, NPT, CPU virtualization extensions]
area: IT Infrastructure
tags: [topic, it-infrastructure, virtualization, hardware]
related: ["[[Hyper-V]]", "[[Virtualization]]", "[[Hypervisor]]", "[[Nested Virtualization]]", "[[Virtualization-Based Security]]"]
created: 2026-12-11
last_reviewed: 2026-12-11
next_review: 2026-12-12
confidence:
status: new
---

# Hardware-Assisted Virtualization

> **Core in one line:** CPU features that let hypervisors run guests safely at near-native speed.

## 1. Definition
- **Simple:** Special built-in abilities of the processor that make running pretend computers fast and safe.
- **Precise:** Processor extensions (Intel VT-x, AMD-V) that add a privileged hypervisor mode and guest-mode execution, plus SLAT (Intel EPT, AMD RVI/NPT) for hardware-translated guest memory.
- **Other meanings:** *VT-d / AMD-Vi* (IOMMU) is the related I/O extension for passing devices into VMs.

## 2. In a sentence
- *Everyday:* "Hyper-V wouldn't install until I enabled virtualization in the BIOS."
- *Professional:* "All hosts need VT-x with EPT and VT-d enabled in firmware before we deploy Hyper-V."

## 3. Area of involvement
| Field | Role of the topic there | Why it matters |
|---|---|---|
| Hyper-V | Hard requirement | Without it, the Hyper-V role cannot be enabled |
| Hardware procurement | Checkbox on CPU spec | Nearly all current server/desktop CPUs have it, but firmware may disable it |
| Security | Basis of [[Virtualization-Based Security]] | Credential Guard and memory integrity rely on it |
| Device passthrough | IOMMU (VT-d / AMD-Vi) | Needed for Discrete Device Assignment and SR-IOV |

## 4. Relation map
```mermaid
graph LR
  A["Hardware-Assisted Virtualization"]
  CPU["Modern x64 CPU"] -->|provides| A
  FW["BIOS / UEFI setting"] -->|must enable| A
  A -->|includes| S["SLAT: EPT / RVI"]
  A -->|related| IO["IOMMU: VT-d / AMD-Vi"]
  A -->|required by| H["Hypervisor"]
  H -->|example| HV["Hyper-V"]
  BT["Software binary translation"] -->|older alternative to| A
  A -->|enables| VBS["Virtualization-Based Security"]
  A -->|exposed to guest for| N["Nested Virtualization"]
  style A fill:#f9d77e,stroke:#333
```

### Related words & topics
| Term | Relation | Key difference / note |
|---|---|---|
| [[Virtualization]] | Prerequisite | The concept this hardware accelerates |
| [[Hypervisor]] | Relative | The software that uses these CPU features |
| [[Hyper-V]] | Relative | Requires VT-x/AMD-V, SLAT and DEP |
| Binary translation | Opposite | Software-only trick used before ~2006 |
| [[Virtualization-Based Security]] | Next step | Security built on the same features |
| [[Nested Virtualization]] | Next step | Exposes these extensions to a guest |

## 5. How it works
| Feature | Intel name | AMD name | What it solves |
|---|---|---|---|
| CPU virtualization | VT-x (VMX) | AMD-V (SVM) | Guest kernels run directly; sensitive instructions trap to hypervisor |
| SLAT | EPT | RVI / NPT | Hardware translates guest memory to host memory (no slow shadow page tables) |
| IOMMU | VT-d | AMD-Vi | Safe DMA for devices assigned to VMs |
| No-execute | XD | NX | Required by Hyper-V (DEP) |

```mermaid
flowchart TD
  G["Guest kernel runs instruction"] --> Q{"Sensitive instruction?"}
  Q -->|"No"| R["Runs directly on CPU"]
  Q -->|"Yes"| E["VM exit to hypervisor"]
  E --> H["Hypervisor handles it"]
  H --> EN["VM entry: guest resumes"]
```

> ⚠️ Time-sensitive: Hyper-V on Windows 10/11 and Windows Server 2016+ requires SLAT. Check current Microsoft system requirements for exact CPU lists.

## 6. Tools & ways to work with it
- **Mental model / analogy:** A building with a security desk built into the doorframe instead of a guard who has to read every letter by hand.
- **Key question to ask:** "Is it supported by the CPU **and** enabled in firmware?"
- **Practical methods & tools:** Windows `systeminfo` → *Hyper-V Requirements* (shows VM Monitor Mode Extensions, SLAT, DEP, "Virtualization Enabled In Firmware"); Task Manager → Performance → CPU → *Virtualization: Enabled*; Linux `lscpu` / `grep -E 'vmx|svm' /proc/cpuinfo`.
- **Go deeper:** Intel SDM Vol. 3 (VMX chapters); AMD64 APM Vol. 2 (SVM); Microsoft Learn Hyper-V system requirements.

## 7. Memorize the core
- **Memory hook:** Acronym trio — **"V, S, I"**: **V**T-x/AMD-V (run guests), **S**LAT (translate memory), **I**OMMU (protect devices).
- **Don't confuse with:** *Hyper-Threading* (SMT) — runs two threads per core; nothing to do with VMs.

## 8. Self-check
<details>
<summary>Q1: What does SLAT do and what are its Intel and AMD names?</summary>

It lets the CPU translate guest-physical to host-physical memory in hardware. Intel: EPT. AMD: RVI (also NPT).
</details>

<details>
<summary>Q2: Hyper-V won't enable, and systeminfo says "Virtualization Enabled In Firmware: No". What do you do?</summary>

Reboot into BIOS/UEFI and enable Intel VT-x / AMD SVM (often named "Intel Virtualization Technology" or "SVM Mode"), then retry.
</details>

## 9. My notes
- [ ] Explained it to someone / out loud
- [ ] Used it in my own example
- 
