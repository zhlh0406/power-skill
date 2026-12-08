# CLI 会话与调用

## 命令发现和会话

- `lceda-pro --search session` 搜索命令。用 `lceda-pro open --help`、`lceda-pro invoke --help` 或子命令的 `--help` 核对参数。帮助输出通常是文本。业务命令返回 JSON。
- `doctor` 可以在编辑器未运行时执行。若 `ok:true` 且 `value.connected:false`，在需要连接时启动桌面编辑器或使用 `open`，然后再检测。连接异常时核对实际使用的可执行文件和返回的版本信息。
- `session list` 可用于查找已打开窗口。路径相同且有多个窗口时，结合会话信息确认目标。后台批处理可在当前版本支持时使用 `open --headless true`。需要渲染或编辑器交互时按任务选择窗口模式。
- `session close --session <ID>` 对 CLI 打开的可见窗口只结束会话。加 `--destroy` 会关闭对应窗口。关闭前应确认保存完成以及会话归属。避免为处理单一会话使用影响整个服务的 `stop`。
- `mode query` 查询运行模式。半离线适合本地文件夹工程，有联网需求时先检查模式。`mode switch --target half_offline` 和 `--target offline` 会立即改变所有窗口并持久化到配置，应在用户要求切换时使用。在线模式无法通过此命令切入或切出。
- `doc api` 列出类型。`doc api --search <词>` 搜索。对类、接口和枚举均可用 `--class-name` 查看，在类上加 `--method-name` 查看完整方法签名。缺失的方法根据当前版本的文档寻找替代路径。

## JavaScript 和输出

- 短小探针可用 `--code 'return 1 + 1'`。复杂脚本保存为 UTF-8 后传给 `--code-file`。若当前版本帮助支持，`--code-file -` 可从 stdin 读取。Windows 内联命令存在长度限制，进程可能在输出 JSON 前启动失败。
- `--args` 传入 JSON 对象，脚本从 `__CLI__.args` 读取。路径优先用正斜杠。避免把输入值拼进 JavaScript。编辑器侧使用全局 `eda` 和 `await`，以 `return` 返回可序列化值。
- `--timeout` 单位为毫秒。超时后 JavaScript 可能仍在运行，晚到的结果会被丢弃。写操作超时后先按对象 ID 或位号回读，批量操作应识别已成功的部分再补做。
- Windows PowerShell 直接赋值和重定向可能拿不到此程序的 stdout。官方建议用 Git Bash，或改用 PowerShell 的 `| Out-String` 或 `Start-Process -Wait -RedirectStandardOutput`。先用 `doctor` 验证捕获方式。空输出、非 JSON、进程失败和 JSON 业务失败分别诊断。
- 外层失败时读取 `error.code` 与 `error.message`，并查看 `logs`（若返回）。检查输出是否属于预期会话和工程。
- `File` / `Blob` 应保存到磁盘，或转换为 Base64 再通过 JSON 返回。读写工程路径可查询 `SYS_FileSystem.getProjectsPaths` 或查看客户端 `config.json` 的 `APP_PROJECT_DIR`。国内版默认配置位置在 `%USERPROFILE%/Documents/LCEDA-Pro` 下，以实际安装为准。若需要将产物交付到其他已授权目录，可先写入工程允许目录，再用本地文件操作交付。

## MCP

本地集成使用 `lceda-pro --mcp stdio`，客户端配置的命令指向已验证的可执行文件。HTTP 模式先查 `lceda-pro --mcp --help`，按需配置 `--port`、`--host`、`--token` 和 `--cors`。HTTP 默认绑定回环地址。需要远程访问时使用明确的地址和 Bearer token，并将 token 保留在应用的凭据配置中。通过 MCP 调用时仍要确认目标会话并检查业务返回值。

[官方 CLI 文档](https://prodocs.lceda.cn/cn/api/guide/cli.html)
