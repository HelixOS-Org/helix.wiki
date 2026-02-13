# Boot Process

> **Crates:** `helix-boot-limine` · `helix-boot-multiboot2` · `helix-boot-uefi` · **Path:** `boot/`

Helix supports three boot protocols, each living in its own crate. The kernel entry point is protocol-agnostic — boot crates translate protocol-specific data into the common `BootConfig` the orchestrator expects.

---

## 1. Boot Flow Overview

```
Firmware (BIOS/UEFI)
    │
    ├─ Limine Protocol ─────────┐
    │                            │
    ├─ Multiboot2 ───────────────┤ → Unified BootConfig → KernelOrchestrator
    │                            │
    └─ UEFI Direct ──────────────┘
```

---

## 2. Limine Boot Protocol

**Path:** `boot/limine/src/` · **~6,500 lines** · **14 files**

### Architecture

| Module | Description |
|:-------|:------------|
| `lib.rs` | Entry point, request registration |
| `requests.rs` | 12 standard Limine request types |
| `boot_info.rs` | `BootInfoBuilder` + validation |
| `hhdm.rs` | Higher-Half Direct Map utilities |
| `memory.rs` | Memory region parsing |
| `acpi.rs` | RSDP/XSDP, ACPI SDT parsing |
| `smp.rs` | SMP CPU startup, per-CPU data |
| `framebuffer.rs` | Framebuffer discovery, pixels |
| `modules.rs` | Bootloader-loaded file access |
| `console.rs` | Early text output |
| `cpu.rs` | Arch-gated CPU detection (x86_64/aarch64/riscv64) |
| `kaslr.rs` | KASLR integration |
| `validation.rs` | Response validation |

### Request Protocol

Limine uses a request/response pattern. Requests are placed in a special section and the bootloader fills in responses:

```rust
pub struct LimineRequest {
    pub id: [u64; 2],       // Magic identifier
    pub revision: u64,       // Protocol revision
}
```

12 standard request types: Bootloader Info, Memory Map, HHDM, Paging Mode, Kernel File, Kernel Address, Modules, SMP, Framebuffer, RSDP, SMBIOS, Boot Time.

### BootInfo

Central boot data aggregation from Limine responses:

```rust
pub struct BootInfo {
    // 15 optional response fields:
    pub bootloader: Option<...>,
    pub memory_map: Option<...>,
    pub hhdm: Option<...>,
    pub paging_mode: Option<...>,
    pub kernel_file: Option<...>,
    pub kernel_address: Option<...>,
    pub modules: Option<...>,
    pub smp: Option<...>,
    pub framebuffer: Option<...>,
    pub rsdp: Option<...>,
    pub smbios: Option<...>,
    pub efi_system_table: Option<...>,
    pub efi_memmap: Option<...>,
    pub dtb: Option<...>,
    pub boot_time: Option<...>,
}
```

Built via `BootInfoBuilder`:
```rust
BootInfoBuilder::new()
    .with_memory_map(...)
    .with_hhdm(...)
    .with_kernel_address(...)
    .with_framebuffer(...)
    .with_smp(...)
    .build()           // → Result<BootInfo, BootInfoError>
```

### HHDM (Higher-Half Direct Map)

```rust
pub struct Hhdm; // Static utilities

impl Hhdm {
    pub fn phys_to_virt(paddr: PhysicalAddress) -> VirtualAddress;
    pub fn virt_to_phys(vaddr: VirtualAddress) -> PhysicalAddress;
    pub fn offset() -> u64;
    pub fn is_initialized() -> bool;
}
```

### Memory Region Types

```rust
pub enum MemoryRegionKind {
    Usable,                    // Free RAM
    Reserved,                  // Hardware reserved
    AcpiReclaimable,          // ACPI tables (reclaimable later)
    AcpiNvs,                  // ACPI Non-Volatile Storage
    BadMemory,                // Faulty RAM
    BootloaderReclaimable,    // Bootloader data (reclaimable)
    KernelAndModules,         // Kernel image + modules
    Framebuffer,              // Display framebuffer
    Unknown,                  // Unknown type
}

pub struct MemoryRegion {
    pub base: u64,
    pub length: u64,
    pub kind: MemoryRegionKind,
}
```

### Validation Layer

```rust
pub struct BootInfoErrors; // Fixed-size [Option<BootInfoError>; 16]

impl BootInfoErrors {
    pub fn validate(info: &BootInfo) -> Self;  // Memory, HHDM, kernel, framebuffer, SMP
}
```

### ACPI Support

```rust
pub struct Rsdp { /* ACPI 1.0 Root System Description Pointer */ }
pub struct Xsdp { /* ACPI 2.0+ Extended RSDP */ }
pub struct AcpiSdtHeader { /* System Description Table header */ }
```

### SMP (Symmetric Multiprocessing)

```rust
pub struct PerCpu<T>;       // Per-CPU data storage
pub struct SpinBarrier;     // Spin-wait barrier with arrive_and_wait()
pub struct OnceClaim;       // One-shot flag
```

### Architecture Detection

```rust
pub enum ArchType {
    X86_64, AArch64, RiscV64, Unknown,
}

pub enum FirmwareType {
    Uefi, DeviceTree, Legacy,
}
```

### Error Hierarchy

```rust
pub enum BootInfoError {
    MissingMemoryMap,
    MissingHhdm,
    MissingKernelAddress,
    InvalidMemoryMap,
}

pub enum LimineError { /* 10 categories × specific variants */ }
pub enum MemoryError { /* 9 variants */ }
pub enum SmpError { /* 6 variants */ }
pub enum FramebufferError { /* 6 variants */ }
pub enum FirmwareError { /* 8 variants */ }
```

---

## 3. Multiboot2 Boot Protocol

**Path:** `boot/multiboot2/src/` · **~2,670 lines** · **6 files**

### Multiboot2 Header

```rust
pub struct Multiboot2Header {
    pub data: HeaderData,
}

impl Multiboot2Header {
    pub fn magic() -> u32;          // 0xE85250D6
    pub fn architecture() -> u32;   // 0 = i386/x86
    pub fn checksum() -> u32;
}
```

Built via `HeaderBuilder`:
```rust
HeaderBuilder::new()
    .with_framebuffer(width, height, depth)
    .with_console_flags(...)
    .with_module_align()
    .with_relocatable(min, max, align, pref)
    .build()
```

### Boot Information

```rust
pub struct Multiboot2Info; // Single unsafe parse boundary

impl Multiboot2Info {
    pub fn from_ptr(ptr: *const u8) -> Result<Self, ParseError>;
    // Tag-based accessors:
    pub fn memory_map(&self) -> Option<MemoryMapIter>;
    pub fn command_line(&self) -> Option<&str>;
    pub fn framebuffer(&self) -> Option<FramebufferInfo>;
    pub fn bootloader_name(&self) -> Option<&str>;
    pub fn rsdp_v1(&self) -> Option<&RsdpV1>;
    pub fn rsdp_v2(&self) -> Option<&RsdpV2>;
    pub fn elf_sections(&self) -> Option<ElfSectionIter>;
    pub fn memory_size(&self) -> Option<(u64, u64)>;  // (lower, upper)
}
```

### Memory Map

```rust
pub struct MemoryRegion {
    pub base: u64,
    pub length: u64,
    pub kind: MemoryKind,
}

pub enum MemoryKind {
    Available = 1,
    Reserved = 2,
    AcpiReclaimable = 3,
    AcpiNvs = 4,
    BadMemory = 5,
    Unknown(u32),
}
```

### Tag Types

22 standard tag types: End, CommandLine, BootLoaderName, Module, BasicMemInfo, BiosBootDevice, MemoryMap, VBE, Framebuffer, ElfSections, APM, EFI32, EFI64, SMBios, ACPIOld, ACPINew, Network, EFIMemMap, EFIBootServices, EFI32ImageHandle, EFI64ImageHandle, BaseAddr.

### Trait: `BootProtocol`

```rust
pub trait BootProtocol: Send + Sync {
    fn name(&self) -> &'static str;
    fn version(&self) -> &'static str;
    fn memory_map(&self) -> &[MemoryRegion];
    fn command_line(&self) -> Option<&str>;
    fn framebuffer(&self) -> Option<FramebufferInfo>;
    fn acpi_rsdp(&self) -> Option<u64>;
}
```

---

## 4. UEFI Boot Protocol

**Path:** `boot/uefi/src/` · **~918 lines**

Direct UEFI boot without an intermediate bootloader. Provides:
- UEFI System Table access
- GOP (Graphics Output Protocol) framebuffer
- Memory map via `EFI_MEMORY_DESCRIPTOR`
- ACPI table discovery via EFI Configuration Table
- ExitBootServices transition

---

## 5. Boot Assembly

**Path:** `boot/src/boot.asm`

Low-level x86_64 entry — sets up initial GDT, long mode, stack, then jumps to Rust `_start`.

---

## 6. Build Profiles

| Profile | Path | Boot Protocol | Features |
|:--------|:-----|:--------------|:---------|
| Minimal | `profiles/minimal/` | Limine | Bare minimum for testing |
| Limine | `profiles/limine/` | Limine | Full-featured |
| UEFI | `profiles/uefi/` | UEFI | Direct UEFI boot |
| Common | `profiles/common/` | Any | Shared configuration |

---

**Next:** [[Architecture Overview]] · [[HAL — Hardware Abstraction Layer]] · [[Subsystem — Memory]]
