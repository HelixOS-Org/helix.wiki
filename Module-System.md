# Module System

> **Crate:** `helix-modules` · **Path:** `modules/src/` · **~2,559 lines** · **9 files**

The module system is the extensibility backbone of Helix. Everything above the core is a module: schedulers, filesystems, drivers, security policies.

---

## 1. Architecture

```
┌────────────────────────────────────────────────┐
│              Module Registry                    │
│  register · load · unload · query · hot-reload │
├────────────────────────────────────────────────┤
│              ABI Checker                        │
│  Version compat · symbol validation · deprecation │
├────────────────────────────────────────────────┤
│             Module Loader                       │
│  ELF loader · Wasm loader · Native loader       │
├────────────────────────────────────────────────┤
│           Interface Registry                    │
│  Service discovery · IPC routing                │
├────────────────────────────────────────────────┤
│           Communication Layer                   │
│  Messages · RPC · Events                        │
└────────────────────────────────────────────────┘
```

---

## 2. Module Trait

Every module implements:

```rust
pub trait Module: Send + Sync {
    fn name(&self) -> &'static str;
    fn version(&self) -> ModuleVersion;
    fn description(&self) -> &'static str;
    fn dependencies(&self) -> &[ModuleDependency];
    fn init(&mut self) -> Result<(), ModuleError>;
    fn shutdown(&mut self) -> Result<(), ModuleError>;
    fn health_check(&self) -> bool;
    fn can_unload(&self) -> bool;
    fn on_event(&mut self, event: ModuleEvent) -> EventResponse;
}
```

---

## 3. Module Metadata

```rust
pub struct ModuleId(u64);  // Auto-incrementing

pub struct ModuleVersion {
    pub major: u32,
    pub minor: u32,
    pub patch: u32,
}

impl ModuleVersion {
    pub fn new(major: u32, minor: u32, patch: u32) -> Self;
    pub fn is_compatible_with(&self, other: &ModuleVersion) -> bool;
    // Compatible if major matches and minor >= other.minor
}

pub struct ModuleInfo {
    pub id: ModuleId,
    pub name: &'static str,
    pub version: ModuleVersion,
    pub description: &'static str,
    pub authors: &'static [&'static str],
    pub license: &'static str,
    pub flags: ModuleFlags,
    pub dependencies: Vec<ModuleDependency>,
    pub provides: Vec<&'static str>,
    pub abi_version: AbiVersion,
}

bitflags! {
    pub struct ModuleFlags: u32 {
        const ESSENTIAL       = 1 << 0;
        const HOT_RELOADABLE  = 1 << 1;
        const USERSPACE       = 1 << 2;
        const DRIVER          = 1 << 3;
        const FILESYSTEM      = 1 << 4;
        const SCHEDULER       = 1 << 5;
        const ALLOCATOR       = 1 << 6;
        const SECURITY        = 1 << 7;
        const EXPERIMENTAL    = 1 << 8;
        const DEPRECATED      = 1 << 9;
    }
}
```

---

## 4. Dependencies

```rust
pub struct ModuleDependency {
    pub name: &'static str,
    pub min_version: Option<ModuleVersion>,
    pub max_version: Option<ModuleVersion>,
    pub optional: bool,
}
```

The registry resolves dependencies as a DAG and detects cycles before loading.

---

## 5. Module Registry (v1)

```rust
pub struct ModuleRegistry { /* ... */ }

impl ModuleRegistry {
    pub fn new() -> Self;
    pub fn register(&mut self, info: ModuleInfo) -> Result<ModuleId, ModuleError>;
    pub fn load(&mut self, id: ModuleId, module: Arc<RwLock<dyn Module>>) -> Result<(), ModuleError>;
    pub fn unload(&mut self, id: ModuleId) -> Result<(), ModuleError>;
    pub fn get(&self, id: ModuleId) -> Option<&LoadedModule>;
    pub fn find_by_name(&self, name: &str) -> Option<ModuleId>;
    pub fn find_by_provides(&self, interface: &str) -> Vec<ModuleId>;
    pub fn list(&self) -> Vec<&ModuleInfo>;
    pub fn hot_reload(&mut self, id: ModuleId, new_module: Arc<RwLock<dyn Module>>) -> Result<(), ModuleError>;
    pub fn dependency_order(&self) -> Vec<ModuleId>;  // Topological sort
    pub fn check_dependencies(&self, id: ModuleId) -> Result<(), ModuleError>;
}
```

### Module States

```rust
pub enum ModuleState {
    Registered,
    Loading,
    Loaded,
    Initializing,
    Running,
    Stopping,
    Stopped,
    Unloading,
    Error,
}
```

### Loaded Module

```rust
pub struct LoadedModule {
    pub module: Arc<RwLock<dyn Module>>,
    pub load_address: u64,
    pub size: usize,
    pub state: ModuleState,
}
```

---

## 6. Module Registry v2 (Simplified API)

```rust
pub struct ModuleInfoV2 {
    // const fn builder
}

impl ModuleInfoV2 {
    pub const fn new(name: &'static str) -> Self;
    pub const fn version(self, major: u32, minor: u32, patch: u32) -> Self;
    pub const fn description(self, desc: &'static str) -> Self;
    pub const fn author(self, author: &'static str) -> Self;
    pub const fn license(self, license: &'static str) -> Self;
}

pub trait ModuleV2: Send + Sync {
    fn info(&self) -> &ModuleInfoV2;
    fn init(&mut self) -> Result<(), &'static str>;
    fn shutdown(&mut self) -> Result<(), &'static str>;
    fn tick(&mut self);                               // Called every scheduler tick
    fn handle_event(&mut self, event: Event) -> EventResponse;
}

pub struct ModuleRegistryV2 { /* ... */ }

impl ModuleRegistryV2 {
    pub fn register(&mut self, module: Box<dyn ModuleV2>) -> Result<usize, &'static str>;
    pub fn init_all(&mut self) -> Result<(), &'static str>;
    pub fn tick_all(&mut self);
    pub fn shutdown_all(&mut self);
}
```

---

## 7. ABI Versioning

```rust
pub struct AbiVersion {
    pub major: u16,
    pub minor: u16,
}

impl AbiVersion {
    pub fn current() -> Self;     // Current kernel ABI
    pub fn is_compatible(&self, other: &AbiVersion) -> bool;
    // Compatible if major matches
}

pub enum AbiCompatibility {
    Compatible,
    TooOld,
    TooNew,
    MinorMismatch,
}

pub struct AbiChecker { /* ... */ }

impl AbiChecker {
    pub fn check(&self, version: &AbiVersion) -> AbiCompatibility;
    pub fn validate_symbols(&self, module: &LoadedModule) -> Result<(), ModuleError>;
}

pub struct DeprecatedSymbol {
    pub name: &'static str,
    pub replacement: Option<&'static str>,
    pub since: AbiVersion,
    pub removed: Option<AbiVersion>,
}
```

---

## 8. Module Loader

```rust
pub trait ModuleLoader: Send + Sync {
    fn name(&self) -> &'static str;
    fn can_load(&self, data: &[u8]) -> bool;
    fn load(&self, data: &[u8]) -> Result<LoadedModule, ModuleError>;
    fn unload(&self, module: &LoadedModule) -> Result<(), ModuleError>;
    fn format(&self) -> ModuleFormat;
}

pub enum ModuleFormat {
    Elf,
    HelixNative,
    Wasm,
}

pub struct ElfModuleLoader { /* ... */ }
// Validates ELF magic, class (64-bit), then maps segments
```

---

## 9. Symbols

```rust
pub struct Symbol {
    pub name: &'static str,
    pub address: u64,
    pub size: u64,
    pub kind: SymbolKind,
    pub exported: bool,
}

pub enum SymbolKind {
    Function, Data, RoData, Bss, Unknown,
}

pub struct SymbolTable { /* ... */ }

impl SymbolTable {
    pub fn lookup(&self, name: &str) -> Option<&Symbol>;
    pub fn add(&mut self, symbol: Symbol);
    pub fn exports(&self) -> Vec<&Symbol>;
}
```

---

## 10. Inter-Module Communication

```rust
pub struct ModuleMessage {
    pub source: ModuleId,
    pub target: ModuleId,
    pub msg_type: MessageType,
    pub payload: MessagePayload,
    pub id: u64,
    pub is_response: bool,
}

pub enum MessageType {
    Request, Notify, Query, Control, Error, Custom(u32),
}

pub enum MessagePayload {
    Empty, Bytes(Vec<u8>), Text(String), Integer(i64),
    Boolean(bool), Map(BTreeMap<String, MessagePayload>),
    List(Vec<MessagePayload>),
}

pub struct MessageBus { /* ... */ }

impl MessageBus {
    pub fn send(&mut self, msg: ModuleMessage) -> Result<(), ModuleError>;
    pub fn receive(&mut self, target: ModuleId) -> Option<ModuleMessage>;
    pub fn broadcast(&mut self, msg: ModuleMessage) -> usize;
    pub fn pending_count(&self, target: ModuleId) -> usize;
}
```

---

## 11. Interface Registry

Service discovery — modules publish interfaces, others look them up:

```rust
pub struct InterfaceRegistry { /* ... */ }

impl InterfaceRegistry {
    pub fn register(&mut self, module: ModuleId, interface: &str);
    pub fn find(&self, interface: &str) -> Vec<ModuleId>;
    pub fn provides(&self, module: ModuleId) -> Vec<&str>;
}
```

---

## 12. Hot-Reload Protocol

```rust
pub enum HotReloadState {
    Idle, Preparing, SavingState, Unloading,
    Loading, RestoringState, Completed, Failed,
}

pub struct HotReloadCoordinator { /* ... */ }

impl HotReloadCoordinator {
    pub fn start_reload(&mut self, id: ModuleId) -> Result<(), ModuleError>;
    pub fn cancel_reload(&mut self, id: ModuleId);
    pub fn state(&self) -> HotReloadState;
}
```

---

## 13. Module Events

```rust
pub enum Event {
    Tick,
    Shutdown,
    MemoryPressure(MemoryPressureLevel),
    CpuHotplug(u32),
    Custom(u32),
}

pub enum EventResponse {
    Handled,
    Ignored,
    Error,
}
```

---

## 14. Error Types

```rust
pub enum ModuleError {
    NotFound, AlreadyExists, AlreadyLoaded, NotLoaded,
    DependencyNotSatisfied, CircularDependency, VersionMismatch,
    AbiIncompatible, LoadError, InitError, WrongState,
    Essential, Internal,
}
```

---

## 15. Macros

```rust
// Declare module metadata
declare_module! {
    name: "my-module",
    version: "1.0.0",
    description: "My module",
    author: "Me",
}

// Register init function
module_init!(my_init_fn);
```

---

## 16. Example: Round-Robin Scheduler Module

**Path:** `modules_impl/schedulers/round_robin/`

```rust
pub struct RoundRobinModule { /* ... */ }

impl Module for RoundRobinModule {
    fn name(&self) -> &'static str { "round-robin-scheduler" }
    fn version(&self) -> ModuleVersion { ModuleVersion::new(1, 0, 0) }
    fn dependencies(&self) -> &[ModuleDependency] { &[] }
    fn init(&mut self) -> Result<(), ModuleError> { /* register as scheduler */ }
    fn health_check(&self) -> bool { true }
    fn can_unload(&self) -> bool { true }  // Hot-reloadable!
}
```

---

**Next:** [[Module Development Guide]] · [[HelixFS]] · [[Core — Self‑Heal & Hot‑Reload]]
