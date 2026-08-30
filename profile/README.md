<div align="center">
  <img src="https://raw.githubusercontent.com/syntra-os/syntra-os/main/assets/syntra_logo_vector.jpg" alt="SYNTRA OS Logo" width="220" />
  <h1>SYNTRA SYSTEMS</h1>
  <p><strong><em>"Born to run everything."</em></strong></p>
  <p>Engineers of SYNTRA OS — A native-first, hardware-intelligent, glass-fluid Linux operating system designed as an uncompromising replacement for Microsoft Windows.</p>

  <p>
    <a href="https://syntra.io"><img src="https://img.shields.io/badge/Official_Website-syntra.io-00D2FF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website" /></a>
    <a href="https://docs.syntra.io"><img src="https://img.shields.io/badge/Documentation-docs.syntra.io-39FF14?style=for-the-badge&logo=gitbook&logoColor=white" alt="Documentation" /></a>
    <a href="https://github.com/syntra-os"><img src="https://img.shields.io/badge/GitHub_Org-syntra--os-blueviolet?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /></a>
  </p>
</div>

---

### 🌌 About SYNTRA OS

SYNTRA OS delivers the raw speed and sovereignty of native Linux, eliminates Windows bloat and forced updates, and preserves human muscle memory with zero cognitive friction.

* 💎 **Prism Desktop Engine:** Bespoke C++20 / Qt6 Wayland environment featuring Dual-Kawase GLSL blur shaders and second-order spring dynamics.
* 🦀 **Autonomous Core Daemons (`syntra-core`):** Safe Rust services for autonomous silicon autotuning (`sysfit`), microsecond lock-free telemetry (`syspulse`), hardware TPM2 PCR sealing (`sysguard`), and transactional updates with 120s rollback watchdog (`syspatch` / `sysrevert`).
* 📁 **Virtual Drive Mapping (`sysshift`):** Instant sub-30ns user-space Windows path normalization (`C:`, `H:`, `D:`, `Z:`) at 0.00% I/O overhead.
* 💿 **Clean-Room Distro Engineering (`isocraft`):** Debootstrapped minimal base, de-snapped package gate, and automated live ISO assembly.

---

### 📦 Repository Directory

The SYNTRA OS umbrella comprises five modular repositories:

| Repository | Purpose | Primary Languages | License |
|:---|:---|:---|:---|
| [**`syntra-core`**](https://github.com/syntra-os/syntra-core) | Autonomous system daemons (`sys*`), C-ABI FFI headers, and standalone `.deb` packages | Rust 2021 | Commercial Proprietary |
| [**`syntra-prism`**](https://github.com/syntra-os/syntra-prism) | Flagship Wayland desktop environment (`libprism`, `s-bar`, `s-launch`, `s-center`, `syntra-files`, `appdeck`) | C++20, Qt6, QML, GLSL | MIT / Apache-2.0 |
| [**`isocraft`**](https://github.com/syntra-os/isocraft) | Live ISO builder, Calamares installer modules, HiDPI GRUB themes, and Debian packaging | Bash, Python, YAML | GPL-3.0-or-later |
| [**`syntra-docs`**](https://github.com/syntra-os/syntra-docs) | Official public documentation source deployed live to [docs.syntra.io](https://docs.syntra.io) | Markdown, mdBook | CC-BY-4.0 |
| [**`.github`**](https://github.com/syntra-os/.github) | Organization-wide defaults, profile landing page, community health, and issue templates | Markdown, YAML | CC0-1.0 |

---

### 🤝 Community & Contributing

We welcome contributions across our open-source desktop components, tooling, and documentation:

* **Code of Conduct:** Review our standard in [`.github/CODE_OF_CONDUCT.md`](https://github.com/syntra-os/.github/blob/main/CODE_OF_CONDUCT.md).
* **Contributing Guide:** Review architecture invariants and setup in [`.github/CONTRIBUTING.md`](https://github.com/syntra-os/.github/blob/main/CONTRIBUTING.md).
* **Security & Vulnerability Disclosure:** Report vulnerabilities responsibly according to [`.github/SECURITY.md`](https://github.com/syntra-os/.github/blob/main/SECURITY.md) or via email to `security@syntra.io`.

---

<div align="center">
  <sub>© 2026 Syntra Systems Inc. All rights reserved. Ubuntu is a registered trademark of Canonical Ltd. Windows is a registered trademark of Microsoft Corporation.</sub>
</div>
