# Aegyce

[![English (current)](https://img.shields.io/badge/English-8C2F39?style=flat-square)](README.md)

> **Vision:** Building the world's premier AI Server OS — and awakening a self-evolving digital civilization.

Aegyce is designed for installation on an existing operating system and for delivery as Aegyce OS, a complete native Linux distribution. Both forms use the same system-level AI Harness core to organize model calls, tool use, and execution around user requirements. Aegyce OS 1.0 and its components, all at version 1.0, are in development and testing. The four core features below describe the intended behavior.

- **Self-evolution**: Analyze work records and feedback to improve existing agents and create specialized agents. Validate candidate changes before adopting a new version, without inheriting permissions from past work.

- **Security**: Enforce identity checks, permissions, runtime isolation, and data protection in code. Keep sensitive source data and its replacement mappings local. Apply data protection and check outbound requests before sending them to external models.

- **Self-organization**: Use a Requirement object for each user requirement to coordinate agent responsibilities, execution dependencies, and result validation. Support collaboration between Aegyce systems while each system checks its own permissions and resource limits.

- **Precise decision-making**: Choose actions using task goals, scenario rules, and the current state. Code handles explicit rules; decision models support semantic or uncertain judgments as needed. Framework code checks permissions, resources, and execution conditions before the responsible module acts.

**Initial delivery:** Aegyce OS (native Linux) · **Language:** Rust · **Interface:** Terminal user interface (TUI)

The long-term direction is a general-purpose AI OS. The current framework does not replace the operating-system kernel or train foundation models. Development and testing continue for decision quality, performance, recovery, and security.

The [Aesy repository](https://github.com/Aegyce/agent-aesy) maintains Aegyce's general-purpose agent. [Aegyce Marketplace](https://github.com/Aegyce/aegyce-marketplace) distributes reusable components from agents. These components may include skills, MCP integrations, tools, and other capabilities. Other AI tools can use them through the formats and interfaces those tools support.

Share feedback in the [project issue tracker](https://github.com/Aegyce/Aegyce/issues).

Original materials are licensed under [CC BY-NC 4.0](LICENSE). Commercial use requires [separate written permission](COMMERCIAL-LICENSE.md).
