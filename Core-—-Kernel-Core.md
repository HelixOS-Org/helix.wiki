# Core — Kernel Core

> **Crate:** `helix-core` · **Path:** `core/` · **~6,400 lines** · The Trusted Computing Base (TCB)

The kernel core is policy-free — it provides mechanisms only. It is the minimal trusted base on which everything else is built.

---

## 1. Kernel State Machine

The kernel has a global state tracked atomically:

```rust
pub enum KernelState {
    Uninitialized,   // Before any init
    Booting,         // Boot sequence in progress
    Running,         // Normal operation
    Suspended,       // Suspended (sleep/hibernate)
    ShuttingDown,    // Shutdown in progress
    Panic,           // Unrecoverable error
}

pub fn kernel_state() -> KernelState;
```

### Kernel Version

```rust
pub const KERNEL_VERSION: KernelVersion = KernelVersion {
    major: 0, minor: 1, patch: 0,
    suffix: "alpha",
};
```

---

## 2. `KernelComponent` Trait

Every subsystem and module must implement:

```rust
pub trait KernelComponent: Send + Sync {
    fn name(&self) -> &'static str;
    fn version(&self) -> &'static str;
    fn init(&mut self) -> KernelResult<()>;
    fn shutdown(&mut self) -> KernelResult<()>;
    fn health_check(&self) -> bool;
}
```

**`ComponentStats`**: `uptime_ticks`, `errors`, `load` (0-100), `memory_usage`.

---

## 3. Error Types

```rust
pub enum KernelError {
    NotInitialized,
    AlreadyInitialized,
    InvalidState,
    ResourceExhausted,
    PermissionDenied,
    NotFound,
    AlreadyExists,
    Timeout,
    InvalidArgument,
    UnsupportedOperation,
    HardwareError,
    ModuleError,
    OutOfMemory,
    Interrupted,
    ComponentFailed,
}

pub type KernelResult<T> = Result<T, KernelError>;
```

---

## 4. Event System

```rust
pub enum KernelEvent {
    SystemBoot,
    SystemShutdown,
    ModuleLoaded,
    ModuleUnloaded,
    MemoryPressure,
    SchedulerTick,
    DeviceAttached,
}

pub enum KernelEventPriority {
    Low, Normal, High, Critical,
}

pub trait KernelEventListener: Send + Sync {
    fn on_event(&self, event: &KernelEvent) -> bool;
    fn event_types(&self) -> &[KernelEventType];
}
```

---

## 5. Orchestrator

**Path:** `core/src/orchestrator/mod.rs`

Central coordination of subsystem lifecycle:

```rust
pub struct KernelOrchestrator { /* ... */ }

impl KernelOrchestrator {
    pub fn new(config: BootConfig) -> Self;
    pub fn register_subsystem(&mut self, subsystem: Arc<dyn Subsystem>);
    pub fn get_subsystem(&self, name: &str) -> Option<Arc<dyn Subsystem>>;
    pub fn init_all(&mut self) -> KernelResult<()>;     // Topological sort on dependencies
    pub fn shutdown_all(&mut self) -> KernelResult<()>;  // Reverse order
    pub fn dispatch_event(&self, event: KernelEvent);
    pub fn boot_config(&self) -> BootConfig;
}
```

### `Subsystem` Trait

```rust
pub trait Subsystem: Send + Sync {
    fn name(&self) -> &'static str;
    fn version(&self) -> &'static str;
    fn dependencies(&self) -> &[&str];
    fn init(&self) -> KernelResult<()>;
    fn shutdown(&self) -> KernelResult<()>;
    fn suspend(&self) -> KernelResult<()>;
    fn resume(&self) -> KernelResult<()>;
    fn is_healthy(&self) -> bool;
}
```

### Boot Configuration

```rust
pub struct BootConfig {
    pub command_line: Option<&'static str>,
    pub memory_map: Vec<MemoryMapEntry>,
    pub boot_modules: Vec<BootModule>,
    pub debug_mode: bool,
    pub verbose: bool,
    pub cpu_count: usize,
    pub custom: BTreeMap<String, String>,
}

pub struct MemoryMapEntry {
    pub start: u64,
    pub size: u64,
    pub kind: MemoryMapKind,
}

pub enum MemoryMapKind {
    Available, Reserved, AcpiReclaimable, AcpiNvs,
    BadMemory, BootloaderReclaimable, KernelAndModules, Framebuffer,
}
```

---

## 6. Lifecycle Manager

**Path:** `core/src/orchestrator/lifecycle.rs`

```rust
pub enum LifecycleStage {
    EarlyBoot,     // Firmware + console
    MemoryReady,   // PMM, VMM, heap
    CoreReady,     // IRQ, timers, scheduler, IPC
    ModulesReady,  // All modules loaded
    Running,       // Normal operation
}

pub struct LifecycleManager { /* ... */ }

impl LifecycleManager {
    pub fn current_stage(&self) -> LifecycleStage;
    pub fn advance(&mut self) -> KernelResult<()>;   // Transitions to next stage
    pub fn register_callback(&mut self, callback: Box<dyn LifecycleCallback>);
    pub fn shutdown(&self) -> !;
    pub fn suspend(&self) -> KernelResult<()>;
    pub fn resume(&self) -> KernelResult<()>;
}

pub trait LifecycleCallback: Send + Sync {
    fn on_stage_enter(&self, stage: LifecycleStage);
    fn on_stage_exit(&self, stage: LifecycleStage);
    fn on_shutdown(&self);
    fn on_panic(&self);
}
```

---

## 7. Capability Broker

**Path:** `core/src/orchestrator/capability_broker.rs`

Capability-based security — unforgeable tokens granting specific rights to resources:

```rust
pub struct Capability {
    pub id: CapabilityId,
    pub resource_type: ResourceType,
    pub resource_id: u64,
    pub rights: CapabilityRights,
    pub parent: Option<CapabilityId>,
    pub owner: u64,
    pub expiry: Option<u64>,
    pub revoked: bool,
}
```

**`CapabilityRights`** (bitflags): `READ`, `WRITE`, `EXECUTE`, `DELETE`, `CREATE`, `MANAGE`, `GRANT`, `REVOKE`, `TRANSFER`, `ALL`.

**`ResourceType`** enum: Memory, Thread, Process, Module, Device, File, Network, IPC, Capability, Custom.

```rust
pub struct CapabilityBroker { /* ... */ }

impl CapabilityBroker {
    pub fn create(&mut self, resource_type, resource_id, rights, owner) -> CapabilityId;
    pub fn derive(&mut self, parent: CapabilityId, subset_rights, new_owner) -> Option<CapabilityId>;
    pub fn validate(&self, id: CapabilityId, required_rights) -> bool;
    pub fn revoke(&mut self, id: CapabilityId);         // Cascading revoke
    pub fn transfer(&mut self, id: CapabilityId, new_owner: u64) -> bool;
    pub fn capabilities_for_owner(&self, owner: u64) -> Vec<&Capability>;
    pub fn capabilities_for_resource(&self, resource_type, resource_id) -> Vec<&Capability>;
}
```

---

## 8. Resource Broker

**Path:** `core/src/orchestrator/resource_broker.rs`

Per-entity and global resource quota enforcement:

```rust
pub enum ResourceClass {
    Memory, CpuTime, FileDescriptors, Threads,
    Processes, NetworkConnections, DiskSpace, Custom(u32),
}

pub struct ResourceBroker { /* ... */ }

impl ResourceBroker {
    pub fn register_provider(&mut self, class: ResourceClass, provider: Box<dyn ResourceProvider>);
    pub fn set_global_limit(&mut self, class: ResourceClass, limit: u64);
    pub fn create_quota(&mut self, entity_id: u64) -> ResourceId;
    pub fn set_quota(&mut self, id: ResourceId, class: ResourceClass, soft: u64, hard: u64);
    pub fn allocate(&mut self, id: ResourceId, class: ResourceClass, amount: u64) -> KernelResult<()>;
    pub fn release(&mut self, id: ResourceId, class: ResourceClass, amount: u64);
    pub fn usage(&self, id: ResourceId, class: ResourceClass) -> Option<u64>;
    pub fn utilization(&self, id: ResourceId, class: ResourceClass) -> Option<f64>;
}
```

---

## 9. Panic Handler

**Path:** `core/src/orchestrator/panic_handler.rs`

Recursive-panic protection (max depth 3) with custom hook support:

```rust
pub fn kernel_panic(context: &PanicContext) -> !;
pub fn set_panic_handler(handler: Box<dyn PanicHandler>);
pub fn trigger_panic(message: &str) -> !;

pub struct PanicContext {
    pub cpu: u32,
    pub message: &'static str,
    pub file: &'static str,
    pub line: u32,
    pub column: u32,
    pub stack_trace: Option<&'static [u64]>,
}
```

**Macros:** `kernel_assert!(cond)`, `debug_assert_kernel!(cond)`.

---

**Next:** [[Core — Syscall Framework]] · [[Core — Interrupts & IPC]] · [[Core — Self‑Heal & Hot‑Reload]]
