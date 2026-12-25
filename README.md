<p align="center">
  <img src="assets/banner.svg" width="100%" alt="dsh-opencode-go-hud — OpenCode Go 用量与花费 HUD" />
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-4d6bfe" alt="license: MIT" /></a>
  <a href="https://github.com/zhangting0228/dsh-opencode-go-hud"><img src="https://img.shields.io/badge/version-v1.7.3-22c3a6" alt="最新版本" /></a>
  <img src="https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-2a3558" alt="平台：Windows、macOS、Linux" />
  <img src="https://img.shields.io/badge/runtime-DSH%20plugin-4d6bfe" alt="运行时：DSH 插件" />
  <img src="https://img.shields.io/badge/tests-27%20passing-22c3a6" alt="测试：27 通过" />
  <img src="https://img.shields.io/badge/maintenance-discontinued-ff9f1c" alt="维护状态：无限期停更" />
</p>

>  **2026-12 适配说明**：本仓库已更名为 **OpenCode Go HUD**，包名与仓库名统一为 `dsh-opencode-go-hud`。此版本在原始 v1.7.1 基础上修复了与 DSH 0.4 的 shell API 兼容问题，并适配新版 OpenCode Console（`/console/org_.../usage/me`）。新版凭据需要填写 `__Host-console_session` Cookie 的 Value 与地址栏中的 `org_...` 组织 ID；旧版 `wrk_...` 配置仍保留兼容。

# OpenCode Go HUD

**OpenCode Go HUD（OpenCode Go 用量仪表盘）** 是一个用于 [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) 的 DSH 插件。它在桌面右下角提供可拖动、可缩放的悬浮 HUD 仪表盘，用于查看 OpenCode Go 的账户级用量、配额和 DSH 会话分析。

数据在本机处理。网络请求只发往 `opencode.ai`，以及用于版本检查的 GitHub 公共 `package.json`；不会把 API key、Cookie 或用量数据发送给第三方。

![界面预览](docs/screenshot.svg)

## 功能

- 官方账户级用量：读取官网新版 Console `/api/usage` 聚合接口，支持跨设备；优先使用 OpenCode Console CLI 的 OAuth 登录并自动续期。旧版 `usage.list` 仍兼容，也保留手工 Cookie 配置。
- DSH 会话分析：按 DSH 会话、模型和日期统计 OpenCode Go 用量。
- 配额监控：显示滚动 5 小时、周、月配额、重置时间和消耗速度预测。
- 多 key 配额池：自动发现 `.credentials.yaml` 中的 `OPENCODE_GO_KEY_*`，支持切换和限流状态提示。
- 交互面板：FAB 拖动、标题栏拖动、边缘缩放、最大化、位置和大小持久化。
- 数据分析：按模型排行、费用分项、7/14/30 天趋势、最近会话和 CSV 导出。
- 中英文界面：可手动切换，也可以跟随 DSH 全局语言。
- 跨平台启动：支持 Windows、macOS、Linux 上的 Chromium 系浏览器调试端口。

## 快速安装

### 推荐：Bundle 插件

在插件仓库的**父目录**执行：

```sh
git clone https://github.com/zhangting0228/dsh-opencode-go-hud.git
dsh plugin --profile my-profile add ./dsh-opencode-go-hud
dsh --profile my-profile
```

Bundle 模式会随 DSH profile 启动，并通过本地 `webServer` 注册以下路由：

- `/ocgo-usage/fetch`：读取面板数据
- `/ocgo-usage/config`：保存官方凭据
- `/ocgo-usage/retry`：绕过缓存重新抓取

如果插件目录路径包含空格，而 `dsh plugin add` 无法正确解析，请把仓库移动到无空格路径，或使用 junction/link 指向无空格目录。

### 快速体验：动态加载

动态加载不需要构建，但只在当前 DSH 进程有效：

1. 在 DSH 会话中让 Agent 执行 `cordis_define`，`kind: new`，`idPrefix: zenus`。
2. 将 [`src/host.js`](src/host.js) 内容填入 `code.host`。
3. 将 [`src/client.js`](src/client.js) 内容填入 `code.client`。
4. 执行 `cordis_run` 并授权。

DSH 重启后动态定义会消失；长期使用请使用 Bundle 模式。

## 首次配置

安装完成后，右下角会出现 OpenCode Go FAB。官方视图优先使用本机的 **OpenCode Console CLI** OAuth 登录（推荐）：

1. 终端运行 `opencode-console login`，选择 OpenCode Go 所在 workspace。
2. HUD 会自动读取 `~/.local/share/opencode-console/credential.json`，用其中的 OAuth access token 请求官方用量；token 临近过期时会调用 `opencode-console token --json` 自动续期。
3. 不需要复制 Cookie，也不需要把 token 填进面板、配置或环境变量。

如果没有安装 Console CLI，也可以使用手动 Cookie 配置（浏览器会话凭据过期后需要重新复制）：

1. 在普通浏览器中打开 OpenCode Console 的 Usage 页面（形如 `https://opencode.ai/console/org_.../usage/me`）并确认已登录。
2. 按 `F12`（或 `Ctrl+Shift+I`）打开开发者工具；进入 **Application/应用 → Storage/存储 → Cookies → https://opencode.ai**。
3. 在 Cookie 列表中找到名称为 `__Host-console_session` 的行（部分环境为 `console_session`），只复制 **Value/值** 一栏。不要复制 Cookie 名称、`console_session=` 前缀、整条 `Cookie:` 请求头，也不要带引号或空格。
4. 回到 Usage 页面地址栏，复制形如 `org_01MAHSRM6R3KHD7DC4A5FE0BAN` 的组织 ID（`org_` 开头）作为 `workspaceId`。
5. 将两项分别填入面板的两个输入框，点击“保存并刷新”。看到“已保存,刷新中…”后等待官方视图更新。

官方文档还提供可设为永不过期的 Console API Key（`oc_sk_...`，需要 `Usage › Read`），用于 `/console/api/v2/usage/export` 的 7/30/90 天用量导出；HUD 目前没有接入该导出接口。

如果浏览器的 Application/应用标签没有显示，点击开发者工具顶部的 `>>` 更多标签；也可以使用 Firefox 的“存储/Storage”面板完成相同操作。

手动 Cookie 保存后，在浏览器会话有效期内无需再次输入，也不需要以调试模式启动浏览器。Safari、Firefox 也可以用于手动复制凭据；会话过期后请重新复制，或改用 Console CLI 登录。

手动填写：

- `authCookie`：新版为 `__Host-console_session` Cookie 的 Value/值；旧版 `wrk_...` 配置使用 `auth` Cookie 的值。直接粘贴带 Cookie 名的值也会自动提取。
- `workspaceId`：新版为 URL 中的 `org_xxx` 组织 ID；旧版为 URL 中的 `wrk_xxx`。

配置保存在本机：

```text
~/.config/dsh-opencode-go-usage.json
```

插件会尝试将配置、缓存和诊断日志限制为当前用户可读写。

## 面板说明

| 区域 | 说明 |
| --- | --- |
| 官方视图 | 账户级官方聚合用量，金额来自新版 Console `/api/usage`（旧版兼容 `usage.list`） |
| DSH 视图 | 当前 DSH 会话的模型、金额、趋势和最近会话 |
| 配额区 | 滚动、周、月配额及重置倒计时 |
| 模型排行 | 按费用排序，点击模型行查看 token 和费用分项 |
| 花费趋势 | 查看最近 7、14 或 30 天的每日费用 |
| 最近会话 | 显示 DSH 会话标题、更新时间和金额（新版控制台按本地估算） |

常用操作：

| 操作 | 效果 |
| --- | --- |
| 点击 FAB | 打开或关闭面板 |
| 拖动 FAB | 移动悬浮入口 |
| 拖动标题栏 | 移动面板 |
| 拖动右缘、底缘或右下角 | 调整面板大小 |
| 双击标题栏 | 最大化或还原 |
| 标题栏语言按钮 | 切换中文/英文 |
| 标题栏下载按钮 | 导出当前视图 CSV |
| 标题栏刷新按钮 | 手动刷新 |

面板和 FAB 的位置、大小会保存在浏览器 `localStorage` 中。

## 数据口径

### 官方视图

官方视图是主数据源：

```text
opencode.ai usage.list
        │
        ├─ 本地配置中的 auth Cookie
        ├─ 官方逐请求 cost
        └─ 账户级统计、模型排行、趋势和配额对账参考
```

官方明细不会直接把可能过期的磁盘缓存显示给用户。磁盘缓存只作为增量抓取基准；首次全量抓取通常需要 15-60 秒，后续增量通常更快。点击“重试提取”会绕过内存、失败冷却和 Python 磁盘缓存，重新发起抓取。

### DSH 视图

DSH 视图只统计：

```text
source.provider == "opencode-go"
```

deepseek 直连等其他 provider 不计入。DSH 事件中的 cache token 是会话累计快照，插件会按相邻事件计算增量，避免重复累计。

金额先按内置模型价格估算，再尝试与官方逐请求记录按模型、时间和 token 数匹配。匹配成功的记录使用官方费用，未匹配记录保留估算值。

### 配额

配额接口按用量单位计算，部分模型可能按 2 倍计量；官方配额百分比与美元明细不是同一口径。因此面板中的“官方窗口 vs 本地明细”只用于参考，不应当直接视为账单对账结果。

Key 的发现顺序：

1. `$DSH_HOME/.credentials.yaml` 中的 `OPENCODE_GO_KEY_<name>`。
2. `OPENCODE_GO_KEY_ACTIVE` 指定当前 key。
3. 无 key 池时回退 `OPENCODE_GO_API_KEY`。
4. Bundle 模式会尝试合并 OpenCode CLI 的 `auth.json` key。

每个 key 独立查询，单个 key 失败不会阻塞其他 key。

## 当前状态与限制

### 已修复：会话列表重复或越积累越多

v1.7.0 会在读取 DSH 会话列表时按真实 `session.id` 去重；统计聚合、最近会话和官方标题回填也都使用真实 session id。这修复了反复切换“官方/DSH”或刷新后出现重复会话的问题。升级 Bundle 后重启一次 DSH 即可加载新 Host。

### 当前已知限制

- 官方主流程不再自动启动浏览器或探测 CDP 端口：优先读取 Console CLI 的 OAuth 登录；没有 CLI 登录时才需要手动填写 Console Cookie（`__Host-console_session`）值和组织 ID（`org_...`）。
- DSH 首次扫描需要读取会话事件，通常需要 10-60 秒；扫描完成前 DSH 视图会显示扫描中，不会用 0 数据误导。
- 新版 Console `/console/api/usage/*` 是官网内部接口，依赖其鉴权与响应格式；新版仅提供每日 × 模型聚合，插件无法再按逐请求时间回填 DSH 会话，官方视图中的最近会话金额使用本地估算。
- `scripts/verify-cdp.mjs` 仍可用于排查本机 CDP，但它不是面板主流程，也不会自动把凭据写入插件配置。

## 故障排查

### 官方视图显示 `NEED_CONFIG`

这表示本机还没有官方凭据配置。请在普通浏览器中打开 OpenCode Console 的 Usage 页面，复制 `__Host-console_session` Cookie 的 Value 和地址栏中的 `org_...` 组织 ID，填入官方视图后点击“保存并刷新”。

主流程不会自动探测或启动调试浏览器，因此不会受已有 Edge 进程合并和调试端口失效影响。

### 官方明细加载失败，但配额正常

这是可能的正常降级状态。配额接口使用 OpenCode CLI key，不依赖官方凭据。官方明细优先读取 Console CLI OAuth；也可运行 `opencode-console status --json` 确认登录，或检查手动 Cookie 和 workspace ID 是否有效。

### 重启后插件消失

动态加载只存在于当前进程。请确认插件已经加入目标 profile：

```sh
dsh plugin --profile my-profile add ./dsh-opencode-go-hud
dsh --profile my-profile
```

### 金额和官方配额百分比不一致

这是计量单位不同导致的预期现象：

- 本地明细是逐请求美元费用。
- 官方配额是滚动、周、月用量单位。
- 部分模型存在倍数计量。

### 如何查看诊断日志

```text
~/.config/dsh-opencode-go-usage.log
```

日志只保留最近约 200 行。日志写入失败不会影响面板主流程。

## 开发

要求：

- Node.js
- DSH/Cordis 运行环境
- Python 3（官方抓取和配额兜底通道使用）

常用命令：

```sh
npm run build      # 生成 lib/并执行构建门禁
npm test           # 运行 31 个 Node 测试（27 通过，4 个既有上游断言失败）
npm run typecheck  # 检查 src/host.js 和 src/client.js 语法
```

目录说明：

```text
src/host.js              Host 数据聚合、缓存、官方抓取和路由
src/client.js            FAB、React 面板和交互逻辑
lib/index.js             构建后的 Host ESM 入口
lib/client.js            构建后的浏览器注册 Bundle
scripts/build-lib.mjs    构建与回归门禁
scripts/verify-cdp.mjs   可选 CDP 诊断工具,不参与主流程
scripts/start-browser-debug.bat
tests/test.mjs           Node 内置测试套件（27 个用例）
cordis.patch.yml         DSH Bundle 补丁层
```

`lib/` 是构建产物，不要直接手工修改；修改 `src/` 后运行 `npm run build`。

## 隐私与安全

- API key 只在本机子进程中读取和使用，不写入诊断日志。
- auth Cookie 只发送到 `opencode.ai`，由用户手动复制并持久化到本机配置文件供后续复用。
- 用量数据、配置和诊断日志不发送到第三方。
- 更新检查只读取 GitHub 公共 `package.json`，不上传用户数据。
- 主流程不需要调试浏览器或开放 CDP 端口，减少已有浏览器进程和本地调试端口带来的风险。

## 许可证

[MIT](LICENSE)

## 变更日志

完整历史见 [CHANGELOG.md](CHANGELOG.md)。
