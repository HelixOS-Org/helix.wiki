# NEXUS — Full Audit & Profile Integration Guide

> **Crate:** `helix-nexus` · **Path:** `subsystems/nexus/` · **2,346 Rust files** · **812,081 lines** · **Codename:** SYMBIOSIS (Year 4)

NEXUS (_Next-generation EXecutive Unified System_) is the kernel intelligence subsystem of Helix OS. This page documents **every** module, its API, configuration, and how to integrate NEXUS into kernel profiles.

---

## Table of Contents

1. [Architecture Overview](#1-architecture-overview)
2. [Module Inventory](#2-module-inventory)
3. [Feature Flags](#3-feature-flags)
4. [Core API](#4-core-api)
5. [Cognitive Architecture](#5-cognitive-architecture)
6. [Year 1 — GENESIS](#6-year-1--genesis)
7. [Year 2 — COGNITION](#7-year-2--cognition)
8. [Year 3 — EVOLUTION](#8-year-3--evolution)
9. [Year 4 — SYMBIOSIS](#9-year-4--symbiosis)
10. [Intelligence Modules](#10-intelligence-modules)
11. [Hardware Subsystem Intelligence](#11-hardware-subsystem-intelligence)
12. [Fast Primitives](#12-fast-primitives)
13. [Profile Integration Guide](#13-profile-integration-guide)
14. [Configuration Reference](#14-configuration-reference)
15. [Initialization Patterns](#15-initialization-patterns)
16. [Current Limitations & Notes](#16-current-limitations--notes)

---

## 1. Architecture Overview

```mermaid
graph TD
  subgraph Year4["Year 4 — SYMBIOSIS"]
    BRIDGE["🔌 bridge\nIntelligent Syscall Layer\n118K lines"]
    APPS["📱 apps\nApplication Understanding\n112K lines"]
    COOP["🤝 coop\nCooperation Protocol\n120K lines"]
    HOLISTIC["🌐 holistic\nSystem-Wide Optimization\n124K lines"]
  end

  subgraph Year3["Year 3 — EVOLUTION"]
    CODEGEN["⚙️ codegen"] --> SANDBOX["🔒 sandbox"]
    GENETIC["🧬 genetic"] --> SANDBOX
    SELFMOD["🔧 selfmod"] --> SANDBOX
    QUANTUM["⚛️ quantum"]
    SWARM["🐝 swarm"]
    SYMBOLIC["🔣 symbolic"]
    FORMAL["✅ formal"]
  end

  subgraph Year2["Year 2 — COGNITION"]
    NEURAL["🧠 neural"]
    SEMANTIC["📝 semantic"]
    LEARNING["📚 learning"]
    PLANNING["🗺️ planning"]
    BEHAVIOR["🎭 behavior"]
    LTM["💾 ltm"]
    UNDERSTAND["🔍 understand"]
    REASON["💡 reason"]
  end

  subgraph Year1["Year 1 — GENESIS"]
    subgraph Q1["Q1 — Hardening"]
      TESTING["testing"] 
      FUZZ["fuzz"]
      CHAOS["chaos"]
      PROOF["proof"]
      BENCH["bench"]
    end
    subgraph Q2["Q2 — Prediction"]
      PREDICT["predict"]
      ANOMALY["anomaly"]
      CANARY["canary"]
      FORECAST["forecast"]
      DEGRADE["degrade"]
    end
    subgraph Q3["Q3 — Self-Healing"]
      HEAL["heal"]
      MICROROLLBACK["microrollback"]
      RECONSTRUCT["reconstruct"]
      QUARANTINE["quarantine"]
      SUBSTITUTE["substitute"]
    end
    subgraph Q4["Q4 — Performance"]
      OPTIMIZE["optimize"]
      ACCEL["accel"]
    end
  end

  subgraph Observe["Observability"]
    TRACE["trace"]
    CAUSAL["causal"]
    REPLAY["replay"]
    DEBUG["debug"]
  end

  subgraph CogArch["Cognitive Architecture"]
    SENSE["👁️ sense"] --> DECIDE["⚖️ decide"] --> ACT["⚡ act"] --> REFLECT["🪞 reflect"]
    REFLECT --> SENSE
    BUS["📨 bus"]
  end

  subgraph Intelligence["Intelligence Modules"]
    SCHED_I["scheduler"]
    MEM_I["memory"]
    SEC_I["security"]
    POWER_I["power"]
    IO_I["io"]
    NET_I["network"]
    CACHE_I["cache"]
    SYNC_I["sync"]
    NUMA_I["numa"]
    PROC_I["process"]
    INT_I["interrupt"]
    FS_I["filesystem"]
    DRIVER_I["driver"]
    VIRT_I["virtualization"]
    TIMER_I["timer"]
  end

  ORCHESTRATOR["🎯 orchestrator\nCentral Intelligence"]

  CogArch --> ORCHESTRATOR
  Intelligence --> ORCHESTRATOR
  Year1 --> ORCHESTRATOR
  Observe --> ORCHESTRATOR
```

---

## 2. Module Inventory

### By Size (top 30)

| Module | Lines | Category | Purpose |
|:-------|------:|:---------|:--------|
| `holistic/` | 123,952 | Year 4 | System-wide cross-subsystem optimization |
| `coop/` | 119,843 | Year 4 | Kernel↔Application cooperation protocol |
| `bridge/` | 118,538 | Year 4 | Intelligent syscall interception & batching |
| `apps/` | 112,341 | Year 4 | Application behavior understanding |
| `cognition/` | 31,266 | Year 2 | Code understanding & causal reasoning (sub-crate) |
| `distributed/` | 13,379 | Year 3 | Federated learning across nodes |
| `codegen/` | 13,357 | Year 3 | Runtime code generation ⚠️ |
| `learning/` | 12,227 | Year 2 | RL, online, meta, transfer learning |
| `reason/` | 11,667 | Year 2 | Causal reasoning & root cause analysis |
| `selfmod/` | 11,653 | Year 3 | Runtime kernel self-modification ⚠️ |
| `understand/` | 10,653 | Year 2 | Code comprehension engine |
| `genetic/` | 10,526 | Year 3 | Evolutionary optimization |
| `decide/` | 9,998 | Cognitive | Decision making with policies |
| `act/` | 9,615 | Cognitive | Effect execution with transactions |
| `ltm/` | 8,916 | Year 2 | Long-term memory (episodic, semantic) |
| `reflect/` | 8,779 | Cognitive | Meta-cognition & calibration |
| `symbolic/` | 7,261 | Year 3 | Logic programming & unification |
| `sense/` | 7,203 | Cognitive | Signal collection & normalization |
| `attention/` | 5,187 | Year 2 | Attention mechanisms |
| `behavior/` | 5,015 | Year 2 | Behavior trees & state machines |
| `quantum/` | 5,011 | Year 3 | Quantum-inspired optimization |
| `transformer/` | 4,874 | Year 2 | Transformer architecture |
| `swarm/` | 4,634 | Year 3 | Emergent swarm intelligence |
| `neural/` | 4,632 | Year 2 | Neural network inference |
| `causal/` | 4,192 | Observability | Causal graph construction |
| `metacog/` | 3,816 | Year 3 | Metacognitive controller |
| `fast/` | 3,714 | Core | O(1) hot-path primitives |
| `types/` | 3,593 | Core | Typed identifiers & domain envelopes |
| `semantic/` | 3,288 | Year 2 | Embeddings & similarity |
| `planning/` | 3,124 | Year 2 | Goal-directed planning |

### Full Module Count by Category

| Category | Modules | Total Lines |
|:---------|--------:|------------:|
| Year 4 — Symbiosis | 4 | ~474,674 |
| Year 3 — Evolution | 11 | ~63,527 |
| Year 2 — Cognition | 12 | ~95,218 |
| Year 1 — Genesis | 12 | ~10,938 |
| Cognitive Architecture | 6 | ~47,144 |
| Intelligence | 15 | ~20,630 |
| Hardware Intelligence | 9 | ~12,786 |
| Observability | 4 | ~6,768 |
| Core Infrastructure | 9 | ~11,619 |
| **TOTAL** | **~120** | **~812,081** |

---

## 3. Feature Flags

NEXUS uses a hierarchical feature system in `Cargo.toml`:

```mermaid
graph TD
  FULL["full (default)"] --> Q1["q1_complete"]
  FULL --> Q2["q2_complete"]
  FULL --> Q3["q3_complete"]
  FULL --> Q4["q4_complete"]
  FULL --> OBS["observability"]
  FULL --> Y4["y4_complete"]

  Q1 --> testing & fuzzing & benchmarking & chaos & proof
  Q2 --> prediction & degradation & canary & forecast & anomaly
  Q3 --> healing & microrollback & reconstruct & quarantine & substitute
  Q4 --> optimization & accel_x86 & accel_arm & accel_riscv
  OBS --> trace & causal & replay & debug
  Y4 --> bridge & apps & coop & holistic

  MINIMAL["minimal"] --> prediction & healing & trace
  LITE["experimental-lite"] --> prediction & anomaly & canary & healing & microrollback & trace
```

### Available Presets

| Feature Flag | Modules Enabled | Use Case |
|:-------------|:----------------|:---------|
| `full` (default) | Everything — all 4 years + observability | Full development/desktop profile |
| `minimal` | `prediction` + `healing` + `trace` | Embedded systems, minimal RAM |
| `experimental-lite` | `prediction` + `anomaly` + `canary` + `healing` + `microrollback` + `trace` | Light profiles needing basic AI |
| `q1_complete` | Testing, fuzzing, benchmarking, chaos, proof | CI/CD and testing profiles |
| `q2_complete` | Prediction, degradation, canary, forecast, anomaly | Predictive-only profiles |
| `q3_complete` | Healing, microrollback, reconstruct, quarantine, substitute | Self-healing-only profiles |
| `q4_complete` | Optimization, arch-specific accelerators | Performance profiles |
| `observability` | Trace, causal, replay, debug | Debug/diagnostic profiles |
| `y4_complete` | Bridge, apps, coop, holistic | Application-cooperative profiles |
| `nightly` | Enables `const_trait_impl` | Nightly Rust only |

### Per-Architecture Accelerators

| Feature | Target |
|:--------|:-------|
| `accel_x86` | x86_64 SIMD (SSE, AVX) |
| `accel_arm` | AArch64 NEON |
| `accel_riscv` | RISC-V vector extensions |

---

## 4. Core API

### Nexus Lifecycle

```rust
use helix_nexus::core::{CoreNexusConfig, Nexus};

// 1. Create instance
let config = CoreNexusConfig::default();
let mut nexus = Nexus::new(boot_id, config);

// 2. Initialize — transitions: Uninitialized → Ready
nexus.init()?;

// 3. Start — transitions: Ready → Running
nexus.start()?;

// 4. Cognitive loop — call on every timer tick
nexus.tick()?;

// 5. Lifecycle management
nexus.pause()?;    // Running → Paused
nexus.resume()?;   // Paused → Running
nexus.shutdown()?; // Running → Stopped
```

### State Machine

```mermaid
stateDiagram-v2
  [*] --> Uninitialized
  Uninitialized --> Ready : init()
  Ready --> Running : start()
  Running --> Paused : pause()
  Paused --> Running : resume()
  Running --> Stopped : shutdown()
  Paused --> Stopped : shutdown()
  Running --> Error : fault
  Paused --> Error : fault
  Error --> Stopped : shutdown()
```

### Global Singleton (optional)

```rust
use helix_nexus::core::Nexus;

// Set global instance (once, at boot)
Nexus::set_global(nexus);

// Access from anywhere
if let Some(n) = Nexus::global() {
    n.tick()?;
}
```

### Key Core Types

| Type | Location | Purpose |
|:-----|:---------|:--------|
| `Nexus` | `core/nexus.rs` | Main cognitive kernel struct |
| `CoreNexusConfig` | `core/config.rs` | Runtime domain enable/disable flags |
| `NexusConfig` | `config/` | User-facing config (budgets, levels) |
| `NexusLevel` | `core/level.rs` | Intelligence level enum (6 tiers) |
| `NexusState` | `core/state.rs` | Lifecycle state machine |
| `CognitiveIdentity` | `core/identity.rs` | Boot ID, instance clock |
| `CognitiveComponent` | `core/traits.rs` | Trait for all cognitive components |
| `DomainStatus` | `core/status.rs` | Per-domain health tracking (7 domains) |

### Intelligence Levels

```mermaid
graph LR
  D["Disabled\n(no AI)"] --> M["Monitoring\n(observe only)"]
  M --> P["Prediction\n(forecast failures)"]
  P --> AD["Advisory\n(suggest actions)"]
  AD --> AU["Autonomous\n(self-act)"]
  AU --> EV["Evolution\n(self-modify)"]
```

---

## 5. Cognitive Architecture

NEXUS implements a 7-domain cognitive pipeline:

```mermaid
flowchart LR
  S["👁️ SENSE\nPerceive kernel signals\n7.2K lines"] --> U["🔍 UNDERSTAND\nCode comprehension\n10.7K lines"]
  U --> R["💡 REASON\nCausal analysis\n11.7K lines"]
  R --> D["⚖️ DECIDE\nPolicy evaluation\n10K lines"]
  D --> A["⚡ ACT\nEffect execution\n9.6K lines"]
  A --> MEM["💾 MEMORY\nLong-term storage\n8.9K lines"]
  MEM --> REF["🪞 REFLECT\nMeta-cognition\n8.8K lines"]
  REF --> S

  BUS["📨 Message Bus\n2.1K lines"]
  BUS -.-> S & U & R & D & A & MEM & REF
```

### Domain Details

#### SENSE — Perception Layer

```rust
use helix_nexus::sense::{SenseEngine, SenseConfig, CpuProbe, MemoryProbe};

let mut engine = SenseEngine::new(SenseConfig::default());

// Register probes
engine.register_probe(Box::new(CpuProbe::new()));
engine.register_probe(Box::new(MemoryProbe::new()));

// Collect signals
let signals = engine.collect();  // → Vec<Signal>
```

**Components:**
- **Probes** — CPU, Memory, I/O, Scheduler, Network (implement `Probe` trait)
- **Collector** — Ring buffer with priority queuing and overflow handling
- **Normalizer** — Raw events → normalized `Signal` objects

#### DECIDE — Decision Making

```rust
use helix_nexus::decide::{DecisionEngine, DecisionConfig, Policy};

let engine = DecisionEngine::new(DecisionConfig::default());
// Config presets: default(), conservative(), aggressive(), performance()

// Policies govern decisions
let policy = Policy::builder()
    .name("memory_pressure")
    .priority(90)
    .condition(/* ... */)
    .build();
```

**Pipeline:** Option generation → Policy evaluation → Ranking → Conflict resolution → Intent production

#### ACT — Execution Layer

```rust
use helix_nexus::act::{ActEngine, Effect};

let engine = ActEngine::new(ActConfig::default());

// ACT is the ONLY domain that modifies kernel state
// All actions go through: PreValidator → RateLimiter → Transaction → Effectors → Audit
```

**Effectors:** SchedulerEffector, MemoryEffector, PowerEffector, SecurityEffector

**Safety:** Transaction semantics with commit/rollback, oscillation prevention, full audit trail

#### REFLECT — Meta-Cognition

```rust
use helix_nexus::reflect::{ReflectEngine, ReflectConfig};

let engine = ReflectEngine::new(ReflectConfig::default());

// Monitors all domains, calibrates predictions, diagnoses failures, evolves strategies
```

**Components:** Introspector, Calibrator, Diagnostician, Evolver

### Message Bus

```rust
use helix_nexus::bus::{MessageBus, DomainId, Message, MessagePayload};

let bus = MessageBus::new();

// Enforced unidirectional flow:
// Sense → Understand → Reason → Decide → Act
// Memory and Reflect receive from multiple domains
bus.send(DomainId::Sense, Message::new(/* ... */))?;
```

---

## 6. Year 1 — GENESIS

### Q1 — Hardening & Testing

| Module | Lines | Public API |
|:-------|------:|:-----------|
| `testing` | 622 | `TestRunner`, `TestSuite`, `TestCase`, `TestResult` |
| `fuzz` | 823 | `Fuzzer`, `FuzzInput`, `MutationStrategy` |
| `bench` | 630 | `Benchmark`, `BenchmarkResult`, `BenchmarkSuite` |
| `chaos` | 887 | `ChaosEngine`, `FaultConfig` |
| `proof` | 1,015 | `Verifier`, `Property`, `PropertyType`, `VerificationResult` |

### Q2 — Predictive Intelligence

#### Crash Prediction (30-second lookahead)

```rust
use helix_nexus::predict::PredictionEngine;

let mut engine = PredictionEngine::default();

// 13 features tracked: alloc_rate, page_faults, memory_pressure,
// cpu_load, io_latency, irq_rate, etc.
engine.update_feature(2, 0.95);  // memory_pressure = 95%
engine.update_feature(0, 0.88);  // alloc_rate = 88%

let predictions = engine.predict();
// → Vec<CrashPrediction> with confidence, time_to_failure_ms, category
```

**Algorithm:** Sliding-window feature extraction → Decision tree evaluation → Multi-signal fusion

#### Anomaly Detection

```rust
use helix_nexus::anomaly::AnomalyDetector;

let mut detector = AnomalyDetector::default();
detector.register_metric("cpu_usage");

// Build baseline with normal data
for val in &[50.0, 52.0, 48.0, 51.0] {
    detector.record("cpu_usage", *val, None);
}

// Detect anomaly on spike
if let Some(anomaly) = detector.record("cpu_usage", 350.0, None) {
    // anomaly.severity, anomaly.anomaly_type, anomaly.baseline_stats
}
```

**Methods:** Z-score, IQR-based outlier, trend detection, pattern matching

#### Resource Forecasting

```rust
use helix_nexus::forecast::Forecaster;

let mut forecaster = Forecaster::new();

// Feed time series
for i in 0..20 {
    forecaster.record("memory", 10.0 + (i as f64) * 1.5);
}

let result = forecaster.forecast("memory", 5)?;
// result.trend, result.values, result.time_to_exhaustion
```

#### Canary Invariants

```rust
use helix_nexus::canary::{Canary, CanaryMonitor};

// Atomic canary for corruption detection
let canary = Canary::new(0xDEADBEEF);
assert!(canary.verify());  // Uses AtomicU64

// Closure-based invariant monitoring
let mut monitor = CanaryMonitor::new();
monitor.add_invariant("heap_valid", || { /* check */ true });
monitor.check_all();
```

### Q3 — Self-Healing

#### Healing Engine

```rust
use helix_nexus::heal::{HealingEngine, HealingStrategy};

let engine = HealingEngine::new();

// Heal a component with automatic strategy escalation
engine.heal("scheduler", HealingStrategy::SoftReset)?;
// Escalation ladder: SoftReset → HardReset → Quarantine
```

#### Micro-Rollback

```rust
use helix_nexus::microrollback::{MicroRollbackEngine, RollbackPolicy};

let mut mrb = MicroRollbackEngine::new(RollbackPolicy::default());

// Create rollback point
let point_id = mrb.create_point("scheduler", checkpoint_id, hash);

// Rollback to latest or specific point
mrb.rollback("scheduler", None)?;         // latest
mrb.rollback("scheduler", Some(point_id))?; // specific
```

#### Quarantine System

```rust
use helix_nexus::quarantine::{QuarantineSystem, QuarantineLevel};

let mut qs = QuarantineSystem::new();

// 5-level escalation ladder
qs.quarantine("faulty_driver", QuarantineLevel::Monitored);
// Levels: Monitored → Degraded → Restricted → Suspended → Isolated
```

### Q4 — Multi-Architecture Performance

```rust
use helix_nexus::optimize::{Optimizer, Architecture, OptimizationLevel};
use helix_nexus::accel::{AcceleratorRegistry, VectorOps, CryptoAccel};

let optimizer = Optimizer::new(Architecture::X86_64, OptimizationLevel::Aggressive);
```

---

## 7. Year 2 — COGNITION

| Module | Lines | Public API |
|:-------|------:|:-----------|
| `neural/` | 4,632 | `InferenceEngine::kernel_engine()`, tensor ops, layers |
| `semantic/` | 3,288 | `EmbeddingSpace::new(name, dim)`, similarity, concepts |
| `learning/` | 12,227 | `OnlineLearner`, `KernelRLAgent`, meta/transfer learning |
| `planning/` | 3,124 | Hierarchical, temporal, reactive planning |
| `behavior/` | 5,015 | Behavior trees, state machines, utility AI |
| `ltm/` | 8,916 | Episodic, semantic, procedural long-term memory |
| `understand/` | 10,653 | Code comprehension engine |
| `reason/` | 11,667 | Root cause analysis & explanation |
| `attention/` | 5,187 | Attention mechanisms |
| `transformer/` | 4,874 | Transformer architecture for kernel data |
| `metacog/` | 3,816 | `StrategySelector`, self-awareness |

### Usage Examples

```rust
// Neural inference
use helix_nexus::neural::inference::InferenceEngine;
let engine = InferenceEngine::kernel_engine();

// Semantic embeddings
use helix_nexus::semantic::embeddings::EmbeddingSpace;
let space = EmbeddingSpace::new("kernel_state", 64);

// Online learning
use helix_nexus::learning::online::{OnlineLearner, OnlineLearnerConfig};
let learner = OnlineLearner::new(OnlineLearnerConfig::default());

// Reinforcement learning
use helix_nexus::learning::reinforcement::KernelRLAgent;
let agent = KernelRLAgent::new();

// Symbolic reasoning
use helix_nexus::symbolic::KnowledgeBase;
let kb = KnowledgeBase::new();
```

---

## 8. Year 3 — EVOLUTION

> ⚠️ **WARNING:** Year 3 modules can modify the kernel at runtime. Use the `sandbox` module for safe access.

| Module | Lines | Risk Level | Purpose |
|:-------|------:|:-----------|:--------|
| `codegen/` | 13,357 | 🔴 HIGH | Runtime code synthesis |
| `selfmod/` | 11,653 | 🔴 HIGH | Running kernel modification |
| `genetic/` | 10,526 | 🟡 MEDIUM | Evolutionary optimization |
| `sandbox/` | 440 | ✅ SAFE | Safety wrapper for above |
| `quantum/` | 5,011 | ✅ SAFE | Quantum-inspired algorithms (QAOA, annealing) |
| `swarm/` | 4,634 | ✅ SAFE | ACO, PSO, flocking |
| `symbolic/` | 7,261 | ✅ SAFE | Logic programming |
| `formal/` | 1,549 | ✅ SAFE | SAT/SMT verification |
| `nas/` | 1,159 | ✅ SAFE | Neural architecture search |
| `morpho/` | 1,250 | ✅ SAFE | Self-organizing structures |
| `zeroshot/` | 1,231 | ✅ SAFE | Novel situation handling |

### Sandboxed Usage

```rust
// SAFE — use sandbox wrapper
use helix_nexus::sandbox;  // Safety controls applied

// UNSAFE — direct access (production: avoid)
use helix_nexus::codegen;  // ⚠️ Can generate arbitrary code
use helix_nexus::selfmod;  // ⚠️ Can modify running kernel
use helix_nexus::genetic;  // ⚠️ Can evolve system parameters
```

```rust
// Genetic algorithms
use helix_nexus::genetic::{GeneticEngine, EvolutionConfig};
let engine = GeneticEngine::new(EvolutionConfig::default());

// Quantum-inspired optimization
use helix_nexus::quantum::types::Complex;
let c = Complex::new(1.0, 0.0);

// Swarm intelligence
use helix_nexus::swarm::stigmergy::MultiChannelStigmergy;
let stigmergy = MultiChannelStigmergy::new(16, 16);

// Formal verification
use helix_nexus::formal::KernelVerifier;
let verifier = KernelVerifier::new();
```

---

## 9. Year 4 — SYMBIOSIS

The four SYMBIOSIS modules form the kernel↔application cooperation layer:

```mermaid
flowchart TD
  APP["🖥️ User Application"] <-->|"hints & advisories"| HINTBUS["📨 HintBus\n(coop)"]
  APP -->|"syscalls"| INTERCEPT["🔌 SyscallInterceptor\n(bridge)"]
  INTERCEPT --> PREDICT_SC["🔮 SyscallPredictor\n(bridge)"]
  PREDICT_SC --> BATCH["📦 BatchOptimizer\n(bridge)"]
  BATCH --> KERNEL["🔧 Kernel"]

  APP -->|"behavior"| PROFILER["📊 AppProfiler\n(apps)"]
  PROFILER --> CLASSIFIER["🏷️ WorkloadClassifier\n(apps)"]
  CLASSIFIER --> ADAPT["⚡ AdaptationEngine\n(apps)"]
  ADAPT --> KERNEL

  HINTBUS <-->|"negotiation"| NEGOTIATE["🤝 NegotiationEngine\n(coop)"]
  NEGOTIATE --> CONTRACT["📋 Contract\n(coop)"]
  CONTRACT --> KERNEL

  KERNEL --> BALANCER["⚖️ ResourceBalancer\n(holistic)"]
  BALANCER --> POLICY["📜 PolicyEngine\n(holistic)"]
  POLICY --> ORCH_H["🎯 HolisticOrchestrator\n(holistic)"]
```

### 9.1 Bridge — Intelligent Syscall Layer (118K lines)

```rust
use helix_nexus::bridge::{SyscallInterceptor, SyscallPredictor, BatchOptimizer, AsyncIoEngine};

// Intercept and analyze syscalls
let interceptor = SyscallInterceptor::new(128);  // window size

// Predict next syscall via n-gram analysis
let predictor = SyscallPredictor::new(256, 3);   // capacity, n-gram order
predictor.observe(SyscallType::Read);
let next = predictor.predict_next();  // → Option<SyscallPrediction>

// Batch small syscalls for efficiency
let optimizer = BatchOptimizer::new();

// Async I/O engine
let aio = AsyncIoEngine::new(64);  // queue depth
```

### 9.2 Apps — Application Understanding (112K lines)

```rust
use helix_nexus::apps::{AppProfiler, WorkloadPredictor, AdaptationEngine};

// Profile application behavior
let profiler = AppProfiler::new();
let profile = profiler.build_profile();
// → ProcessProfile { cpu_usage_avg, io_ratio, memory_ratio, syscall_rate, ... }

// Classify workload type
// → WorkloadCategory: CpuBound, IoBound, Interactive, BatchProcessing, ...

// Predict resource needs
let predictor = WorkloadPredictor::new(64);  // history size
let future_cpu = predictor.predict_cpu(5);   // horizon = 5 ticks
```

### 9.3 Coop — Cooperation Protocol (120K lines)

```rust
use helix_nexus::coop::{HintBus, NegotiationEngine, Contract};
use helix_nexus::coop::hints::{AppHint, AppHintType, KernelAdvisory};

// Bidirectional hint bus
let bus = HintBus::new();
bus.submit_hint(AppHint::new(AppHintType::LatencySensitive));
let advisories = bus.drain_advisories();  // → Vec<KernelAdvisory>

// Resource negotiation → contract
use helix_nexus::coop::negotiate::SystemCapacity;
let engine = NegotiationEngine::new(SystemCapacity {
    total_cpu_cores: 4,
    available_cpu: 3.5,
    total_memory: 256 * 1024 * 1024,
    available_memory: 200 * 1024 * 1024,
    total_io_bandwidth: 1_000_000,
    available_io_bandwidth: 800_000,
});

// Contract lifecycle: Proposed → Accepted → Active → Completed/Violated
```

### 9.4 Holistic — System-Wide Optimization (124K lines)

```rust
use helix_nexus::holistic::{ResourceBalancer, PolicyEngine, PolicyRule, Orchestrator, SystemPredictor};

// Cross-subsystem resource balancing
let balancer = ResourceBalancer::new(4, 256 * 1024 * 1024);  // 4 CPU, 256MB

// Policy engine with condition→action rules
let rule = PolicyRule::new(
    PolicyCondition::MemoryPressure(0.9),
    PolicyAction::ReduceCache,
);

// System-wide prediction
let predictor = SystemPredictor::new();

// Unified orchestrator
let orchestrator = Orchestrator::new();
```

---

## 10. Intelligence Modules

Per-subsystem intelligence analyzers:

| Module | Lines | Constructor | Key Methods |
|:-------|------:|:------------|:------------|
| `scheduler/` | 1,329 | `SchedulerIntelligence::new(cores)` | `classify_task()`, `LoadPredictor`, `PriorityLearner`, `AffinityPredictor` |
| `memory/` | — | (types pending) | `AllocationIntelligence`, `HotPageTracker`, `PatternDetector` |
| `security/` | 1,409 | `IntrusionDetectionSystem::new()` | `SyscallMonitor`, `MemorySecurityMonitor`, `BehavioralProfile` |
| `power/` | 1,436 | `PowerIntelligence::new()` | `CStateSelector`, `PStateGovernor`, `EnergyProfiler` |
| `io/` | 1,348 | `IoIntelligence::new()` | `IoScheduler`, `PrefetchEngine`, `LatencyPredictor` |
| `network/` | 1,409 | `NetworkIntelligence::new()` | `TrafficAnalyzer`, `ConnectionPredictor`, `QosEngine` |
| `cache/` | 1,432 | `CacheIntelligence::new()` | `EvictionOptimizer`, `CacheWarmer`, `MultiLevelCache` |
| `sync/` | 1,547 | `SyncIntelligence::new()` | `ContentionAnalyzer`, `DeadlockDetector`, `SpinlockAnalyzer` |
| `numa/` | 1,476 | `NumaIntelligence::new(nodes)` | `PlacementOptimizer`, `BandwidthMonitor`, `MigrationCostAnalyzer` |
| `process/` | 1,317 | (types pending) | `ProcessBehaviorAnalyzer`, `PriorityOptimizer`, `LifecycleManager` |
| `interrupt/` | 1,287 | `InterruptIntelligence::new()` | `AffinityOptimizer`, `StormDetector`, `CoalescingOptimizer` |
| `filesystem/` | 1,422 | `FilesystemIntelligence::new()` | `FileAccessTracker`, `FragmentationAnalyzer`, `FsWorkloadClassifier` |
| `driver/` | 1,401 | `DriverIntelligence::new()` | `DriverHealthMonitor`, `DriverFaultPredictor`, `CompatibilityAnalyzer` |
| `virtualization/` | 1,700 | `VirtualizationIntelligence::new()` | `ContainerIntelligence`, `VmIntelligence`, `IsolationAnalyzer` |
| `timer/` | 1,483 | (types pending) | `TimerCoalescer`, `JitterAnalyzer`, `DeadlinePredictor` |

### Usage Pattern

```rust
use helix_nexus::scheduler::{SchedulerIntelligence, TaskFeatures, WorkloadType};

let mut sched = SchedulerIntelligence::new(4);  // 4 cores

let features = TaskFeatures {
    avg_cpu_usage: 0.92,
    io_ops_per_sec: 5.0,
    voluntary_switches: 2.0,
    ..TaskFeatures::default()
};

let wtype = sched.classify_task(&features);
// → WorkloadType::CpuBound | IoBound | Interactive | Mixed
```

---

## 11. Hardware Subsystem Intelligence

| Module | Lines | Constructor | Scope |
|:-------|------:|:------------|:------|
| `iommu/` | 1,464 | `IommuIntelligence::new()` | IOMMU/DMA remapping, fault tracking |
| `pci/` | 1,396 | `PciIntelligence::new()` | PCI bus enumeration, PCIe link analysis |
| `usb/` | 1,470 | `UsbIntelligence::new()` | USB device detection, transfer analysis |
| `block/` | 1,389 | `BlockIntelligence::new()` | Block I/O scheduling, workload analysis |
| `net/` | 1,374 | (types pending) | Network interface management |
| `thermal/` | 1,350 | `ThermalIntelligence::new()` | Thermal zones, cooling device control |
| `perf/` | 1,375 | (types pending) | PMU counters, hardware events |
| `ftrace/` | 1,409 | `FtraceIntelligence::new()` | Function tracing, latency analysis |
| `firmware/` | 1,378 | — | Firmware intelligence |

---

## 12. Fast Primitives

Zero-heap, O(1) data structures for nanosecond hot paths:

| Type | Purpose | Key Properties |
|:-----|:--------|:---------------|
| `RingBuffer<T, N>` | Fixed-capacity circular buffer | Stack-allocated, O(1) push/pop |
| `FastEma` | Exponential moving average | Cache-line aligned, `#[inline(always)]` |
| `FlatMap<V, N>` | Array-backed map (small key range) | O(1) lookup, stack-only |
| `FastHasher` | FNV-1a hasher | Stack-allocated, no alloc |
| `ArrayMap<V, N>` | Fixed-size usize-indexed array | O(1) access |
| `LinearMap<K, V, N>` | Linear-scan small map (<128 entries) | Cache-friendly |
| `InlineStr<N>` | Stack-allocated string (default 64 bytes) | No heap, Copy |
| `SlabPool<T, N>` | Fixed-size slab allocator | O(1) alloc/free |
| `BitSet<N>` | Compact boolean array | Hardware popcnt/ctz |

```rust
use helix_nexus::fast::{RingBuffer, FastEma, FlatMap, InlineStr};

let mut ring: RingBuffer<u64, 256> = RingBuffer::new();
ring.push(42);

let mut ema = FastEma::new(0.1);  // alpha = 0.1
ema.update(100.0);

let mut map: FlatMap<&str, 64> = FlatMap::new();
map.insert(0, "hello");

let s = InlineStr::<64>::from("kernel_metric");
```

---

## 13. Profile Integration Guide

### How Profiles Use NEXUS

Currently, only the `minimal` profile integrates NEXUS. Here's how to add NEXUS to any kernel profile:

### Step 1: Add Dependency

In your profile's `Cargo.toml`:

```toml
[dependencies]
# Full NEXUS (all modules — 812K lines)
helix-nexus = { path = "../../subsystems/nexus" }

# Or with specific features only:
helix-nexus = { path = "../../subsystems/nexus", default-features = false, features = ["minimal"] }
```

### Step 2: Choose Feature Set

```mermaid
flowchart TD
  Q{"What does your\nprofile need?"} -->|"Just crash prediction\n& basic healing"| MINIMAL["features = ['minimal']\n~2,600 lines\npredict + heal + trace"]
  Q -->|"Prediction + anomaly\n+ canary + rollback"| LITE["features = ['experimental-lite']\n~4,600 lines\nLightweight AI subset"]
  Q -->|"Full Year 1\nall hardening + healing"| Y1["features = ['q1_complete',\n'q2_complete', 'q3_complete',\n'q4_complete', 'observability']\n~11K lines"]
  Q -->|"Everything including\ncognition & evolution"| FULL["features = ['full']\n~812K lines\nAll 4 years"]
  Q -->|"Custom selection"| CUSTOM["Pick individual features:\nprediction, healing, trace,\nanomaly, canary, etc."]
```

### Feature Set Comparison

| Feature Set | Modules | Lines | RAM Overhead | Use Case |
|:------------|:--------|------:|:-------------|:---------|
| `minimal` | 3 | ~2,600 | ~512KB | Embedded, IoT, real-time |
| `experimental-lite` | 6 | ~4,600 | ~1MB | Light embedded with AI |
| `q1_complete` | 5 | ~3,977 | ~1MB | CI/testing profiles |
| `q2_complete` | 5 | ~3,905 | ~1MB | Monitoring/alerting |
| `q3_complete` | 5 | ~3,537 | ~1MB | High-availability |
| `observability` | 4 | ~6,768 | ~2MB | Debug/diagnostic |
| `full` | ~120 | ~812K | ~16MB+ | Desktop/server development |

### Step 3: Initialize NEXUS in Your Profile

#### Minimal Initialization

```rust
use helix_nexus::core::{CoreNexusConfig, Nexus};
use helix_nexus::config::NexusConfig;

pub fn init_nexus() {
    // Use minimal config for embedded
    let config = NexusConfig::minimal();
    // memory_budget = 4MB, cpu_budget = 1%, level = Prediction

    let core_config = CoreNexusConfig::default();
    let mut nexus = Nexus::new(1, core_config);
    nexus.init().expect("NEXUS init failed");
    nexus.start().expect("NEXUS start failed");

    // Store globally
    Nexus::set_global(nexus);
}

// Call on every timer tick
pub fn nexus_tick() {
    if let Some(mut nexus) = Nexus::global() {
        let _ = nexus.tick();
    }
}
```

#### Full Initialization with All Subsystems

```rust
pub fn init_nexus_full() {
    use helix_nexus::core::{CoreNexusConfig, Nexus};

    // 1. Core lifecycle
    let config = CoreNexusConfig::default();
    let mut nexus = Nexus::new(1, config);
    nexus.init().unwrap();
    nexus.start().unwrap();
    Nexus::set_global(nexus);

    // 2. Prediction engine
    use helix_nexus::predict::PredictionEngine;
    let _prediction = PredictionEngine::default();

    // 3. Anomaly detection
    use helix_nexus::anomaly::AnomalyDetector;
    let mut detector = AnomalyDetector::default();
    detector.register_metric("cpu_usage");
    detector.register_metric("mem_pressure");

    // 4. Self-healing
    use helix_nexus::heal::HealingEngine;
    let _healing = HealingEngine::new();

    // 5. Scheduler intelligence
    use helix_nexus::scheduler::SchedulerIntelligence;
    let _sched = SchedulerIntelligence::new(4);  // num_cores

    // 6. Telemetry
    use helix_nexus::telemetry::TelemetryRegistry;
    let mut telemetry = TelemetryRegistry::new();
    telemetry.register_series("cpu_usage", 256);
    telemetry.register_series("mem_pressure", 256);

    // 7. Orchestrator
    use helix_nexus::orchestrator::OrchestratorManager;
    let _orchestrator = OrchestratorManager::new();
}
```

### Step 4: Wire into Boot Sequence

In your profile's `main.rs` or `boot.rs`:

```rust
// After memory, interrupts, and scheduler are initialized:
mod nexus_init;

fn kernel_main() {
    // ... early init: GDT, IDT, heap, interrupts, scheduler ...

    // Initialize NEXUS
    nexus_init::init_nexus();

    // Main kernel loop
    loop {
        nexus_init::nexus_tick();
        // ... handle interrupts, schedule tasks ...
    }
}
```

### Step 5: Profile Configuration (helix.toml)

Add a `[nexus]` section to your profile's `helix.toml`:

```toml
[nexus]
# Intelligence level: disabled, monitoring, prediction, advisory, autonomous, evolution
level = "prediction"

# Memory budget for NEXUS subsystem
memory_budget_mb = 4

# CPU budget (percentage of total CPU time)
cpu_budget_percent = 1

# Enabled subsystems
prediction = true
healing = true
telemetry = true
scheduler_intelligence = true
anomaly_detection = true

# Disabled subsystems (save resources)
cognition = false
evolution = false
symbiosis = false
```

> **Note:** The `helix.toml` is currently declarative metadata. It is not read by the build system. Feature selection is done via `Cargo.toml` features.

---

## 14. Configuration Reference

### NexusConfig (User-Facing)

```rust
use helix_nexus::config::NexusConfig;

let config = NexusConfig {
    level: NexusLevel::Prediction,
    memory_budget: 4 * 1024 * 1024,      // 4MB
    cpu_budget_percent: 1,                 // 1% of CPU
    max_decision_cycles: 100_000,          // cycles per decision
    event_queue_size: 10_000,              // event buffer
    decision_history_size: 1_000,          // decision audit trail
    // ... plus sub-configs for prediction, healing, tracing, chaos, performance
};

// Presets:
let _ = NexusConfig::default();   // 16MB, Prediction level
let _ = NexusConfig::minimal();   // 4MB, Prediction level, smaller queues
let _ = NexusConfig::full();      // 64MB, Autonomous level, large queues

// Validation:
config.validate()?;
// Checks: memory ≥ 1MB, CPU ≤ 10%, decision time ≥ 1K cycles, queue ≥ 100
```

### CoreNexusConfig (Runtime)

```rust
use helix_nexus::core::CoreNexusConfig;

let config = CoreNexusConfig::default();
// Controls which cognitive domains are enabled:
// sense, understand, reason, decide, act, memory, reflect
```

### Orchestrator Configuration

```rust
use helix_nexus::orchestrator::OrchestratorManager;

let mut mgr = OrchestratorManager::new();

// Registers 12 standard subsystems by default:
// Memory, Scheduler, Filesystem, Network, Block, Power,
// Thermal, Security, Virtualization, Drivers, IPC, Interrupts

// Each subsystem tracks: health level, CPU usage, memory usage,
// request rate, error rate, latency stats
```

---

## 15. Initialization Patterns

### Pattern A: Embedded/Minimal Profile

```rust
// Cargo.toml:
// helix-nexus = { ..., default-features = false, features = ["minimal"] }

use helix_nexus::core::{CoreNexusConfig, Nexus};
use helix_nexus::predict::PredictionEngine;
use helix_nexus::heal::HealingEngine;
use helix_nexus::trace::Tracer;

pub fn init() {
    let mut nexus = Nexus::new(1, CoreNexusConfig::default());
    nexus.init().unwrap();
    nexus.start().unwrap();

    let _predict = PredictionEngine::default();
    let _heal = HealingEngine::new();
    let _trace = Tracer::new(Default::default());
}
```

### Pattern B: Server Profile

```rust
// Cargo.toml:
// helix-nexus = { ..., features = ["q2_complete", "q3_complete", "observability"] }

use helix_nexus::core::{CoreNexusConfig, Nexus};
use helix_nexus::predict::PredictionEngine;
use helix_nexus::anomaly::AnomalyDetector;
use helix_nexus::forecast::Forecaster;
use helix_nexus::heal::HealingEngine;
use helix_nexus::microrollback::{MicroRollbackEngine, RollbackPolicy};
use helix_nexus::quarantine::QuarantineSystem;
use helix_nexus::telemetry::TelemetryRegistry;

pub fn init() {
    let mut nexus = Nexus::new(1, CoreNexusConfig::default());
    nexus.init().unwrap();
    nexus.start().unwrap();

    // Prediction stack
    let _predict = PredictionEngine::default();
    let mut detector = AnomalyDetector::default();
    detector.register_metric("cpu_usage");
    detector.register_metric("mem_pressure");
    detector.register_metric("io_latency");
    let _forecast = Forecaster::new();

    // Self-healing stack
    let _heal = HealingEngine::new();
    let _mrb = MicroRollbackEngine::new(RollbackPolicy::default());
    let _quarantine = QuarantineSystem::new();

    // Telemetry
    let mut telemetry = TelemetryRegistry::new();
    telemetry.register_series("cpu_usage", 1024);
    telemetry.register_series("mem_pressure", 1024);
    telemetry.register_histogram("request_latency");
}
```

### Pattern C: Desktop/Full Profile

```rust
// Cargo.toml:
// helix-nexus = { ..., features = ["full"] }

// All modules available — see the minimal profile's nexus.rs (732 lines)
// for a complete example initializing all 20 subsystem demos
```

---

## 16. Current Limitations & Notes

### Audit Findings

| Finding | Severity | Detail |
|:--------|:---------|:-------|
| `decide/mod.rs` is empty | 🔴 Critical | The DECIDE cognitive domain has 18 sub-files (9,998 lines) but `mod.rs` re-exports nothing. The domain is unreachable from outside the module. |
| Duplicate `NexusState` enums | 🟡 Medium | `core/state.rs` and `core/nexus.rs` define different `NexusState` enums with non-overlapping variants. |
| Duplicate `NexusConfig` types | 🟡 Medium | `config/NexusConfig` (user-facing budgets) vs `core/CoreNexusConfig` (runtime domain flags) — no conversion between them. |
| Duplicate `SubsystemId` types | 🟡 Medium | `types/SubsystemId` (u64, 10 IDs) vs `orchestrator/SubsystemId` (u32, 12 IDs) — overlapping concepts, different ID spaces. |
| Feature flags are no-ops | 🟡 Medium | Features like `nexus-full` in the profile's Cargo.toml are defined but never checked with `#[cfg(feature = ...)]`. All NEXUS code compiles unconditionally. |
| `helix.toml` not wired | 🟢 Low | The profile config TOML is declarative metadata, not read by the build system. |
| TODO markers in core | 🟢 Low | `Nexus::tick()` has TODO for domain message routing. Domain integration is scaffolded but not fully wired. |
| Only 1 active profile | 🟢 Info | Only `minimal` is a buildable crate. `common/`, `limine/`, `uefi/` contain only linker scripts. |

### Resource Requirements

| Config | Memory Budget | CPU Budget | Recommended Min RAM |
|:-------|:-------------|:-----------|:--------------------|
| `NexusConfig::minimal()` | 4 MB | 1% | 16 MB |
| `NexusConfig::default()` | 16 MB | 1% | 64 MB |
| `NexusConfig::full()` | 64 MB | 5% | 256 MB |

### Architecture Support

| Architecture | Status | Accelerator Feature |
|:-------------|:-------|:--------------------|
| x86_64 | ✅ Primary | `accel_x86` (SSE/AVX) |
| AArch64 | 🔲 Planned | `accel_arm` (NEON) |
| RISC-V 64 | 🔲 Planned | `accel_riscv` (V-ext) |

---

**See also:** [[Subsystem — NEXUS]] · [[Module System]] · [[Architecture Overview]] · [[Project Structure]]
