# Aegyce

[![简体中文（当前）](https://img.shields.io/badge/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-8C2F39?style=flat-square)](README.zh-CN.md) [![English (available)](https://img.shields.io/badge/English-555555?style=flat-square)](README.md)

> **Requirement is all you need.**
>
> **愿景：** 打造世界上最好的 AI 服务器操作系统，唤醒一个持续进化的数字文明。

**Aegyce** 是面向未来的原生 AI 操作系统。直接说出你的需求，系统就会自动拆解任务、调度最合适的专业智能体在本地或跨主机环境分工完成，并在每一步守住权限与隐私边界。过程中你可以随时查看进展、确认重要操作，而且用得越多，系统越懂你的工作方式。

访问官方网站：[aegyce.com](https://aegyce.com)。

## 两种产品形态

Aegyce 贯通系统级服务、交互控制台与面向未来的内核级扩展能力，以两种统一形态交付：

- **完整 Aegyce OS**：端到端为 AI 原生协同打造的独立原生 Linux 操作系统发行版。
- **已有 Linux 自动安装**：在不重装现有系统的前提下，自动部署 Aegyce 系统服务、前端控制台及可选内核模块。

## 四项核心特性

- **自进化**：智能体会在使用中总结经验，经安全测试通过后再更新升级，不满意可以随时回退到旧版本。
- **安全**：身份、权限、数据与运行环境都由系统隔离保护，敏感信息优先留在本地，智能体绝不越权操作。
- **自组织**：提出需求后，系统自动拆解任务并在多个专业智能体、隔离工作区及跨主机节点间分工协作。
- **精准决策**：日常判断优先在本机完成，遇到复杂任务再按需调用远程模型，响应更快，也更省资源。

## 开源生态与仓库入口

- **官方网站**：[aegyce.com](https://aegyce.com) — 产品总览、交互控制台演示、智能体市场、AGT 工具、下载安装与在线手册。
- **官方 `.agt` 智能体市场**：[Aegyce/aegyce-marketplace](https://github.com/Aegyce/aegyce-marketplace) — 官方 `.agt` 智能体目录、信任根及面向其他 AI 工具的跨平台复用指南。
- **`.agt` 打包工具链**：[Aegyce/agt](https://github.com/Aegyce/agt) — 独立的 `.agt` 能力包创建、打包、签名、验证与解包命令行工具及库。
- **多仓开发环境清单**：[Aegyce/manifest](https://github.com/Aegyce/manifest) — 官方 `git-repo` 清单仓库，用于一键同步 Aegyce 开源开发环境。
- **反馈与建议**：欢迎在 [Issue 列表](https://github.com/Aegyce/Aegyce/issues) 提交建议或反馈问题。

### 开源智能体（`1.0` 签名 `.agt`）

| 智能体 | 类型 | 仓库 | 职责 |
| --- | --- | --- | --- |
| **Aesy** | 内置通用 | [Aegyce/agent-aesy](https://github.com/Aegyce/agent-aesy) | 面向本机非跨系统场景的内置通用智能体。 |
| **Aeco** | 跨系统协作 | [Aegyce/agent-aeco](https://github.com/Aegyce/agent-aeco) | 面向跨系统场景的本机内置协作智能体，负责多智能体编排与跨主机转交。 |
| **AppCompat** | 领域智能体 | [Aegyce/agent-app-compat](https://github.com/Aegyce/agent-app-compat) | 诊断并适配 ELF 程序、脚本与软件包，使其顺利运行于 Aegyce OS。 |
| **CodeCraft** | 领域智能体 | [Aegyce/agent-codecraft](https://github.com/Aegyce/agent-codecraft) | 承担代码仓库测绘、检索、原子编辑、测试调试与代码重构任务。 |
| **DocCraft** | 领域智能体 | [Aegyce/agent-doccraft](https://github.com/Aegyce/agent-doccraft) | 承担技术文档、发布说明及 GB/T 9704—2012 中文公文的起草与审校。 |
| **SysOps** | 领域智能体 | [Aegyce/agent-sysops](https://github.com/Aegyce/agent-sysops) | 承担主机健康监测、容量趋势预测、故障诊断与带检查点的受控修复。 |

## 许可协议

本仓库原创内容采用 [CC BY-NC 4.0](LICENSE) 许可协议。商业用途须另行取得[书面授权](COMMERCIAL-LICENSE.md)。
