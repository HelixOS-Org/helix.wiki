# Subsystem — Relocation & Userspace

> **Path:** `subsystems/relocation/src/` (~1,285 lines) + `subsystems/userspace/src/` (~3,407 lines)

---

## Part 1: Relocation Subsystem

### Overview

The relocation subsystem enables Position-Independent Executable (PIE) kernel loading with KASLR. It processes ELF relocations in two phases: early (pre-MMU) and full (post-MMU).

### Two-Phase Relocation

```
Phase 1: Early (pre-MMU)
  └── Only R_X86_64_RELATIVE relocations
  └── Minimal, runs with identity mapping
  └── Enables kernel to execute at randomized address

Phase 2: Full (post-MMU)
  └── All relocation types (RELATIVE, 64, PC32, GOT, PLT)
  └── Full symbol resolution
  └── GOT/PLT fixup
  └── Integrity verification
```

### Relocation Context

```rust
pub struct RelocationContext {
    pub phys_base: u64,
    pub virt_base: u64,
    pub link_base: u64,
    pub kernel_size: usize,
    pub slide: u64,              // KASLR slide
    pub elf: &'static [u8],
    pub strategy: RelocationStrategy,
    pub boot_protocol: BootProtocol,
    pub state: RelocationState,
}

pub enum RelocationStrategy {
    FullPie,          // Full PIE processing
    StaticMinimal,    // Only RELATIVE
    Hybrid,           // Start minimal, upgrade to full
    EarlyBoot,        // Pre-MMU only
    None,             // No relocation
}

pub enum RelocationState {
    Initial,
    EarlyRelocated,
    FullyRelocated,
    Finalized,
    Error,
}

pub enum BootProtocol {
    Uefi, Limine, Multiboot2, DirectBoot, Unknown,
}
```

### Relocation Engines

```rust
// Phase 1: Early boot (pre-MMU)
pub struct EarlyRelocator {
    pub kernel_base: u64,
    pub kernel_size: usize,
    pub slide: u64,
}

impl EarlyRelocator {
    pub unsafe fn apply_early_relocations(&self) -> Result<RelocationStats, RelocationError>;
}

// Phase 2: Full (post-MMU)
pub struct FullRelocator {
    pub ctx: RelocationContext,
}

impl FullRelocator {
    pub unsafe fn apply_relocations(&self) -> Result<RelocationStats, RelocationError>;
    pub unsafe fn resolve_symbol(&self, name: &str) -> Option<u64>;
    pub fn validate(&self) -> Result<(), RelocationError>;
}
```

### Relocation Manager

```rust
pub struct RelocationManager { /* ... */ }

impl RelocationManager {
    pub fn new(ctx: RelocationContext) -> Self;
    pub unsafe fn phase1_early(&mut self) -> Result<RelocationStats, RelocationError>;
    pub unsafe fn phase2_full(&mut self) -> Result<RelocationStats, RelocationError>;
    pub fn finalize(&mut self) -> Result<(), RelocationError>;
    pub fn stats(&self) -> &RelocationStats;
}
```

### Statistics

```rust
pub struct RelocationStats {
    pub total: u64,
    pub applied: u64,
    pub skipped: u64,
    pub errors: u64,
    pub relative_count: u64,
    pub absolute_count: u64,
    pub pc32_count: u64,
    pub got_entries: u64,
    pub plt_entries: u64,
    pub time_taken: u64,
}
```

### Relocation Trait

```rust
pub trait Relocatable {
    fn needs_relocation(&self) -> bool;
    fn relocate(&mut self, slide: u64) -> Result<(), RelocationError>;
    fn verify_relocation(&self) -> Result<(), RelocationError>;
    fn relocation_stats(&self) -> RelocationStats;
    fn base_address(&self) -> u64;
}
```

### Error Types

```rust
pub enum RelocationError {
    InvalidElfMagic, InvalidElfClass, UnsupportedRelocType(u32),
    OutOfBounds(u64), Overflow(u64), SectionNotFound, SymbolNotFound,
    NoRelocations, TooManyRelocations, IntegrityFailed,
    InsufficientEntropy, NotInitialized, AlreadyFinalized,
    InvalidAddress, InvalidKernelLayout, MisalignedAccess,
    InvalidAlignment { required: u64, actual: u64 },
}
```

---

## Part 2: Userspace Subsystem

### Overview

The userspace subsystem provides ELF loading, process management, syscall dispatch, and an interactive shell.

### Architecture

```
┌────────────────────────────────────────┐
│              Shell (hsh)                │
│   Command dispatch, history, env vars  │
├────────────────────────────────────────┤
│          Process Manager                │
│   Spawn, kill, wait, scheduling        │
├────────────────────────────────────────┤
│          Syscall Gateway                │
│   Linux-compatible + Helix extensions  │
├────────────────────────────────────────┤
│           ELF Loader                    │
│   ELF64, PIE, segment mapping          │
├────────────────────────────────────────┤
│          Runtime (HAL bridge)           │
│   Ring 3 transition, fault handling     │
└────────────────────────────────────────┘
```

### ELF Loader

```rust
pub struct ElfLoader {
    pub config: LoaderConfig,
}

pub struct LoaderConfig {
    pub default_base: u64,           // 0x400000
    pub max_segment_size: usize,     // 256 MiB
}

impl ElfLoader {
    pub fn new() -> Self;
    pub fn load(&self, data: &[u8]) -> Result<LoadedElf, ElfError>;
    pub fn validate(&self, data: &[u8]) -> Result<(), ElfError>;
}

pub struct LoadedElf {
    pub header: Elf64Header,
    pub program_headers: Vec<Elf64Phdr>,
    pub section_headers: Vec<Elf64Shdr>,
    pub segments: Vec<Segment>,
    pub entry_point: u64,
    pub base_address: u64,
    pub is_pie: bool,
}

pub struct Segment {
    pub vaddr: u64,
    pub size: usize,
    pub data: Vec<u8>,
    pub readable: bool,
    pub writable: bool,
    pub executable: bool,
}

pub struct MemoryLayout {
    pub code_size: usize,
    pub data_size: usize,
    pub rodata_size: usize,
    pub stack_size: usize,    // default: 8 MiB
    pub heap_size: usize,     // default: 16 MiB
}
```

### Syscall Layer

Linux-compatible syscall numbers with Helix extensions (1000+):

```rust
#[repr(u64)]
pub enum SyscallNumber {
    // POSIX-compatible
    Read        = 0,
    Write       = 1,
    Open        = 2,
    Close       = 3,
    Stat        = 4,
    Fstat       = 5,
    Mmap        = 9,
    Mprotect    = 10,
    Munmap      = 11,
    Brk         = 12,
    Fork        = 57,
    Execve      = 59,
    Exit        = 60,
    Wait4       = 61,
    GetPid      = 39,
    GetPPid     = 110,
    Getuid      = 102,
    Clone       = 56,
    ExitGroup   = 231,

    // Helix-specific (1000+)
    HelixDisStats    = 1000,
    HelixModuleLoad  = 1001,
    HelixSelfHeal    = 1002,
    HelixHotReload   = 1003,
    HelixKernelInfo  = 1004,
}

pub struct SyscallArgs {
    pub arg1: u64,  // RDI
    pub arg2: u64,  // RSI
    pub arg3: u64,  // RDX
    pub arg4: u64,  // R10
    pub arg5: u64,  // R8
    pub arg6: u64,  // R9
}

#[repr(i32)]
pub enum Errno {
    EPERM   = 1,   // Operation not permitted
    ENOENT  = 2,   // No such file or directory
    ESRCH   = 3,   // No such process
    EINTR   = 4,   // Interrupted
    EIO     = 5,   // I/O error
    ENOMEM  = 12,  // Out of memory
    EACCES  = 13,  // Permission denied
    EFAULT  = 14,  // Bad address
    ENOSYS  = 38,  // Function not implemented
    // ...
}

pub struct SyscallDispatcher { /* ... */ }

impl SyscallDispatcher {
    pub fn dispatch(&self, number: u64, args: &SyscallArgs) -> i64;
    pub fn register_handler(&mut self, number: u64, handler: SyscallHandlerFn);
}
```

### Process Management

```rust
pub struct Process {
    pub pid: u64,
    pub ppid: u64,
    pub name: String,
    pub state: ProcessState,
    pub priority: ProcessPriority,
    pub fd_table: FileDescriptorTable,
    pub exit_code: Option<i32>,
    pub entry_point: u64,
    pub stack_ptr: u64,
    pub heap_base: u64,
}

pub enum ProcessState {
    Creating, Ready, Running, Waiting, Stopped, Zombie, Dead,
}

pub enum ProcessPriority {
    Idle, Low, Normal, High, RealTime,
}

pub struct ProcessManager { /* ... */ }

impl ProcessManager {
    pub fn spawn(&mut self, name: &str, entry: u64) -> Result<u64, UserspaceError>;
    pub fn kill(&mut self, pid: u64) -> Result<(), UserspaceError>;
    pub fn wait(&self, pid: u64) -> Option<i32>;
    pub fn get_process(&self, pid: u64) -> Option<&Process>;
    pub fn list_processes(&self) -> Vec<&Process>;
    pub fn set_priority(&mut self, pid: u64, priority: ProcessPriority) -> Result<(), UserspaceError>;
}

pub struct ProcessConfig {
    pub default_stack_size: usize,   // 8 MiB
    pub default_heap_size: usize,    // 16 MiB
    pub max_processes: usize,        // 1024
    pub aslr_enabled: bool,
}
```

### File Descriptors

```rust
pub struct FileDescriptorTable { /* [Option<FdEntry>; MAX_FDS] */ }

pub struct FdEntry {
    pub fd_type: FdType,
    pub flags: u32,
    pub offset: u64,
}

pub enum FdType {
    File, Directory, Pipe, Socket, Console, Null,
}

pub const STDIN_FD: i32 = 0;
pub const STDOUT_FD: i32 = 1;
pub const STDERR_FD: i32 = 2;
pub const MAX_FDS: usize = 256;
```

### Shell (hsh)

An interactive shell with pluggable commands:

```rust
pub struct Shell { /* commands, history, env */ }

impl Shell {
    pub fn new() -> Self;
    pub fn register_command(&mut self, name: &str, handler: Box<dyn ShellCommand>);
    pub fn execute(&mut self, input: &str) -> CommandResult;
    pub fn history(&self) -> &[String];
}

pub trait ShellCommand: Send + Sync {
    fn name(&self) -> &str;
    fn help(&self) -> &str;
    fn execute(&self, args: &[&str]) -> CommandResult;
}

pub enum CommandResult {
    Success(Option<String>),
    Error(String),
    Exit(i32),
    Continue,
}
```

### Environment Variables

```rust
pub struct Environment { /* variables: BTreeMap */ }

impl Environment {
    pub fn get(&self, name: &str) -> Option<&str>;
    pub fn set(&mut self, name: &str, value: &str);
    pub fn remove(&mut self, name: &str);
    pub fn expand(&self, input: &str) -> String;  // $VAR, ${VAR}
    pub fn list(&self) -> Vec<(&str, &str)>;
}
```

### Capabilities

```rust
pub struct UserspaceCapabilities {
    pub can_load_elf: bool,
    pub can_spawn: bool,
    pub has_shell: bool,
    pub can_syscall: bool,
    pub has_network: bool,
    pub has_filesystem: bool,
}
```

### Statistics

```rust
pub struct UserspaceStats {
    pub programs_loaded: AtomicU64,
    pub processes_spawned: AtomicU64,
    pub syscalls_made: AtomicU64,
    pub commands_executed: AtomicU64,
}
```

---

**Next:** [[Module System]] · [[HelixFS]] · [[Subsystem — Init]]
