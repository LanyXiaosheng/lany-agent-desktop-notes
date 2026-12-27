# lany-agent-desktop-notes

lany-agent-desktop 项目架构与技术方案学习笔记。

> **在线阅读**：https://LanyXiaosheng.github.io/lany-agent-desktop-notes/

> 来源：本机工作区 `halfbeak/notes/architecture/`（原为本地 git 忽略笔记，2026-12-20 实测）。
> 路径若与仓库漂移，以仓库为准。

## 目录

- `notes/architecture/lany-project-architecture.md` — 业务理解 + 六层解读 + 13 条设计决策（通俗版）
- `notes/architecture/lany-code-architecture.md` — 代码目录架构图 + 职责矩阵 + 强制依赖规则 + 改动落点（架构师版）
- `notes/architecture/assets/` — 配套架构图（SVG 矢量 + 2x PNG）：
  - `lany-code-architecture.svg` / `.png` — 图 1：目录结构图
  - `lany-runtime-topology.svg` / `.png` — 图 2：进程 / 协议拓扑
- `notes/architecture/rebuild/` — 拆解复刻指南 01–21，入口 `README.md`；先读白话版 `00-plain-language.md`

## 先读哪篇

1. `notes/architecture/rebuild/00-plain-language.md` — 普通人也能看懂
2. `notes/architecture/lany-project-architecture.md` — 为什么这样设计
3. `notes/architecture/lany-code-architecture.md` — 代码怎么组织
4. `notes/architecture/rebuild/README.md` — 按 6 个阶段 21 篇逐块复刻
