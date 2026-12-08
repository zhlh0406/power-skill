# PowerSkill

面向嘉立创 EDA 的许愿式电源设计 Skill。

#嘉立创EDA AI生态热身赛

## 仓库内容

- [`skills/power-skill/`](skills/power-skill/SKILL.md) 包含主 Skill，以及功率级、磁件、器件选型、布局、热管理、反馈和 EMI 参考。
- [`skills/easyeda-cli/`](skills/easyeda-cli/SKILL.md) 提供嘉立创 EDA 专业版的命令行操作流程。将该目录复制到 Codex 的个人技能目录后，使用 `$easyeda-cli` 调用。已在桌面客户端 V4.1.126 实测会话、脚本调用和格式校验。
- [`skills/new-circuit-project/`](skills/new-circuit-project/SKILL.md) 包含新项目需求确认、拓扑和器件选择，以及原理图审查与 PCB 开工确认流程。
- [`skills/basic-skill/`](skills/basic-skill/SKILL.md) 包含[原理图设计](skills/basic-skill/references/schematic.md)和 [PCB 设计](skills/basic-skill/references/pcb.md)两个基础流程，可分别维护。
- [`examples/`](examples/README.md) 存放可复现的测试需求、工程样例及验证记录。目前只有案例说明。

## 安装与调用

把 `skills/power-skill` 整个目录复制到 Codex 的个人技能目录（通常为 `~/.codex/skills`），在新对话中调用 `$power-skill`。

> $power-skill 设计一个 9–16 V 输入、5 V／2 A 输出、500 kHz 的 Buck。请检查 12 µH 电感在 −20% 容差下能否满足 0.60 A 峰峰值电流纹波。

[参考算例](skills/power-skill/references/dc-dc.md#手算示例)按理想连续导通模型计算。在 16 V 输入下，标称电感的纹波约为 0.573 A，计入容差后约为 0.716 A，超过目标。

使用新项目流程时，将 `skills/new-circuit-project`、`skills/basic-skill` 与 `skills/power-skill` 放在同一技能目录，并在新对话中调用 `$new-circuit-project`。也可以在本仓库里直接指定 `skills/new-circuit-project/SKILL.md`。原理图和 PCB 阶段由 `$basic-skill` 提供各自的流程。

> $new-circuit-project 设计一块 9–16 V 输入、5 V／2 A 输出的降压电源板，先确认需求，再用嘉立创 EDA 画原理图。原理图审查后等我确认是否继续 PCB。

预期先收到控制方案及缺失指标的问题，再看到方案比较、关键器件候选和原理图审查结果。只有审查通过并得到用户开工批准后才开始 PCB。

一般嘉立创 EDA API 操作加载外部 Skill `easyeda-api`（核对版本为 1.0.3），按其说明连接支持扩展的桌面客户端。明确采用 CLI 时，加载仓库中的 [easyeda-cli](skills/easyeda-cli/SKILL.md)（核对的最低客户端版本为 V4.1.70），按其「设计与导出」说明选定会话并执行。将所选的 Skill 安装到 Codex 的技能目录。此处的调用示例用于说明流程，实机验证结果以实际工程和检查记录为准。[官方扩展 API](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) · [官方 CLI 指南](https://prodocs.lceda.cn/cn/api/guide/cli.html)
