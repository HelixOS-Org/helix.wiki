# Subsystem — Memory

> **Crate:** `helix-memory` · **Path:** `subsystems/memory/src/` · **~2,100 lines** · **12 files**

The memory subsystem provides all physical and virtual memory management. It defines allocation traits so backends (bitmap, buddy) are pluggable.

---

## 1. Architecture

```
┌──────────────────────────────────────────────┐
│               Public API                      │
│   allocate_frame · map_page · create_heap     │
├──────────────────────────────────────────────┤
│          Virtual Memory Manager               │
│   AddressSpace · PageTableMapper · Regions    │
├──────────────────────────────────────────────┤
│          Physical Frame Allocator             │
│   BitmapAllocator │ BuddyAllocator │ Bump    │
├──────────────────────────────────────────────┤
│            Memory Protection                  │
│   MemoryProtection · GuardPage · MPK          │
├──────────────────────────────────────────────┤
│               Heap                            │
│   KernelHeap · GlobalHeap · SlabAllocator     │
└──────────────────────────────────────────────┘
```

---

## 2. Core Types

### Physical & Virtual Frames

```rust
pub struct PhysicalFrame {
    pub address: PhysAddr,
    pub size: PageSize,
}

pub struct VirtualPage {
    pub address: VirtAddr,
    pub size: PageSize,
}

pub enum PageSize {
    Small,    // 4 KiB
    Large,    // 2 MiB
    Huge,     // 1 GiB
}
```

### Memory Statistics

```rust
pub struct MemoryStats {
    pub total_physical: u64,
    pub free_physical: u64,
    pub used_physical: u64,
    pub total_virtual: u64,
    pub used_virtual: u64,
    pub allocations: u64,
    pub deallocations: u64,
}
```

### Memory Regions

```rust
pub struct MemoryRegionDescriptor {
    pub start: u64,
    pub size: u64,
    pub region_type: MemoryRegionType,
    pub name: &'static str,
    pub reserved: bool,
}

pub enum MemoryRegionType {
    Ram, Rom, Device, Reserved, Acpi, Kernel, Initrd, Framebuffer,
}

pub enum MemoryZone {
    Dma,     // 0–16 MiB
    Dma32,   // 16 MiB–4 GiB
    Normal,  // 4 GiB+
    High,    // Above physical address space
    Device,  // Memory-mapped I/O
}
```

### Memory Map

```rust
pub enum MemoryType {
    Usable, Reserved, AcpiReclaimable, AcpiNvs, Bad,
    Kernel, Bootloader, Device,
}

pub struct MemoryMapEntry {
    pub start: u64,
    pub size: u64,
    pub kind: MemoryType,
}
```

### Error Types

```rust
pub enum MemoryError {
    OutOfMemory,
    InvalidAddress,
    InvalidSize,
    NotAligned,
    AlreadyMapped,
    NotMapped,
    PermissionDenied,
    InvalidRegion,
    NotInitialized,
    Internal,
}
```

---

## 3. Physical Frame Allocator Trait

```rust
pub trait FrameAllocator: Send + Sync {
    fn allocate_frame(&mut self) -> Result<PhysicalFrame, MemoryError>;
    fn deallocate_frame(&mut self, frame: PhysicalFrame) -> Result<(), MemoryError>;
    fn free_frames(&self) -> usize;
    fn total_frames(&self) -> usize;
    fn stats(&self) -> MemoryStats;
}
```

### BitmapAllocator

One bit per 4 KiB frame. Simple, O(n) scan:

```rust
pub struct BitmapAllocator { /* bitmap: [u64; SIZE], total, free */ }

impl BitmapAllocator {
    pub fn new(memory_size: u64) -> Self;
    pub fn init_from_memory_map(map: &[MemoryMapEntry]) -> Self;
    pub fn allocate_contiguous(&mut self, count: usize) -> Result<PhysAddr, MemoryError>;
}
// Implements FrameAllocator
```

### BuddyAllocator

Power-of-two coalescing. `MAX_ORDER = 11` (4 KiB → 4 MiB):

```rust
pub struct BuddyAllocator { /* free_lists: [Vec; MAX_ORDER+1] */ }

impl BuddyAllocator {
    pub fn new(base: u64, size: u64) -> Self;
    pub fn allocate_order(&mut self, order: usize) -> Result<PhysAddr, MemoryError>;
    pub fn deallocate_order(&mut self, addr: PhysAddr, order: usize) -> Result<(), MemoryError>;
}
// Implements FrameAllocator
```

### BumpAllocator

Watermark-only, never frees. Used only during early boot:

```rust
pub struct BumpAllocator { /* base, top, next */ }

impl BumpAllocator {
    pub fn new(base: u64, size: u64) -> Self;
}
// Implements FrameAllocator
```

---

## 4. Virtual Memory Manager

### Page Table Trait

```rust
pub trait PageTableManager: Send + Sync {
    fn map_page(&mut self, virt: VirtAddr, phys: PhysAddr, flags: PageFlags) -> Result<(), MemoryError>;
    fn unmap_page(&mut self, virt: VirtAddr) -> Result<PhysAddr, MemoryError>;
    fn translate(&self, virt: VirtAddr) -> Option<PhysAddr>;
    fn update_flags(&mut self, virt: VirtAddr, flags: PageFlags) -> Result<(), MemoryError>;
    fn is_mapped(&self, virt: VirtAddr) -> bool;
    fn flush_tlb(&self, virt: VirtAddr);
}
```

### Page Flags

```rust
bitflags! {
    pub struct PageFlags: u64 {
        const PRESENT      = 1 << 0;
        const WRITABLE     = 1 << 1;
        const USER         = 1 << 2;
        const NO_EXECUTE   = 1 << 63;
        // Composite:
        const KERNEL_READ  = PRESENT;
        const KERNEL_WRITE = PRESENT | WRITABLE;
        const KERNEL_CODE  = PRESENT;           // (NX clear)
        const USER_READ    = PRESENT | USER;
        const USER_WRITE   = PRESENT | WRITABLE | USER;
        const USER_CODE    = PRESENT | USER;    // (NX clear)
    }
}
```

### Address Space

```rust
pub struct AddressSpace { /* page_table, regions */ }
pub struct PageTableMapper<A: FrameAllocator> { /* ... */ }
pub struct VirtualRegion { /* start, size, flags, mapping_type */ }

pub enum MappingType {
    Anonymous, File, Device, Kernel, Guard, Reserved,
}
```

---

## 5. Memory Protection

```rust
pub struct MemoryProtection { /* regions */ }

impl MemoryProtection {
    pub fn protect_region(&mut self, addr: VirtAddr, size: usize, rights: ProtectionRights) -> Result<(), MemoryError>;
    pub fn check_access(&self, addr: VirtAddr, rights: ProtectionRights) -> bool;
    pub fn add_guard_page(&mut self, addr: VirtAddr) -> Result<GuardPage, MemoryError>;
}

bitflags! {
    pub struct ProtectionRights: u32 {
        const NONE    = 0;
        const READ    = 1 << 0;
        const WRITE   = 1 << 1;
        const EXECUTE = 1 << 2;
        const RW      = READ | WRITE;
        const RX      = READ | EXECUTE;
        const RWX     = READ | WRITE | EXECUTE;
    }
}

pub struct ProtectionKey(pub u8);  // Intel MPK support
pub enum ProtectionDomain { Kernel, User, Supervisor }

pub struct GuardPage {
    pub address: VirtAddr,
    pub size: usize,
}
```

---

## 6. Heap Allocators

### KernelHeap

```rust
pub struct KernelHeap { /* base, size, allocated */ }

impl KernelHeap {
    pub fn new(base: u64, size: usize) -> Self;
    pub fn allocate(&mut self, layout: Layout) -> *mut u8;
    pub fn deallocate(&mut self, ptr: *mut u8, layout: Layout);
    pub fn stats(&self) -> HeapStats;
}
```

### SlabAllocator

8 size classes for common allocations:

| Class | Size |
|:------|:-----|
| 0 | 16 bytes |
| 1 | 32 bytes |
| 2 | 64 bytes |
| 3 | 128 bytes |
| 4 | 256 bytes |
| 5 | 512 bytes |
| 6 | 1024 bytes |
| 7 | 2048 bytes |

```rust
pub struct SlabAllocator { /* slabs: [Slab; 8] */ }

impl SlabAllocator {
    pub fn new() -> Self;
    pub fn allocate(&mut self, size: usize) -> Option<*mut u8>;
    pub fn deallocate(&mut self, ptr: *mut u8, size: usize);
}
```

### GlobalHeap

Implements `GlobalAlloc` for the `#[global_allocator]`:

```rust
pub struct GlobalHeap { /* inner: Mutex<KernelHeap> */ }

unsafe impl GlobalAlloc for GlobalHeap { /* ... */ }
```

### BumpHeap

Simple bump allocator for very early boot (before the real heap is ready):

```rust
pub struct BumpHeap { /* base, size, next */ }
```

---

## 7. Global Access

```rust
pub static FRAME_ALLOCATOR: Mutex<Option<BitmapAllocator>>;
pub static MEMORY_STATS: AtomicMemoryStats;
```

---

## 8. Memory Layout (x86_64)

| Range | Usage |
|:------|:------|
| `0x0000_0000_0000_0000` – `0x0000_7FFF_FFFF_FFFF` | User space (128 TiB) |
| `0xFFFF_8000_0000_0000` – `0xFFFF_BFFF_FFFF_FFFF` | HHDM (physical map) |
| `0xFFFF_C000_0000_0000` – `0xFFFF_CFFF_FFFF_FFFF` | Kernel heap |
| `0xFFFF_D000_0000_0000` – `0xFFFF_DFFF_FFFF_FFFF` | Module space |
| `0xFFFF_E000_0000_0000` – `0xFFFF_EFFF_FFFF_FFFF` | vmalloc |
| `0xFFFF_FFFF_8000_0000` – `0xFFFF_FFFF_FFFF_FFFF` | Kernel image |

---

**Next:** [[Subsystem — Execution]] · [[Subsystem — DIS]] · [[HAL — Hardware Abstraction Layer]]
