# Architecture Overview

This document describes the internal architecture of the Helix kernel as it exists in the source tree.

---

## 1. Design Philosophy

### 1.1 `no_std` Rust, No Runtime

Helix compiles with `#![no_std]` on every crate. There is no Rust standard library, no libc, no runtime. The kernel controls the allocator, the panic handler, and the entry point. The `alloc` crate is available after heap initialization; before that, all data structures are stack-allocated or statically placed.

The nightly channel (`nightly-2025-01-15`) is required for: `naked_functions`, `abi_x86_interrupt`, `allocator_api`, `negative_impls`, `auto_traits`, and `build-std` (to compile `core` and `alloc` for `x86_64-unknown-none`).

### 1.2 Mechanism, Not Policy

The kernel core provides **mechanisms** — interrupt dispatch, capability validation, memory protection primitives, context switching, syscall gateway. It does not embed scheduling algorithms, allocation strategies, or security policies. Those are provided by pluggable **modules** that implement framework traits and can be swapped at runtime via the hot-reload system.

The trusted computing base (TCB) is small (~6.4K lines in `core/`), and everything above it is replaceable. Unlike a true micro-kernel, subsystems run in kernel space for performance — but they are architecturally isolated behind trait boundaries, dependency injection, and the module registry.

### 1.3 Trait-Based Abstraction

Every hardware and subsystem boundary is defined by a trait:

```rust
// hal/src/lib.rs — The main HAL trait
pub trait HardwareAbstractionLayer: Send + Sync + 'static {
    type Cpu: CpuAbstraction;
    type Mmu: MmuAbstraction;
    type InterruptController: InterruptController;
    type Firmware: FirmwareInterface;

    fn early_init(&mut self) -> HalResult<()>;
    fn init(&mut self) -> HalResult<()>;
    fn halt(&self) -> !;
}

// core/src/lib.rs — The component trait
pub trait KernelComponent: Send + Sync {
    fn name(&self) -> &'static str;
    fn version(&self) -> &'static str;
    fn init(&mut self) -> KernelResult<()>;
    fn shutdown(&mut self) -> KernelResult<()>;
    fn health_check(&self) -> bool;
}
```

---

## 2. System Layers

The codebase is organized into strict layers. Lower layers never depend on upper layers.

```
Layer 0 — Hardware
Layer 1 — Boot Protocols + HAL
Layer 2 — Kernel Core (TCB: Orchestrator, Syscall, Interrupts, IPC, SelfHeal)
Layer 3 — Subsystems (Memory, Execution, DIS, NEXUS, Init, Relocation, Userspace)
Layer 4 — Module System + Module Implementations
Layer 5 — OS Profiles (compose layers into bootable images)
```

### Crate Dependency Graph

```
boot/{limine,uefi,multiboot2}
  └── hal
       └── core
            ├── subsystems/memory     (depends on: hal)
            ├── subsystems/execution  (depends on: hal)
            ├── subsystems/dis        (depends on: execution)
            ├── subsystems/nexus      (self-contained)
            ├── subsystems/init       (depends on: hal, core)
            ├── subsystems/relocation (depends on: hal)
            ├── subsystems/userspace  (depends on: execution, memory)
            ├── modules               (depends on: core)
            └── fs                    (depends on: hal)
```

---

## 3. Boot Sequence

The boot sequence progresses through deterministic phases. If any phase fails, the rollback chain executes in reverse order and the kernel halts.

```
Firmware (POST, ACPI, memory map)
    │
    ▼
Bootloader (Limine / UEFI / Multiboot2)
    │  Load kernel ELF, KASLR, SMP discovery
    ▼
Early Boot
    │  GDT, IDT, paging (4/5-level), APIC, timers, SMP (INIT-SIPI-SIPI), serial
    ▼
Kernel Init (5-phase DAG)
    │  Phase 1: Boot      — firmware, console
    │  Phase 2: Early     — PMM, VMM, heap
    │  Phase 3: Core      — IRQ, timers, scheduler, IPC
    │  Phase 4: Late      — drivers, FS, network, security
    │  Phase 5: Runtime   — debug, userland
    ▼
NEXUS Calibration
    │  Baseline collection (100 ticks), threshold init, policy load
    ▼
Running
    │  Timer tick + NEXUS advisory loop
    │  Self-heal watchdog active
    ▼
Shutdown / Panic
```

**State transitions are one-directional during normal boot.** There is no partial boot state — the system is either fully initialized or halted.

---

## 4. Memory Layout

### 4.1 Virtual Address Space (x86_64, 4-level paging, 48-bit)

| Range | Size | Region | Notes |
|:------|:-----|:-------|:------|
| `0x0000_0000_0000_0000` — `0x0000_7FFF_FFFF_FFFF` | 128 TiB | **Userspace** | Per-process, SMAP/SMEP protected |
| `0x0000_8000_0000_0000` — `0xFFFF_7FFF_FFFF_FFFF` | — | Non-canonical hole | Hardware-enforced gap |
| `0xFFFF_8000_0000_0000` — `0xFFFF_BFFF_FFFF_FFFF` | 64 TiB | **HHDM** | Direct mapping of all physical RAM |
| `0xFFFF_C000_0000_0000` — `0xFFFF_CFFF_FFFF_FFFF` | 16 TiB | **Kernel heap** | Guard pages between slabs |
| `0xFFFF_D000_0000_0000` — `0xFFFF_DFFF_FFFF_FFFF` | 16 TiB | **MMIO** | Device register windows, framebuffers |
| `0xFFFF_E000_0000_0000` — `0xFFFF_EFFF_FFFF_FFFF` | 16 TiB | **Module space** | Hot-loaded module code/data |
| `0xFFFF_F000_0000_0000` — `0xFFFF_FFFF_7FFF_FFFF` | ~16 TiB | **Reserved** | Recursive paging, per-CPU |
| `0xFFFF_FFFF_8000_0000` — `0xFFFF_FFFF_C000_0000` | 1 GiB | **Kernel image** | KASLR: 2MB-aligned, ~256K slots |
| `0xFFFF_FFFF_C000_0000` — `0xFFFF_FFFF_FFFF_FFFF` | 1 GiB | **Kernel stacks** | Per-CPU + IST stacks, guard pages |

### 4.2 Physical Memory Zones

| Zone | Range | Purpose |
|:-----|:------|:--------|
| DMA | 0 — 16 MiB | Legacy ISA DMA (24-bit addressing) |
| DMA32 | 16 MiB — 4 GiB | 32-bit device DMA |
| Normal | 4 GiB — end | General purpose allocation |
| High | above Normal | Systems with >4 GiB, accessed via HHDM |
| Device | varies | MMIO regions, non-cacheable |

### 4.3 Page Sizes

| Size | x86_64 | aarch64 | riscv64 |
|:-----|:-------|:--------|:--------|
| 4 KiB | PTE (default) | 4K granule | Sv39/48/57 |
| 2 MiB | PDE (huge) | 2M block | Sv39/48/57 |
| 1 GiB | PDPTE (huge) | 1G block | Sv39/48/57 |
| 16 KiB | — | 16K granule | — |
| 64 KiB | — | 64K granule | — |

---

## 5. Subsystem Isolation Model

Subsystems run in ring 0 for performance. Isolation is enforced at the **architectural** level:

1. **Trait boundaries** — Subsystems interact through trait objects and typed channels. No global mutable statics shared across boundaries.
2. **Module registry** — All module instances are registered, tracked for dependencies and ABI version. A module can only call another module's published trait interface.
3. **Event bus** — Cross-subsystem communication uses the NEXUS event bus (30+ event types, 5 priority levels) or core IPC primitives.
4. **Self-heal** — The watchdog monitors every `KernelComponent` via `health_check()`. Failed components are restarted, failed over, or isolated.

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│  Scheduler  │     │  Allocator  │     │  FS Driver  │
│  (module)   │     │  (module)   │     │  (module)   │
├─────────────┤     ├─────────────┤     ├─────────────┤
│ trait iface │     │ trait iface │     │ trait iface │
└──────┬──────┘     └──────┬──────┘     └──────┬──────┘
       └───────────────────┼───────────────────┘
                           │
                    ┌──────▼──────┐
                    │   Module    │
                    │  Registry   │
                    │  + ABI      │
                    │  + Hot-     │
                    │    Reload   │
                    └──────┬──────┘
                           │
                    ┌──────▼──────┐
                    │   Kernel    │
                    │  Core (TCB) │
                    └─────────────┘
```

---

## 6. Multi-Architecture Support

| Arch | HAL | Paging | Interrupt Controller | Timer | SMP |
|:-----|:----|:-------|:---------------------|:------|:----|
| x86_64 | CPUID, MSR, CR0-4, GDT/IDT/TSS | 4/5-level, PCID | xAPIC, x2APIC, I/O APIC | TSC, HPET, APIC, PIT | INIT-SIPI-SIPI |
| aarch64 | System registers, EL0-3 | 4KB/16KB/64KB granule | GICv2, GICv3 | Generic Timer | PSCI 0.2+ |
| riscv64 | CSRs, M/S/U modes | Sv39/Sv48/Sv57 | PLIC, CLINT | MTIME/MTIMECMP | SBI HSM |

Architecture backends are selected at compile time via `#[cfg(target_arch)]`. Stub implementations provide no-op fallbacks for cross-compilation.

---

## 7. The NEXUS Cognitive Loop

NEXUS intercepts timer ticks and uses the inter-interrupt window to run a bounded pipeline:

**sense → classify → predict → decide → act → verify**

| Stage | Operation | Complexity | Typical x86_64 |
|:------|:----------|:-----------|:---------------|
| Sense | Read atomic counters | O(1) | ~50 ns |
| Classify | Decision tree traversal | O(log n) | ~200 ns |
| Predict | Linear trend extrapolation | O(1) | ~100 ns |
| Decide | Policy hash lookup | O(1) | ~80 ns |
| **Total** | | | **~430 ns** |

Budget: 10% of a 1000 Hz tick = 100,000 ns. Headroom: >200×.

**Fail-safe invariant:** If NEXUS exceeds its deadline, the scheduler ignores the advisory and falls back to the baseline algorithm. NEXUS is advisory, never authoritative. The kernel never blocks on intelligence.

NEXUS is **not** a neural network. The "intelligence" is: decision trees (bounded depth), exponential moving averages, threshold comparisons with hysteresis, and a policy table with O(1) lookup. Every decision is deterministic, explainable, and auditable.

---

**Next:** [[HAL — Hardware Abstraction Layer]] · [[Core — Kernel Core]] · [[Boot Process]]
