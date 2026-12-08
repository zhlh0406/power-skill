# PowerSkill

面向嘉立创 EDA 的许愿式电源设计 Skill。

#嘉立创EDA AI生态热身赛

## 仓库内容

- [`skills/power-skill/`](skills/power-skill/SKILL.md) 包含主 Skill，以及功率级、磁件、器件选型、布局、热管理、反馈和 EMI 参考。
- [`skills/easyeda-cli/`](skills/easyeda-cli/SKILL.md) 提供嘉立创 EDA 专业版的命令行操作流程。将该目录复制到 Codex 的个人技能目录后，使用 `$easyeda-cli` 调用。已在桌面客户端 V4.1.126 实测会话、脚本调用和格式校验。
- [`examples/`](examples/README.md) 存放可复现的测试需求、工程样例及验证记录。目前只有案例说明。

## 安装与调用

把 `skills/power-skill` 整个目录复制到 Codex 的个人技能目录（通常为 `~/.codex/skills`），在新对话中调用 `$power-skill`。

> $power-skill 设计一个 9–16 V 输入、5 V／2 A 输出、500 kHz 的 Buck。请检查 12 µH 电感在 −20% 容差下能否满足 0.60 A 峰峰值电流纹波。

[参考算例](skills/power-skill/references/dc-dc.md#手算示例)按理想连续导通模型计算。在 16 V 输入下，标称电感的纹波约为 0.573 A，计入容差后约为 0.716 A，超过目标。

当前版本提供电源设计计算和审查流程。嘉立创 EDA 自动生成原理图及 PCB 的流程仍在规划中。
