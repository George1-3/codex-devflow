# Windows 执行入口

在调用终端工具时用 `workdir` 指向选定的可信工作目录。以下示例在 PowerShell 中运行，`$briefPath` 是当前任务经筛选的 UTF-8 简报绝对路径，包含目标、改动范围、验收及回报格式。

派工时确认本次选用的入口、路由和模型。Claude Code 的显式 `--model` 参数是请求名，`modelUsage` 是 CLI 报告的用量，`auth status` 的 `apiProvider` 提供认证信息。转发地址可以帮助识别线路，实际后端模型以服务端确认的模型或可核实的映射为准。证据冲突或无法核实时，后端模型写 `未知`。

## Claude Code

先用 `Get-Command claude -All` 检查本机启动器，并读取所选启动器确认参数路由。当前已知 `claude.cmd` 包装器在未传 `--model` 时走本机模型路由器；显式传入 `--model` 会绕过该路由器，使用 Claude Code 的直接启动配置。需要使用配置好的 DeepSeek 转发时，不传 `--model`，用无工具的短请求确认默认路由。请求别名和 `modelUsage` 只记录为 CLI/服务端回报的信息，不据此单独断言后端模型。用户明确要求 Anthropic Claude 后端时，选择受信任的原生 `.exe` 并确认相应路由。已知原生程序路径为 `$env:USERPROFILE\local\claude-bin\claude-2.1.285.exe`。可对选定入口运行 `auth status`，只取 `loggedIn` 和 `apiProvider` 检查认证状态。

`$claudeLauncher` 是已确认路由和参数的启动器绝对路径。走默认的 DeepSeek 转发路线时省略 `--model`；仅在明确需要切换模型且核对启动器行为后再传模型参数。

```powershell
$workerBrief = Get-Content -Raw -Encoding UTF8 -LiteralPath $briefPath
$workerReply = $workerBrief | & $claudeLauncher -p --safe-mode --restricted `
  --strict-mcp-config --disable-slash-commands --tools 'Read,Glob,Grep,Edit,Write' `
  --permission-mode acceptEdits --permission-prompts none `
  --no-session-persistence --output-format json
$workerExit = $LASTEXITCODE
```

用 `ConvertFrom-Json` 读取 `$workerReply`，结合退出码和 `is_error` 字段判定调用结果，查看 `result` 并按需记录 `modelUsage`。默认示例允许工作目录内的文件操作，验收命令由 Codex 单独运行。项目所需约定放进任务简报，因为 `--safe-mode` 会跳过自定义配置和项目说明自动加载。新版 CLI 如有参数变更，先用对应入口的 `--help` 核对工具和权限选项。

## DeepSeek Harness

以 `dsh --profile headless --help` 确认入口和参数。首次使用或切换线路后，在本机检查 `dsh --profile headless --dump-config` 的默认 provider、模型和权限预设。只记录相关字段，避免输出原始配置和凭据。默认配置代表预期线路，本次请求实际选中的线路以运行结果为准。

派工前在空的临时目录执行短测试。预期退出码为 `0`，最终回复为 `DSH_OK`。

```powershell
dsh --profile headless --permission-mode read-only --approval-policy never -- 'Reply with exactly DSH_OK. Do not use tools.'
```

如果返回 `MISSING_CREDENTIAL`，先核对实际线路及凭据来源。`deepseek-official` 可以从启动环境读取 `DEEPSEEK_API_KEY`。使用本机凭据库时，在同一 Windows 账号下运行 `dsh web`，打开 **设置 → 模型 → DeepSeek**，保存官方 API Key。检查 `headless` 和 `web` 是否使用同一个 `DSH_HOME`，并确认 `headless` 的 `credentials` 插件已启用。

`dsh 0.2.2-rc.5` 的 `headless` 默认关闭 `credentials`。需要复用网页保存的官方密钥时，在 `DSH_HOME/profiles/headless/cordis.patch.yml`（Windows 默认位于 `%USERPROFILE%\.dsh` 下）合并以下覆盖项，保留已有配置并核对合成结果。覆盖项只启用凭据库，密钥仍通过网页保存。

```yaml
- id: credentials
  disabled: false
```

自定义网关还需要核对 headless profile 的 provider、API 地址、协议和模型 ID。配置完成后重跑短测试。把插件加载警告与本次退出原因分别记录。

按任务明确指定预设。只读审查用 `read-only`，需要编辑工作区时用 `workspace-write`。需要强制限制文件访问时，使用支持访问限制的执行环境。

```powershell
$workerBrief = Get-Content -Raw -Encoding UTF8 -LiteralPath $briefPath
$workerPermission = 'workspace-write' # 只读审查改为 'read-only'
dsh --profile headless --permission-mode $workerPermission -- $workerBrief
$workerExit = $LASTEXITCODE
```

简报较长或原生命令参数转义异常时，把经筛选的简报放在选定的工作目录内，保留相同权限参数，把 `$workerBrief` 换成短指令，例如 `'Read task-brief.md and execute the assigned task.'`。任务简报留在本次工作区，合入时只取实际交付的改动。stdout 是最终回报，stderr 可能包含推理、进度或诊断，只保留需要的诊断摘要。
