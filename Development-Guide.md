# Development Guide

This guide covers the development environment, code standards, and contribution workflow for Helix OS.

---

## 1. Toolchain

The project pins **Rust nightly-2025-01-15** in `rust-toolchain.toml`. Rustup installs it automatically when you enter the repository. Do **not** override it.

Required components (also pinned):

| Component | Purpose |
|:----------|:--------|
| `rust-src` | Required for `-Zbuild-std` (rebuild `core`/`alloc` for bare metal) |
| `rustfmt` | Code formatting — enforced in CI |
| `clippy` | Linting — enforced in CI |
| `llvm-tools-preview` | `objcopy`, `objdump`, binary inspection |

---

## 2. Code Standards (Non-Negotiable)

These checks run in CI. A PR that fails any of them will not be reviewed.

### 2.1 Formatting — `rustfmt`

```bash
cargo fmt --all -- --check    # Check
cargo fmt --all               # Fix
```

Configuration: `rustfmt.toml` (100-column width, module-level imports, Unix line endings).

### 2.2 Linting — `clippy`

```bash
cargo clippy --all-targets --all-features -- -D warnings
```

Key lint levels in `Cargo.toml`:
- **`correctness`** — denied (build fails)
- **`suspicious`**, **`complexity`**, **`perf`**, **`style`** — warned
- **`unsafe_op_in_unsafe_fn`** — warned
- **`missing_safety_doc`** — warned
- **`unwrap_used`**, **`todo`**, **`unimplemented`** — warned

### 2.3 Documentation

Every public item must have a `///` doc comment explaining:
- **What** it does (one sentence)
- **Safety** (if `unsafe`) — invariants the caller must uphold
- **Panics** (if applicable)

```rust
/// Allocate a contiguous range of physical frames.
///
/// Returns `Err(MemError::OutOfMemory)` if the request cannot be satisfied.
///
/// # Safety
/// The caller must ensure `count > 0` and that the returned frames are not aliased.
pub unsafe fn alloc_frames(count: usize) -> MemResult<Frame> { ... }
```

### 2.4 `#![no_std]` Rules

- **No `std::` imports.** Use `core::` and `alloc::` only.
- **No hidden allocations.** Be deliberate about every `format!()`, `vec![]`, `String::from()`.
- **No `println!()`.** Use the kernel debug console.
- **No `unwrap()` in production paths.** Handle errors explicitly.

### 2.5 `unsafe` Code

- Minimize the scope of each `unsafe` block.
- Every `unsafe fn` must have a `# Safety` doc section.
- Every `unsafe` block must have a `// SAFETY: ...` comment.

```rust
// SAFETY: `ptr` is guaranteed non-null and aligned by the frame allocator.
unsafe { core::ptr::write(ptr, value) };
```

---

## 3. Contribution Workflow

### 3.1 Fork & Branch

```bash
git clone https://github.com/YOUR_USERNAME/helix.git
cd helix
git remote add upstream https://github.com/HelixOS-Org/helix.git
git checkout -b feat/my-feature   # or fix/, refactor/, docs/, test/, bench/
```

### 3.2 One PR, One Concern

Each PR addresses **one** logical change. A scheduler refactor and a typo fix are two PRs.

### 3.3 Rebase Before Review

```bash
git fetch upstream
git rebase upstream/main
git push --force-with-lease origin feat/my-feature
```

### 3.4 Commit Conventions

All commits follow [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <short description>
```

| Type | Usage |
|:-----|:------|
| `feat` | New feature or module |
| `fix` | Bug fix |
| `refactor` | Code restructuring (no behavior change) |
| `docs` | Documentation only |
| `test` | Tests only |
| `perf` | Performance improvement |
| `ci` | CI/CD pipeline changes |
| `chore` | Build scripts, tooling |

**Scope** is the crate: `hal`, `core`, `execution`, `memory`, `fs`, `nexus`, `modules`, `boot/limine`, etc.

**Sign every commit** with DCO:

```bash
git commit -s -m "feat(hal): add x2APIC MSR-based IPI support"
```

---

## 4. Testing

### 4.1 Pre-Push Gate

```bash
cargo fmt --all -- --check
cargo clippy --all-targets --all-features -- -D warnings
cargo test --target x86_64-unknown-linux-gnu --lib
./scripts/build.sh
```

### 4.2 CI Checks

| Check | Command | Blocking |
|:------|:--------|:---------|
| Format | `cargo fmt --all -- --check` | ✅ |
| Lint | `cargo clippy --all-targets --all-features -- -D warnings` | ✅ |
| Unit tests | `cargo test --target x86_64-unknown-linux-gnu --lib` | ✅ |
| Kernel build | `./scripts/build.sh` | ✅ |
| DCO | Signed-off-by present | ✅ |

### 4.3 Writing Tests

- Unit tests go in `#[cfg(test)]` modules in the same file.
- Tests run on **host** (`x86_64-unknown-linux-gnu`), not bare metal.
- `std` is available in test modules.
- Integration/boot tests: `./scripts/test.sh`.

---

## 5. Where to Start

| Area | Crate(s) | What to do |
|:-----|:---------|:-----------|
| **New scheduler** | `modules_impl/schedulers/` | Implement the `Scheduler` trait. Use `round_robin/` as reference. |
| **Drivers** | (new crate) | VirtIO block/net, PS/2 keyboard. HAL provides interrupt and MMIO abstractions. |
| **Filesystem** | `fs/` | Implement a ramfs, extend VFS, add CoW snapshot tests. |
| **HAL** | `hal/` | Timer calibration, HPET, ACPI parsing. |
| **Benchmarks** | `benchmarks/` | IPC latency, context switch, allocation throughput. |
| **Documentation** | `docs/`, wiki | Improve guides, add diagrams, write tutorials. |
| **Tests** | Any crate | Increase test coverage. |

---

## 6. Bug Reports

Include:
1. **Summary** — one sentence
2. **Expected behavior**
3. **Reproduction steps** — from `git clone`
4. **Environment** — `rustc --version`, `qemu --version`, host OS, boot protocol
5. **Logs** — full serial output (not screenshots)
6. **Bisect** — `git bisect` if possible

---

**Next:** [[Quick Start]] · [[Module Development Guide]] · [[Architecture Overview]]
