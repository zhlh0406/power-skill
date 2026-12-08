# 设计文件格式

直接生成文件适用于明确要求离线生成、修复或分析文件的任务。先用同版本编辑器生成最小基准工程，保留目录索引、板和图页关联、规则及未知元数据。在项目副本或编辑器关闭该工程的状态下修改。对仍由编辑器管理的原项目，优先用 API 完成修改；如需读取最新磁盘副本，应先等待持久化。

## 格式定位

- `.eprj3` 是文件夹工程的入口索引。典型结构为 `sch/<原理图>/<页>.esch2`、`pcb/<板>.epcb2`、`panel/<面板>.epan2`，其中原理图目录还可能包含 `.ecfg` 和 `.evar`。
- 设计文件含多个以 `DOCHEAD` 开头的文档段。逐行结构为 `<记录头 JSON>||<载荷 JSON>|<LF>`。保留 LF 行尾以及同版本样本中的文档顺序。
- 用 `lceda-pro doc format --class-name TMSchComponent` 或 `--search <字段>` 查实际字段。其他常见类型索引为 `TSchAttr`、`TWire`、`TSchLine`、`TMPcbComponent`、`TPcbAttr`、`TPadNetWire`。
- 原理图的符号、器件、封装等定义可内嵌在同一文件中。核对普通元件的 `partId`、符号及器件引用，原理图属性的父对象，以及 `LINE.lineGroup` 对应的 `WIRE`。新增普通原理图图元时使用文档内唯一 ID 和 ticket，元件 ticket 应早于自身属性。特殊记录的 ID 以其类型定义为准。
- PCB 保留板级样板中的层、规则及配置。核对 `PAD_NET` 的元件、焊盘与网络引用，以及板框和走线层。原理图文件的 `COMPONENT.rotation` 与 API 的角度方向相反，按 `(360 - apiAngle) % 360` 换算到标准角度范围。PCB 文件角度方向与 API 一致。

## 校验及复核

1. 对每个改动的设计文件运行 `lceda-pro format validate --file <文件>`。核对外层 `ok`、内层 `value.ok`、`summary` 与 `problems`。用记录、行号和字段定位错误。持续集成可按本机帮助加 `--fail-on-problem`。仅在确需兼容旧数据时考虑 `--lenient`，并检查降级的警告。
2. 另外核对工程索引、跨文件关联及网表预期。用桌面客户端打开生成的工程副本，回读位号、对象数、焊盘网络等，并在适用时运行 DRC，检查渲染或输出。静态格式通过只证明校验器覆盖的结构和引用符合要求。

[官方设计文件格式与校验说明](https://prodocs.lceda.cn/cn/api/guide/cli.html)
