# Module Development Guide

> Step-by-step guide to creating, testing, and deploying modules for Helix OS.

---

## 1. What is a Module?

A module is a self-contained unit of kernel functionality that can be loaded, unloaded, and hot-reloaded at runtime. Examples:
- Scheduler algorithms (round-robin, CFS, DIS)
- Filesystem drivers (HelixFS, ext4, FAT32)
- Device drivers (NVMe, USB, GPU)
- Security policies (SELinux-like, capability enforcement)
- Network protocols (TCP/IP, QUIC)

---

## 2. Quick Start

### 2.1 Create the Crate

```bash
mkdir modules_impl/my_module
cd modules_impl/my_module
cargo init --lib
```

### 2.2 Configure Cargo.toml

```toml
[package]
name = "helix-my-module"
version = "0.1.0"
edition = "2021"

[dependencies]
helix-modules = { path = "../../modules" }
helix-core = { path = "../../core" }

[lib]
crate-type = ["rlib"]
```

### 2.3 Implement the Module Trait

```rust
#![no_std]

extern crate alloc;

use helix_modules::{Module, ModuleVersion, ModuleDependency, ModuleError, ModuleEvent, EventResponse};

pub struct MyModule {
    initialized: bool,
    counter: u64,
}

impl MyModule {
    pub fn new() -> Self {
        Self { initialized: false, counter: 0 }
    }
}

impl Module for MyModule {
    fn name(&self) -> &'static str {
        "my-module"
    }

    fn version(&self) -> ModuleVersion {
        ModuleVersion::new(1, 0, 0)
    }

    fn description(&self) -> &'static str {
        "My first Helix module"
    }

    fn dependencies(&self) -> &[ModuleDependency] {
        &[] // No dependencies
    }

    fn init(&mut self) -> Result<(), ModuleError> {
        self.initialized = true;
        Ok(())
    }

    fn shutdown(&mut self) -> Result<(), ModuleError> {
        self.initialized = false;
        Ok(())
    }

    fn health_check(&self) -> bool {
        self.initialized
    }

    fn can_unload(&self) -> bool {
        true // Allow hot-reload
    }

    fn on_event(&mut self, event: ModuleEvent) -> EventResponse {
        match event {
            ModuleEvent::Tick => {
                self.counter += 1;
                EventResponse::Handled
            }
            _ => EventResponse::Ignored,
        }
    }
}
```

### 2.4 Register with the Kernel

```rust
use helix_modules::module_init;

module_init!(init);

fn init() -> Result<(), ModuleError> {
    let module = MyModule::new();
    helix_modules::registry().register(module)?;
    Ok(())
}
```

---

## 3. Module Metadata

Use `ModuleFlags` to declare capabilities:

```rust
use helix_modules::ModuleFlags;

let flags = ModuleFlags::HOT_RELOADABLE | ModuleFlags::EXPERIMENTAL;
```

| Flag | Meaning |
|:-----|:--------|
| `ESSENTIAL` | Kernel panics if this module fails |
| `HOT_RELOADABLE` | Can be replaced at runtime |
| `USERSPACE` | Runs in user mode |
| `DRIVER` | Hardware driver |
| `FILESYSTEM` | Filesystem implementation |
| `SCHEDULER` | Scheduler algorithm |
| `ALLOCATOR` | Memory allocator |
| `SECURITY` | Security policy |
| `EXPERIMENTAL` | Not production-ready |
| `DEPRECATED` | Will be removed |

---

## 4. Dependencies

Declare what your module needs:

```rust
fn dependencies(&self) -> &[ModuleDependency] {
    &[
        ModuleDependency {
            name: "memory-manager",
            min_version: Some(ModuleVersion::new(1, 0, 0)),
            max_version: None,
            optional: false,
        },
        ModuleDependency {
            name: "network-stack",
            min_version: None,
            max_version: None,
            optional: true, // Will load without this
        },
    ]
}
```

The module system resolves dependencies as a DAG and loads them in topological order.

---

## 5. Hot-Reload Support

To support live replacement, implement state export/import:

```rust
use helix_core::hotreload::{HotReloadableModule, ModuleState};

impl HotReloadableModule for MyModule {
    fn export_state(&self) -> Option<Box<dyn ModuleState>> {
        Some(Box::new(MyModuleState {
            counter: self.counter,
        }))
    }

    fn import_state(&mut self, state: Box<dyn ModuleState>) -> Result<(), &'static str> {
        if let Some(my_state) = state.as_any().downcast_ref::<MyModuleState>() {
            self.counter = my_state.counter;
            Ok(())
        } else {
            Err("Invalid state type")
        }
    }

    fn can_unload(&self) -> bool { true }
}

struct MyModuleState { counter: u64 }

impl ModuleState for MyModuleState {
    fn export(&self) -> Vec<u8> {
        self.counter.to_le_bytes().to_vec()
    }

    fn import(data: &[u8]) -> Option<Box<dyn ModuleState>> {
        if data.len() >= 8 {
            let counter = u64::from_le_bytes(data[..8].try_into().ok()?);
            Some(Box::new(Self { counter }))
        } else {
            None
        }
    }
}
```

### Hot-Reload Sequence

```
1. Registry pauses old module
2. Old module exports state → serialized bytes
3. New module version loaded
4. New module imports state → deserialized
5. Registry activates new module
6. Old module dropped

On failure → automatic rollback to old module
```

---

## 6. Inter-Module Communication

### Sending Messages

```rust
use helix_modules::{ModuleMessage, MessageType, MessagePayload};

let msg = ModuleMessage {
    source: self_id,
    target: target_id,
    msg_type: MessageType::Request,
    payload: MessagePayload::Text("hello".into()),
    id: 42,
    is_response: false,
};

message_bus().send(msg)?;
```

### Publishing Interfaces

Register services for other modules to discover:

```rust
// In init():
interface_registry().register(my_id, "scheduler");
interface_registry().register(my_id, "load-balancer");

// Other modules can find you:
let schedulers = interface_registry().find("scheduler");
```

---

## 7. Handling Events

```rust
fn on_event(&mut self, event: ModuleEvent) -> EventResponse {
    match event {
        ModuleEvent::Tick => {
            // Called every scheduler tick
            self.do_periodic_work();
            EventResponse::Handled
        }
        ModuleEvent::MemoryPressure(level) => {
            match level {
                MemoryPressureLevel::Low => self.reduce_caches(),
                MemoryPressureLevel::Critical => self.emergency_free(),
                _ => {}
            }
            EventResponse::Handled
        }
        ModuleEvent::Shutdown => {
            self.save_state();
            EventResponse::Handled
        }
        _ => EventResponse::Ignored,
    }
}
```

---

## 8. Using the v2 API

The simplified v2 API uses `const fn` builders:

```rust
use helix_modules::v2::{ModuleV2, ModuleInfoV2, Event, EventResponse};

const INFO: ModuleInfoV2 = ModuleInfoV2::new("my-module-v2")
    .version(1, 0, 0)
    .description("My v2 module")
    .author("Helix Team")
    .license("MIT");

pub struct MyModuleV2;

impl ModuleV2 for MyModuleV2 {
    fn info(&self) -> &ModuleInfoV2 { &INFO }
    fn init(&mut self) -> Result<(), &'static str> { Ok(()) }
    fn shutdown(&mut self) -> Result<(), &'static str> { Ok(()) }
    fn tick(&mut self) { /* periodic work */ }
    fn handle_event(&mut self, event: Event) -> EventResponse {
        EventResponse::Handled
    }
}
```

---

## 9. Testing

### Unit Tests

```bash
cargo test --target x86_64-unknown-linux-gnu --lib
```

### Integration with CrasherModule

Test self-heal by using the built-in `CrasherModule`:

```rust
use helix_core::hotreload::CrasherModule;

// Crashes after 5 operations — self-heal should restart it
let crasher = CrasherModule::new(5);
registry.load(slot, Box::new(crasher));
```

### Benchmarking

Use the benchmark suite to measure your module's overhead:

```rust
use helix_benchmarks::{define_benchmark, BenchmarkCategory};

define_benchmark! {
    name: "my-module-operation",
    category: Custom,
    description: "Measures my module's main operation",
    run: || {
        my_module.do_operation()
    },
}
```

---

## 10. Best Practices

| Do | Don't |
|:---|:------|
| ✅ Keep modules `no_std` | ❌ Use `std` — it's a kernel |
| ✅ Implement `health_check()` properly | ❌ Always return `true` |
| ✅ Handle `MemoryPressure` events | ❌ Ignore resource limits |
| ✅ Export/import state for hot-reload | ❌ Rely on static state surviving reload |
| ✅ Declare all dependencies | ❌ Use hidden cross-module references |
| ✅ Use `ModuleFlags` accurately | ❌ Mark non-essential as `ESSENTIAL` |
| ✅ Support `can_unload() = true` | ❌ Block unloading without reason |
| ✅ Use the message bus for IPC | ❌ Share raw pointers between modules |

---

## 11. Reference Module: Round-Robin Scheduler

See `modules_impl/schedulers/round_robin/` for a complete example of:
- Module trait implementation
- Scheduler trait implementation
- Hot-reload with task state migration
- Event handling
- Health checks

---

**Next:** [[Module System]] · [[Core — Self‑Heal & Hot‑Reload]] · [[Development Guide]]
