# 20 · 示例插件（examples/plugins/）

> 对应图 1：其他顶层 `examples/plugins/`（6 个示例插件 + 1 个安全测试夹具）
> 复刻阶段：**2 核心（扩展体系）** ｜ 前置：02（插件 manifest schema）、11（插件宿主与四档 `execution`）｜ 参考：15（插件参考文档）
> 事实来源：2026-12-20 `find examples -type f`（43 个文件）、逐个读 `examples/plugins/*/lany-plugin.json`、`config/electron-builder.config.cjs`（`!examples` 排除）、`package.json`（`validate:plugin`），并实测 `validate:plugin examples/plugins/hello-lany` exit 0

## 1. 这一块解决什么

`examples/plugins/` 是插件作者的最小可运行样例，也是插件宿主 / 组件面板的活文档：覆盖四档 `execution` 中的三档（`data`、`sandboxed-ui`、`trusted-worker`），从静态 HTML 面板到免构建 TSX、预构建 TSX、worker + 面板协作、组件全家桶与语法高亮包。另有 `test-fixtures/hostile-panel/` 作为对抗性安全夹具，**绝不打进安装包**。

## 2. 目录与关键文件

| 示例目录 | `execution` | 关键文件 | 展示什么 |
|---|---|---|---|
| `hello-lany/` | `trusted-worker` | `examples/plugins/hello-lany/lany-plugin.json`、`examples/plugins/hello-lany/main.mjs`、`examples/plugins/hello-lany/panel.html` | 单插件同时有面板（`panels[0].entry: panel.html`）、worker 命令 `hello-ping`、事件订阅 `workspace.created` / `agent.status.changed`、capabilities `workspace:read` / `notifications:show` / `storage:own` / `agent:read` |
| `hello-tsx/` | `sandboxed-ui` | `examples/plugins/hello-tsx/lany-plugin.json`、`examples/plugins/hello-tsx/src/panel.tsx`、`examples/plugins/hello-tsx/src/todo-list.tsx`、`examples/plugins/hello-tsx/src/todos.ts` | 免构建 TSX 面板：Lany 加载时转译，无 `dist`；`ui: components` |
| `hello-components/` | `sandboxed-ui` | `examples/plugins/hello-components/lany-plugin.json`、`examples/plugins/hello-components/src/panel.tsx`、`examples/plugins/hello-components/build.mjs`、`examples/plugins/hello-components/dist/panel.js` | 预构建组件面板（persisted state、列表、输入、开关、按钮）；入口指向 `dist/panel.js` |
| `hello-worker-panel/` | `trusted-worker` | `examples/plugins/hello-worker-panel/lany-plugin.json`、`examples/plugins/hello-worker-panel/worker/main.mjs`、`examples/plugins/hello-worker-panel/src/panel.tsx`、`examples/plugins/hello-worker-panel/src/protocol.ts`、`examples/plugins/hello-worker-panel/src/todo-list.tsx`、`examples/plugins/hello-worker-panel/src/todos.ts` | 免构建 TSX 面板 + 自己的 worker：request/post 协议、storage-backed atom、`settings` 项（`celebrate` 布尔）、agent 事件；类型集中在 `protocol.ts` |
| `components-gallery/` | `sandboxed-ui` | `examples/plugins/components-gallery/lany-plugin.json`、`examples/plugins/components-gallery/src/panel.tsx`、`examples/plugins/components-gallery/src/layout.tsx`、`examples/plugins/components-gallery/src/forms.tsx`、`examples/plugins/components-gallery/src/data.tsx`、`examples/plugins/components-gallery/src/files.ts`、`examples/plugins/components-gallery/src/content.tsx`、`examples/plugins/components-gallery/assets/logo.png` | 组件面板全家桶：forms、`Box` 布局、分页 Table、懒加载 Tree、Markdown、代码与图片 |
| `lany-gleam-syntax/` | `data` | `examples/plugins/lany-gleam-syntax/lany-plugin.json`、`examples/plugins/lany-gleam-syntax/syntaxes/gleam.tmLanguage.json`、`examples/plugins/lany-gleam-syntax/syntaxes/language-configuration.json` | 纯数据语言包（Gleam 语法高亮，扩展名 `.gleam`）；manifest 带 `$schema` 指向 `docs/schemas/plugins/lany-plugin.v2.schema.json` |
| `test-fixtures/hostile-panel/` | — | `examples/plugins/test-fixtures/hostile-panel/lany-plugin.json`、`examples/plugins/test-fixtures/hostile-panel/panel.html` | 对抗性恶意夹具（验证宿主隔离 / 校验）；只用于测试 |

共同事实：所有示例 manifest 均为 `manifestVersion: 2`；`sandboxed-ui` / `trusted-worker` 写 `pluginApi: 1`，`data`（`lany-gleam-syntax`）按规则不写 `pluginApi`；`engines.lany` 约束到 `>= 1.4.24x`（各例略有不同）；共 43 个文件（排除 `node_modules`）。

| 校验 / 打包接线 | 作用（实测） |
|---|---|
| `config/scripts/plugin-authoring/content-validation/validate-plugin-files.mjs`（`pnpm validate:plugin <plugin dir | lany-plugin.json>...`） | 严格校验 manifest、声明的产物、安装内容、host-call 与 strict artifact 规则；仓库示例可直接跑 |
| `config/electron-builder.config.cjs`（`!examples{,/**/*}` 与注释） | 示例无运行时消费者且包含 hostile-panel，**不进安装包**（只 ship `resources/plugins/launch`） |

## 3. 复刻步骤

1. 先有 02 的 `src/shared/plugins/manifest/plugin-manifest.ts` 与生成的 `docs/schemas/plugins/lany-plugin.v2.schema.json`。
2. 建 `hello-lany/`：manifest（`trusted-worker`、`main: main.mjs`、`panels` / `commands` / `events` / `capabilities`）+ `main.mjs` + `panel.html`。
3. 建 `hello-tsx/` 与 `hello-components/`：`sandboxed-ui` + `ui: components`；前者入口直接指 `examples/plugins/hello-tsx/src/panel.tsx`（免构建），后者加 `build.mjs` 产出 `dist/panel.js`。
4. 建 `hello-worker-panel/`：`trusted-worker` + 免构建 TSX 面板 + 共享 `examples/plugins/hello-worker-panel/src/protocol.ts` + `settings` 声明。
5. 建 `components-gallery/`（组件综合样例）与 `lany-gleam-syntax/`（`data` 语法包，含 tmLanguage 与 language-configuration）。
6. 建 `test-fixtures/hostile-panel/` 恶意夹具；确认 `electron-builder.config.cjs` 排除 `examples/**`。
7. 每个示例跑 `pnpm validate:plugin examples/plugins/<name>`，确认 exit 0。

## 4. 验收

- `pnpm validate:plugin examples/plugins/hello-lany` exit 0（2026-12-20 实测通过）。
- `find examples/plugins -name lany-plugin.json | wc -l` = 7（6 个示例 + 1 个夹具）。
- 打包产物里没有 `examples/`（`config/electron-builder.config.cjs` 的 `!examples` 生效）。
- 每个示例的 `execution` 与入口存在：`hello-lany/main.mjs`、`hello-tsx/src/panel.tsx`、`hello-components/dist/panel.js`、`hello-worker-panel/worker/main.mjs`、`components-gallery/src/panel.tsx`、`lany-gleam-syntax/syntaxes/gleam.tmLanguage.json`。

## 5. 约束 / 坑

- 示例永远不进安装包（`!examples{,/**/*}`）；`test-fixtures/hostile-panel` 是恶意样例，不能 ship。
- 免构建 TSX 只需 `execution: sandboxed-ui` + `ui: components` + `entry: src/panel.tsx`；别为样例加打包步骤。
- `trusted-worker` 需要 `main` 入口与显式 `capabilities`；能跑 Node worker 的权限只给可信插件（四档权限见 11）。
- manifest 用 `manifestVersion: 2`；需要调用 host API 的 `sandboxed-ui` / `trusted-worker` 写 `pluginApi: 1`，`data` / `declarative` 禁止写 `pluginApi`（规则 `src/shared/plugins/manifest/plugin-manifest-v2-rules.ts`）；`$schema` 可指向 `docs/schemas/plugins/lany-plugin.v2.schema.json`（生成物，见 15）。
- 改 manifest 字段先改 02 的 schema 并跑 `pnpm generate:plugin-schemas`，再跑示例校验。

## 6. 源码索引

- `examples/plugins/hello-lany/`、`examples/plugins/hello-tsx/`、`examples/plugins/hello-components/`
- `examples/plugins/hello-worker-panel/`、`examples/plugins/components-gallery/`、`examples/plugins/lany-gleam-syntax/`
- `examples/plugins/test-fixtures/hostile-panel/`
- `config/scripts/plugin-authoring/content-validation/validate-plugin-files.mjs`
- `config/electron-builder.config.cjs`
