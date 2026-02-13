# Project Structure

> Complete directory walkthrough of the Helix OS workspace.

---

## Top-Level Layout

```
helix/
├── Cargo.toml              ← Workspace root (all crates)
├── rust-toolchain.toml     ← nightly-2025-01-15
├── rustfmt.toml            ← Code formatting rules
├── deny.toml               ← cargo-deny configuration
├── Makefile                 ← Build shortcuts
├── justfile                 ← Justfile commands
├── flake.nix               ← Nix flake for reproducible builds
├── Dockerfile              ← Container build environment
├── docker-compose.yml      ← Docker compose for CI
│
├── assets/                 ← Logos, images, static assets
│
├── boot/                   ← Boot protocol crates
│   ├── limine/             ← Limine boot protocol
│   ├── multiboot2/         ← Multiboot2 boot protocol
│   ├── uefi/               ← UEFI direct boot
│   └── src/boot.asm        ← Assembly entry point
│
├── core/                   ← Kernel core (TCB)
│   └── src/
│       ├── lib.rs          ← KernelComponent trait, errors, events
│       ├── selfheal.rs     ← Recovery manager
│       ├── orchestrator/   ← Lifecycle, capabilities, resources, panic
│       ├── syscall/        ← Gateway, dispatcher, registry, validation
│       ├── interrupts/     ← Dispatch, exceptions, routing, handlers
│       ├── ipc/            ← Channels, event bus, message router
│       ├── hotreload/      ← Registry, schedulers, crasher demo
│       └── debug/          ← Console, commands
│
├── hal/                    ← Hardware Abstraction Layer
│   └── src/
│       ├── lib.rs          ← Core traits (HAL, CPU, MMU, Interrupts)
│       ├── kaslr.rs        ← KASLR engine (RDSEED/RDRAND/TSC)
│       ├── relocation.rs   ← ELF relocation engine
│       ├── arch_stubs.rs   ← Stub implementations for testing
│       └── arch/
│           ├── x86_64/     ← GDT, IDT, PIC, PIT, APIC, paging, v2 frameworks
│           ├── aarch64/    ← GIC, MMU, PSCI, PL011, generic timer
│           └── riscv64/    ← PLIC, CLINT, SBI, Sv39/48/57
│
├── subsystems/
│   ├── memory/             ← Physical/virtual memory management
│   │   └── src/            ← Bitmap, buddy, slab, heap, protection
│   │
│   ├── execution/          ← Thread/process/scheduler framework
│   │   └── src/            ← Scheduler trait, context switch, domains
│   │
│   ├── dis/                ← Dynamic Intent Scheduling (~10.5K lines)
│   │   └── src/            ← Intent engine, MLFQ, policy, ML optimizer
│   │
│   ├── nexus/              ← Kernel intelligence (~800K+ lines)
│   │   └── src/            ← Cognitive, neural, memory/scheduler/security AI
│   │
│   ├── init/               ← 5-phase boot DAG
│   │   └── src/            ← Phase barriers, dependency resolution
│   │
│   ├── relocation/         ← ELF relocation, PIE loading
│   │   └── src/            ← Early/full relocator, KASLR
│   │
│   ├── userspace/          ← ELF loader, shell, process manager
│   │   └── src/            ← Syscalls, environment, FD table
│   │
│   └── early_boot/         ← Early boot subsystem (~23.8K lines)
│       └── src/            ← Pre-memory-init operations
│
├── modules/                ← Module system framework
│   └── src/                ← Registry, ABI, loader, IPC, v2 API
│
├── modules_impl/           ← Concrete module implementations
│   └── schedulers/
│       └── round_robin/    ← Example: round-robin scheduler module
│
├── fs/                     ← HelixFS (CoW filesystem, ~15K lines)
│   └── src/
│       ├── core/           ← Types, errors
│       ├── vfs/            ← Inode, dentry, namespace
│       ├── api/            ← POSIX handles, mount, ops
│       ├── alloc/          ← Bitmap, buddy, zone, freelist, CoW
│       ├── tree/           ← B+Tree, radix, cursor, directory
│       ├── journal/        ← WAL, txn, checkpoint, recovery
│       ├── snapshot/       ← Instant snapshots, diff, clone
│       ├── cache/          ← ARC, buffer, page cache
│       ├── compress/       ← Compression
│       ├── crypto/         ← Encryption, checksums
│       ├── disk/           ← Superblock, layout, extent, device
│       └── ops/            ← High-level operations
│
├── graphics/               ← Lumina Graphics API
│   ├── lumina-core/        ← Core engine
│   ├── lumina-render/      ← Render pipeline
│   ├── lumina-shader/      ← Shader compilation
│   ├── lumina-spirv/       ← SPIR-V backend
│   ├── lumina-3d/          ← 3D rendering
│   ├── lumina-math/        ← Math library
│   ├── lumina-mesh/        ← Mesh processing
│   ├── lumina-material/    ← Material system
│   ├── lumina-pipeline/    ← Pipeline management
│   ├── lumina-scene/       ← Scene graph
│   ├── lumina-ui/          ← UI framework
│   ├── lumina-backend/     ← GPU backend abstraction
│   ├── lumina-memory/      ← GPU memory management
│   ├── lumina-sync/        ← GPU synchronization
│   ├── lumina-asset/       ← Asset loading
│   ├── lumina-ir/          ← Intermediate representation
│   ├── lumina-derive/      ← Procedural macros
│   ├── lumina-debug/       ← Debug tools
│   ├── lumina-inspector/   ← Runtime inspector
│   ├── lumina-cli/         ← CLI tools
│   └── lumina-tools/       ← Development tools
│
├── drivers/
│   └── gpu/                ← GPU drivers
│
├── benchmarks/             ← Benchmark suite (~6.3K lines)
│   └── src/                ← Engine, scheduler, memory, IRQ, IPC, stress
│
├── profiles/               ← Build profiles
│   ├── common/             ← Shared config
│   ├── minimal/            ← Minimal boot (testing)
│   ├── limine/             ← Limine profile
│   └── uefi/               ← UEFI profile
│
├── scripts/                ← Build & utility scripts
│   ├── build.sh            ← Main build script
│   ├── run_qemu.sh         ← QEMU launcher
│   ├── test.sh             ← Test runner
│   └── ...                 ← Various helpers
│
├── build/                  ← Build output
│   ├── output/
│   │   ├── helix-kernel    ← Kernel binary (ELF)
│   │   └── BOOTX64.EFI    ← UEFI bootloader
│   ├── iso/                ← ISO image layout
│   └── logs/               ← Build logs
│
├── docs/                   ← Documentation
│   ├── ARCHITECTURE.md
│   ├── MODULE_GUIDE.md
│   ├── ROADMAP.md
│   ├── PROJECT_STRUCTURE.md
│   ├── NEXUS_EVOLUTION.md
│   ├── OS_BUILDER_GUIDE.md
│   └── ...                 ← API docs, guides, reports
│
└── target/                 ← Cargo build artifacts
    ├── x86_64-unknown-none/    ← Kernel target
    └── x86_64-unknown-linux-gnu/ ← Host target (tests)
```

---

## Crate Dependency Graph

```
                    ┌──────────┐
                    │   hal    │  ← Lowest level (no deps)
                    └────┬─────┘
                         │
                    ┌────┴─────┐
                    │   core   │  ← Depends on hal
                    └────┬─────┘
                         │
           ┌─────────────┼──────────────┐
           │             │              │
     ┌─────┴────┐  ┌─────┴────┐  ┌─────┴─────┐
     │  memory  │  │execution │  │  modules   │
     └─────┬────┘  └─────┬────┘  └─────┬─────┘
           │             │              │
     ┌─────┴─────────────┴──────────────┴──────┐
     │                                          │
     │  ┌────┐  ┌──────┐  ┌─────┐  ┌────────┐ │
     │  │dis │  │nexus │  │init │  │reloc   │ │
     │  └────┘  └──────┘  └─────┘  └────────┘ │
     │                                          │
     │  ┌─────────┐  ┌────┐  ┌────────────┐   │
     │  │userspace│  │ fs │  │benchmarks  │   │
     │  └─────────┘  └────┘  └────────────┘   │
     │                                          │
     │  ┌────────┐  ┌──────────┐  ┌──────┐    │
     │  │limine  │  │multiboot2│  │ uefi │    │
     │  └────────┘  └──────────┘  └──────┘    │
     └──────────────────────────────────────────┘
```

---

## Key Configuration Files

| File | Purpose |
|:-----|:--------|
| `Cargo.toml` | Workspace definition, all member crates |
| `rust-toolchain.toml` | Pinned nightly toolchain |
| `rustfmt.toml` | Code formatting rules |
| `deny.toml` | Dependency audit configuration |
| `.cargo/config.toml` | Target, linker, build flags |
| `profiles/*/` | Build profile configs |

---

**Next:** [[Home]] · [[Architecture Overview]] · [[Quick Start]]
