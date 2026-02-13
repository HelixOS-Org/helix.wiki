# Benchmarks

> **Crate:** `helix-benchmarks` · **Path:** `benchmarks/src/` · **~6,300 lines** · **9 files**

The benchmark suite provides statistical micro-benchmarks for all kernel subsystems using TSC cycle counting.

---

## 1. Architecture

```
┌────────────────────────────────────────────┐
│            Benchmark Engine                 │
│  register · run · warmup · collect · report │
├────────────────────────────────────────────┤
│          Statistical Analysis               │
│  min/max/mean · percentiles · std_dev       │
├────────────────────────────────────────────┤
│          Benchmark Categories               │
│  Scheduler · Memory · IRQ · IPC · Stress    │
├────────────────────────────────────────────┤
│            Timing Layer                     │
│  TSC · calibration · overhead compensation  │
└────────────────────────────────────────────┘
```

---

## 2. Core Types

### Benchmark Definition

```rust
pub struct BenchmarkDef {
    pub id: u64,
    pub name: String,
    pub description: String,
    pub category: BenchmarkCategory,
    pub setup: Option<fn()>,
    pub run: fn() -> u64,         // Returns cycle count
    pub teardown: Option<fn()>,
    pub baseline_cycles: u64,
}

pub enum BenchmarkCategory {
    Scheduler,
    Memory,
    Irq,
    Ipc,
    Stress,
    Custom,
}
```

### Results & Statistics

```rust
pub struct BenchmarkResult {
    pub id: u64,
    pub name: String,
    pub category: BenchmarkCategory,
    pub measurements: Vec<Measurement>,
    pub stats: BenchmarkStats,
    pub total_time_cycles: u64,
    pub baseline_cycles: u64,
    pub vs_baseline_pct: f64,     // % difference from baseline
    pub failed: bool,
    pub failure_reason: Option<String>,
}

pub struct Measurement {
    pub cycles: u64,
    pub iteration: u64,
    pub timestamp: u64,
}

pub struct BenchmarkStats {
    pub min: u64,
    pub max: u64,
    pub mean: f64,
    pub p50: u64,      // Median
    pub p95: u64,       // 95th percentile
    pub p99: u64,       // 99th percentile
    pub std_dev: f64,
    pub variance: f64,
    pub jitter: f64,    // max - min
}
```

### Engine Configuration

```rust
pub struct BenchmarkConfig {
    pub iterations: u64,           // default: 1000
    pub warmup_iterations: u64,    // default: 100
}

pub struct PlatformInfo {
    pub arch: &'static str,
    pub cpu_freq_mhz: u64,
    pub num_cpus: u32,
    pub cache_line_size: u32,
    pub has_tsc: bool,
    pub is_vm: bool,
}
```

---

## 3. Benchmark Engine

```rust
pub struct BenchmarkEngine { /* ... */ }

impl BenchmarkEngine {
    pub fn new(config: BenchmarkConfig) -> Self;
    pub fn register(&mut self, benchmark: BenchmarkDef);
    pub fn run_all(&mut self) -> Vec<BenchmarkResult>;
    pub fn run_category(&mut self, category: BenchmarkCategory) -> Vec<BenchmarkResult>;
    pub fn run_single(&mut self, id: u64) -> Option<BenchmarkResult>;
    pub fn generate_report(&self, results: &[BenchmarkResult]) -> String;
}

pub enum BenchmarkState {
    Idle, WarmingUp, Running, Collecting, Completed, Failed,
}
```

---

## 4. Timing

### TSC (Time Stamp Counter)

All measurements use the CPU's TSC for cycle-accurate timing:

```rust
pub fn read_tsc() -> u64;               // RDTSC instruction
pub fn calibrate_tsc() -> u64;          // Determine TSC frequency
pub fn cycles_to_ns(cycles: u64) -> u64;

pub enum TimeUnit {
    Cycles, Nanoseconds, Microseconds, Milliseconds,
}

impl TimeUnit {
    pub fn convert(&self, cycles: u64, freq_mhz: u64) -> f64;
}
```

### Macro

```rust
/// Measure a code block in TSC cycles
measure_cycles! {
    // code to benchmark
}
```

---

## 5. Benchmark Categories

### Scheduler Benchmarks

```rust
pub fn register_scheduler_benchmarks(engine: &mut BenchmarkEngine);
```

| Benchmark | What it measures |
|:----------|:----------------|
| Context switch latency | Time to switch between two threads |
| Thread creation | Time to create and start a thread |
| Thread yield | Voluntary yield overhead |
| Priority change | Time to reprioritize a thread |
| Scheduler tick | Timer tick processing time |

### Memory Benchmarks

```rust
pub fn register_memory_benchmarks(engine: &mut BenchmarkEngine);
```

| Benchmark | What it measures |
|:----------|:----------------|
| Frame allocation | Time to allocate a physical frame |
| Frame deallocation | Time to free a physical frame |
| Page mapping | Time to map a virtual page |
| Page unmapping | Time to unmap a virtual page |
| TLB flush | TLB invalidation cost |
| Slab allocation | Small object allocation |

### IRQ Benchmarks

```rust
pub fn register_irq_benchmarks(engine: &mut BenchmarkEngine);
```

| Benchmark | What it measures |
|:----------|:----------------|
| IRQ dispatch | Interrupt handler dispatch latency |
| IRQ acknowledge | PIC/APIC acknowledge time |
| Exception handling | Exception dispatch overhead |
| IPI latency | Inter-processor interrupt round-trip |

### IPC Benchmarks

```rust
pub fn register_ipc_benchmarks(engine: &mut BenchmarkEngine);
```

| Benchmark | What it measures |
|:----------|:----------------|
| Channel send | Message send to channel |
| Channel receive | Message receive from channel |
| Event publish | Event bus publish latency |
| Module message | Inter-module RPC latency |

### Stress Benchmarks

```rust
pub fn register_stress_benchmarks(engine: &mut BenchmarkEngine);
```

| Benchmark | What it measures |
|:----------|:----------------|
| Mass allocation | 1000 frames in sequence |
| Concurrent threads | Spawn/join N threads |
| Mixed workload | Allocation + scheduling + IPC |

---

## 6. Macros

```rust
/// Define a benchmark
define_benchmark! {
    name: "my-benchmark",
    category: Memory,
    description: "Measures frame allocation",
    run: || {
        allocate_frame()
    },
}
```

---

## 7. Report Format

The engine generates human-readable reports:

```
═══════════════════════════════════════════════
  Helix Kernel Benchmark Report
  Platform: x86_64 @ 3600 MHz, 8 cores
═══════════════════════════════════════════════

── Scheduler ──────────────────────────────────
  context_switch       min: 120  p50: 145  p95: 210  p99: 380  mean: 156.3 cycles
  thread_create        min: 890  p50: 920  p95: 1100 p99: 1500 mean: 945.2 cycles

── Memory ─────────────────────────────────────
  frame_alloc          min: 45   p50: 52   p95: 78   p99: 120  mean: 55.7  cycles
  page_map             min: 180  p50: 195  p95: 250  p99: 400  mean: 202.1 cycles

── Summary ────────────────────────────────────
  Total benchmarks: 15
  Passed: 14  Failed: 1
  Total time: 2.3s
═══════════════════════════════════════════════
```

---

**Next:** [[Project Structure]] · [[Module System]] · [[Architecture Overview]]
