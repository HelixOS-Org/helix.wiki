# Core — Self-Heal & Hot-Reload

> **Path:** `core/src/selfheal.rs` + `core/src/hotreload/`

These two systems work together: **hot-reload** enables live module replacement, and **self-heal** uses hot-reload to automatically recover from module crashes.

---

## Part 1: Self-Heal System

**Path:** `core/src/selfheal.rs`

### Overview

The self-heal system monitors hot-reloadable modules for crashes, hangs, and health-check failures. When a module fails, the system automatically attempts recovery via the hot-reload mechanism.

### Key Types

```rust
pub enum ModuleStatus {
    Healthy,
    Degraded,
    Failed,
    Restarting,
    Unresponsive,
    Quarantined,
}

pub enum RecoveryAction {
    Restart,
    Failover,
    Isolate,
    Ignore,
}

pub struct ModuleHealth {
    pub slot_id: usize,
    pub name: &'static str,
    pub status: ModuleStatus,
    pub last_check: u64,
    pub consecutive_failures: u32,
    pub restart_count: u32,
    pub max_restarts: u32,
}

pub struct RecoveryStats {
    pub health_checks: u64,
    pub failures_detected: u64,
    pub successful_recoveries: u64,
    pub failed_recoveries: u64,
    pub system_health: u8,   // 0-100
}

pub struct RecoveryEvent {
    pub tick: u64,
    pub slot_id: usize,
    pub module_name: &'static str,
    pub event_type: RecoveryEventType,
    pub success: bool,
}
```

### API

```rust
pub struct RecoveryManager { /* ... */ }

impl RecoveryManager {
    pub fn new(check_interval: u64) -> Self;
    pub fn register_module(&mut self, slot_id: usize, name: &'static str, max_restarts: u32);
    pub fn unregister_module(&mut self, slot_id: usize);
    pub fn report_crash(&mut self, slot_id: usize);           // Trigger recovery
    pub fn report_health(&mut self, slot_id: usize, healthy: bool);
    pub fn force_replace(&mut self, slot_id: usize, factory: ModuleFactory);
    pub fn save_module_state(&self, slot_id: usize) -> Option<Vec<u8>>;
    pub fn check_all_modules(&mut self, current_tick: u64);    // Periodic health check
    pub fn system_health(&self) -> u8;                          // 0-100
    pub fn get_module_health(&self, slot_id: usize) -> Option<&ModuleHealth>;
    pub fn recent_events(&self) -> &[RecoveryEvent];
    pub fn stats(&self) -> &RecoveryStats;
}

// Global access
pub fn init_recovery_manager(check_interval: u64);
pub fn recovery_manager() -> &'static Mutex<RecoveryManager>;

// Convenience
pub fn register_module(slot_id: usize, name: &'static str, max_restarts: u32);
pub fn report_crash(slot_id: usize);
pub fn report_health(slot_id: usize, healthy: bool);
pub fn check_health(tick: u64);
pub fn system_health() -> u8;
```

---

## Part 2: Hot-Reload System

**Path:** `core/src/hotreload/mod.rs`

### Overview

The hot-reload registry manages module slots and handles live module swapping with state migration, rollback support, and force-replacement for crashed modules.

### Core Traits

```rust
/// Serializable module state for hot-reload
pub trait ModuleState: Send + Sync {
    fn export(&self) -> Vec<u8>;
    fn import(data: &[u8]) -> Option<Box<dyn ModuleState>> where Self: Sized;
}

/// Hot-reloadable module
pub trait HotReloadableModule: Send + Sync {
    fn name(&self) -> &'static str;
    fn version(&self) -> ModuleVersion;
    fn category(&self) -> &'static str;
    fn init(&mut self) -> Result<(), &'static str>;
    fn prepare_unload(&mut self) -> Result<(), &'static str>;
    fn export_state(&self) -> Option<Box<dyn ModuleState>>;
    fn import_state(&mut self, state: Box<dyn ModuleState>) -> Result<(), &'static str>;
    fn can_unload(&self) -> bool;
    fn as_any(&self) -> &dyn Any;
    fn as_any_mut(&mut self) -> &mut dyn Any;
}

pub struct ModuleVersion {
    pub major: u32,
    pub minor: u32,
    pub patch: u32,
}
```

### Slot System

Modules are loaded into typed slots. Each slot holds one module instance:

```rust
pub struct HotReloadRegistry { /* ... */ }

impl HotReloadRegistry {
    pub fn create_slot<T: HotReloadableModule + 'static>(&mut self) -> usize;
    pub fn load_module(&mut self, slot: usize, module: Box<dyn HotReloadableModule>) -> Result<(), HotReloadError>;
    pub fn unload_module(&mut self, slot: usize) -> Result<(), HotReloadError>;
    
    /// The core hot-reload function:
    /// pause → export state → init new → migrate state → activate
    pub fn reload_module(&mut self, slot: usize, new_module: Box<dyn HotReloadableModule>) -> Result<(), HotReloadError>;
    
    /// For crashed modules (no state export possible)
    pub fn force_replace(&mut self, slot: usize, new_module: Box<dyn HotReloadableModule>) -> Result<(), HotReloadError>;
    
    pub fn get_module<T: 'static>(&self, slot: usize) -> Option<&T>;
    pub fn get_module_mut<T: 'static>(&mut self, slot: usize) -> Option<&mut T>;
    pub fn slot_count(&self) -> usize;
    pub fn is_slot_occupied(&self, slot: usize) -> bool;
    pub fn module_info(&self, slot: usize) -> Option<(&str, ModuleVersion)>;
    pub fn reload_history(&self) -> &[ReloadEvent];
}
```

### Reload Sequence

```
1. Pause module         ── stop processing
2. Export state          ── serialize current state
3. Init new module       ── create replacement
4. Import state          ── deserialize into new module
5. Activate new module   ── swap pointer atomically
6. Resume                ── continue processing

On failure at any step → rollback to old module
```

### Slot States

```rust
pub enum SlotState {
    Empty,
    Loading,
    Active,
    Paused,
    Reloading,
    Unloading,
    Failed,
    Crashed,
}
```

### Error Types

```rust
pub enum HotReloadError {
    SlotNotFound,
    SlotOccupied,
    SlotEmpty,
    ModuleInitFailed,
    StateExportFailed,
    StateImportFailed,
    VersionMismatch,
    ModuleNotUnloadable,
    ReloadInProgress,
    RollbackFailed,
    InvalidState,
}
```

---

## Part 3: Demo Modules

### CrasherModule

**Path:** `core/src/hotreload/crasher.rs`

A module that intentionally crashes after N operations — for testing self-heal:

```rust
pub struct CrasherModule { /* crash_threshold, ops_count, crash_count */ }

impl CrasherModule {
    pub fn new(crash_threshold: u32) -> Self;
    pub fn crasher_factory() -> Box<dyn HotReloadableModule>;  // threshold = 5
    pub fn do_operation(&mut self) -> Result<u32, &'static str>;
}
```

### Hot-Swappable Schedulers

**Path:** `core/src/hotreload/scheduler.rs`

Two schedulers demonstrating live replacement with full task-state migration:

```rust
pub trait HotScheduler: HotReloadableModule {
    fn add_task(&mut self, task: SchedulableTask);
    fn remove_task(&mut self, id: TaskId) -> Option<SchedulableTask>;
    fn pick_next(&mut self) -> Option<TaskId>;
    fn current(&self) -> Option<TaskId>;
    fn yield_current(&mut self);
    fn stats(&self) -> SchedulerStats;
    fn export_tasks(&self) -> Vec<SchedulableTask>;
    fn import_tasks(&mut self, tasks: Vec<SchedulableTask>);
}

pub struct RoundRobinScheduler { /* ... */ }  // Implements HotScheduler
pub struct PriorityScheduler { /* ... */ }    // Implements HotScheduler
```

**Task states**: `Ready`, `Running`, `Blocked`, `Terminated`.

**`SchedulerState`** (implements `ModuleState`): serializes tasks, current task, context switch count — enabling seamless scheduler replacement at runtime.

---

## Interaction: Self-Heal + Hot-Reload

```mermaid
flowchart TD
  CRASH["💥 Module crashes"] --> DETECT["🔍 Self-heal detects\n(health_check fails / crash reported)"]
  DETECT --> CHECK{"Recovery manager:\nrestart count vs max_restarts?"}
  CHECK -->|Under limit| FR["🔄 force_replace() via hot-reload registry"]
  FR --> NEW["New module created from factory"]
  NEW --> MIG["State migration attempted"]
  MIG --> RESUME["✅ Module resumes"]
  CHECK -->|Over limit| Q["🚫 Quarantine module"]
  Q --> LOG["Log event"]
  LOG --> ALERT["🚨 Alert system"]
```

---

**Next:** [[Subsystem — Memory]] · [[Subsystem — Execution]] · [[Module System]]
