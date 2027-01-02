# 09 · 扩展平台：Plugins、Skills、MCP 与工具面（Browser / Computer-Use / Speech）

> **本章吃透目标**：完整掌握 Lany 的三大扩展体系（声明式/Worker 插件宿主 + 安全防逃逸、11 个内置 Skill 的 Thin Stub 投影与防覆盖安装、MCP Server 多 Agent 发现与 `/mcp` 鉴权面板）以及三大内置工具面（嵌入式 Chromium + CDP 拾取、三端原生 Computer-Use、国内镜像并行分片 STT 语音模型下载）。

---

## 1. 核心工程问题（Why）

扩展生态是平台能长大的前提，但一旦开放第三方代码与外部工具，马上要回答四个硬问题：
1. **恶意插件怎么关进笼子**：如果第三方 UI 插件尝试 `fetch()` 外泄用户代码、通过 `<img>` 信标偷数据、或劫持 `window.top` 跳转，怎么拦？
2. **内置 Skill 升级与用户定制冲突**：App 升级更新了内置 Skill，如何只自动更新“用户没动过的 Lany 原版”，绝不覆盖用户改过的文件？
3. **十几个 Agent 各自一套 MCP 配置**：Claude、Codex、Cursor、Grok 各自存各自的 MCP JSON，怎么统一管理、导入、并按工作区/Agent 粒度开关？
4. **工具面跨端且国内可用**：Headless `lany serve` 下没有可见窗口怎么跑嵌入式浏览器？三端操作系统怎么做 UI 自动化？国内下载几百 MB 的 HuggingFace 语音识别模型断流极慢怎么破？

---

## 2. 插件宿主与安全隔离（`src/main/plugins/`, `src/shared/plugins/`, `examples/plugins/`）

### 2.1 三类执行形态与安全边界
从 `examples/plugins/` 的 7 个实测样例可直接看清全部插件形态：
- **`data`（纯数据）**：如 `lany-gleam-syntax`（TextMate 语法与语言配置），零代码执行；
- **`sandboxed-ui`（沙箱 UI）**：如 `components-gallery`、`hello-tsx`、`hello-components`，仅在受控自定义协议帧中运行；
- **`trusted-worker`（受信任 Worker）**：如 `hello-lany`、`hello-worker-panel`，除面板外还在独立 Node 子进程跑业务逻辑，声明所需 capabilities（`workspace:read`、`notifications:show`、`storage:own`、`agent:read`）。

### 2.2 核心隔离与校验机制（精准溯源）
1. **独立 Worker 进程与并发/空闲回收**（`src/main/plugins/workers/plugin-host-entry.ts:1-94`、`plugin-worker-manager.ts:57-160`）：
   - `plugin-host-entry.ts` 以 `ELECTRON_RUN_AS_NODE` 独立启动，走结构化 JSON IPC，Windows 上附父进程 watchdog（`startWindowsPluginWorkerParentWatchdog`）防僵尸；
   - `PluginWorkerManager` 用 `PluginWorkerSlots` 限制最大活跃 Worker 数（`PLUGIN_WORKER_MAX_ACTIVE_DEFAULT`）、用 `PluginWorkerIdleClock`（`PLUGIN_WORKER_IDLE_REAP_MS`）自动回收空闲插件，并经 `runPluginWorkerRestartLoop` 监管重启。
2. **`lany-plugin-frame://` 协议与完整性校验**（`src/main/plugins/panels/plugin-frame-protocol.ts:107-150`、`plugin-declarative-content-integrity.ts:12-47`）：
   - 每个会话分区分配独立 `lany-plugin-frame://<frameKey>/<path>`；
   - 渲染前执行 `verifyPluginFrameTree` 校验文件摘要，对免构建 `.ts/.tsx/.mts/.jsx` 面板实时编译（`createPluginSourceModuleCompiler`），并自动注入声明式运行时 `resources/plugins/declarative/lany-runtime.mjs`；
   - 任何声明式贡献（`vmRecipes`、快捷键、MCP server）在生效前都须通过 `verifyDeclarativePluginContent` 哈希复验。
3. **沙箱 SDK 门面**（`src/shared/plugins/declarative/runtime/declarative-sdk.ts:24-128`）：
   - `createLanySdk()` 仅暴露严格受限的 `lany` API：`host.call`（带 `timeoutMs`/`signal`）、`host.has`、`api.major/minor`、`env.locale/theme`、`shell.openExternal`、`files.saveAs`、`on`（屏蔽保留事件）。
4. **对抗性安全夹具 `hostile-panel`**（`examples/plugins/test-fixtures/hostile-panel/`）：
   - 仓库自带「恶意插件」测试夹具（`execution: "sandboxed-ui", capabilities: []`），自动化 E2E 实测其发动 `fetch()` 外泄（被 `connect-src 'none'` 拦截）、`<img>` 信标（被 `img-src data:` 拦截）、`window.top`/表单/meta-refresh 逃逸跳转、bridge 消息洪水与死循环攻击时均无法突破沙箱！

---

## 3. Skills 管线：Thin Stub 投影与防覆盖自动更新

- **11 个规范内置 Skill**（`skills/`）：`jira-tickets`、`lany-cli`、`lany-computer-use`、`lany-emulator`、`lany-emulator-android`、`lany-jira`、`lany-linear`、`lany-per-workspace-env`、`lany-plugin-authoring`、`linear-tickets`、`orchestration`。
- **为什么搞「Thin Stub 投影」？**（`config/scripts/skills/bundle-generation/generate-bundled-skill-guides.mjs:15-115`）：
  - 如果把 11 份几千字的完整 Skill 直接拷进每个 Agent 的全局 prompt 目录，会极大浪费上下文窗口且升级易过期；
  - 生成器保留与完整指南**逐字节一致的 YAML frontmatter**，正文则展开为精简引导 stub（引用 `src/cli/skills/stubs/_shared/cli-resolution.md`），告诉 Agent 仅在真正触发时执行 `LANY skills get <name>` 拉取当前版本精确匹配的完整指南！
- **只追加历史摘要防覆盖**（`generate-skill-bundle-manifest.mjs:10-120`、`src/main/skills/bundled-skill-install/bundled-skill-installation.ts:24-44`）：
  - 生成 `resources/skills/current-manifest.json`（v3）、**只追加不删除的 `resources/skills/released-digests.json`**（历史版本 SHA-256 库）及 `bundled-skill-sources.ts`；
  - `installBundledSkills(input, planDigest)` 严格按预览摘要执行；
  - `autoUpdateInstalledBundledSkills()` 在更新前计算磁盘文件的 SHA-256——**只有哈希命中 `releasedDigests`（证明是 Lany 历代原版且用户未魔改）的文件才会自动覆写升级**，用户修改过的副本一律不动！

---

## 4. MCP Servers 统一治理（`src/shared/mcp-servers/`, `src/main/mcp-servers/`）

1. **多维度作用域 Schema**（`src/shared/mcp-servers/mcp-servers.ts:18-128`）：
   - 同时支持 HTTP（`url`）与 Stdio（`command`/`args`/`env`/`sharedProcess`）；
   - 通过 `agentsOff` 精细屏蔽 10 大 Agent（`claude`/`codex`/`opencode`/`copilot`/`pi`/`amp`/`grok`/`cursor`/`droid`/`antigravity`），通过 `McpServerWorkspacesSchema`（`{ later, on, off }`）按仓库或 `folder:<id>` 控制启停；其中 `MCP_FILE_AGENTS`（`grok`/`cursor`/`droid`/`antigravity`，`:65`）自动镜像写入对应配置文件。
2. **宿主机存储、启动快照与自动导入**（`src/main/mcp-servers/`）：
   - `mcp-host-list.ts:1-160` 维护宿主机统一列表、稳定 `id` 与凭据指纹（`botToolCredentialsFingerprint`）；
   - `session-mcp-launch.ts:75-120` 合并 Bot 专属工具与宿主机列表，记录 `SessionLaunchedTools`（`bot`/`host` 摘要与 `epoch`），以便检测会话中途 MCP 配置变更；
   - `agent-configs/agent-mcp-import.ts:1-120` 扫描各 Agent 自有配置、按 URL/命令去重合并（`agentMcpServerMergeKey`），支持 `Copy` 或 `Move`（**先写宿主机列表成功，再删各 Agent 原配置**，防中途失败丢数据）。
3. **Native Chat 深度融合**：
   - `/` 补全选择器和 `/mcp` 托盘（`use-native-chat-mcp-picker-servers.ts:39-100`、`NativeChatMcpTray.tsx:55-120`）实时计算每个服务器对当前会话的状态（`ready` / `signed-in` / `needs-sign-in` / `key-missing` / `disabled`），并可一键拉起系统浏览器走 OAuth 登录（`openSignInPage`）。

---

## 5. 三大内置工具面：Browser、Computer-Use 与 Speech

### 5.1 嵌入式浏览器与 CDP Element Grab（`src/main/browser/`）
- **在线/无头双后端**（`browser-backend.ts:1-22`、`offscreen-browser-backend.ts:34-120`）：桌面复用渲染层 webview；`lany serve` 无头环境由 `OffscreenBrowserBackend` 托管隐藏 `BrowserWindow` 并支持 `idleFreeMs` 空闲页回收与 Profile 切换。
- **Agent 操控桥**（`guest-lifecycle/manager/browser-manager.ts:12-77`、`agent-browser/agent-browser-bridge.ts:33-120`）：`AgentBrowserBridge` 将 `agent-browser` CLI 指令排入目标队列，直通 CDP 管理 Cookie（`sendGuestCdpCommand`）和视口尺寸（`Emulation.setVisibleSize`）。
- **双通道 DOM 拾取器**（`element-grab/grab-guest-execution.ts:18-130`）：在 guest `WebContents` 内分 `script` 与 `selection` 两条串行车道执行拾取脚本，遇页面跳转或取消自动 `retireGrabOverlay` 清理高亮层。

### 5.2 三端 Computer-Use 原生架构（`src/main/computer/` & `native/computer-use-*`）
- 统一命令分发：`computer-sidecar.ts:37-105` 暴露 14 个原语（`listApps`/`launchApp`/`listWindows`/`getAppState`/`click`/`performSecondaryAction`/`scroll`/`drag`/`typeText`/`pressKey`/`hotkey`/`pasteText`/`setValue`），并用 `ComputerTreeBaselines` 做无障碍树增量 diff；
- 平台适配器分流（`computer-provider-lifecycle.ts:24-53`）：
  - **macOS**：`MacOSNativeProviderClient`（`macos-native-provider-client.ts:35-120`）通过带令牌的 Unix Socket（60s 超时）驱动独立 Swift 6 助手 `Lany Computer Use.app`（`native/computer-use-macos/Sources/LanyComputerUseMacOS/main.swift`，直调 `ApplicationServices` AX + `CoreGraphics` + `ScreenCaptureKit`）；
  - **Linux / Windows**：`DesktopScriptProviderClient` 分别驱动 `native/computer-use-linux/runtime.py`（AT-SPI）与 `native/computer-use-windows/runtime.ps1`（持久 `-Serve` 模式 + 内联 C# P/Invoke）。

### 5.3 本地语音识别模型下载与国内加速镜像（`src/main/speech/`）
- `ModelManager`（`model-manager.ts:29-180`）管理本地/云端 STT 模型状态、ASCII 安全缓存目录迁移（避开中文用户名路径坑）与 `.partial` 暂存下载；
- `SpeechModelDownloadTransport`（`speech-model-download-transport.ts:16-140`）在全量下载且文件 `>= 512 KB` 时**优先尝试镜像分片加速**（`tryAcceleratedHfMirrorDownload`），失败后无缝切回官方地址并支持 HTTP Range 断点续传，落盘后强制 `verifyFileSha256`；
- `speech-model-mirror.ts:12-145`：将 `huggingface.co` 重写至 `HF_ENDPOINT` 或 `https://hf-mirror.com`，先发 `Range: bytes=0-0` 探测 5s（且拒绝 302 跳回 `huggingface.co`），确认可用后按 **`4 MiB` 分片 × `4` 并发 Worker**（每片最多重试 3 次）高速拉取。

---

## 6. 吃透自检题

1. **追问 1**：用户改了已安装的内置 Skill 文件里的几行提示词，App 升级到新版本时为什么不会把用户的修改抹掉？

    ??? tip "展开参考答案与源码核对"
        自动升级前计算磁盘文件 SHA-256 并比对只追加的 `resources/skills/released-digests.json` 历代原版摘要，只有命中历代原版哈希才自动覆写，用户改过的文件一律保留。见 `config/scripts/skills/bundle-generation/generate-skill-bundle-manifest.mjs:10-120` 与 `src/main/skills/bundled-skill-install/bundled-skill-installation.ts:24-44`。

2. **追问 2**：仓库里的 `examples/plugins/test-fixtures/hostile-panel/` 是干什么用的？它验证了哪几类安全边界？

    ??? tip "展开参考答案与源码核对"
        对抗性安全测试夹具，主动尝试 `fetch()` 外泄（CSP `connect-src 'none'`）、`<img>` 信标（`img-src data:`）、`window.top`/表单/meta-refresh 逃逸导航、bridge 消息洪水与死循环，在 E2E 中验证均被沙箱拦截。见 `examples/plugins/test-fixtures/hostile-panel/panel.html`。

3. **追问 3**：国内下载本地 STT 模型走 `hf-mirror.com` 时，如果镜像站 302 重定向回了被墙的 `huggingface.co`，代码会怎么处理？

    ??? tip "展开参考答案与源码核对"
        `resolveMirrorCdnUrl` 5s Range 探针会主动拒绝重定向回 `huggingface.co` 的响应，并自动无缝回退到标准官方地址断点续传下载器。见 `src/main/speech/speech-model-mirror.ts:12-145`。
