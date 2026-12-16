---
title: Containers
aliases: [Container, Docker Container, OS-level Virtualization, Hyper-V Isolation, Windows Containers]
area: IT Infrastructure
tags: [topic, it-infrastructure, virtualization, devops]
related: ["[[Hyper-V]]", "[[Virtualization]]", "[[Virtual Machine]]", "[[Hypervisor]]", "[[Nested Virtualization]]"]
created: 2026-12-11
last_reviewed: 2026-12-11
next_review: 2026-12-12
confidence:
status: new
---

# Containers

> **Core in one line:** Isolated app packages that share the host's OS kernel instead of running their own.

## 1. Definition
- **Simple:** A lunchbox for an app: it carries everything the app needs, but uses the computer's own operating system underneath.
- **Precise:** OS-level virtualization in which processes run in isolated namespaces with their own file system, network and resource limits, sharing the host kernel; packaged as images (e.g. OCI/Docker format).
- **Other meanings:** On Windows, *Hyper-V isolation* runs each container inside a lightweight utility VM with its own kernel, combining container workflow with VM-level isolation.

## 2. In a sentence
- *Everyday:* "I ran the database in a Docker container so I didn't have to install it."
- *Professional:* "We deploy 200 microservice containers on Kubernetes instead of 200 VMs."

## 3. Area of involvement
| Field | Role of the topic there | Why it matters |
|---|---|---|
| Software delivery / DevOps | Standard packaging | Same image runs on laptop and server |
| Cloud-native | Kubernetes, AKS/EKS/GKE | Scale services in seconds |
| Windows & Hyper-V | Process vs Hyper-V isolation | Choose sharing vs stronger isolation |
| Windows desktop | Docker Desktop uses WSL 2 (which runs on the Hyper-V hypervisor) | Hypervisor is involved even for "Linux containers on Windows" |

## 4. Relation map
```mermaid
graph LR
  A["Containers"]
  V["Virtualization"] -->|OS-level form of| A
  K["Shared host kernel"] -->|basis of| A
  VM["Virtual Machine"] -->|heavier alternative to| A
  A -->|Windows option| HI["Hyper-V isolation"]
  HI -->|uses| H["Hypervisor"]
  A -->|orchestrated by| KU["Kubernetes"]
  A -->|inside a VM may need| NV["Nested Virtualization"]
  style A fill:#f9d77e,stroke:#333
```

### Related words & topics
| Term | Relation | Key difference / note |
|---|---|---|
| [[Virtualization]] | Prerequisite | Containers are OS-level virtualization |
| [[Virtual Machine]] | Opposite / contrast | VM has its own kernel; container shares one |
| [[Hypervisor]] | Relative | Only needed for Hyper-V isolation / VM-based runtimes |
| [[Nested Virtualization]] | Next step | Hyper-V isolated containers inside a VM need it |
| Kubernetes | Next step | Orchestrates containers at scale |

## 5. How it works
| | Container (process isolation) | Container (Hyper-V isolation) | Virtual machine |
|---|---|---|---|
| Kernel | Shared with host | Own, in a utility VM | Own |
| Start time | ~seconds or less | Slower than process | Tens of seconds to minutes |
| Size | MBs to hundreds of MBs | Similar image, plus VM overhead | GBs |
| Isolation | Namespaces/cgroups (Linux) or job objects (Windows) | Hypervisor boundary | Hypervisor boundary |
| Host/guest OS match | Must match kernel (Linux on Linux; Windows version rules) | Looser version rules on Windows | Any OS |

```mermaid
flowchart TD
  HW["Hardware"] --> OS["Host OS kernel"]
  OS --> RT["Container runtime (containerd, Docker)"]
  RT --> C1["Container A: app + libs"]
  RT --> C2["Container B: app + libs"]
```

> ⚠️ Time-sensitive: Windows container version-compatibility rules and Docker Desktop licensing change; check current docs.

## 6. Tools & ways to work with it
- **Mental model / analogy:** VMs are separate houses; containers are apartments sharing one building's foundation and plumbing (kernel).
- **Key question to ask:** "Does this workload need its own kernel or stronger isolation? If yes, VM or Hyper-V isolation."
- **Practical methods & tools:** Docker / Podman, `docker run --isolation=hyperv` (Windows), Kubernetes, WSL 2.
- **Go deeper:** Docker docs; Microsoft Learn "Windows containers" and "Isolation modes"; Kubernetes docs.

## 7. Memorize the core
- **Memory hook:** Analogy — **shipping containers**: standard box, any ship (host) can carry it, but every box rides on the same ship's hull (kernel).
- **Don't confuse with:** a VM — containers do not virtualize hardware.

## 8. Self-check
<details>
<summary>Q1: What is the core technical difference between a container and a VM?</summary>

A container shares the host OS kernel; a VM runs its own full OS kernel on virtual hardware provided by a hypervisor.
</details>

<details>
<summary>Q2: You must run untrusted customer code in Windows containers on a shared host. Which isolation mode?</summary>

Hyper-V isolation: each container gets its own kernel in a utility VM, so a kernel exploit doesn't reach the host or other containers.
</details>

## 9. My notes
- [ ] Explained it to someone / out loud
- [ ] Used it in my own example
- 
