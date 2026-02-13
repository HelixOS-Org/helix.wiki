# Subsystem — DIS (Dynamic Intent Scheduling)

> **Crate:** `helix-dis` · **Path:** `subsystems/dis/src/` · **~10,573 lines** · **11 files**

DIS is Helix's next-generation scheduler. Instead of assigning static priorities, **tasks declare their intent** (interactive, batch, real-time, etc.) and the scheduler optimizes globally.

---

## 1. Core Concept

```
Traditional:   task.priority = 5;  task.timeslice = 10ms;
DIS:           task.intent = Interactive { latency: 1ms };
                 → scheduler automatically picks priority, queue, timeslice, CPU
```

---

## 2. Architecture

```
┌────────────────────────────────────────────────────────┐
│                    DIS API Facade                       │
│   create_task · submit · configure · system_stats      │
├────────────────────────────────────────────────────────┤
│              Intent Engine                              │
│   IntentClass · IntentFlags · Intent → EffectivePriority│
├────────────────────────────────────────────────────────┤
│            Policy Engine                                │
│   SchedulingPolicy · PolicyRule · Conditions · Actions  │
├────────────────────────────────────────────────────────┤
│           ML Optimizer                                  │
│   TaskPredictionModel · OptimizationHint · Adaptation   │
├────────────────────────────────────────────────────────┤
│        Core Scheduler                                   │
│   MLFQ · Per-CPU RunQueues · Aging · Priority Inherit   │
├────────────────────────────────────────────────────────┤
│        Execution Engine                                 │
│   Context Switch · IPC · Security Domains               │
└────────────────────────────────────────────────────────┘
```

---

## 3. Task Descriptor

The central scheduling unit, far richer than a traditional TCB:

```rust
pub struct TaskDescriptor {
    pub id: TaskId,
    pub name: &'static str,
    pub state: TaskState,
    pub intent: IntentClass,
    pub stats: TaskStats,
    pub domain: SecurityDomain,
    pub cpu: Option<u32>,
    pub parent: Option<TaskId>,
    pub children: Vec<TaskId>,
    pub runtime: Duration,
    pub wait_time: Duration,
    pub effective_priority: Priority,
    pub deadline: Option<Instant>,
    pub time_slice: Duration,
    pub affinity: CpuAffinity,
    pub flags: TaskFlags,
}

pub enum TaskState {
    Ready, Running, Blocked, Sleeping, Suspended,
    Completed, Killed, Migrating,
}

bitflags! {
    pub struct TaskFlags: u32 {
        const KERNEL       = 1 << 0;
        const IDLE         = 1 << 1;
        const NO_PREEMPT   = 1 << 2;
        const REALTIME     = 1 << 3;
        const PINNED       = 1 << 4;
        const INTERACTIVE  = 1 << 5;
        const BATCH        = 1 << 6;
        const IO_BOUND     = 1 << 7;
        const CPU_BOUND    = 1 << 8;
        const LOW_LATENCY  = 1 << 9;
        const DEBUGGED     = 1 << 10;
        const FROZEN       = 1 << 11;
        const MIGRATING    = 1 << 12;
        const CPU_AFFINITY = 1 << 13;
        const DEADLINE     = 1 << 14;
    }
}
```

### Task Builder

Fluent API for task creation:

```rust
TaskBuilder::new("my-task")
    .with_intent(IntentClass::Interactive)
    .with_priority(Priority::new(50))
    .with_cpu_affinity(CpuAffinity::specific(0))
    .with_flags(TaskFlags::LOW_LATENCY)
    .with_domain(SecurityDomain::User)
    .build()    // → TaskDescriptor
```

---

## 4. Intent Engine

### Intent Classes

```rust
pub enum IntentClass {
    RealTime,       // Hard deadlines (audio, control loops)
    SoftRealTime,   // Soft deadlines (video playback)
    Interactive,    // Low-latency (UI, shell)
    Server,         // Throughput-oriented (web server)
    Batch,          // Background computation
    Background,     // Lowest priority work
    Idle,           // Run only when nothing else to do
    Critical,       // System-critical (cannot be preempted)
}
```

### Intent Descriptor

```rust
pub struct Intent {
    pub class: IntentClass,
    pub flags: IntentFlags,
    pub latency: LatencyRequirement,
    pub cpu_budget: CpuBudget,
    pub memory_budget: MemoryBudget,
    pub io_budget: IoBudget,
}

pub enum LatencyRequirement {
    None,
    BestEffort,
    Target(Duration),
    Maximum(Duration),
    Bounded { target: Duration, max: Duration },
}

pub enum CpuBudget {
    Unlimited,
    Percent(u8),                           // e.g. 50% of one core
    Quota { quota: Duration, period: Duration },  // CBS-style
    Shares(u32),                           // Proportional share
}

pub enum MemoryBudget {
    Unlimited,
    Limit(u64),
    Soft { limit: u64, priority: u8 },
}

pub enum IoBudget {
    Unlimited,
    Bandwidth(u64),
    Iops(u32),
    Combined { bandwidth: u64, iops: u32 },
}
```

Built via `IntentBuilder`:

```rust
IntentBuilder::new(IntentClass::Interactive)
    .with_latency(LatencyRequirement::Target(Duration::from_millis(1)))
    .with_cpu_budget(CpuBudget::Percent(25))
    .with_flags(IntentFlags::PREEMPT_OK | IntentFlags::LOW_LATENCY)
    .build()
```

### Intent Flags

```rust
bitflags! {
    pub struct IntentFlags: u32 {
        // Scheduling
        const PREEMPT_OK     = 1 << 0;
        const NO_MIGRATE     = 1 << 1;
        const COOPERATIVE    = 1 << 2;
        // Affinity
        const NUMA_AWARE     = 1 << 3;
        const CACHE_HOT      = 1 << 4;
        // Preemption
        const LOW_LATENCY    = 1 << 5;
        const HIGH_THROUGHPUT = 1 << 6;
        // Energy
        const POWER_SAVE     = 1 << 7;
        const PERFORMANCE    = 1 << 8;
        // Security
        const ISOLATED       = 1 << 9;
        const AUDITED        = 1 << 10;
        // Deadline
        const FIRM_DEADLINE  = 1 << 11;
        const SOFT_DEADLINE  = 1 << 12;
        // Accounting
        const DETAILED_STATS = 1 << 13;
    }
}
```

---

## 5. Priority System

```rust
pub struct Priority(u8);  // 0 = highest, 255 = lowest

impl Priority {
    pub fn new(value: u8) -> Self;
    pub fn kernel() -> Self;        // 0
    pub fn realtime() -> Self;      // 10
    pub fn interactive() -> Self;   // 30
    pub fn normal() -> Self;        // 50
    pub fn batch() -> Self;         // 70
    pub fn idle() -> Self;          // 90
    pub fn value(&self) -> u8;
    pub fn boost(&self, amount: u8) -> Self;
    pub fn decay(&self, amount: u8) -> Self;
}
```

---

## 6. Core Scheduler

### Multi-Level Feedback Queue (MLFQ)

```rust
pub struct DisScheduler {
    pub config: SchedulerConfig,
    pub per_cpu: Vec<PerCpuState>,
    // ...
}

pub struct SchedulerConfig {
    pub cpu_count: usize,
    pub time_slice: Duration,
    pub tick_interval: Duration,
    pub balance_interval: Duration,
    pub adaptive: bool,
    pub intent_aware: bool,
    pub load_balancing: bool,
}

impl DisScheduler {
    pub fn new(config: SchedulerConfig) -> Self;
    pub fn submit(&mut self, task: TaskDescriptor) -> Result<TaskId, DisError>;
    pub fn remove(&mut self, id: TaskId) -> Result<(), DisError>;
    pub fn pick_next(&mut self, cpu: u32) -> Option<TaskId>;
    pub fn tick(&mut self, cpu: u32);
    pub fn block(&mut self, id: TaskId) -> Result<(), DisError>;
    pub fn unblock(&mut self, id: TaskId) -> Result<(), DisError>;
    pub fn yield_task(&mut self, id: TaskId);
    pub fn set_affinity(&mut self, id: TaskId, affinity: CpuAffinity) -> Result<(), DisError>;
    pub fn stats(&self) -> SystemStats;
}
```

### Per-CPU State

```rust
pub struct PerCpuState {
    pub current: Option<TaskId>,
    pub idle_task: TaskId,
    pub queues: [Mutex<RunQueue>; 6],   // 6 priority levels
    pub load: AtomicU8,
    pub need_resched: AtomicBool,
}

pub struct RunQueue {
    pub queue: VecDeque<TaskId>,
    pub priority_level: QueueLevel,
}

pub enum QueueLevel {
    RealTime, Interactive, Normal, Batch, Background, Idle,
}
```

### Aging & Priority Inheritance

Tasks that wait too long get **aged up** to prevent starvation. Priority inheritance prevents priority inversion when a low-priority task holds a resource needed by a high-priority task.

---

## 7. CPU Context

Full register save/restore for context switches:

```rust
#[repr(C)]
pub struct CpuContext {
    // General purpose (x86_64)
    pub rax: u64, pub rbx: u64, pub rcx: u64, pub rdx: u64,
    pub rsi: u64, pub rdi: u64, pub rbp: u64, pub rsp: u64,
    pub r8: u64,  pub r9: u64,  pub r10: u64, pub r11: u64,
    pub r12: u64, pub r13: u64, pub r14: u64, pub r15: u64,
    // Control
    pub rip: u64, pub rflags: u64,
    pub cs: u64, pub ss: u64,
    // Segments
    pub ds: u64, pub es: u64, pub fs: u64, pub gs: u64,
    pub fs_base: u64, pub gs_base: u64, pub kernel_gs_base: u64,
    // Control registers
    pub cr2: u64, pub cr3: u64,
}

#[repr(C, align(64))]
pub struct FpuState {
    pub data: [u8; 4096],   // XSAVE area
}
```

---

## 8. IPC System

DIS includes an integrated message-passing IPC:

```rust
pub struct IpcMessage {
    pub id: MessageId,
    pub sender: IpcEndpoint,
    pub recipient: IpcEndpoint,
    pub msg_type: MessageType,
    pub payload: MessagePayload,
    pub priority: MessagePriority,
    pub flags: MessageFlags,
    pub expiry: Option<Instant>,
}

pub enum MessageType {
    Data, Request, Response, Notification, Signal, Control, Error,
}

pub enum MessagePriority { Low, Normal, High, Urgent }

pub struct IpcCoordinator { /* ... */ }

impl IpcCoordinator {
    pub fn send(&mut self, msg: IpcMessage) -> Result<(), DisError>;
    pub fn receive(&mut self, endpoint: IpcEndpoint) -> Option<IpcMessage>;
    pub fn broadcast(&mut self, msg: IpcMessage) -> usize;
}
```

---

## 9. Security Domains

```rust
pub struct Domain {
    pub id: DomainId,
    pub name: &'static str,
    pub domain_type: DomainType,
    pub parent: Option<DomainId>,
    pub capabilities: u64,
    pub isolation: IsolationLevel,
    pub limits: ResourceLimits,
    pub tasks: Vec<TaskId>,
    pub children: Vec<DomainId>,
}

pub enum DomainType { Kernel, System, User, Service, Sandbox, Guest, Container }
pub enum IsolationLevel { None, Light, Standard, Strict, Paranoid }
```

Domain presets: `kernel_domain()`, `system_domain()`, `user_domain()`, `sandbox_domain()`, etc.

---

## 10. Policy Engine

Rule-based scheduling policies:

```rust
pub struct PolicyRule {
    pub name: &'static str,
    pub priority: u8,
    pub condition: PolicyCondition,
    pub action: PolicyAction,
    pub enabled: bool,
}

pub enum PolicyCondition {
    SystemCpuLoad(Comparison, u8),
    TaskClass(IntentClass),
    TaskPriority(Comparison, u8),
    TaskRuntime(Comparison, Duration),
    All(Vec<PolicyCondition>),
    Any(Vec<PolicyCondition>),
    Not(Box<PolicyCondition>),
    Custom(u32),
}

pub enum PolicyAction {
    SetPriority(u8),
    AdjustPriority(i8),
    BoostPriority(u8),
    SetTimeSlice(Duration),
    PinToCpu(u32),
    MoveToQueue(QueueLevel),
    Throttle(u8),
}

pub struct PolicyRuleBuilder; // Fluent API for rule construction
```

---

## 11. ML Optimizer

Adaptive optimization using execution history:

```rust
pub struct TaskOptimizer { /* ... */ }

impl TaskOptimizer {
    pub fn optimize(&mut self, task: &TaskDescriptor) -> Vec<OptimizationHint>;
    pub fn record(&mut self, task: &TaskDescriptor);   // Feed execution data
}

pub enum OptimizationHint {
    TimeSlice(Duration),
    Priority(u8),
    Affinity(u32),
    Queue(QueueLevel),
    Energy(EnergyMode),
    Memory(u64),
    Frequency(u32),
}

pub struct TaskPredictionModel { /* ... */ }

impl TaskPredictionModel {
    pub fn predict_behavior(&self, task: &TaskDescriptor) -> BehaviorPattern;
    pub fn predict_runtime(&self, task: &TaskDescriptor) -> Duration;
}

pub enum BehaviorPattern {
    Unknown, CpuBound, IoBound, Mixed, Bursty, Periodic, Interactive, Background,
}
```

---

## 12. Task Statistics

```rust
pub struct TaskStats {
    pub cpu_time: Duration,
    pub user_time: Duration,
    pub kernel_time: Duration,
    pub wait_time: Duration,
    pub schedule_count: u64,
    pub context_switches: u64,
    pub migrations: u64,
    pub deadlines_met: u64,
    pub deadlines_missed: u64,
    pub behavior_pattern: BehaviorPattern,
    // ... 20+ more fields
}
```

---

## 13. Error Types

```rust
pub enum DisError {
    // 24 variants covering:
    // Task management, IPC, Security, Scheduling
    TaskNotFound, TaskAlreadyExists, InvalidState,
    InvalidPriority, InvalidAffinity, InvalidDeadline,
    IpcChannelFull, IpcTimeout, IpcEndpointNotFound,
    SecurityViolation, DomainNotFound, InsufficientCapabilities,
    SchedulerFull, QueueFull, MigrationFailed,
    // ...
}
```

---

**Next:** [[Subsystem — NEXUS]] · [[Subsystem — Execution]] · [[Subsystem — Init]]
