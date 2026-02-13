# Subsystem — Init

> **Crate:** `helix-init` · **Path:** `subsystems/init/src/` · **~2,800 lines**

The init subsystem orchestrates the 5-phase kernel initialization using a DAG-based dependency resolver.

---

## 1. Initialization Phases

```mermaid
flowchart TD
  P0["🔌 Phase 0: Boot\nFirmware, console, early allocator"] --> P1
  P1["⚡ Phase 1: Early\nMMU, physical memory, GDT/IDT"] --> P2
  P2["🔧 Phase 2: Core\nHeap, interrupts, scheduler, IPC"] --> P3
  P3["📦 Phase 3: Late\nDrivers, filesystem, module loader"] --> P4
  P4["🚀 Phase 4: Runtime\nUserspace, shell, services"]
```

### Phase Enum

```rust
pub enum InitPhase {
    Boot    = 0,
    Early   = 1,
    Core    = 2,
    Late    = 3,
    Runtime = 4,
}

impl InitPhase {
    pub fn name(&self) -> &'static str;
    pub fn next(&self) -> Option<InitPhase>;
    pub fn is_early(&self) -> bool;
    pub fn is_final(&self) -> bool;
    pub fn description(&self) -> &'static str;
}
```

---

## 2. Init Service

Every initializable component is registered as a service:

```rust
pub struct InitService {
    pub id: u64,
    pub name: &'static str,
    pub phase: InitPhase,
    pub priority: u32,            // Within phase (lower = earlier)
    pub dependents: Vec<u64>,     // Services that depend on this
    pub dependencies: Vec<u64>,   // Services this depends on
    pub in_degree: usize,         // DAG in-degree (for topological sort)
    pub processed: bool,
    pub essential: bool,          // Panic if fails?
}
```

---

## 3. Dependency Resolution

### DAG (Directed Acyclic Graph)

Services declare dependencies. The init system builds a DAG and processes services in topological order (Kahn's algorithm):

```rust
pub struct DependencyEdge {
    pub from: u64,
    pub to: u64,
    pub kind: DependencyKind,
    pub min_version: Option<u32>,
    pub max_version: Option<u32>,
}
```

**Algorithm:**
1. Collect all services, group by phase
2. Build DAG edges from dependency declarations
3. Compute in-degrees
4. Process services with in-degree 0 first (BFS)
5. Decrement dependents' in-degrees as each service completes
6. Detect cycles (if queue empties before all processed → circular dependency)

---

## 4. Registry

```rust
pub struct ServiceRegistration {
    pub factory: fn() -> Box<dyn InitService>,
    pub info: ServiceInfo,
    pub valid: bool,
}

pub struct RegisteredService {
    pub wrapper: ServiceRegistration,
    pub registered_at: u64,
    pub is_static: bool,
    pub index: usize,
}
```

Services can be registered:
- **Statically** via `register_init_service!` macro (compile-time)
- **Dynamically** at boot via `init_registry().register(service)`

---

## 5. Phase Barriers

Each phase transition has a barrier:

```mermaid
flowchart TD
  C0["✅ Phase 0 services complete"] --> B0
  B0{"Phase 0 → Phase 1 barrier\nVerify all essential Phase 0 services OK"} --> P1
  P1["▶️ Phase 1 services begin"]
  P1 --> MORE["..."]
```

If an essential service fails → panic (unless self-heal catches it).
If a non-essential service fails → log warning, continue.

---

## 6. Rollback Support

If a service fails during initialization:
1. Mark service as failed
2. If essential → attempt rollback of already-initialized services in reverse order
3. If non-essential → skip and continue
4. Rollback calls `shutdown()` on each successfully-initialized service in reverse topological order

---

## 7. Key Constants

```rust
pub const MAX_INIT_SERVICES: usize = 256;
pub const MAX_DEPENDENCIES: usize = 32;
pub const INIT_TIMEOUT_TICKS: u64 = 10000;
```

---

## 8. Typical Boot Sequence

| Phase | Services | Duration |
|:------|:---------|:---------|
| Boot (0) | Serial console, early allocator, ACPI parse | ~1ms |
| Early (1) | GDT, IDT, PMM, VMM, HHDM, KASLR | ~5ms |
| Core (2) | Heap, PIC/APIC, PIT/HPET, scheduler, IPC, syscall | ~10ms |
| Late (3) | Module loader, HelixFS, drivers, DIS, NEXUS | ~50ms |
| Runtime (4) | Userspace, shell, network stack | ~100ms |

Total cold boot: **~170ms** (target).

---

**Next:** [[Subsystem — Relocation & Userspace]] · [[Module System]] · [[Subsystem — NEXUS]]
