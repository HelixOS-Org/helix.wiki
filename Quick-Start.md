# Quick Start

Get Helix built and running in QEMU in under 5 minutes.

---

## Prerequisites

| Tool | Purpose | Install |
|:-----|:--------|:--------|
| **Rust** (nightly-2025-01-15) | Compiler — auto-installed via `rust-toolchain.toml` | [rustup.rs](https://rustup.rs/) |
| **QEMU** | x86_64 emulation | `sudo apt install qemu-system-x86` |
| **LLD** | Linker | `sudo apt install lld` |
| **Make / Git** | Build scripting | `sudo apt install make git` |

### Platform-specific

```bash
# Debian / Ubuntu
sudo apt install qemu-system-x86 lld make git

# Fedora
sudo dnf install qemu-system-x86 lld make git

# Arch Linux
sudo pacman -S qemu-full lld make git
```

---

## Clone & Build

```bash
git clone https://github.com/HelixOS-Org/helix.git
cd helix

# The toolchain installs automatically via rust-toolchain.toml
rustc --version   # → nightly-2025-01-15

# Build the kernel (release, x86_64-unknown-none)
./scripts/build.sh
```

The build output is placed in `build/output/helix-kernel`.

---

## Boot in QEMU

```bash
./scripts/run_qemu.sh
```

This launches QEMU with the kernel using the Limine boot protocol. You should see serial output from the kernel boot sequence.

---

## Other Build Targets

```bash
# Debug build (unoptimized, full debug info)
./scripts/build.sh --debug

# Create bootable ISO image
./scripts/build.sh --iso

# Unit tests (run on host, not bare metal)
cargo test --target x86_64-unknown-linux-gnu --lib

# Full test suite
./scripts/test.sh

# Lint
cargo clippy --all-targets --all-features -- -D warnings

# Format check
cargo fmt --all -- --check

# Generate documentation
cargo doc --no-deps --document-private-items --open
```

---

## Build Profiles

| Profile | Command | Optimization | Debug | LTO | Use |
|:--------|:--------|:-------------|:------|:----|:----|
| `dev` | default | O0 | ✅ | ❌ | Development |
| `release` | `--release` | O3 | ❌ | fat | Production |
| `release-with-debug` | `--profile release-with-debug` | O3 | ✅ | fat | Profiling |
| `bench` | `--profile bench` | O3 | ❌ | thin | Benchmarks |

---

## Verify Your Setup

Run the pre-commit gate — this mirrors CI:

```bash
cargo fmt --all -- --check          # Format
cargo clippy --all-targets --all-features -- -D warnings  # Lint
cargo test --target x86_64-unknown-linux-gnu --lib         # Tests
./scripts/build.sh                   # Build
```

If all four pass, your environment is correctly configured.

---

**Next:** [[Architecture Overview]] · [[Development Guide]] · [[Module Development Guide]]
