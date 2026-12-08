# Skill 上传规则

## 文件位置

- 主 Skill 放到 `skills/power-skill/SKILL.md`，使用 UTF-8 和 YAML 文件头，至少填写 `name: power-skill` 和 `description`。
- 仅在 Skill 实际使用时添加 `references/` 或 `scripts/`，从 `SKILL.md` 用相对路径链接。各目录统一纳入本仓库。
- 自有的原理图、PCB 子 Skill 如需单独加载，各自使用一个目录和一份 `SKILL.md`。复用外部 Skill 时，在根目录 README 记录来源、版本和加载方法。随仓库分发前核对许可证。

## 提交内容

- 写清 Skill 的触发条件、需要追问的参数、各阶段怎样交接数据，以及失败时怎样报告。调用嘉立创 EDA CLI 时，记录适用的客户端版本与复现方式。
- 同步更新中文 README，让评审者能从安装说明找到运行入口、案例、预期结果和参赛话题。
- 可分享的样例工程和运行证据放在根目录 `examples/`。成功案例应保留完整工程目录，包括 `.eprj3` 及其配套文件。记录实际模型名称、版本和运行结果。
- 提交前核对公开内容，排除 API 密钥、账号凭据、私人路径和未经授权的工程文件。
- 从启动起按实际开发进度提交，提交说明写明可核对的改动。每个声称可运行的案例应能按仓库说明复现。

[赛事官网 · 作品提交要求](https://oshwhub.com/activities/ai-hardware-tool-ecosystem#l-guide)
