<div align="center">

# 🧬 Helix OS — Wiki

**A modular, capability-based kernel framework written in Rust.**

[![Rust: nightly-2025-01-15](https://img.shields.io/badge/rust-nightly--2025--01--15-orange?style=flat-square&logo=rust)](#)
[![Target: x86_64 · aarch64 · riscv64](https://img.shields.io/badge/target-x86__64%20·%20aarch64%20·%20riscv64-green?style=flat-square)](#)
[![License: MIT / Apache-2.0](https://img.shields.io/badge/license-MIT%2FApache--2.0-blue?style=flat-square)](#)
[![Version: 0.4.0 Aurora](https://img.shields.io/badge/version-0.4.0%20Aurora-purple?style=flat-square)](#)

</div>

---

## Welcome

Helix is a `no_std` kernel framework targeting bare-metal `x86_64`, `aarch64`, and `riscv64`. It boots via **Limine**, **UEFI**, or **Multiboot2**, and is built entirely in Rust (edition 2021, nightly channel). The workspace is structured as a Cargo workspace of ~20 crates where subsystems provide trait-based *frameworks* and pluggable modules provide *implementations*. The core kernel is **policy-free by design**.

> **Status:** Research / pre-alpha (`v0.4.0-Aurora`). Not suitable for production use.

---

## 📚 Wiki Navigation

### Getting Started
| Page | Description |
|:-----|:------------|
| [[Quick Start]] | Build, boot, and test in 5 minutes |
| [[Development Guide]] | Environment setup, code standards, contribution workflow |
| [[Project Structure]] | Crate-by-crate directory walkthrough |

### Architecture
| Page | Description |
|:-----|:------------|
| [[Architecture Overview]] | Layered design, system overview, boot sequence, memory layout |
| [[Boot Process]] | Limine, UEFI, Multiboot2 boot protocols in detail |
| [[HAL — Hardware Abstraction Layer]] | CPU, MMU, interrupts, firmware traits & x86_64/aarch64/riscv64 backends |

### Kernel Core (TCB)
| Page | Description |
|:-----|:------------|
| [[Core — Kernel Core]] | Orchestrator, lifecycle, capabilities, resources, panic handler |
| [[Core — Syscall Framework]] | Syscall gateway, dispatcher, registry, argument validation |
| [[Core — Interrupts & IPC]] | Interrupt dispatch, exception handling, event bus, channels, message router |
| [[Core — Self‑Heal & Hot‑Reload]] | Watchdog, module crash recovery, live module replacement |

### Subsystems
| Page | Description |
|:-----|:------------|
| [[Subsystem — Memory]] | Physical allocators, virtual memory, heap, protection, address spaces |
| [[Subsystem — Execution]] | Threads, processes, scheduler trait, context switching, TLS |
| [[Subsystem — DIS]] | Dynamic Intent Scheduling — intent-based task management |
| [[Subsystem — NEXUS]] | Kernel intelligence — prediction, healing, cognition, evolution |
| [[Subsystem — Init]] | 5-phase boot DAG, dependency resolution, rollback |
| [[Subsystem — Relocation]] | ELF relocation engine, KASLR, multi-protocol support |
| [[Subsystem — Userspace]] | ELF loader, shell, process runtime, syscall handlers |

### Module System
| Page | Description |
|:-----|:------------|
| [[Module System]] | Module lifecycle, registry, ABI versioning, hot-reload protocol |
| [[Module Development Guide]] | Step-by-step guide to creating kernel modules |

### Filesystem & Storage
| Page | Description |
|:-----|:------------|
| [[HelixFS]] | Copy-on-write filesystem — B+tree, journal, compression, encryption, snapshots |

### Benchmarks & Testing
| Page | Description |
|:-----|:------------|
| [[Benchmarks]] | Benchmark engine, scheduler/memory/IPC/IRQ/stress benchmarks |

---

## 🏗️ Architecture at a Glance

```
┌─────────────────────────────────────────────────────────────────┐
│                        Applications / Shell                      │
├─────────────────────────────────────────────────────────────────┤
│                   Userspace Runtime (ELF, FD, ENV)               │
├──────────┬──────────┬──────────┬──────────┬─────────────────────┤
│ HelixFS  │   DIS    │  NEXUS   │  Init    │  Relocation         │
│ (CoW FS) │ (Intent) │ (Intel)  │ (DAG)    │  (ELF/KASLR)       │
├──────────┴──────────┴──────────┴──────────┴─────────────────────┤
│              Execution (Thread/Process/Scheduler)                │
│              Memory (Phys/Virt/Heap/Protection)                  │
├─────────────────────────────────────────────────────────────────┤
│                   Module System (Registry, ABI, Hot-Reload)      │
├─────────────────────────────────────────────────────────────────┤
│            Kernel Core — TCB (~6.4K lines)                       │
│   Orchestrator · Syscall · Interrupts · IPC · SelfHeal · Debug   │
├─────────────────────────────────────────────────────────────────┤
│            HAL — Hardware Abstraction Layer                       │
│   CPU · MMU · Interrupts · Firmware · Relocation · KASLR         │
├──────────┬──────────┬───────────────────────────────────────────┤
│  Limine  │   UEFI   │  Multiboot2        (Boot Protocols)       │
├──────────┴──────────┴───────────────────────────────────────────┤
│            Hardware: CPU · Memory · Devices · Timers             │
└─────────────────────────────────────────────────────────────────┘
```

---

## 🔑 Design Principles

| Principle | Description |
|:----------|:------------|
| **Mechanism, not policy** | The core kernel provides interrupt dispatch, capability validation, and context switching. All scheduling policies, allocation strategies, and filesystem behavior live in swappable modules outside the TCB. |
| **`no_std` everywhere** | Every crate compiles with `#![no_std]`. Dependencies: `spin`, `bitflags`, `hashbrown`, `heapless` — nothing that touches a system allocator or OS API. |
| **Trait-driven HAL** | Architecture-specific code is isolated behind trait boundaries. Adding a new target means implementing `Cpu`, `Mmu`, `InterruptController`, and `Firmware` — the rest of the kernel compiles unchanged. |
| **Hot-reload as a first-class primitive** | Module replacement at runtime: state snapshot → atomic swap → ABI compatibility check → automatic rollback. |
| **Self-healing by default** | Watchdog + health-monitor + recovery-manager pipeline. When a module crashes, the kernel can restart it and migrate state without a full reboot. |

---

## 📦 Workspace Crates

| Crate | Path | Role |
|:------|:-----|:-----|
| `helix-limine` | `boot/limine/` | Limine boot protocol |
| `helix-multiboot2` | `boot/multiboot2/` | Multiboot2 boot protocol |
| `helix-uefi` | `boot/uefi/` | UEFI boot protocol |
| `helix-hal` | `hal/` | Hardware abstraction layer |
| `helix-core` | `core/` | Kernel core (TCB) |
| `helix-memory` | `subsystems/memory/` | Memory subsystem |
| `helix-execution` | `subsystems/execution/` | Execution subsystem |
| `helix-dis` | `subsystems/dis/` | Dynamic Intent Scheduling |
| `helix-nexus` | `subsystems/nexus/` | Kernel intelligence |
| `helix-init` | `subsystems/init/` | Init subsystem |
| `helix-relocation` | `subsystems/relocation/` | ELF relocation |
| `helix-userspace` | `subsystems/userspace/` | Userspace runtime |
| `helix-modules` | `modules/` | Module system |
| `helix-fs` | `fs/` | HelixFS filesystem |
| `helix-benchmarks` | `benchmarks/` | Benchmark suite |
| `helix-scheduler-round-robin` | `modules_impl/schedulers/round_robin/` | Round-robin scheduler |
| `helix-minimal-os` | `profiles/minimal/` | Minimal OS profile |

---

## 🔗 External Links

- [Repository](https://github.com/HelixOS-Org/helix)
- [Issues](https://github.com/HelixOS-Org/helix/issues)
- [Discussions](https://github.com/HelixOS-Org/helix/discussions)
