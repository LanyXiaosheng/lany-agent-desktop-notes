# 15 · 文档站与参考文档（docs/site · docs/reference · docs/schemas）

> 对应图 1：`docs/`（`site/` · `reference/` · `schemas/` · `STYLEGUIDE.md` · `agents-md-refs/`）
> 复刻阶段：**5 治理** ｜ 前置：01（根 workspace） ｜ 生成物依赖 02（插件 manifest）
> 事实来源：2026-12-20 读 `docs/site/README.md`、`docs/site/package.json` scripts、`ls docs/site/content/docs`、`ls docs/site/scripts`、`ls docs/reference/plugin-*.md`、读 `src/shared/plugins/manifest/plugin-json-schema.ts:65-80`

## 1. 这一块解决什么

- `docs/site/`：产品文档站（Next.js + Fumadocs），对外服务在 `/docs`（`agent.lanyxiaosheng.com/docs`）；是**自包含 Next.js 应用**，刻意不是根 monorepo 的 workspace 成员。
- `docs/reference/`、`docs/schemas/`：插件 manifest / host API / 主题 token 的参考与 JSON Schema（其中一部分是生成物）。
- `docs/STYLEGUIDE.md`：所有 UI 工作的规范（设计系统、token、组件选择）。
- `docs/agents-md-refs/`：给 agent 看的专题参考（如 `cross-platform-support.md`、`test-antipatterns.md`、`git-workflow.md`、`component-fixtures.md`）。

## 2. 目录与关键文件

| 路径 | 作用（实测） |
|---|---|
| `docs/site/package.json` | 独立包 `@lany/docs`；scripts：`dev`（`next dev --port 3004`）、`build`、`start`、`lint`、`check:media`（`scripts/check-media-budget.mjs`）、`check:seo`（`scripts/check-seo.mjs`）、`check`（media + seo + lint + `tsc --noEmit`）、`postinstall` / `prebuild`（`fumadocs-mdx`） |
| `docs/site/README.md` | 说明：自包含 Next.js app，刻意不是根 workspace 成员（装 Electron 依赖时不拉 Next/Fumadocs）；Node.js 24；本地 `pnpm dev` 后开 `http://localhost:3004/docs` |
| `docs/site/{next.config.ts,source.config.ts,versioning.config.ts,vercel.json,postcss.config.mjs,tsconfig.json,pnpm-lock.yaml,pnpm-workspace.yaml}` | Next / Fumadocs / 版本化 / Vercel 配置，自己的 lockfile |
| `docs/site/content/docs/` | MDX 内容：`index.mdx`、`install.mdx`、`first-session.mdx`、`agents/`（含 `supported.mdx`）、`bots/`、`browser/`、`cli/`、`plugins/`、`recipes/`、`remote-servers.mdx`、`ssh.mdx`、`terminal.mdx`、`wsl-hosts.mdx`、`troubleshooting.mdx`、`settings.mdx`、`model/`、`review/`、`editing/` … |
| `docs/reference/` | 参考文档：`plugin-authoring.md`、`plugin-catalog.md`、`plugin-declarative-ui.md`、`plugin-host-api.md`、`plugin-isolated-frames.md`、`plugin-listing-policy.md`、`plugin-manifest.md`、`plugin-syntax.md`、`plugin-theme-tokens.md`、`plugin-themes.md` 等——其中 **manifest / catalog / host-api / theme-tokens 这 4 个是生成物** |
| `docs/schemas/` | JSON Schema（`docs/schemas/plugins/*.json` 由生成器产出） |
| `docs/STYLEGUIDE.md` | UI 设计规范（必读）；token 的规范源是 `src/renderer/src/assets/main.css`，原语是 `src/renderer/src/components/ui/` |
| `docs/agents-md-refs/` | `cross-platform-support.md`、`test-antipatterns.md`、`git-workflow.md`、`component-fixtures.md` 等 |
| `.github/workflows/docs.yml` | 文档站 CI（稳定 tag 门控） |

## 3. 复刻步骤

1. 写 `docs/STYLEGUIDE.md`：先定角色（布局/颜色/字号/间距/组件选择），token 指向 `src/renderer/src/assets/main.css`。
2. 建 `docs/site/` 独立项目：`package.json`（`@lany/docs`，Node 24）、`pnpm install`（自己的 lockfile）、`next.config.ts` + `source.config.ts`（Fumadocs）、`content/docs/index.mdx`；`dev` 端口 3004。
3. 写内容：`content/docs/**/*.mdx`（install → first-session → 各功能域 → troubleshooting）。
4. 生成参考：在 02 的 `src/shared/plugins/manifest/plugin-json-schema.ts` 里用 `pluginSchemaGeneratedFiles()` 声明 4 个 `docs/reference/plugin-*.md` + `docs/schemas/plugins/*.json`；跑 `pnpm generate:plugin-schemas`（`config/scripts/plugin-authoring/generated-contracts/generate-plugin-schemas.mjs`）。
5. 加检查脚本 `docs/site/scripts/check-seo.mjs`、`check-media-budget.mjs`，接到 `pnpm check` 与 `.github/workflows/docs.yml`。
6. 写 `docs/agents-md-refs/*`（跨平台、测试反模式、git 工作流、组件 fixture 等）。

## 4. 验收

- `cd docs/site && pnpm check` exit 0（media + seo + lint + tsc）。
- `cd docs/site && pnpm dev` → `http://localhost:3004/docs` 能打开。
- `ls docs/schemas/plugins/*.json docs/reference/plugin-manifest.md` 存在，且 `pnpm generate:plugin-schemas` 后无意外 diff。

## 5. 约束 / 坑

- **不要手改生成物**：`docs/schemas/plugins/*.json` 与 4 个 `plugin-*.md`（manifest / catalog / host-api / theme-tokens）；其余 `plugin-*.md` 是手写。
- `docs/site` 独立安装、独立 lockfile、独立 CI；别把它拉进根 workspace。
- 改 UI 前先读 `docs/STYLEGUIDE.md`；文档里引用截图/媒体注意 `check-media-budget` 限制。
- 文档站 URL 形状 `/docs`（与产品官网同域 `agent.lanyxiaosheng.com`）。

## 6. 源码索引

- `docs/site/README.md`
- `docs/site/package.json`
- `src/shared/plugins/manifest/plugin-json-schema.ts:65-80`
- `docs/STYLEGUIDE.md`
- `.github/workflows/docs.yml`
