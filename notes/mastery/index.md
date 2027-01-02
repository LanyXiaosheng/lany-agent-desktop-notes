# Lany Agent 源码溯源精读笔记

> **吃透整套 `lany-agent-desktop`，而不是停留在目录与表面。**
> 本站全部 **15 篇系统精读文档** 均基于实读源码重写（基线 `halfbeak` / `feature-theme` `300e85bf740`），包含 **350+ 处精确到 `路径:行号` 与真实符号的溯源证据**、线协议字节布局、架构与时序图、15 条反常识架构权衡、8 大二次开发改造配方，以及每章自带可折叠答案的自检题。

!!! info "在线阅读、源码仓库与姊妹知识库"
    - **在线文档站（本站 · 桌面端产品实战 15 章）**：<https://LanyXiaosheng.github.io/lany-agent-desktop-notes/>
    - **笔记仓库**：[LanyXiaosheng/lany-agent-desktop-notes](https://github.com/LanyXiaosheng/lany-agent-desktop-notes) · **目标项目源码**：[LanyXiaosheng/lany-agent-desktop](https://github.com/LanyXiaosheng/lany-agent-desktop)
    - **姊妹站 · Agent Harness 原理精读（11 章）**：<https://LanyXiaosheng.github.io/lany-harness-notes/> · [GitHub](https://github.com/LanyXiaosheng/lany-harness-notes)
    - **姊妹站 · LLM / Model 底层精读（10 章）**：<https://LanyXiaosheng.github.io/lany-model-notes/> · [GitHub](https://github.com/LanyXiaosheng/lany-model-notes)

---

## 推荐学习路径（5 步从入门到彻底吃透）

1. **建立全局骨架**：先读 [00 · 全景架构总图与精读路线](00-master-map.md)，看懂领域对象模型、全局进程拓扑和排错落点。
2. **穿透底层三件套**：精读 [01 进程拓扑与双宿主同核](01-process-topology-and-dual-host.md) → [02 统一运行时与 RPC 总线](02-runtime-core-and-rpc-bus.md) → [03 终端平面与 Rust PTY 宿主](03-terminal-plane-daemon-and-rust-pty.md)。
3. **吃透 AI 与工程核心**：精读 [04 Agent 适配与 Native Chat](04-agent-adapters-hooks-and-native-chat.md) → [05 Worktree CoW 与远端主机](05-workspaces-git-and-remote-hosts.md) → [06 常驻 Bots 与连接器](06-bots-memory-automations-and-connectors.md)。
4. **攻克性能、安全与多端生态**：精读 [07 持久化与 SQLite 安全](07-persistence-sqlite-profiles-and-security.md) → [08 渲染层分块 Store / Skydive / v8 主题](08-renderer-state-and-v8-design-system.md) → [09 插件 / Skills / MCP / 工具面](09-extensibility-plugins-skills-mcp-and-tools.md) → [10 CLI / Cloud Relay / Mobile](10-cli-cloud-relay-and-mobile-companion.md) → [11 24 个原生模块与棘轮治理](11-native-modules-and-governance-ratchets.md)。
5. **横向贯通与动手改造**：通读 [12 端到端 5 条核心链路追踪](12-end-to-end-trace-playbook.md)、[13 15 条反常识架构决策](13-design-decisions-and-tradeoffs.md)，开发时把 [14 符号辞典、二次开发配方与排错速查](14-glossary-and-dev-recipes.md) 当手边工具书。

---

## 配套矢量架构图

- **图 1 · 代码目录结构图**：[PNG 2x 高清版](assets/lany-code-architecture.png) · [SVG 矢量版](assets/lany-code-architecture.svg)
- **图 2 · 运行时进程与协议拓扑**：[PNG 2x 高清版](assets/lany-runtime-topology.png) · [SVG 矢量版](assets/lany-runtime-topology.svg)

---

## 相对旧版笔记的实证纠偏与补齐

- **补齐近期核心模块**：完整补全旧版缺失的 **Skydive 双透明防截屏助手**、**v8 Porcelain & Obsidian Prism 光学表面与动态像素萌宠**、**32 槽 `ChunkedSnapshotTable` 分块 Store**、**`hf-mirror` 4×4 MiB 并行 STT 模型下载**。
- **源码级纠偏**：
  - 终端渲染层实测为 **`@xterm/xterm` + `@xterm/addon-webgl`**（非 Ghostty）；
  - `native/lany-terminal-host` 已从 `Cargo.toml` 移除 `portable-pty`，改用异步信号安全 `openpty`/`fork`/`exec` 以规避 Linux 静态 musl `mallocng` 死锁；
  - `BotPrWaker` 已退为 no-op，Bot 现通过 `automation.once` 一次性等待追踪 PR 进展。
