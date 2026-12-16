---
title: Virtualization-Based Security
aliases: [VBS, Credential Guard, HVCI, Memory Integrity, Virtual Secure Mode, VSM]
area: IT Infrastructure
tags: [topic, it-infrastructure, security, virtualization]
related: ["[[Hyper-V]]", "[[Hypervisor]]", "[[Hardware-Assisted Virtualization]]", "[[Generation 2 VM]]"]
created: 2026-12-11
last_reviewed: 2026-12-11
next_review: 2026-12-12
confidence:
status: new
---

# Virtualization-Based Security

> **Core in one line:** Windows uses the Hyper-V hypervisor to wall off secrets from the OS itself.

## 1. Definition
- **Simple:** Windows builds a locked safe-room next to itself, using the hypervisor, so even malware that takes over Windows can't open it.
- **Precise:** A Windows security architecture that uses the Hyper-V hypervisor to create an isolated Virtual Secure Mode (VTL1) alongside the normal OS (VTL0), hosting features like Credential Guard and Hypervisor-protected Code Integrity (HVCI / Memory integrity).
- **Other meanings:** none common.

## 2. In a sentence
- *Everyday:* "Memory integrity is on in Windows Security, so VBS is running on my laptop."
- *Professional:* "Credential Guard via VBS blocks pass-the-hash by keeping NTLM hashes and Kerberos tickets in an isolated process."

## 3. Area of involvement
| Field | Role of the topic there | Why it matters |
|---|---|---|
| Endpoint security | Credential Guard, HVCI | Defeats classic credential theft (e.g. Mimikatz-style dumping of LSASS secrets) |
| Windows 11 | Often enabled by default on new devices | ⚠️ Can affect performance in games or other hypervisors |
| Gaming / other hypervisors | Hypervisor is active even without Hyper-V role | Older VirtualBox/VMware versions conflicted with it |
| Compliance | Part of security baselines | Required in many hardened builds |

## 4. Relation map
```mermaid
graph LR
  A["Virtualization-Based Security"]
  H["Hypervisor (Hyper-V)"] -->|foundation of| A
  HAV["Hardware-Assisted Virtualization"] -->|required by| A
  SB["UEFI Secure Boot + TPM"] -->|strengthens| A
  A -->|hosts| CG["Credential Guard"]
  A -->|hosts| HVCI["Memory integrity: HVCI"]
  G2["Generation 2 VM with vTPM"] -->|enables VBS in guests| A
  NO["Traditional kernel-only security"] -->|opposite of| A
  style A fill:#f9d77e,stroke:#333
```

### Related words & topics
| Term | Relation | Key difference / note |
|---|---|---|
| [[Hypervisor]] | Prerequisite | VBS needs the Hyper-V hypervisor loaded |
| [[Hardware-Assisted Virtualization]] | Prerequisite | VT-x/AMD-V, SLAT; IOMMU recommended |
| [[Hyper-V]] | Relative | Same hypervisor; full Hyper-V role not required |
| Kernel-only security | Opposite | A kernel exploit sees everything |
| [[Generation 2 VM]] | Next step | Run VBS inside VMs (Secure Boot, vTPM) |

## 5. How it works
```mermaid
flowchart TD
  HW["Hardware: CPU virtualization, SLAT, TPM"] --> HV["Hyper-V hypervisor"]
  HV --> V0["VTL0: normal Windows kernel + apps"]
  HV --> V1["VTL1: secure kernel + isolated processes"]
  V1 --> CG["Credential Guard: LSAIso.exe holds secrets"]
  V1 --> CI["HVCI: checks kernel code before it runs"]
  V0 -.->|"cannot read memory of"| V1
```
- **VTL = Virtual Trust Level.** Higher VTL can see lower; VTL0 (even the Windows kernel) cannot read VTL1 memory.
- **HVCI** ensures only signed kernel code runs and kernel pages can't be both writable and executable.

> ⚠️ Time-sensitive: default-on status, hardware requirements and feature names vary by Windows version and device; check current Microsoft docs.

## 6. Tools & ways to work with it
- **Mental model / analogy:** A bank inside a bank: even the bank manager (Windows kernel) can't open the inner vault; only the security company (hypervisor) controls it.
- **Key question to ask:** "Is VBS running, and which services (Credential Guard, HVCI) are active?"
- **Practical methods & tools:** `msinfo32` → System Summary → *Virtualization-based security* rows; Windows Security → Device security → Core isolation; Group Policy *Turn On Virtualization Based Security*; PowerShell `Get-CimInstance -ClassName Win32_DeviceGuard -Namespace root\Microsoft\Windows\DeviceGuard`.
- **Go deeper:** Microsoft Learn "Virtualization-based Security (VBS)", "Credential Guard overview".

## 7. Memorize the core
- **Memory hook:** Image — **two floors**: VTL0 is the busy ground floor (Windows), VTL1 is the locked upstairs vault; the hypervisor is the staircase guard.
- **Don't confuse with:** running a VM — VBS doesn't create a normal guest VM; it splits *one* Windows into trust levels.

## 8. Self-check
<details>
<summary>Q1: What is VTL1 and what runs there?</summary>

Virtual Trust Level 1, the isolated secure mode created by the hypervisor. It runs the secure kernel and isolated processes such as Credential Guard's LSAIso.
</details>

<details>
<summary>Q2: An old VirtualBox version runs very slowly on a new Windows 11 PC where Hyper-V was never installed. Why might that be?</summary>

VBS/memory integrity loads the Hyper-V hypervisor anyway, so the other hypervisor must run on top of it (via the Windows Hypervisor Platform) or fall back to slower modes.
</details>

## 9. My notes
- [ ] Explained it to someone / out loud
- [ ] Used it in my own example
- 
