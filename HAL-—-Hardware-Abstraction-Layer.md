# HAL — Hardware Abstraction Layer

> **Crate:** `helix-hal` · **Path:** `hal/` · **~25,000 lines** · **3 architectures**

The HAL defines trait-based abstractions for all hardware interaction. No subsystem issues raw `in`/`out` or writes to MMIO directly — everything goes through the HAL.

---

## 1. Core Traits

### `HardwareAbstractionLayer`

The top-level trait every architecture backend must implement:

```rust
pub trait HardwareAbstractionLayer: Send + Sync + 'static {
    type Cpu: CpuAbstraction;
    type Mmu: MmuAbstraction;
    type InterruptController: InterruptController;
    type Firmware: FirmwareInterface;

    fn early_init(&mut self) -> HalResult<()>;
    fn init(&mut self) -> HalResult<()>;
    fn halt(&self) -> !;
}
```

### `CpuAbstraction`

```rust
pub trait CpuAbstraction: Send + Sync {
    type Context: CpuContext;
    type FpuState: FpuContext;

    fn enable_interrupts(&self);
    fn disable_interrupts(&self);
    fn are_interrupts_enabled(&self) -> bool;
    fn halt(&self);
    fn memory_barrier(&self);
    fn read_timestamp(&self) -> u64;
    fn cpu_id(&self) -> u32;
    fn features(&self) -> CpuFeatures;
    fn topology(&self) -> CpuTopology;
}
```

**`CpuContext`** — Saved register state for context switching:
- `new()`, `set_instruction_pointer()`, `set_stack_pointer()`, `set_flags()`
- `instruction_pointer()`, `stack_pointer()`, `flags()`
- `set_kernel_mode()`, `set_user_mode()`, `is_kernel_mode()`

**`FpuContext`** — FPU/SIMD state:
- `save()`, `restore()`, `init()`

**`CpuFeatures`** — Feature detection:
- `has_fpu`, `has_simd`, `has_advanced_simd`, `has_virtualization`
- `has_memory_protection_keys`, `has_transactional_memory`, `has_crypto`, `has_atomics`

**`CpuTopology`** — Topology info:
- `physical_cores`, `logical_cores`, `numa_nodes`, `cache_levels`
- `cache_line_size`, `l1_cache_size`, `l2_cache_size`, `l3_cache_size`

### `MmuAbstraction`

```rust
pub trait MmuAbstraction: Send + Sync {
    type PageTable: PageTable;

    fn create_page_table(&self) -> HalResult<Self::PageTable>;
    fn switch_page_table(&self, table: &Self::PageTable) -> HalResult<()>;
    fn translate(&self, vaddr: VirtualAddress) -> Option<PhysicalAddress>;
    fn invalidate_page(&self, vaddr: VirtualAddress);
    fn invalidate_all(&self);
    fn current_asid(&self) -> Option<u16>;
    fn set_asid(&self, asid: u16) -> HalResult<()>;
}
```

**`PageFlags`** (bitflags):
- `PRESENT`, `WRITABLE`, `USER`, `WRITE_THROUGH`, `CACHE_DISABLE`
- `ACCESSED`, `DIRTY`, `HUGE_PAGE`, `GLOBAL`, `NO_EXECUTE`

**`PageTable` trait**:
- `map()`, `unmap()`, `translate()`, `update_flags()`
- `is_mapped()`, `physical_address()`, `entries()`, `walk()`, `flush_tlb_entry()`

### `InterruptController`

```rust
pub trait InterruptController: Send + Sync {
    fn init(&mut self) -> HalResult<()>;
    fn enable_interrupt(&self, vector: InterruptVector) -> HalResult<()>;
    fn disable_interrupt(&self, vector: InterruptVector) -> HalResult<()>;
    fn set_priority(&self, vector: InterruptVector, priority: InterruptPriority) -> HalResult<()>;
    fn acknowledge(&self, vector: InterruptVector) -> HalResult<()>;
    fn send_ipi(&self, target: u32, vector: InterruptVector) -> HalResult<()>;
    fn set_trigger_mode(&self, vector: InterruptVector, mode: TriggerMode) -> HalResult<()>;
}
```

**`ExceptionType`** enum: DivideByZero, Debug, NMI, Breakpoint, Overflow, BoundRangeExceeded, InvalidOpcode, DeviceNotAvailable, DoubleFault, InvalidTSS, SegmentNotPresent, StackSegmentFault, GeneralProtection, PageFault, x87FloatingPoint, AlignmentCheck, MachineCheck, SIMDFloatingPoint, VirtualizationException, ControlProtection, HypervisorInjection, VMMCommunication, SecurityException.

### `FirmwareInterface`

```rust
pub trait FirmwareInterface: Send + Sync {
    fn memory_map(&self) -> &[MemoryDescriptor];
    fn acpi_rsdp(&self) -> Option<PhysicalAddress>;
    fn device_tree(&self) -> Option<&[u8]>;
    fn framebuffer(&self) -> Option<FramebufferInfo>;
    fn reboot(&self) -> !;
    fn shutdown(&self) -> !;
    fn firmware_type(&self) -> FirmwareType;
    fn system_time(&self) -> Option<SystemTime>;
    fn smbios(&self) -> Option<SmbiosInfo>;
    fn cpu_info(&self) -> Option<&[FirmwareCpuInfo]>;
}
```

---

## 2. Address Types

```rust
pub struct PhysicalAddress(u64);   // Physical memory address
pub struct VirtualAddress(u64);    // Virtual memory address
```

Both provide: `new()`, `as_u64()`, `is_aligned()`, `align_down()`, `align_up()`, `offset()`, `is_null()`, arithmetic ops.

---

## 3. KASLR Engine

**Path:** `hal/src/kaslr.rs` (~847 lines)

Kernel Address Space Layout Randomization using hardware entropy:

| Source | Method | Priority |
|:-------|:-------|:---------|
| RDSEED | True hardware RNG | Highest |
| RDRAND | DRBG-based RNG | High |
| TSC | Timestamp counter | Fallback |

```rust
pub fn generate_kaslr_offset(config: &KaslrConfig, kernel_size: usize) -> KaslrResult<u64>;
pub fn kaslr_active() -> bool;
pub fn kaslr_slide() -> u64;
```

Configuration: alignment (2 MiB default), slot count, 1 GiB window, entropy bits.

---

## 4. ELF Relocation Engine

**Path:** `hal/src/relocation.rs` (~1193 lines)

Processes ELF relocations for PIE kernel loading:

```rust
pub fn apply_relocations(ctx: &RelocationContext) -> RelocResult<RelocationStats>;
pub fn validate_relocation(ctx: &RelocationContext, kernel_base: u64) -> RelocResult<()>;
```

Supported relocation types (x86_64): `R_X86_64_NONE`, `R_X86_64_64`, `R_X86_64_PC32`, `R_X86_64_GOT32`, `R_X86_64_PLT32`, `R_X86_64_RELATIVE`, `R_X86_64_GOTPCREL`, `R_X86_64_32`, `R_X86_64_32S`.

ELF structures: `Elf64Header`, `Elf64ProgramHeader`, `Elf64SectionHeader`, `Elf64Rela`, `Elf64Sym`, `Elf64Dyn`.

---

## 5. x86_64 Backend

**Path:** `hal/src/arch/x86_64/`

### Modules

| Module | Key Types | Description |
|:-------|:----------|:------------|
| `cpu.rs` | `X86Cpu` | CPUID, MSR, CR0-4, I/O ports |
| `gdt.rs` | `Gdt`, `Tss`, `GdtEntry` | Global Descriptor Table + TSS setup |
| `idt.rs` | `Idt`, `IdtEntry`, `IdtPointer` | Interrupt Descriptor Table (256 vectors) |
| `pic.rs` | `PicIrq` | 8259 PIC remapping (vectors 0x20-0x2F) |
| `pit.rs` | — | PIT timer (1193182 Hz base, 1000 Hz default) |
| `exceptions.rs` | `InterruptStackFrame` | Naked exception handlers for all 32 CPU exceptions |
| `irq.rs` | — | Timer tick handler, keyboard handler |
| `syscall.rs` | — | SYSCALL/SYSRET MSR configuration |
| `context_switch.rs` | — | Naked register save/restore, IRETQ to ring 3 |
| `tasks.rs` | `Task`, `TaskScheduler`, `KernelStack` | Task system (16 KiB stacks) |
| `paging.rs` | — | 4-level page table walker |
| `userspace.rs` | `UserProgram` | Ring 3 program loading |

### Industrial-Grade Frameworks

| Framework | Path | Description |
|:----------|:-----|:------------|
| `cpu_v2/` | 6 modules | Extended CPU abstraction (feature detection, power management, context) |
| `gdt_v2/` | 3 modules | Industrial GDT with per-CPU TSS |
| `idt_v2/` | 5 modules | Dynamic IDT with handler stacks |
| `paging_v2/` | 5 modules | Full page table management (4/5-level, PCID) |
| `apic_v2/` | 5 modules | xAPIC + x2APIC + I/O APIC + MSI/MSI-X |
| `timer_v2/` | 5 modules | TSC, HPET, APIC timer, PIT (1 GHz precision target) |
| `serial_v2/` | 4 modules | 16550 UART (256 vectors, 64 KiB buffers) |

### GDT Selectors

| Selector | Value | Description |
|:---------|:------|:------------|
| `KERNEL_CODE` | 0x08 | Ring 0 code |
| `KERNEL_DATA` | 0x10 | Ring 0 data |
| `USER_CODE` | 0x1B | Ring 3 code |
| `USER_DATA` | 0x23 | Ring 3 data |
| `TSS_SELECTOR` | 0x28 | Task State Segment |

---

## 6. aarch64 Backend

**Path:** `hal/src/arch/aarch64/` (~3,500 lines)

| Module | Description |
|:-------|:------------|
| `cpu.rs` | System registers, EL0-3, barriers |
| `mmu.rs` | 4KB/16KB/64KB granule page tables |
| `gic.rs` | GICv2 + GICv3 auto-detection |
| `timer.rs` | ARM Generic Timer |
| `psci.rs` | PSCI 0.2+ for SMP and power management |
| `serial.rs` | PL011 UART |

---

## 7. RISC-V 64 Backend

**Path:** `hal/src/arch/riscv64/` (~3,600 lines)

| Module | Description |
|:-------|:------------|
| `cpu.rs` | CSRs, M/S/U privilege modes |
| `mmu.rs` | Sv39/Sv48/Sv57 paging |
| `plic.rs` | Platform-Level Interrupt Controller |
| `clint.rs` | Core-Local Interruptor |
| `sbi.rs` | Supervisor Binary Interface |
| `serial.rs` | 16550 UART |
| `timer.rs` | MTIME/MTIMECMP via SBI |

---

## 8. Stub Implementations

**Path:** `hal/src/arch_stubs.rs`

Provides `StubHal`, `StubCpu`, `StubMmu`, `StubInterruptController`, `StubFirmware` for cross-compilation and testing. `CurrentHal` type alias points to `StubHal` when no architecture is selected.

---

## 9. Error Handling

```rust
pub enum HalError {
    NotSupported,
    InvalidParameter,
    NotInitialized,
    AlreadyInitialized,
    HardwareError,
    Timeout,
    OutOfMemory,
    PermissionDenied,
    AddressTranslationFailed,
}

pub type HalResult<T> = Result<T, HalError>;
```

---

**Next:** [[Architecture Overview]] · [[Core — Kernel Core]] · [[Boot Process]]
