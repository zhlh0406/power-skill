---
name: easyeda-cli
description: 使用嘉立创 EDA 专业版桌面客户端内置的 lceda-pro CLI，进行工程与会话管理、调用扩展 API 自动绘制或检查原理图及 PCB、导出制造文件、查询或校验设计文件格式，以及配置 CLI 的 MCP 模式。适用于明确要求 lceda-pro、CLI、命令行或脚本自动化的嘉立创 EDA 任务。
---

# 嘉立创 EDA 命令行客户端

国内版命令为 `lceda-pro`，海外版为 `easyeda-pro`。官方中文指南标注的最低桌面客户端版本为 V4.1.70。浏览器版不提供这里的会话和桥接功能。命令选项、API 签名和设计文件字段以当前客户端的 `--help`、`doc api` 和 `doc format` 为准。

## 操作流程

1. 用 `lceda-pro --help` 核实可执行文件与版本。Windows 若未加入 PATH，可检查实际安装目录，官方示例为 `C:/Program Files/lceda-pro/lceda-pro.exe`。在线查文档时直接用下方官方链接。只查询本机 API、格式或校验文件时无需启动编辑器。
2. 操作编辑器前，用 `lceda-pro doctor` 查看 `value.connected` 和版本信息。用 `lceda-pro session list` 找到目标会话，按工程路径核对。需要打开独立会话时，用 `lceda-pro open --path <工程路径>` 并取 `value.sessionId`。新建工程可以先用 `open` 打开空会话。对常用会话参数、Windows 输出、错误处理和 MCP，见 [CLI 会话与调用](references/cli-runtime.md)。
3. 写脚本前查询 `lceda-pro doc api --class-name <类名> --method-name <方法名>`，按返回的 `callPath`、参数和返回类型调用。批量脚本用 `lceda-pro invoke --session <ID> --code-file <脚本.js>`。每次解析 JSON 检查外层 `ok`。对 `invoke` 检查 `value` 中的业务结果，例如布尔值、对象 ID、Source 操作的 `ok` 或 DRC 结果。对 `format validate` 还要检查 `value.ok` 和问题详情。
4. 按下一步选用相应的就绪接口。完成修改后回读目标对象和连通性，导出后检查文件路径、内容或大小。保留用户已有会话。仅当本次任务创建的会话已完成、保存成功且用户无需继续使用该窗口时，关闭该会话并按需加 `--destroy`。

## 按任务查阅

- 创建工程、批量绘制原理图、同步 PCB、运行 DRC 或导出制造文件时，见 [设计与导出](references/design-workflows.md)。
- 用户要求直接生成或校验 `.eprj3`、`.esch2`、`.epcb2` 时，见 [设计文件格式](references/design-files.md)。常规编辑优先走 CLI API。编辑器会与文件夹工程双向同步，直接写盘应在项目副本或关闭编辑器中的目标工程后进行。

[官方命令行指南](https://prodocs.lceda.cn/cn/api/guide/cli.html) · [官方 AI Agent 指南](https://prodocs.lceda.cn/docs/cli-for-ai.md)
