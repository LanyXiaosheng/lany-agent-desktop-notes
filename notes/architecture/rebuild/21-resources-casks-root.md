# 21 · 打包资源、Homebrew Cask 与仓库根配置（resources/ · Casks/ · 根文件）

> 对应图 1：其他顶层 `resources/` · `Casks/` · `lany.yaml` · `AGENTS.md` · `README.md` · `LICENSE` · `components.json` · `opencode.json`
> 复刻阶段：**4 客户端（打包分发）** ｜ 前置：01（根配置）、05（Electron / 打包）、16（CI）
> 事实来源：2026-12-20 `ls resources`（134 个文件）、逐个 `find resources/<dir> -type f | wc -l`、读 `Casks/lany.rb` 与 `Casks/lany@rc.rb`（`ruby -c` 语法通过）、`config/electron-builder.config.cjs`、`.github/workflows/homebrew-bump.yml`、根文件实体内容

## 1. 这一块解决什么

`resources/` 是随安装包分发的静态资产：图标与 entitlements、三平台启动 shim、第三方许可、通知音、引导 / 功能演示素材、内置插件与 Skill 清单、原生辅助脚本。`Casks/` 是 Homebrew 分发的两个 cask（稳定版 `lany` 与预发布 `lany@rc`）。其余根文件是仓库入口与通用配置（`README.md`、`AGENTS.md`、`LICENSE`、`lany.yaml`、`components.json`、`opencode.json`）。

## 2. 目录与关键文件

| `resources/` 子目录 | 文件数 | 内容（实测） |
|---|---|---|
| `build/` | 5 | `icon.icns`、`icon.ico`、`icon.png`、`entitlements.mac.plist`、`entitlements.computer-use.mac.plist`；electron-builder 的 `buildResources: 'resources/build'` |
| `icon-source/` | 4 | `icon.icon`（Icon Composer 工程）、`generate.sh`、`generate-bundle-icon.sh`；`pnpm build:icons` → `bash resources/icon-source/generate.sh`（需 `xcrun actool` + ImageMagick） |
| `app-icons/` | 3 | `lany-blue.png`、`lany-watercolor.png`、`lany-watercolor-mac.png` |
| `plugins/` | 37 | `declarative/`（`lany.d.ts`、`lany-components*.d.ts`、`lany-runtime.mjs`、`lany-test-hooks.mjs`、`lany-test-register.mjs`、`lany-testing.mjs`）、`launch/`（`bundled-plugins.json`、`lany-marketplace.json` 及内置插件目录）、`types/`（`lany-frame.d.ts`、`lany-host.d.ts`、`lany-services.d.ts`、`lany-testing.d.ts`、`lany-worker.d.ts`） |
| `skills/` | 2 | `current-manifest.json`、`released-digests.json`（`generate:skill-bundle-manifest` 生成，见 19） |
| `native-chat-visuals/` | 2 | `.claude-plugin/plugin.json`、`skills/lany-chat-visuals/` |
| `onboarding/feature-wall/` | 37 | 36 个 `tile-*` 素材（`webp` / `.poster.jpg` / `.recorded-at.json`）+ `.gitkeep` |
| `notification-sounds/` | 9 | `beep`、`blip`、`blop`、`bong`、`clack`、`ding`、`sonar`、`thump`、`two-tone`（`.mp3`） |
| `licenses/` | 16 | 第三方许可：`emojibase-data`、`gitlab-emoji-names`、`heic-to`、`ripgrep`、`scowl`、`shadcn` |
| `tray/` | 2 | `lany-menu-barTemplate.png`、`lany-menu-barTemplate@2x.png` |
| `notebook/` | 1 | `kernel-bridge.py` |
| `darwin/`、`linux/`、`win32/` | 1 / 3 / 1 | `darwin/bin/lany`、`linux/bin/lany-ide`、`linux/packaging/{after-install.sh,after-remove.sh}`、`win32/bin/lany.cmd`（平台启动 shim） |

- 根级散文件：`logo.svg`、`ghostty.svg`、`icon.png`、`icon-dev.png`、`icon-dev-mac.png`、`claude.webp`、`gremlin.webp`、`opencode.webp`、`minimax-icon.svg`、`gwindows_logo.svg`、`openclaude-logo.png`（合计 11 个）。
- 打包接线（`config/electron-builder.config.cjs`）：`buildResources: 'resources/build'`；`files` 包含 `resources/**`；`extraResources` 复制 `resources/onboarding/feature-wall`、`resources/skills`、`resources/native-chat-visuals`、`resources/plugins/launch`、`resources/plugins` 与三平台 bin；asar 排除这些源目录与 `examples/`、`Casks/`、`docs/`、`mobile/`、`native/`、`skills/`、`tests/`、`notes/` 等，避免重复打包。

| Casks / 工作流 | 内容（实测） |
|---|---|
| `Casks/lany.rb` | 稳定版 cask `lany`：`version "1.3.24"`；从 GitHub release `lany-macos-#{arch}.dmg` 下载；`app "Lany Agent.app"`；`binary "#{appdir}/Lany Agent.app/Contents/Resources/bin/lany"`；`depends_on macos: :ventura`；preflight 拒绝 macOS 13.0–13.3；`zap trash` 清 `~/.lany` 与 `~/Library/{Application Support/Lany,Caches/com.lany.agent...}` |
| `Casks/lany@rc.rb` | RC cask `lany@rc`：`version "1.4.36-rc.3"`；livecheck 按 `-rc.N` tag 匹配 prerelease；`conflicts_with cask: "lany"` |
| `.github/workflows/homebrew-bump.yml` | 按 release tag 下载 DMG 重算 sha256 并更新 cask；由 `release-cut` 的 `workflow_call` 或手动触发；当前受仓库变量 `LANY_RELEASE_BOT_ENABLED == 'true'` 门控（注释：等 Lany 有自己的 GitHub App 与 tap 仓库） |

| 根文件 | 作用（实测） |
|---|---|
| `README.md` | 项目入口：简介、个人定制亮点（品牌 / 主题 / 中文体验）、本地开发与构建命令、致谢与许可；引用 `resources/logo.svg`；翻译在 `docs/readme/`（见 18）；本地链接受 `pnpm check:readme-local-links` 校验 |
| `AGENTS.md`（60 行） | agent 协作硬规则：不抢焦点（`LANY_BACKGROUND_LAUNCH=1`；禁 `show()` / `showInactive()` / `bringToFront()` / `app.focus()`）、本地只跑改动、禁裸 `tsc`、推送前 `pnpm check:changed`、禁 `--no-verify`、测试反模式、设计系统、跨平台 / 远程 / 移动 / 文件夹工作区一等公民、git 规矩（详见 16） |
| `LICENSE`（25 行） | MIT License：Copyright (c) 2026 LanyXiaosheng；原始上游作品 Copyright (c) 2026 Lovecast Inc. (stablyai/orca)；附个人学习 / 研究、非商用声明 |
| `lany.yaml`（4 行） | `scripts.setup`：`node config/scripts/development/setup/run-internal-dev-setup.mjs` + `pnpm install` |
| `components.json`（21 行） | shadcn 配置：`style: new-york-v4`、`tailwind.css: src/renderer/src/assets/main.css`、`baseColor: neutral`、`cssVariables: true`、`tsx: true`、别名 `@/components`、`@/components/ui`、`@/lib`、`@/hooks`；`utils` 指向 `@/lib/class-names`（`src/renderer/src/lib/class-names.ts`） |
| `opencode.json`（37 行） | opencode 配置：权限（`*.env` 为 `ask`、外部目录 `ask`）；`lsp.lany-typescript` 指向 `config/scripts/typecheck/language-server/agent-typescript-lsp.mjs`；MCP `lany-component-fixtures` 加载 `config/scripts/component-fixtures/fixtures-mcp-server.mjs` |

## 3. 复刻步骤

1. 建 `resources/` 资产树：`build/`（entitlements + 三格式图标）、`icon-source/`（Icon Composer 工程 + 生成脚本）、`app-icons/`、`tray/`、`notification-sounds/`、`onboarding/feature-wall/`、`licenses/`、`notebook/kernel-bridge.py`、`native-chat-visuals/`、`plugins/{declarative,types,launch}/`、`skills/` 与三平台 `bin/`。
2. 写 `resources/icon-source/generate.sh`（`xcrun actool` 跑 `icon.icon` 生成 `.icns`/`.png` 到 `resources/build/` 与 `resources/`）并接 `pnpm build:icons`。
3. 写 `config/electron-builder.config.cjs`：`buildResources: 'resources/build'`、各 `extraResources`、asar 排除（不重复打包已由 extraResources 复制的目录）与 `!examples`/`!Casks` 等排除；三平台 shim 走 `extraResources` 并保留可执行权限。
4. 写 `Casks/lany.rb` 与 `Casks/lany@rc.rb`，再写 `.github/workflows/homebrew-bump.yml` 按 release tag 更新版本 / sha256（自有 GitHub App 与 tap 就绪后把 `LANY_RELEASE_BOT_ENABLED` 置 `true`）。
5. 写根文件：`README.md`、`LICENSE`、`AGENTS.md`、`lany.yaml`、`components.json`、`opencode.json`；翻译 README 放 `docs/readme/`（见 18）。
6. 跑 `pnpm check:readme-local-links`、`ruby -c Casks/lany.rb`、`ruby -c Casks/lany@rc.rb`（`ruby -c` 只检查第一个文件，分开跑）；有平台工具链时跑 `pnpm build:unpack` 检查包内 `resources/` 布局。

## 4. 验收

- `ls resources/build/icon.icns resources/darwin/bin/lany resources/licenses resources/plugins/types resources/skills/current-manifest.json` 均存在。
- `pnpm check:readme-local-links` exit 0（2026-12-20 实测通过）。
- `ruby -c Casks/lany.rb` 与 `ruby -c Casks/lany@rc.rb` → `Syntax OK`（2026-12-20 实测）。
- macOS 且装有完整 Xcode（提供 `xcrun actool`；仅 Command Line Tools 不够）+ ImageMagick 时 `pnpm build:icons` exit 0，`resources/build/icon.icns` 更新。
- `pnpm build:unpack` 后安装包 `Resources/` 含 extraResources 各项、不含 `examples/` / `Casks/`（需整包构建，复刻时执行）。

## 5. 约束 / 坑

- `examples/` 与 `Casks/` 不进安装包；已经被 `extraResources` 复制的 `resources/*` 不要再进 asar（`electron-builder.config.cjs` 有对应排除，避免体积膨胀）。
- 改图标先改 `resources/icon-source/icon.icon` 再跑 `pnpm build:icons`，别手改 `.icns` / `.ico`。
- 平台 shim（`resources/{darwin,linux,win32}/bin`）在 asar 外，注意可执行权限与路径（macOS `binary` 指向 `Contents/Resources/bin/lany`）。
- `resources/skills/*.json` 是生成物（见 19）；`resources/plugins/declarative/*.d.ts` 与 `types/*.d.ts` 随插件 API 与 `generate:plugin-authoring-skill-references` 同步（见 19、20）。
- `lany@rc` 与 `lany` 互斥（`conflicts_with`）；`homebrew-bump.yml` 受 `LANY_RELEASE_BOT_ENABLED` 门控，未开启时 cask 需手动更新。
- `components.json` 的 `utils` 别名是 `@/lib/class-names`（不是 `@/lib/utils`）；`opencode.json` 把 `*.env` 设为 `ask`，别改成放行。

## 6. 源码索引

- `resources/`、`Casks/lany.rb`、`Casks/lany@rc.rb`
- `config/electron-builder.config.cjs`、`config/scripts/development/setup/run-internal-dev-setup.mjs`
- `.github/workflows/homebrew-bump.yml`
- `README.md`、`AGENTS.md`、`LICENSE`、`lany.yaml`、`components.json`、`opencode.json`
- `resources/icon-source/generate.sh`
