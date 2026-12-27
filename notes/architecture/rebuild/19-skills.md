# 19 · Agent Skills（skills/ 与生成源 src/cli/skills/）

> 对应图 1：`skills/`（11 个技能包，每个 = 一个目录 + 一个 `SKILL.md`）
> 复刻阶段：**2 核心（扩展体系）** ｜ 前置：01、02、11（安装/发现管线在 `src/main/skills/`）｜ 生成物接入 12（CLI）与打包（21）
> 事实来源：2026-12-20 `ls skills`、`wc -l skills/*/SKILL.md`（11 个文件共 692 行）、读 `skills/*/SKILL.md` 与 `src/cli/skills/guides/*.md` frontmatter、读 `config/scripts/skills/bundle-generation/{generate-bundled-skill-guides,generate-skill-bundle-manifest,generate-plugin-authoring-skill-references,skill-stub-composition}.mjs`、`package.json` scripts、`config/scripts/preflight/changed-checks/check-changed-selection.mjs:141-153`

## 1. 这一块解决什么

`skills/` 是随应用 / CLI 分发的**内置 Agent Skill 包**（11 个，每个目录一个 `SKILL.md`）：教 agent 用 `lany` CLI、Computer Use、iOS/Android 模拟器、插件开发、per-workspace 环境配方、Jira/Linear 工单与 orchestration。**真源是 `src/cli/skills/guides/<name>.md`**（完整指南）+ `src/cli/skills/stubs/<name>.md`（精简安装投影）；生成器把它们投影成 `skills/<name>/SKILL.md`，同时嵌入 CLI 的 `bundled-skill-guides.ts`。安装 / 发现 / 打包实现在 `src/main/skills/`（17 个子目录，见 11）。

## 2. 目录与关键文件

| 技能主题（共 11 个） | 用途（取自 `SKILL.md` description） |
|---|---|
| `lany-cli` | 用 `lany` CLI 操作 worktree、文件夹工作区、终端、仓库、automations、内置浏览器，及与另一个 agent 交接 / 通信 |
| `lany-computer-use` | 经 `lany computer` 后台驱动本地应用窗口 GUI（不抢前台与键鼠） |
| `lany-emulator` | iOS Simulator 控制：点击、手势、输入、旋转、accessibility tree |
| `lany-emulator-android` | Android 设备 / 模拟器控制：adb、logcat、APK 安装启动；Windows / Linux / macOS |
| `lany-plugin-authoring` | 端到端构建、调试、发布 Lany 插件（主题、语法、语言包、面板、命令、worker 命令） |
| `lany-per-workspace-env` | 配置 / 排查 `lany.yaml` 的 `environmentRecipes`（按工作区创建一次性 runtime） |
| `lany-jira`、`jira-tickets` | Jira 工单工作流（`lany-jira` 走 CLI；`jira-tickets` 走已保存的 Jira 连接） |
| `lany-linear`、`linear-tickets` | Linear 工单工作流；`linear-tickets` 是旧内置名，仍是独立 canonical 条目（别名列表为空；description 标注 legacy name），保留勿删 |
| `orchestration` | 用 Lany worker agent 拆分并行任务、监控、ask/reply、决策门与结果回收 |

| 路径 | 作用（实测） |
|---|---|
| `src/cli/skills/guides/<name>.md` | **真源**（11 篇完整指南，YAML frontmatter `name` + `description`）；`lany-plugin-authoring/references/` 为生成参考 |
| `src/cli/skills/stubs/<name>.md` + `stubs/_shared/cli-resolution.md` | 精简投影的源（11 个 stub + 共享 CLI 解析片段） |
| `generate-bundled-skill-guides.mjs`（`pnpm generate:bundled-skill-guides` / `verify:bundled-skill-guides`） | 读 guides + stubs → 写 `src/cli/skills/bundled-skill-guides.ts`（嵌入完整指南）**并**写 `skills/<name>/SKILL.md`（11 个精简投影） |
| `generate-plugin-authoring-skill-references.mjs`（`pnpm generate:plugin-authoring-skill-references` / `verify:plugin-authoring-skill-references`） | 从 `resources/plugins/{declarative,types}/*.d.ts` 与 `src/shared/plugins/**` 生成 `src/cli/skills/guides/lany-plugin-authoring/references/` |
| `generate-skill-bundle-manifest.mjs`（`pnpm generate:skill-bundle-manifest` / `verify:skill-bundle-manifest`） | 扫 `skills/<name>/SKILL.md` → 写 `resources/skills/current-manifest.json`、`released-digests.json`（sha256 台账，只增不改）**和** `src/main/skills/bundled-skill-install/bundled-skill-sources.ts` |
| `skill-stub-composition.mjs` | 把 `stubs/<name>.md` 与共享片段拼成 stub 投影；`SHARED_STUB_SOURCE = src/cli/skills/stubs/_shared/cli-resolution.md` |
| `src/shared/skills/bundled/bundled-skill-renames.json` | 新名 → 旧名数组（如 `lany-linear: ["orca-linear"]`）；`GUIDE_ALIASES` 从它读取 |
| `src/cli/skills/` | `bundled-skill-guides.ts`（生成）、`bundled-skill-guide-table.ts`、`skill-guide-get.ts`、`skill-guide-host-gate.ts`、`bundled-skill-install-command.ts`、`skills.ts`、`skills-cli-agent-aliases.ts`、`guides/`、`stubs/` |
| `src/main/skills/`（17 个子目录） | 安装 / 发现 / 打包 / 分享实现：`install`、`discovery`、`bundled-skill-install`、`package-download`、`package-archive`、`bundle-archive`、`filesystem`、`cloud`、`managed-remove`、`observability`、`provider-placement`、`providers`、`runtime-transfer`、`runtime-upload`、`sharing`、`skill-delete`、`transaction-state` |
| `check-changed-selection.mjs:141-153` | `skills/`、`src/cli/skills/{guides,stubs}` 改动 → 跑 guides `--check` 与 manifest 生成检查（两条）；`verify:plugin-authoring-skill-references` 在 `config/scripts/preflight/changed-checks/run-lint.mjs:62` |
| `config/scripts/workflow/source-routing/pr-package-test-paths.mjs:82,87` | `skills/`、`resources/skills/` 的包测试路径映射 |

## 3. 复刻步骤

1. 建 `src/cli/skills/guides/<name>.md`（11 篇）：frontmatter 写 `name` + `description`（触发条件 + 适用范围），正文写流程 / 命令 / 边界。
2. 建 `src/cli/skills/stubs/<name>.md` 与 `stubs/_shared/cli-resolution.md`：stub 只保留触发与精简步骤，共享片段由 `skill-stub-composition.mjs` 注入。
3. 在 `src/shared/skills/bundled/bundled-skill-renames.json` 登记新名 → 旧名数组（如 `lany-linear: ["orca-linear"]`）；`linear-tickets` 不走 renames，作为独立 canonical 条目保留。
4. 写 `generate-bundled-skill-guides.mjs`：校验 guide 列表与 canonical 名单一致、stub 列表与 `STUB_TOPICS` 一致 → 写 `src/cli/skills/bundled-skill-guides.ts` 与 `skills/<name>/SKILL.md`。
5. 写 `generate-plugin-authoring-skill-references.mjs`：从插件 typings / 契约源生成 `lany-plugin-authoring` 的 references；写 `generate-skill-bundle-manifest.mjs` 生成 `resources/skills/{current-manifest,released-digests}.json` 与 `src/main/skills/bundled-skill-install/bundled-skill-sources.ts`。
6. 建 `src/cli/skills/` 的读取 / 安装命令（`bundled-skill-guide-table.ts`、`skill-guide-get.ts`、`bundled-skill-install-command.ts` 等）与 `src/main/skills/` 的安装 / 发现 / 打包 / 分享管线（见 11 步骤 3）。
7. 在 `check-changed-selection.mjs` 把 `skills/` 与 `src/cli/skills/{guides,stubs}` 变更映射到两条检查（guides `--check`、manifest 生成检查），并把三条 `verify:*` 加进 `run-lint.mjs` 的 lint 清单。

## 4. 验收

- `pnpm verify:bundled-skill-guides`、`pnpm verify:skill-bundle-manifest`、`pnpm verify:plugin-authoring-skill-references` 全部 exit 0（2026-12-20 本工作区实测：第三条 exit 0；前两条分别报 `src/cli/skills/bundled-skill-guides.ts`、`resources/skills/current-manifest.json` stale —— 先跑对应 `pnpm generate:bundled-skill-guides` / `generate:skill-bundle-manifest` 再 verify）。
- 读 `src/cli/skills/bundled-skill-guides.ts`、`resources/skills/current-manifest.json`、`src/main/skills/bundled-skill-install/bundled-skill-sources.ts`，能看到 11 个 skill 条目；`ls skills/*/SKILL.md` 有 11 个。
- `pnpm test:skill-sharing:release` exit 0（`vitest run --config config/vitest.config.ts src/main/skills`）。

## 5. 约束 / 坑

- **别直接手改 `skills/<name>/SKILL.md`**：它是 `generate-bundled-skill-guides.mjs --write` 的产物；改 `src/cli/skills/guides/`（与 `stubs/`）后重新生成。`bundled-skill-guides.ts` 同理。
- 内置 skill 包**只含一个文本 `SKILL.md`**：manifest 生成器会拒绝缺 `SKILL.md` 或夹带其他文件的包；guide / stub 列表必须与 `CANONICAL_GUIDE_NAMES` / `STUB_TOPICS` 一一对应。
- 摘要台账只增不改：旧 `SKILL.md` 的哈希要一直留在 `released-digests.json`，否则已安装副本会被认不出。
- `linear-tickets` 是独立 canonical 条目（不会经 renames 合并到 `lany-linear`），保留勿删；`GUIDE_ALIASES` 只追加不删。
- 改 `src/cli/skills/{guides,stubs}` 或 `skills/` 后重跑 verify，否则 `check:changed` 会失败（`check-changed-selection.mjs:141-153` 跑 guides `--check` 与 manifest 生成检查两条）。
- 打包侧：`config/electron-builder.config.cjs` 的 asar 排除 `skills/**`；安装包带编译后的 `bundled-skill-guides.ts`、`bundled-skill-sources.ts` 与 `resources/skills/*.json`（见 21）。

## 6. 源码索引

- `src/cli/skills/guides/`、`src/cli/skills/stubs/`、`skills/`（11 个生成投影）
- `config/scripts/skills/bundle-generation/generate-bundled-skill-guides.mjs`
- `config/scripts/skills/bundle-generation/generate-skill-bundle-manifest.mjs`
- `config/scripts/skills/bundle-generation/generate-plugin-authoring-skill-references.mjs`
- `config/scripts/skills/bundle-generation/skill-stub-composition.mjs`
- `src/shared/skills/bundled/bundled-skill-renames.json`
- `src/cli/skills/bundled-skill-guides.ts`、`src/cli/skills/skills.ts`
- `resources/skills/current-manifest.json`、`resources/skills/released-digests.json`
- `src/main/skills/bundled-skill-install/bundled-skill-sources.ts`
- `src/main/skills/`（17 个子目录）
