# 🤝 Contributing to SYNTRA OS

Thank you for your interest in contributing to **SYNTRA OS**!

---

## 🏛️ Architectural Invariants

All contributions must adhere to the foundational laws documented in [`docs/internal/src/blueprint.md`](docs/internal/src/blueprint.md):

1. **Zero Terminal Requirement:** End-user features must never require opening a terminal shell.
2. **Memory Safety & Hardening:** All core daemons must be written in safe Rust with 100% checksec mitigation compliance (Full RELRO, Stack Canaries, PIE, NX Stack).
3. **No Electron in Core Shell:** Core desktop components are built strictly with native Qt6/QML, C++, and Rust.
4. **Clean-Room Windows Interop:** Never reverse-engineer or extract proprietary Microsoft encryption keys or DPAPI stores.

---

## 🛠️ Development Setup

### Prerequisites
* Rust 1.80+ (`rustup default stable`)
* GCC 13+ / Clang 18+
* `cargo-deny`, `checksec`, `cyclonedx-bom`

### Building the Workspace
```bash
cargo build --workspace
cargo test --workspace
```

### Running the Compliance Gate Locally
```bash
cargo deny check licenses bans sources
cargo build --release
checksec --file=target/release/syspulse --format=json
```

---

## 📋 Pull Request Guidelines

1. Ensure all commits follow the **Conventional Commits** specification (`feat:`, `fix:`, `refactor:`, `docs:`).
2. Every new D-Bus method must include an explicit Polkit authorization check.
3. Every external C-ABI export must use `std::panic::catch_unwind` to prevent C++ exception propagation.
