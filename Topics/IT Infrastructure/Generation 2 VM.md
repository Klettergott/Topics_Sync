---
title: Generation 2 VM
aliases: [Gen 2 VM, Generation 2 Virtual Machine, Gen2, Generation 1 VM]
area: IT Infrastructure
tags: [topic, it-infrastructure, virtualization, hyper-v]
related: ["[[Hyper-V]]", "[[Virtual Machine]]", "[[VHDX]]", "[[VMBus]]", "[[Virtualization-Based Security]]"]
created: 2026-12-11
last_reviewed: 2026-12-11
next_review: 2026-12-12
confidence:
status: new
---

# Generation 2 VM

> **Core in one line:** Modern Hyper-V VM type: UEFI firmware, Secure Boot, synthetic devices only.

## 1. Definition
- **Simple:** The newer, cleaner kind of Hyper-V virtual machine that starts like a modern PC instead of an old one.
- **Precise:** A Hyper-V VM type (since Windows Server 2012 R2) with UEFI firmware instead of BIOS, Secure Boot, optional virtual TPM, and no legacy emulated devices; boots from SCSI-attached VHDX, DVD or PXE over a synthetic NIC.
- **Other meanings:** *Generation 1 VM* = the older BIOS-based type with emulated IDE, legacy NIC, floppy and COM ports.

## 2. In a sentence
- *Everyday:* "I picked Generation 2 so I could install Windows 11 with Secure Boot and TPM."
- *Professional:* "All new VMs are Gen 2; Gen 1 only for 32-bit or legacy guests."

## 3. Area of involvement
| Field | Role of the topic there | Why it matters |
|---|---|---|
| Hyper-V VM creation | Chosen once at creation | ⚠️ Cannot be changed later in place |
| Security | Secure Boot, vTPM, shielded VMs | Needed for Windows 11, BitLocker in guest, VBS |
| Performance | Synthetic-only devices | Faster boot and install |
| Azure | Azure supports Gen 1 and Gen 2 images | Some VM sizes / features need Gen 2 |

## 4. Relation map
```mermaid
graph LR
  A["Generation 2 VM"]
  G1["Generation 1 VM"] -->|older alternative to| A
  A -->|firmware| U["UEFI + Secure Boot"]
  A -->|boot disk| V["VHDX on SCSI"]
  A -->|devices via| VB["VMBus synthetic devices"]
  A -->|supports| T["Virtual TPM"]
  T -->|enables| VBS["Virtualization-Based Security in guest"]
  A -->|requires| X64["64-bit guest OS"]
  style A fill:#f9d77e,stroke:#333
```

### Related words & topics
| Term | Relation | Key difference / note |
|---|---|---|
| [[Virtual Machine]] | Prerequisite | General concept |
| Generation 1 VM | Opposite | BIOS, IDE boot, emulated devices, supports 32-bit guests |
| [[VHDX]] | Relative | Gen 2 boots only from VHDX (not VHD) |
| [[VMBus]] | Relative | All Gen 2 devices are synthetic |
| [[Virtualization-Based Security]] | Next step | Guest VBS needs Secure Boot / vTPM |

## 5. How it works
| Feature | Generation 1 | Generation 2 |
|---|---|---|
| Firmware | BIOS | UEFI |
| Secure Boot | ❌ | ✅ (Windows or Microsoft UEFI CA template for Linux) |
| Virtual TPM | ❌ | ✅ |
| Boot disk controller | IDE (emulated) | SCSI (synthetic) |
| Disk format for boot | VHD or VHDX | VHDX only |
| PXE boot | Legacy NIC | Standard synthetic NIC |
| Guest OS | 32- and 64-bit | 64-bit only (Windows 8 / Server 2012+, many Linux distros) |

> ⚠️ Linux guests with Secure Boot often need the template set to *Microsoft UEFI Certificate Authority* (`Set-VMFirmware -SecureBootTemplate MicrosoftUEFICertificateAuthority`).

## 6. Tools & ways to work with it
- **Mental model / analogy:** Gen 1 is a 2005 PC with every legacy port; Gen 2 is a modern laptop with only USB-C.
- **Key question to ask:** "Is the guest 64-bit and UEFI-capable? Then Gen 2."
- **Practical methods & tools:** `New-VM -Name X -Generation 2 -NewVHDPath ... -NewVHDSizeBytes 60GB`; `Get-VM | Select Name, Generation`; `Enable-VMTPM` (needs a key protector set first).
- **Go deeper:** Microsoft Learn "Should I create a generation 1 or 2 virtual machine in Hyper-V?".

## 7. Memorize the core
- **Memory hook:** Chunking — Gen 2 = **"U-S-S"**: **U**EFI, **S**ecure Boot, **S**CSI/Synthetic only.
- **Don't confuse with:** the *VM configuration version* (e.g. 9.0, 10.0), which tracks host feature level and *can* be upgraded; the generation cannot.

## 8. Self-check
<details>
<summary>Q1: Name three things a Gen 2 VM has that Gen 1 lacks.</summary>

UEFI firmware, Secure Boot, virtual TPM (also: SCSI boot, PXE via synthetic NIC).
</details>

<details>
<summary>Q2: You must run a 32-bit Windows guest. Which generation, and why?</summary>

Generation 1, because Gen 2 supports only 64-bit guest operating systems.
</details>

## 9. My notes
- [ ] Explained it to someone / out loud
- [ ] Used it in my own example
- 
