# Subsystem — Execution

> **Crate:** `helix-execution` · **Path:** `subsystems/execution/src/` · **~1,200 lines** · **10 files**

The execution subsystem manages threads, processes, and scheduler dispatch. Like all subsystems, it is trait-based — the actual scheduler implementation is pluggable.

---

## 1. Architecture

```
┌──────────────────────────────────────┐
│            Public API                 │
│  spawn_thread · kill · yield · wait  │
├──────────────────────────────────────┤
│       Scheduler Framework             │
│  Scheduler trait · LoadBalancer       │
├──────────────────────────────────────┤
│       Context Switching               │
│  save/restore registers · FPU state   │
├──────────────────────────────────────┤
│       Process & Thread Model          │
│  Process · Thread · ExecutionDomain   │
└──────────────────────────────────────┘
```

---

## 2. Thread

```rust
pub struct Thread {
    pub id: ThreadId,
    pub process: ProcessId,
    pub name: String,
    pub state: ThreadState,
    pub priority: u8,
    pub flags: ThreadFlags,
    pub context: CpuContext,
}

pub enum ThreadState {
    Creating, Running, Stopped, Zombie, Dead,
}

bitflags! {
    pub struct ThreadFlags: u32 {
        const KERNEL       = 1 << 0;
        const IDLE         = 1 << 1;
        const INIT         = 1 << 2;
        const FPU          = 1 << 3;
        const TRACED       = 1 << 4;
        const KILL_PENDING = 1 << 5;
        // ...
    }
}
```

Thread lifecycle: `Creating` → `Running` ↔ `Stopped` → `Zombie` → `Dead`.

---

## 3. Process

```rust
pub struct Process {
    pub id: ProcessId,
    pub parent: Option<ProcessId>,
    pub name: String,
    pub state: ProcessState,
    pub threads: Vec<ThreadId>,
    pub domain: ExecutionDomain,
}

pub enum ProcessState {
    Creating, Running, Stopped, Zombie, Dead,
}
```

---

## 4. Execution Domain

Capability-based isolation — each domain defines what its threads can do:

```rust
pub struct ExecutionDomain {
    pub domain_type: DomainType,
    pub capabilities: u64,
}

pub enum DomainType {
    Kernel,   // Full access
    User,     // Restricted via capabilities
    Driver,   // Hardware access subset
    Sandbox,  // Minimal capabilities
}
```

---

## 5. Scheduler Trait

The core abstraction — implement this to plug in any scheduling algorithm:

```rust
pub trait Scheduler: Send + Sync {
    fn name(&self) -> &'static str;
    fn add_thread(&mut self, thread: SchedulableThread) -> Result<(), ExecutionError>;
    fn remove_thread(&mut self, id: ThreadId) -> Result<(), ExecutionError>;
    fn pick_next(&mut self) -> Option<ThreadId>;
    fn current(&self) -> Option<ThreadId>;
    fn yield_current(&mut self);
    fn block_thread(&mut self, id: ThreadId) -> Result<(), ExecutionError>;
    fn unblock_thread(&mut self, id: ThreadId) -> Result<(), ExecutionError>;
    fn set_priority(&mut self, id: ThreadId, priority: u8) -> Result<(), ExecutionError>;
    fn tick(&mut self);
    fn thread_count(&self) -> usize;
    fn stats(&self) -> SchedulerStats;
    fn set_policy(&mut self, policy: SchedulingPolicy) -> Result<(), ExecutionError>;
    fn current_policy(&self) -> SchedulingPolicy;
}
```

### Schedulable Thread

```rust
pub struct SchedulableThread {
    pub id: ThreadId,
    pub process: ProcessId,
    pub priority: u8,
    pub affinity: Option<u32>,   // CPU affinity
    pub name: String,
    pub is_kernel: bool,
    pub is_realtime: bool,
}
```

### Scheduling Policies

```rust
pub enum SchedulingPolicy {
    Normal,
    Fifo,
    RoundRobin,
    Batch,
    Idle,
    Deadline {
        runtime_ns: u64,
        deadline_ns: u64,
        period_ns: u64,
    },
}
```

### Scheduler Stats

```rust
pub struct SchedulerStats {
    pub context_switches: u64,
    pub runnable_threads: usize,
    pub blocked_threads: usize,
    pub avg_wait_time: u64,
    pub avg_run_time: u64,
    pub cpu_load: u8,           // 0-100
}
```

---

## 6. Load Balancer

```rust
pub trait LoadBalancer: Send + Sync {
    fn balance(&mut self, per_cpu: &mut [PerCpuScheduler]) -> Vec<Migration>;
    fn suggest_cpu(&self, thread: &SchedulableThread) -> u32;
    fn stats(&self) -> LoadBalancerStats;
}

pub struct Migration {
    pub thread_id: ThreadId,
    pub from_cpu: u32,
    pub to_cpu: u32,
}
```

---

## 7. Per-CPU Scheduler

```rust
pub trait PerCpuScheduler: Send + Sync {
    fn cpu_id(&self) -> u32;
    fn load(&self) -> u8;       // 0-100
    fn thread_count(&self) -> usize;
    fn push(&mut self, thread: SchedulableThread);
    fn pop(&mut self) -> Option<SchedulableThread>;
}
```

---

## 8. Context Switching

```rust
pub struct ContextSwitch { /* ... */ }

impl ContextSwitch {
    pub fn new() -> Self;
    pub fn switch(&self, from: &mut CpuContext, to: &CpuContext);
    pub unsafe fn switch_asm(from: *mut CpuContext, to: *const CpuContext);
}

pub trait ContextSwitchHook: Send + Sync {
    fn pre_switch(&self, from: ThreadId, to: ThreadId);
    fn post_switch(&self, from: ThreadId, to: ThreadId);
}

pub struct SwitchStats {
    pub total: u64,
    pub voluntary: u64,
    pub involuntary: u64,
    pub avg_time_ns: u64,
}

pub enum SwitchReason {
    Yield,         // Voluntary
    Preemption,    // Timer tick
    Blocked,       // I/O wait
    Exit,          // Thread termination
    Interrupt,     // Interrupt handler
    NewThread,     // Higher priority thread spawned
}
```

---

## 9. Thread Trait

```rust
pub trait ThreadOps: Send + Sync {
    fn create(&mut self, config: ThreadConfig) -> Result<ThreadId, ExecutionError>;
    fn destroy(&mut self, id: ThreadId) -> Result<(), ExecutionError>;
    fn suspend(&mut self, id: ThreadId) -> Result<(), ExecutionError>;
    fn resume(&mut self, id: ThreadId) -> Result<(), ExecutionError>;
    fn get_state(&self, id: ThreadId) -> Result<ThreadState, ExecutionError>;
}
```

---

## 10. Error Types

```rust
pub enum ExecutionError {
    ThreadNotFound,
    ProcessNotFound,
    InvalidState,
    AlreadyExists,
    OutOfResources,
    PermissionDenied,
    InvalidArgument,
    Internal,
}
```

---

## 11. Global Access

```rust
pub static SCHEDULER: Mutex<Option<Box<dyn Scheduler>>>;
pub static CONTEXT_SWITCH: ContextSwitch;
pub static THREAD_TABLE: RwLock<BTreeMap<ThreadId, Thread>>;
```

---

**Next:** [[Subsystem — DIS]] · [[Subsystem — Memory]] · [[Module System]]
