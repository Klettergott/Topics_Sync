---
title: Enhanced Session Mode
aliases: [ESM, Hyper-V Enhanced Session, Enhanced Session]
area: IT Infrastructure
tags: [topic, it-infrastructure, virtualization, hyper-v]
related: ["[[Hyper-V]]", "[[VMBus]]", "[[Integration Services]]", "[[Virtual Machine]]"]
created: 2026-12-11
last_reviewed: 2026-12-11
next_review: 2026-12-12
confidence:
status: new
---

# Enhanced Session Mode

> **Core in one line:** A richer VM console using RDP over VMBus: clipboard, drives, audio, any resolution.

## 1. Definition
- **Simple:** A better way to look at and use your VM's screen, with copy-paste, sound and shared drives, even without network.
- **Precise:** A Hyper-V VMConnect feature that runs a Remote Desktop Protocol session over [[VMBus]] (not the network), enabling clipboard, local drive, printer, audio, smart card and USB device redirection plus flexible display resolution.
- **Other meanings:** *Basic session* = the plain console (keyboard, mouse, screen only).

## 2. In a sentence
- *Everyday:* "Enhanced session lets me paste text from my laptop into the VM."
- *Professional:* "Enhanced Session Mode is disabled on our servers by policy; admins use basic console or RDP via jump hosts."

## 3. Area of involvement
| Field | Role of the topic there | Why it matters |
|---|---|---|
| Desktop Hyper-V | Daily VM use | Comfort: clipboard, resolution, audio |
| Troubleshooting | Works without guest network | Access VMs with broken networking |
| Security | Redirects drives/clipboard into VMs | Risk in isolated labs; disable for malware analysis |
| Linux guests | Via xrdp + hv_sock | ⚠️ Works only on configured distros |

## 4. Relation map
```mermaid
graph LR
  A["Enhanced Session Mode"]
  VB["VMBus"] -->|transport for| A
  RDP["Remote Desktop Protocol"] -->|protocol inside| A
  IS["Integration Services"] -->|guest support| A
  VC["VMConnect"] -->|client for| A
  BS["Basic session"] -->|simpler alternative| A
  A -->|redirects| R["Clipboard, drives, audio, USB"]
  NR["Normal RDP over network"] -->|contrast| A
  style A fill:#f9d77e,stroke:#333
```

### Related words & topics
| Term | Relation | Key difference / note |
|---|---|---|
| [[VMBus]] | Prerequisite | Carries the RDP session instead of the network |
| [[Integration Services]] | Prerequisite | Guest-side support |
| Basic session | Opposite | Screen, keyboard, mouse only |
| Remote Desktop (network) | Relative | Needs guest IP, firewall rules, network |
| [[Virtual Machine]] | Relative | Per-VM console experience |

## 5. How it works
```mermaid
flowchart TD
  U["You open VMConnect"] --> C{"Enhanced allowed on host and supported by guest?"}
  C -->|"Yes"| E["RDP session over VMBus: clipboard, drives, audio"]
  C -->|"No"| B["Basic session: screen, keyboard, mouse"]
```
Requirements:
- **Host:** `Set-VMHost -EnableEnhancedSessionMode $true` (on by default on Windows client, off on Windows Server).
- **Guest (Windows):** Windows 8.1 / Server 2012 R2 or later; Remote Desktop Services running; user signs in through the RDP prompt.
- **Guest (Linux):** xrdp configured for hv_sock; e.g. Ubuntu images from Hyper-V *Quick Create*. Per VM: `Set-VM -VMName X -EnhancedSessionTransportType HvSocket`.

> ⚠️ Time-sensitive: Linux support depends on distro and setup scripts; check current Microsoft and distro guidance.

## 6. Tools & ways to work with it
- **Mental model / analogy:** Basic session = looking through a window; enhanced session = sitting at the desk with your own USB stick and headphones.
- **Key question to ask:** "Do I want host resources (clipboard, drives) to reach this VM?"
- **Practical methods & tools:** VMConnect View menu → *Enhanced session* toggle; *Show Options* to choose resolution and redirected devices.
- **Go deeper:** Microsoft Learn "Share devices with your virtual machine".

## 7. Memorize the core
- **Memory hook:** Keyword — **ESM = "Easy Sharing Mode"**: easy sharing of clipboard, drives and sound, all through the VMBus, not the network.
- **Don't confuse with:** normal Remote Desktop — ESM needs no IP address or open RDP port on the guest network.

## 8. Self-check
<details>
<summary>Q1: Which transport does Enhanced Session Mode use, and why does that matter?</summary>

RDP over VMBus. It works even when the guest has no network connectivity.
</details>

<details>
<summary>Q2: You analyze malware in a VM. Should Enhanced Session be on? Why?</summary>

No. Clipboard and drive redirection create paths between the infected VM and your host; use a basic session.
</details>

## 9. My notes
- [ ] Explained it to someone / out loud
- [ ] Used it in my own example
- 
