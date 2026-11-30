

# OpenCANNBot — 把 CANNBOT 接到你顺手的开发环境里

> 良将当配好马。CANNBOT 网关提供的模型实力不俗，可一旦只能困在自带的那道命令行里，就有几分「吕布骑狗」的憋屈——身手施展不开。
>
> [OpenCode](https://opencode.ai)、[Trae IDE](https://www.trae.ai)、[Claude Code](https://claude.com/claude-code)、[VS Code Copilot Chat](https://code.visualstudio.com/docs/copilot/overview)、[DeepSeek Harness (DSH)](https://github.com/deepseek-ai/deepseek-harness) 这些日常常用的 Agent 框架，正是称手的坐骑。OpenCANNBot 一键把 CANNBot 网关的模型接进它们，让良将配上好马，在你每天都在用的框架里跑出全部身手。

## 目录

- [支持的模型](#支持的模型)
- [通用约定](#通用约定)
- [OpenCode 接入](#opencode-接入)
- [Trae IDE 接入](#trae-ide-接入)
- [Claude Code 接入](#claude-code-接入)
- [VS Code Copilot Chat 接入](#vs-code-copilot-chat-接入)
- [DeepSeek Harness (DSH) 接入](#deepseek-harness-dsh-接入)
- [仓库结构](#仓库结构)
- [许可](#许可)

---

## OpenCode 接入

### 前置要求

- 已安装 [opencode](https://opencode.ai/docs/installation/)
- 已安装 Node.js

### 安装

直连：

```bash
# macOS / Linux
curl -fsSL https://raw.githubusercontent.com/BadFatCat0919/opencannbot/main/install-cannbot-provider.sh | bash
```

```powershell
# Windows（PowerShell）
irm https://raw.githubusercontent.com/BadFatCat0919/opencannbot/main/install-cannbot-provider.ps1 | iex
```

国内加速（以 `gh-proxy.com` 为例）：

```bash
# macOS / Linux
B="https://gh-proxy.com/https://raw.githubusercontent.com/BadFatCat0919/opencannbot/main"; curl -fsSL "$B/install-cannbot-provider.sh" | CANNBOT_REPO_RAW="$B" bash
```

```powershell
# Windows（PowerShell）
$B="https://gh-proxy.com/https://raw.githubusercontent.com/BadFatCat0919/opencannbot/main"; $env:CANNBOT_REPO_RAW=$B; irm "$B/install-cannbot-provider.ps1" | iex
```

> **opencode 版本说明**：安装脚本会自动识别版本并选择插件布局。opencode 2.x 使用 V2 插件
> （`cannbot-v2/index.js`，安装到 `plugins/cannbot/`，无需修改配置）；opencode 1.x 继续使用
> `cannbot-auth.js` / `cannbot-pro-auth.js`。两类插件互不兼容，若启动时报
> `Plugin must export a default definition with an id and an effect or setup function.`，
> 说明 2.x 仍在加载 1.x 插件，重跑安装脚本即可。

### 配置

安装完成后重启 opencode，输入 `/connect`，选择 **CANNBOT**（标准模型）或 **CANNBOT-Pro**（Claude Opus / GPT，仅内测用户开放）并填入你的 VK。两个 provider 使用独立的 VK，可以分别配置：

```
/connect → CANNBOT      → 填入标准 VK（DeepSeek / GLM / Qwen）
/connect → CANNBOT-Pro  → 填入 Pro VK（Claude Opus 4.8 / GPT 5.4）
```

opencode 2.x 中模型在 VK 连接完成后才会出现在模型列表里（连接后无需重启）。

脚本化运行（非交互）请在 `opencode.json` 中指定模型，而不是 `opencode run --model`：

```json
{ "$schema": "https://opencode.ai/config.json", "model": "cannbot/deepseek-v4-pro" }
```

原因：`--model` 会在 CLI 本地目录中校验模型，此时插件尚未在该进程生效，会报 `Model unavailable`；
TUI 与 `/api/session/{id}/model` 走服务端目录，均正常。

### 验证

在 opencode 中发起一次对话，能正常返回即接入成功。

---

## Trae IDE 接入

### 前置要求

- Python 3.8+（macOS / Linux 通常自带；Windows 从 <https://python.org> 下载）
- Trae IDE（任意版本）

### 安装

直连：

```bash
# macOS / Linux
curl -fsSL https://raw.githubusercontent.com/BadFatCat0919/opencannbot/main/install-cannbot-trae.sh | bash
```

```powershell
# Windows（PowerShell）
irm https://raw.githubusercontent.com/BadFatCat0919/opencannbot/main/install-cannbot-trae.ps1 | iex
```

国内加速（以 `gh-proxy.com` 为例）：

```bash
# macOS / Linux
B="https://gh-proxy.com/https://raw.githubusercontent.com/BadFatCat0919/opencannbot/main"; curl -fsSL "$B/install-cannbot-trae.sh" | CANNBOT_REPO_RAW="$B" bash
```

```powershell
# Windows（PowerShell）
$B="https://gh-proxy.com/https://raw.githubusercontent.com/BadFatCat0919/opencannbot/main"; $env:CANNBOT_REPO_RAW=$B; irm "$B/install-cannbot-trae.ps1" | iex
```

安装脚本会下载运行组件、提示输入 VK 并保存到 `~/.cannbot/vk`，然后注册为登录自启、崩溃自重启的后台服务（macOS 用 launchd，Linux 用 systemd user unit，Windows 用名为 `CANNBOTProxyForTrae` 的 Scheduled Task），最后自动启动并做一次健康检查。

**手动前台运行**（不装后台服务时）：

```bash
curl -fsSL https://raw.githubusercontent.com/BadFatCat0919/opencannbot/main/cannbot-proxy.py -o /tmp/cannbot-proxy.py
CANNBOT_VK="vk-xxxxxxxxxxxxxxxxxxxx" python3 /tmp/cannbot-proxy.py
```

支持的 flag / 环境变量：

| Flag           | Env 变量                 | 默认值      | 说明 |
|----------------|--------------------------|-------------|------|
| `--vk`         | `CANNBOT_VK`             | （必填）    | 你的 Virtual Key |
| `--port`       | `CANNBOT_PROXY_PORT`     | `8765`      | 监听端口 |
| `--host`       | `CANNBOT_PROXY_HOST`     | `127.0.0.1` | 监听地址（请勿暴露到公网） |
| `--log-level`  | `CANNBOT_LOG_LEVEL`      | `INFO`      | `DEBUG` / `INFO` / `WARNING` / `ERROR` |
| `--log`        | —                        | —           | 把日志同时写到指定文件 |
| `--daemon`     | —                        | —           | fork 到后台，PID 写入 `~/.cannbot/proxy/proxy.pid`（仅 POSIX） |
| —              | `CANNBOT_KEEPALIVE_IDLE` | `300`       | 无数据最大等待秒数 |
| —              | `CANNBOT_SOCKET_TIMEOUT` | `30`        | 单次 socket 读超时 |

### 配置

打开 Trae IDE → **Settings → AI → Model Provider → Add Provider**（自定义），按下表填写：

| 字段          | 值 |
|---------------|-----|
| Provider 名称 | `CANNBOT`（任意，方便识别即可） |
| API Base URL  | `http://127.0.0.1:8765/v1` |
| API Key       | 你的 Virtual Key（`vk-xxxxxx`） |
| Model         | `claude-opus-4-8`（或其它，见[支持的模型](#支持的模型)） |

保存后即可在 Trae 中使用。

### 验证

```bash
curl -sS http://127.0.0.1:8765/_health
# {"status": "ok", "vk_configured": true, "jwt_cached": true, "jwt_expires_in": 3540, "gateway": "..."}
```

返回 `ok` 即接入正常。

### 卸载

```bash
# macOS / Linux
curl -fsSL https://raw.githubusercontent.com/BadFatCat0919/opencannbot/main/uninstall-cannbot-trae.sh | bash
```

```powershell
# Windows
Unregister-ScheduledTask -TaskName CANNBOTProxyForTrae -Confirm:$false
Remove-Item -Recurse -Force "$env:USERPROFILE\.cannbot"
```

### 常见问题

**Q: 提示 `No Virtual Key configured`？**
A: 用 `--vk vk-xxxxx` 传入，或设置 `CANNBOT_VK=vk-xxxxx`，或在 `~/.cannbot/vk` 写一行（权限 `0600`）。

**Q: Trae 报 `connection refused`？**
A: 先 `curl http://127.0.0.1:8765/_health` 确认服务在跑；若用了自定义 host，确认 Trae 的 `API Base URL` 与之匹配；macOS 防火墙可能拦截 8765，在「系统设置 → 网络 → 防火墙」放行 `python3`。

**Q: 能暴露到公网吗？**
A: **不要**。VK/JWT 均为明文，本地环回（`127.0.0.1`）是唯一安全方式。

---

## Claude Code 接入

### 前置要求

- Python 3.8+（macOS / Linux 通常自带；Windows 从 <https://python.org> 下载）
- [Claude Code](https://claude.com/claude-code)

### 一键安装

直连：

```bash
# macOS / Linux
curl -fsSL https://raw.githubusercontent.com/BadFatCat0919/opencannbot/main/install-cannbot-claude.sh | bash
```

国内加速（以 `gh-proxy.com` 为例）：

```bash
# macOS / Linux
B="https://gh-proxy.com/https://raw.githubusercontent.com/BadFatCat0919/opencannbot/main"; curl -fsSL "$B/install-cannbot-claude.sh" | CANNBOT_REPO_RAW="$B" bash
```

安装脚本会：
1. 下载 `cannbot-claude-proxy.py` 和 `cannbot-proxy.sh` 到 `~/.cannbot/proxy/`
2. 提示输入 VK（或从 `$CANNBOT_VK` / `~/.cannbot/vk` 读取）并保存
3. 自动追加 `ANTHROPIC_BASE_URL`、`ANTHROPIC_AUTH_TOKEN`、`ANTHROPIC_MODEL`、`CLAUDE_CODE_MAX_CONTEXT_TOKENS` 到 `~/.bashrc`（或 `~/.zshrc`）
4. 启动代理并做健康检查

如需开机自启服务，加 `--service` 参数：

```bash
curl -fsSL https://raw.githubusercontent.com/BadFatCat0919/opencannbot/main/install-cannbot-claude.sh | bash -s -- --service
```

### 手动安装

用管理脚本 `cannbot-proxy.sh` 后台启停：

```bash
./cannbot-proxy.sh start     # 启动（别名 install）
./cannbot-proxy.sh status    # 查看运行状态与健康检查
./cannbot-proxy.sh stop      # 停止（别名 uninstall）
./cannbot-proxy.sh restart   # 重启
```

VK 来源优先级：请求头 `ANTHROPIC_AUTH_TOKEN`（`vk-` 开头）> `$CANNBOT_VK` > `~/.cannbot/vk`（`0600`）。端口 / 地址可用 `CANNBOT_CLAUDE_PROXY_PORT`（默认 `8766`）/ `CANNBOT_PROXY_HOST`（默认 `127.0.0.1`）覆盖。

### 配置

```bash
export ANTHROPIC_BASE_URL="http://127.0.0.1:8766"
export ANTHROPIC_AUTH_TOKEN="vk-xxxxxxxxxxxxxxxxxxxx"
export ANTHROPIC_MODEL="deepseek-v4-pro"                # 或其它，见「支持的模型」
# 上下文窗口（deepseek-v4-pro 为 1M / 393K，设置后充分利用）
export CLAUDE_CODE_MAX_CONTEXT_TOKENS=393216
claude
```

### 验证

```bash
curl -sS http://127.0.0.1:8766/_health
# {"status": "ok", "vk_configured": true, "jwt_cached": true, ...}
```

返回 `ok` 即可在 Claude Code 中直接对话。

### 卸载

```bash
# macOS / Linux
curl -fsSL https://raw.githubusercontent.com/BadFatCat0919/opencannbot/main/uninstall-cannbot-claude.sh | bash
```

加 `--purge` 参数可同时删除代理文件和 VK：

```bash
curl -fsSL https://raw.githubusercontent.com/BadFatCat0919/opencannbot/main/uninstall-cannbot-claude.sh | bash -s -- --purge
```

---

## VS Code Copilot Chat 接入

提供两个独立的 VS Code 扩展，可以同时安装、分别配置不同的 VK：

| 扩展 | 显示名称 | 模型 |
|------|----------|------|
| `cannbot` | CANNBot | DeepSeek V4 Pro, GLM 5.2, GLM 5.1, Qwen 3.7 Max, Qwen 3.6 Plus |
| `cannbot-pro` | CANNBot Pro | Claude Opus 4.8, GPT 5.4 |

> **注意：** Claude Opus 4.8 和 GPT 5.4 目前仅对部分内测用户开放。如果你是内测用户，安装 `cannbot-pro` 扩展即可使用这两个模型。`cannbot-pro` 与 `cannbot` 使用独立的 VK，在 VS Code 设置中可以分别配置（命令面板里分别有 `CANNBot: Set VK` 和 `CANNBot Pro: Set VK` 两个命令）。

### 前置要求

- VS Code + GitHub Copilot Chat
- Node.js（用于构建 VSIX）

### 安装

```bash
# CANNBot（标准模型）
cd cannbot && npm install && npm run compile && npx vsce package
code --install-extension cannbot-*.vsix

# CANNBot Pro（内测模型，需单独 VK）
cd cannbot-pro && npm install && npm run compile && npx vsce package
code --install-extension cannbot-pro-*.vsix
```

### 配置

**CANNBot（cannbot）：**
1. `Ctrl+Shift+P` → **`CANNBot: Set Virtual Key (VK)`** → 输入你的 VK
2. 打开 Copilot Chat（`Ctrl+Shift+I`），选择任意标准模型

**CANNBot Pro（cannbot-pro）：**
1. `Ctrl+Shift+P` → **`CANNBot Pro: Set Virtual Key (VK)`** → 输入你的 Pro VK
2. 打开 Copilot Chat（`Ctrl+Shift+I`），选择 Claude Opus 4.8 或 GPT 5.4

VK 存储在 VS Code 的 `SecretStorage`（操作系统密钥链），不会出现在 `settings.json` 中。

### 验证

在 Copilot Chat 模型选择器中能看到 CANNBot / CANNBot Pro 的模型，且对话正常返回即接入成功。

### 构建

```bash
cd cannbot      # 或 cd cannbot-pro
npm install           # 安装依赖
npm run compile       # 编译 TypeScript
npm run package       # 打包 .vsix
```

---

## 支持的模型

| Provider | 模型 | Context | Max Output |
|----------|------|---------|------------|
| **cannbot-pro** | Claude Opus 4.8 ★ | 1M | 131,072 |
| **cannbot-pro** | GPT 5.4 ★ | 1M | 128,000 |
| cannbot | DeepSeek V4 Pro | 1M | 393,216 |
| cannbot | GLM 5.2 | 1M | 131,072 |
| cannbot | GLM 5.1 | 202K | 131,072 |
| cannbot | GLM 5 | 166K | 131,072 |
| cannbot | Qwen 3.7 Max | 1M | 65,535 |
| cannbot | Qwen 3.6 Plus | 1M | 65,535 |

> ★ Claude Opus 4.8 和 GPT 5.4 仅对部分内测用户开放，安装 `cannbot-pro` 扩展并使用对应的 Pro VK 即可接入。

---

## DeepSeek Harness (DSH) 接入

### 前置要求

- 已安装 [Node.js](https://nodejs.org/) >= 22.19 或 >= 24
- 已通过 `npx @deepseek-ai/dsh web` 初始化过 DSH（生成 `~/.dsh`）
- 有一个有效的 CANNBOT Virtual Key（`vk-xxxx`）

### 安装

DSH 插件已独立发布到 [RemakerHammand/dsh-llm-cannbot](https://github.com/RemakerHammand/dsh-llm-cannbot)。

**方式一：官方命令安装（推荐）**

```bash
dsh plugin --profile web add github:RemakerHammand/dsh-llm-cannbot
```

**方式二：一键安装脚本**

```bash
curl -fsSL https://raw.githubusercontent.com/BadFatCat0919/opencannbot/main/install-cannbot-dsh.sh | bash
```

脚本会通过 `dsh plugin add` 从 GitHub 安装插件，并引导配置 `CANNBOT_API_KEY`。

**方式三：手动 patch**

在 `~/.dsh/profiles/web/cordis.patch.yml` 追加：

```yaml
- insert:
    - id: llm-cannbot
      name: 'dsh-llm-cannbot'
      config:
        apiKeyEnv: CANNBOT_API_KEY
        baseURL: 'https://cannbot.hicann.cn/gateway/compatible-mode/v1'
        authURL: 'https://cannbot.hicann.cn/cannbot/api/auth/authenticate'
        modelsURL: 'https://cannbot.hicann.cn/cannbot/api/models/list'
```

### 配置

安装后重启 DSH Web：

```bash
npx @deepseek-ai/dsh web
```

刷新浏览器页面，在 **Settings → Models** 页面会看到 CANNBOT 卡片，可以：
- 输入/修改 VK（写入 `~/.dsh/.credentials.yaml`）
- 编辑网关 baseURL
- 查看和探测可用模型列表

### 验证

在模型选择器中选择 `cannbot / glm-5.2` 等模型，对话正常返回即接入成功。

输入 `/cannbot-usage` 可查看当日 token 使用量。

### 特性

- **进程内运行**：DSH 启动即用，无需额外进程
- **自由切换模型**：尊重选择的模型，可自由切换任意 cannbot 模型
- **热重载**：改 VK / 模型 / 参数走 settings HMR，下一次请求即生效
- **模型自动发现**：网关新增模型自动出现在选择器里
- **使用量记录**：每次调用的 token 用量记录到 `~/.dsh/cannbot-usage.jsonl`

### 可用模型

| 模型 | Context | Max Output |
|------|---------|------------|
| DeepSeek V4 Pro | 1M | 393,216 |
| GLM 5.2 | 1M | 131,072 |
| GLM 5.1 | 202K | 131,072 |
| DeepSeek V4 Flash 0731 | 1M | 393,216 |
| Qwen 3.7 Max | 1M | 65,535 |

> 插件源码与完整文档：[github.com/RemakerHammand/dsh-llm-cannbot](https://github.com/RemakerHammand/dsh-llm-cannbot)

---

## 仓库结构

| 文件 | 作用 |
|------|------|
| `cannbot-auth.js` | OpenCode 1.x provider 插件（标准模型：DeepSeek / GLM / Qwen） |
| `cannbot-pro-auth.js` | OpenCode 1.x provider 插件（Pro 模型：Claude Opus / GPT，独立 VK） |
| `cannbot-v2/index.js` | OpenCode 2.x V2 插件（`export default { id, setup }`，含两个 provider） |
| `install-cannbot-provider.sh` / `.ps1` | 一键安装；按 opencode 版本自动选择 V2 / 1.x 插件布局 |
| `cannbot-proxy.py` | Trae IDE 用的本地运行组件 |
| `install-cannbot-trae.sh` / `.ps1` | 一键安装 Trae 组件（macOS / Linux / Windows） |
| `uninstall-cannbot-trae.sh` | 卸载 Trae 组件 |
| `install-cannbot-claude.sh` | 一键安装 Claude Code 组件（VK 配置 + shell rc + 代理启动） |
| `uninstall-cannbot-claude.sh` | 卸载 Claude Code 组件 |
| `cannbot-claude-proxy.py` | Claude Code 用的本地运行组件 |
| `cannbot-proxy.sh` | Claude Code 组件的启停管理脚本（start / stop / status / restart） |
| `cannbot/` | VS Code 扩展（标准模型：DeepSeek / GLM / Qwen） |
| `cannbot-pro/` | VS Code 扩展（Pro 模型：Claude Opus / GPT，独立 VK） |
| `install-cannbot-dsh.sh` | 一键把 DSH 插件装进 web profile |

## 许可

MIT License。
