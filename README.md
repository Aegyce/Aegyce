# Aegyce

[![English (current)](https://img.shields.io/badge/English-8C2F39?style=flat-square)](README.md) [![简体中文 (available)](https://img.shields.io/badge/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-555555?style=flat-square)](README.zh-CN.md)

> **Vision:** Building the world's premier AI Server OS — and awakening a self-evolving digital civilization.

Aegyce is a user-space, system-level AI Harness framework available in two forms: installation on an existing operating system and delivery as **Aegyce OS**, a native Linux distribution. Both forms share the same Rust core framework to coordinate model calls, tool execution, permissions, and persistent state around user requirements. Version **1.0** delivers **Aegyce OS 1.0**, with the operating system, runtime services, and built-in agent packages unified at version `1.0`.

Visit the official website at [aegyce.com](https://aegyce.com).

## Core Characteristics

- **Self-evolution**: Analyzes execution records and feedback to refine agent rules, prompts, knowledge, and strategies, and to build specialized agents. Candidate changes pass validation before adoption and do not inherit permissions from previous runs.
- **Security**: Enforces identity checks, role and capability permissions, runtime isolation, **SELinux Enforcing**, and local data protection in code. Sensitive source data and replacement mappings (`⟪AEG-REF:...⟫`) remain local, outbound model requests are screened before leaving the host, and `.agt` package verification and uncertified import approval use local **PAM** re-authentication.
- **Self-organization**: Organizes work under `Requirement` → `Agent` → `Workspace` → `Task`. Seven Requirement-level logical Roles coordinate planning, delegation, and verification in persistent sessions, while Agent Workspaces operate as role-free, isolated execution environments. Cross-host collaboration runs over **TCP+mTLS** (`aegyce-peer`), with each instance retaining independent local permissions and resource limits.
- **Precise decision-making**: Combines code-enforced explicit rules with local and remote decision models for semantic judgment. Framework code verifies identity, permissions, budgets, and preconditions before dispatching execution.

## Aegyce OS 1.0 Overview

| Area | Aegyce OS 1.0 Baseline |
| --- | --- |
| Delivery & Kernel | Native Linux distribution (**Aegyce OS 1.0**) running on the **Linux 6.6 kernel** |
| Core Runtime | **Rust** coordinator with systemd-managed shared runtime services (version `1.0`) |
| Terminal Interface | **Ink** (dark) and **Paper** (light) **TUI** with a deeply customized dual-surface `tmux` **Terminal Control Panel**, shared across local console and SSH with keyboard and mouse support |
| Built-in Certified Agents | Six signed `1.0` agents: `Aesy` (general-purpose), `Aeco` (multi-agent and cross-host collaboration), `AppCompat` (application runtime diagnostics and compatibility adaptation), `CodeCraft` (workspace software development and testing), `DocCraft` (technical and official document drafting), and `SysOps` (system diagnostics and bounded remediation) |
| Managed Toolchains | Four managed Python runtimes (`3.11`, `3.12`, `3.13`, `3.14`; default `3.12`), plus native C/C++ and Rust toolchains |
| Official Document Workflow | Built-in GB/T 9704—2012 official-document (Gongwen) drafting, interactive terminal preview, and print-ready **PDF** and **SVG** export |
| Cross-host Collaboration | Native peer pairing and cross-instance delegation over **TCP+mTLS** via `aegyce-peer` |

The long-term direction is a general-purpose AI OS. The current framework runs in user space without replacing the Linux kernel or training foundation model weights.

## Ecosystem & Repositories

- **Official Website**: [aegyce.com](https://aegyce.com)
- **`.agt` Packaging CLI & Library**: [Aegyce/agt](https://github.com/Aegyce/agt) provides the standalone Rust `agt` (`1.0`) CLI and library for creating, packing, signing, verifying, inspecting, and unpacking `.agt` agent packages.
- **General-purpose Agent (`.agt` Distribution)**: [Aegyce/agent-aesy](https://github.com/Aegyce/agent-aesy) maintains `Aesy`, Aegyce OS's built-in general-purpose agent (`1.0`). Aegyce agent repositories distribute signed `.agt` packages through GitHub Releases (for example, `aesy-1.0.agt` on [Aesy Releases](https://github.com/Aegyce/agent-aesy/releases)).
- **Official `.agt` Marketplace**: [Aegyce/aegyce-marketplace](https://github.com/Aegyce/aegyce-marketplace) maintains the official `.agt` agent catalog (`catalog.json`), release checksum locks, public publisher trust roots (`trust/`), and a practical guide for using `.agt` packages with other AI tools.
- **Feedback & Issues**: Report issues or share feedback in the [project issue tracker](https://github.com/Aegyce/Aegyce/issues).

## License

Original materials are licensed under [CC BY-NC 4.0](LICENSE). Commercial use requires [separate written permission](COMMERCIAL-LICENSE.md).
