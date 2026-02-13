# Core — Syscall Framework

> **Path:** `core/src/syscall/` · 5 files

The syscall framework provides the gateway between userspace and kernel, with validation, dispatch, hooks, and a 512-entry registry.

---

## 1. Types

```rust
pub type SyscallNumber = u64;

pub struct SyscallArgs {
    pub args: [u64; 6],    // Up to 6 arguments
    pub count: usize,
}

pub const MAX_SYSCALL_ARGS: usize = 6;

pub enum SyscallReturn {
    Success(u64),
    Error(SyscallError),
}

pub enum SyscallError {
    InvalidSyscall,    PermissionDenied,  InvalidArgument,
    NotFound,          AlreadyExists,     OutOfMemory,
    WouldBlock,        Interrupted,       NotSupported,
    BadAddress,        TooManyFiles,      BadFileDescriptor,
    IoError,           DeviceBusy,        InvalidSize,
    Overflow,          DeadlockAvoided,   OperationCanceled,
}

pub struct CallerContext {
    pub pid: u64,
    pub tid: u64,
    pub uid: u32,
    pub gid: u32,
    pub from_user: bool,
}
```

---

## 2. `SyscallHandler` Trait

```rust
pub trait SyscallHandler: Send + Sync {
    fn name(&self) -> &'static str;
    fn number(&self) -> SyscallNumber;
    fn handle(&self, args: &SyscallArgs, context: &CallerContext) -> SyscallReturn;
    fn validate(&self, args: &SyscallArgs) -> Result<(), SyscallError>;
}
```

**Macro:** `define_syscall!` — generate a `SyscallHandler` impl from a closure.

---

## 3. Registry

**Path:** `core/src/syscall/registry.rs`

```rust
pub struct SyscallRegistry { /* 512-entry table */ }

pub const MAX_SYSCALLS: usize = 512;

impl SyscallRegistry {
    pub fn register(&mut self, number: SyscallNumber, handler: Box<dyn SyscallHandler>) -> KernelResult<()>;
    pub fn unregister(&mut self, number: SyscallNumber) -> KernelResult<()>;
    pub fn get(&self, number: SyscallNumber) -> Option<&dyn SyscallHandler>;
    pub fn find_by_name(&self, name: &str) -> Option<SyscallNumber>;
    pub fn dispatch(&self, number: SyscallNumber, args: &SyscallArgs, ctx: &CallerContext) -> SyscallReturn;
}

// Global access
pub fn syscall_registry() -> &'static RwLock<SyscallRegistry>;
pub fn register_syscall(number: SyscallNumber, handler: Box<dyn SyscallHandler>) -> KernelResult<()>;
pub fn dispatch_syscall(number: SyscallNumber, args: &SyscallArgs, ctx: &CallerContext) -> SyscallReturn;
```

---

## 4. Dispatcher

**Path:** `core/src/syscall/dispatcher.rs`

Pre/post hooks for tracing, security, auditing:

```rust
pub trait SyscallHook: Send + Sync {
    fn pre_syscall(&self, number: SyscallNumber, args: &SyscallArgs, ctx: &CallerContext) -> Option<SyscallReturn>;
    fn post_syscall(&self, number: SyscallNumber, result: &SyscallReturn, ctx: &CallerContext);
}

pub struct SyscallDispatcher { /* ... */ }

impl SyscallDispatcher {
    pub fn dispatch(&self, number: SyscallNumber, args: &SyscallArgs, ctx: &CallerContext) -> SyscallReturn;
    pub fn add_pre_hook(&mut self, hook: Box<dyn SyscallHook>);
    pub fn add_post_hook(&mut self, hook: Box<dyn SyscallHook>);
}
```

Pre-hooks can **short-circuit** execution by returning `Some(SyscallReturn)`.

---

## 5. Gateway (Entry Point)

**Path:** `core/src/syscall/gateway.rs`

```rust
pub fn syscall_entry(number: SyscallNumber, args: &SyscallArgs, ctx: &CallerContext) -> SyscallReturn;
pub fn syscall_stats() -> &'static SyscallStats;

// Raw entry from assembly (called from SYSCALL instruction handler)
pub unsafe extern "C" fn helix_syscall_entry(
    number: u64, arg1: u64, arg2: u64, arg3: u64, arg4: u64, arg5: u64, arg6: u64
) -> i64;

pub struct SyscallStats {
    pub total_calls: AtomicU64,
    pub successful: AtomicU64,
    pub failed: AtomicU64,
}
```

---

## 6. Argument Validation

**Path:** `core/src/syscall/validation.rs`

```rust
pub fn validate_pointer(ptr: u64, size: u64, align: u64) -> Result<(), SyscallError>;
pub fn validate_string(ptr: u64, max_len: usize) -> Result<(), SyscallError>;
pub fn validate_fd(fd: i32) -> Result<(), SyscallError>;
pub fn validate_flags(flags: u64, allowed_mask: u64) -> Result<(), SyscallError>;
pub fn validate_buffer_read(ptr: u64, len: u64) -> Result<(), SyscallError>;
pub fn validate_buffer_write(ptr: u64, len: u64) -> Result<(), SyscallError>;
```

**Builder pattern:**

```rust
pub struct ArgValidator { /* ... */ }

impl ArgValidator {
    pub fn new() -> Self;
    pub fn arg_not_null(self, arg: u64) -> Self;
    pub fn arg_aligned(self, arg: u64, align: u64) -> Self;
    pub fn arg_in_range(self, arg: u64, min: u64, max: u64) -> Self;
    pub fn arg_nonzero(self, arg: u64) -> Self;
    pub fn arg_valid_fd(self, fd: i32) -> Self;
    pub fn validate(self) -> Result<(), SyscallError>;
}
```

---

**Next:** [[Core — Interrupts & IPC]] · [[Core — Self‑Heal & Hot‑Reload]] · [[Core — Kernel Core]]
