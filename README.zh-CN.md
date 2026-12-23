# Aegyce

[![简体中文（当前）](https://img.shields.io/badge/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-8C2F39?style=flat-square)](README.zh-CN.md) [![English (available)](https://img.shields.io/badge/English-555555?style=flat-square)](README.md)

> **愿景：** 打造世界上最好的 AI 服务器操作系统，唤醒一个持续进化的数字文明。

Aegyce 是运行于用户态的系统级 AI Harness 核心框架，提供两种产品形态：安装到已有操作系统中运行，或作为完整适配的原生 Linux 发行版 **Aegyce OS** 交付。两种形态共用同一套 Rust 核心框架，围绕用户需求统一编排模型调用、工具执行、权限控制与持久化状态。当前 **1.0** 版本独立交付 **Aegyce OS 1.0**，操作系统、共享运行时服务与内置 Agent 能力包统一采用 `1.0` 版本号。

访问官方网站：[aegyce.com](https://aegyce.com)。

## 核心特性

- **自进化**：依据历史执行记录与反馈改进 Agent 的规则、提示词、知识库与执行策略，并构建面向特定领域的专业 Agent。候选变更须经独立验证后方可采用，且不继承历史任务的授权。
- **安全**：通过代码强制执行身份认证、权限边界、运行隔离、**SELinux Enforcing** 与本地数据保护。发送给外部大模型前，敏感源数据与替换映射表（`⟪AEG-REF:...⟫`）严格留在本地；`.agt` 能力包验签与未认证导入审批均采用本地 **PAM** 复验机制。
- **自组织**：遵循 `Requirement` → `Agent` → `Workspace` → `Task` 分级架构。需求层由 7 项逻辑 Role 在持久连续会话中统筹规划、委派与验收，Agent 下的 Workspace 保持无 Role 的纯隔离执行职责；跨主机协作通过 `aegyce-peer` 建立 **TCP+mTLS** 通道，各节点始终保留独立的本地权限与资源配额边界。
- **精准决策**：明确规则由代码判定，语义理解与不确定研判按需调用本地或远程决策模型；所有执行动作发出前均由框架代码核验身份、权限、资源预算与前置条件。

## Aegyce OS 1.0 能力概览

| 维度 | Aegyce OS 1.0 基线能力 |
| --- | --- |
| 发行形态与内核 | 独立原生 Linux 发行版（**Aegyce OS 1.0**），基于 **Linux 6.6 内核** |
| 核心运行时 | **Rust** 主协调框架与 systemd 托管的共享运行时服务（统一版本 `1.0`） |
| 终端交互界面 | **玄墨（Ink）**与**暖纸（Paper）**双主题 **TUI**，结合深度定制双平面 `tmux` **终端控制面板**，本机终端与 SSH 统一支持键盘与鼠标操作 |
| 内置认证 Agent | 6 个官方签名的 `1.0` 版本内置 Agent：`Aesy`（通用执行）、`Aeco`（多 Agent 与跨机协同）、`AppCompat`（应用运行环境诊断与兼容适配）、`CodeCraft`（工作区代码开发与测试）、`DocCraft`（技术文档与公文撰写）、`SysOps`（系统诊断与受控修复） |
| 受控开发与运行环境 | 内置 4 套受控 Python（`3.11`、`3.12`、`3.13`、`3.14`，默认主力 `3.12`），以及原生 C/C++ 与 Rust 工具链 |
| 公文处理工作流 | 内置符合 GB/T 9704—2012 规范的公文起草、交互式终端预览，以及可直接打印的 **PDF** 与 **SVG** 导出能力 |
| 跨主机协作 | 通过 `aegyce-peer` 提供节点配对与基于 **TCP+mTLS** 的跨实例任务协同 |

Aegyce 的长期方向是通用 AI 操作系统。当前框架运行于用户态，不替代操作系统内核，也不涉及基础大模型权重训练。

## 生态与公开仓库

- **官方网站**：[aegyce.com](https://aegyce.com)
- **`.agt` 打包工具与库**：[Aegyce/agt](https://github.com/Aegyce/agt) 提供独立的纯 Rust `agt`（`1.0`）命令行工具与库，用于创建、打包、签名、验证、查看与安全解包 `.agt` Agent 能力包。
- **通用 Agent 仓库（`.agt` 发行）**：[Aegyce/agent-aesy](https://github.com/Aegyce/agent-aesy) 维护 Aegyce OS 的内置通用 Agent `Aesy`（`1.0`）。Aegyce 各 Agent 仓库通过 GitHub Releases 分发已签名的 `.agt` 交付包（例如 [Aesy Releases](https://github.com/Aegyce/agent-aesy/releases) 发布的 `aesy-1.0.agt`）。
- **官方 `.agt` 市场**：[Aegyce/aegyce-marketplace](https://github.com/Aegyce/aegyce-marketplace) 维护官方 `.agt` Agent 目录（`catalog.json`）、Release 校验锁定索引与公开验签根（`trust/`），并提供在其他 AI 工具中直接使用 `.agt` 能力包的指南。
- **问题反馈**：通过 [项目 Issue 列表](https://github.com/Aegyce/Aegyce/issues) 提交建议或反馈问题。

## 许可协议

本仓库原创内容采用 [CC BY-NC 4.0](LICENSE) 许可协议。商业用途须另行取得[书面授权](COMMERCIAL-LICENSE.md)。
