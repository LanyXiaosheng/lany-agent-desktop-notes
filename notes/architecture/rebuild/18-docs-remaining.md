# 18 · 文档周边目录（docs/ 其余：styleguide · connectors · readme · assets · bug-reproductions · relay-region-correction · telemetry）

> 对应图 1：`docs/` 下除 `site/`、`reference/`、`schemas/`、`agents-md-refs/` 之外的目录与文件
> 复刻阶段：**5 治理** ｜ 前置：01（根 `README.md`）、15（文档站 / `STYLEGUIDE.md` / 生成物）
> 事实来源：2026-12-20 `ls docs`、`find docs/{styleguide,connectors,readme,assets,bug-reproductions,relay-region-correction,telemetry} -type f | wc -l`、读各目录首页、`package.json`（`check:readme-local-links`）、`.github/workflows/pr.yml:79,100`、`config/scripts/preflight/changed-checks/check-changed-selection.mjs:304`

## 1. 这一块解决什么

除文档站与参考文档外，`docs/` 还存放：设计细则（`styleguide/`）、连接器使用指南（`connectors/`）、多语言 README 与工程笔记（`readme/`）、图片与演示资产（`assets/`）、历史缺陷复现档案（`bug-reproductions/`）、relay 区域纠正的设计/验收文档（`relay-region-correction/`）、遥测 rollout 看板说明（`telemetry/`）、开发环境说明（`development.md`）。这些不进产品运行时，但都进仓库，并被 README、CI 与排障流程引用。

## 2. 目录与关键文件

| 路径 | 内容（实测） |
|---|---|
| `docs/styleguide/`（5 个 md） | `color.md`（颜色角色表；值在 `src/renderer/src/assets/main.css`）、`components.md`（组件原语规范）、`native-chat.md`（改 `src/renderer/src/components/native-chat/` 前读；`config/ast-grep/rules/native-chat-*.yml` 强制）、`ux-review-rubric.md`（界面评审输出格式）、`ux-rules.md`（规则依据）；都是 `docs/STYLEGUIDE.md` 的深入版 |
| `docs/connectors/`（2 个 md） | `feishu-lark-beta.md`（飞书/Lark 本地连接器 Beta 指南；凭据留在主机）、`telegram.md`（Telegram 连接器：一键托管 bot，出站 HTTPS 长轮询，消息不经 Lany Cloud） |
| `docs/readme/`（15 个 md） | 9 个翻译 README（`README.{es,fr,ja,ko,pt,ru,tr,uk,zh-CN}.md`）+ 6 篇工程笔记（`ci-runners.md`、`fleet-perf-gate.md`、`release-source-sharing.md`、`terminal-perf.md`、`unit-test-input-ownership.md`、`worktree-storage-maintenance.md`） |
| `docs/assets/`（34 个文件） | `claude-logo.svg`、`droid-logo.svg`、`readme-hero.jpg`、`readme-downloads.svg`、`readme-features/*.webp` + `.poster.jpg`（13 组功能演示）、`feature-wall/mobile-companion-app-showcase.gif` / `.jpg`、`star-history.png`、`wechat-qr.png` |
| `docs/bug-reproductions/`（53 个文件） | 顶层 2 篇（`daemon-async-io-stall.md`、`delayed-agent-launch.md`）+ 5 个子目录：`inline-reference-status/`（8）、`native-chat-tool-pairing/`（10）、`opencode2-form-created-kinds/`（4）、`opencode2-session-lineage/`（3）、`usage-scan-append/`（26） |
| `docs/relay-region-correction/`（6 个 md） | `RELAY-REGION-CORRECTION-{PLAN,IDLE-CUTOVER-PLAN,API,ACCEPTANCE,CHECKLIST,ROLLOUT}.md`：relay 区域自动纠正的设计、契约、验收与 rollout 记录（文档标注 2026-09-11 更新） |
| `docs/telemetry/bun-aot-rollout-dashboard.md` | PostHog 看板搭建说明，用于把 `experimentalBunAotRuntime` 从 Experimental 推到 100% |
| `docs/development.md`（65 行） | 补充 `.github/CONTRIBUTING.md`：Node 24 / pnpm / Bun 版本、各平台编译依赖、`pnpm dev` 的 profile 与端口（`LANY_DEV_INSTANCE`、`out/dev-instance.json`、`--shared-profile` / `--worktree-profile` / `--seed-profile`）、安装与构建（`pnpm install:release`、`pnpm build:mac`、Linux Docker clipboard helper）、排障（sourcemap、隔离 worker、typecheck 缓存） |
| `config/scripts/static-analysis/repository-layout/check-readme-local-links.mjs`（`pnpm check:readme-local-links`） | 检查根 `README.md` + `docs/readme/*.md` 的本地链接 / 图片目标是否存在（只看 tracked 文件）；已接入 `run-lint.mjs:63`、`check-changed-selection.mjs:304`、`.github/workflows/pr.yml:79,100` |

## 3. 复刻步骤

1. 先写根 `README.md` 与 `docs/readme/README.zh-CN.md`（再补 8 个语言翻译），图片放 `docs/assets/`。
2. 写 `check-readme-local-links.mjs`：扫描 `README.md` + `docs/readme/*.md`，对外链放行、对本地路径用 git tracked 文件验证；接进 `pr.yml`、lint 与 `check:changed`。
3. 写 `docs/development.md`：版本要求、安装命令、dev profile 规则与故障排查。
4. 写 `docs/styleguide/` 5 篇（color / components / native-chat / ux-rules / ux-review-rubric），每篇回链 `docs/STYLEGUIDE.md` 对应小节。
5. 写 `docs/connectors/` 使用指南（feishu-lark-beta、telegram），写明本地 / 远程 host 与凭据存放边界。
6. 有问题复现就建 `docs/bug-reproductions/`：一个问题一个 md 或子目录，写清版本、平台、步骤与附件。
7. 云端 relay 变更时把设计 / 契约 / 验收 / rollout 落进 `docs/relay-region-correction/`；遥测 rollout 看板说明放 `docs/telemetry/`。

## 4. 验收

- `pnpm check:readme-local-links` exit 0（输出 `README local link check passed.`）。
- `ls docs/readme/README.*.md` 有 9 个；`docs/styleguide/` 5 篇、`docs/connectors/` 2 篇、`docs/development.md` 存在。
- 根 `README.md` 与 `docs/readme/*.md` 里的 Markdown 本地链接 / 图片目标（脚本解析 Markdown 链接与 HTML `src` / `href`；反引号里的路径文本不在校验范围）全部存在。

## 5. 约束 / 坑

- `README.md` 与 `docs/readme/*.md` 的本地链接受 `check:readme-local-links` 强制；改完跑一次（CI 的 PR 也会跑）。
- `docs/styleguide/` 只解释角色与规范，token 规范源是 `docs/STYLEGUIDE.md` 与 `src/renderer/src/assets/main.css`；不要在这里发明新颜色 / 字号。
- `docs/relay-region-correction/` 是设计 / 验收历史文档，字段与协议以 `cloud/` 代码与 `cloud/packages/relay-contract/` 为准。
- `docs/bug-reproductions/` 是历史档案，别把其中旧版本号或旧结论当现状。
- 不要手改 `docs/reference` / `docs/schemas` 的生成物（见 15）；`docs/site` 的 `check:media`（`docs/site/scripts/check-media-budget.mjs`）只扫 `docs/site/public/` 与 `docs/site/content/docs/`（单图 ≤250 KB、总量 ≤3 MB、禁 gif/mp4 等），`docs/assets/` 不受它管。

## 6. 源码索引

- `README.md`、`docs/readme/`、`docs/assets/`
- `docs/development.md`、`docs/STYLEGUIDE.md`、`docs/styleguide/`
- `docs/connectors/`、`docs/bug-reproductions/`、`docs/relay-region-correction/`、`docs/telemetry/`
- `config/scripts/static-analysis/repository-layout/check-readme-local-links.mjs`
