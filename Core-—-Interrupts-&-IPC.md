# Core — Interrupts & IPC

> **Path:** `core/src/interrupts/` + `core/src/ipc/`

---

## Part 1: Interrupt Infrastructure

### 1.1 Interrupt Dispatcher

**Path:** `core/src/interrupts/mod.rs`

Central dispatch for 256 interrupt vectors with shared/exclusive handler support:

```rust
pub type InterruptHandlerFn = dyn Fn(InterruptVector) + Send + Sync;

pub struct InterruptDispatcher { /* 256-entry table */ }

impl InterruptDispatcher {
    pub fn new() -> Self;
    pub fn register(&mut self, vector: u8, handler: Arc<InterruptHandlerFn>, name: &'static str, shared: bool) -> KernelResult<()>;
    pub fn unregister(&mut self, vector: u8, name: &'static str) -> KernelResult<()>;
    pub fn dispatch(&self, vector: u8);
}

pub fn interrupt_dispatcher() -> &'static RwLock<InterruptDispatcher>;
```

### 1.2 Exception Dispatcher

**Path:** `core/src/interrupts/exceptions.rs`

```rust
pub trait ExceptionHandler: Send + Sync {
    fn handle(&self, exception: ExceptionType, info: &ExceptionInfo) -> bool;
}

pub struct ExceptionInfo {
    pub instruction_pointer: u64,
    pub stack_pointer: u64,
    pub error_code: Option<u64>,
    pub from_user: bool,
    pub page_fault_address: Option<u64>,
    pub cpu_id: u32,
}

pub struct ExceptionDispatcher { /* ... */ }

impl ExceptionDispatcher {
    pub fn set_handler(&mut self, exception: ExceptionType, handler: Box<dyn ExceptionHandler>);
    pub fn set_default_handler(&mut self, handler: Box<dyn ExceptionHandler>);
    pub fn dispatch(&self, exception: ExceptionType, info: &ExceptionInfo) -> bool;
}
```

### 1.3 Built-in Handlers

**Path:** `core/src/interrupts/handlers.rs`

| Handler | Behavior |
|:--------|:---------|
| `timer_handler()` | Increments tick counter, periodic reschedule check |
| `spurious_handler()` | Logs spurious interrupt |
| `page_fault_handler()` | Placeholder — logs fault address |
| `general_protection_handler()` | Logs GPF details |
| `double_fault_handler()` | Halts CPU (unrecoverable) |
| `breakpoint_handler()` | Logs breakpoint |
| `invalid_opcode_handler()` | Logs invalid opcode |
| `device_not_available_handler()` | FPU context switching stub |

**Global:** `TIMER_TICKS: AtomicU64` — monotonic tick counter.

### 1.4 Interrupt Router

**Path:** `core/src/interrupts/router.rs`

```rust
pub enum RoutingMode {
    Fixed(u32),       // Always route to specific CPU
    RoundRobin,       // Rotate across CPUs
    LowestLoad,       // Send to least-loaded CPU
    Local,            // Handle on local CPU
}

pub struct InterruptRouter { /* ... */ }

impl InterruptRouter {
    pub fn set_routing(&mut self, vector: u8, mode: RoutingMode);
    pub fn get_routing(&self, vector: u8) -> RoutingMode;
    pub fn route(&self, vector: u8) -> u32;  // Returns target CPU
}
```

---

## Part 2: IPC — Inter-Process Communication

### 2.1 Channels

**Path:** `core/src/ipc/channels.rs`

Bounded MPSC ring-buffer channels, `no_std` compatible:

```rust
pub fn channel<T: Send>(capacity: usize) -> (Sender<T>, Receiver<T>);
pub fn default_channel<T: Send>() -> (Sender<T>, Receiver<T>);  // capacity = 32
pub fn oneshot<T: Send>() -> (OneShotSender<T>, OneShotReceiver<T>);
```

**`Sender<T>`** (cloneable — MPSC):
- `send(value: T) -> IpcResult<()>` — non-blocking, fails if full
- `try_send(value: T) -> IpcResult<()>`
- `is_full()`, `is_closed()`, `capacity()`, `len()`, `stats()`

**`Receiver<T>`**:
- `receive() -> IpcResult<T>` — non-blocking, fails if empty
- `try_receive() -> IpcResult<T>`
- `is_empty()`, `is_closed()`, `capacity()`, `len()`, `stats()`, `drain()`

**`OneShotSender<T>`**: `send(value: T)` — consumes self (single use).
**`OneShotReceiver<T>`**: `receive() -> Option<T>`, `try_receive() -> Option<T>`.

**`ChannelStats`**: `sent`, `received`, `queue_length`, `capacity`.

### 2.2 Event Bus

**Path:** `core/src/ipc/event_bus.rs`

Kernel-wide publish-subscribe with topic filtering and priority dispatch:

```rust
pub enum EventTopic {
    System, Memory, Scheduler, Module, Device, Network, FileSystem, Custom(u16),
}

pub enum EventPriority {
    Low, Normal, High, Critical,
}

pub struct KernelEventBus { /* ... */ }

impl KernelEventBus {
    pub fn subscribe(&mut self, name: &'static str, topics: &[EventTopic], handler: EventHandler, priority: EventPriority) -> SubscriberId;
    pub fn unsubscribe(&mut self, id: SubscriberId) -> bool;
    pub fn publish(&self, event: KernelEvent) -> usize;       // Consuming
    pub fn publish_ref(&self, event: &KernelEvent) -> usize;  // By reference
    pub fn pause(&mut self, id: SubscriberId);
    pub fn resume(&mut self, id: SubscriberId);
    pub fn subscriber_count(&self) -> usize;
    pub fn is_active(&self) -> bool;
}

// Convenience functions
pub fn publish_event(event: KernelEvent) -> usize;
pub fn subscribe_event(name: &'static str, topics: &[EventTopic], handler: EventHandler) -> SubscriberId;
```

**Event types**: `SystemBoot`, `SystemShutdown`, `MemoryPressure`, `ModuleLoaded`, `ModuleUnloaded`, `SchedulerTick`, `DeviceAttached`, `Custom`.

### 2.3 Message Router

**Path:** `core/src/ipc/message_router.rs`

Point-to-point request/response messaging between modules:

```rust
pub struct MessageRouter { /* ... */ }

impl MessageRouter {
    pub fn register_module(&mut self, name: &'static str, handler: MessageCallback) -> ModuleId;
    pub fn unregister_module(&mut self, id: ModuleId);
    pub fn send_request(&self, target: ModuleId, request: Request) -> Response;
    pub fn broadcast(&self, request: Request) -> Vec<Response>;
    pub fn send_async(&mut self, message: AsyncMessage) -> IpcResult<()>;
    pub fn process_mailbox(&mut self, id: ModuleId) -> Vec<AsyncMessage>;
    pub fn module_count(&self) -> usize;
    pub fn is_registered(&self, id: ModuleId) -> bool;
}

pub enum RequestType { Query, Command, Subscribe, Unsubscribe }
pub enum Response { Success(Vec<u8>), Error(String), NotFound, Timeout }
```

### 2.4 Error Types

```rust
pub enum IpcError {
    ChannelFull,
    ChannelEmpty,
    ChannelClosed,
    InvalidMessage,
    Timeout,
    PermissionDenied,
}

pub type IpcResult<T> = Result<T, IpcError>;
```

---

**Next:** [[Core — Self‑Heal & Hot‑Reload]] · [[Core — Kernel Core]] · [[Core — Syscall Framework]]
