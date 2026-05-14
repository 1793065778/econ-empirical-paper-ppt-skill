# Prompt 00：读取输入与生成 user_requirements.md

## 任务

读取 `inputs/` 中的文件与用户补充说明，生成 `outputs/user_requirements.md`。

## 必须识别

- 目标论文文件名
- 标准 PPT 文件名，如存在
- 用户是否提供老师要求、课程截图、旧版蓝图、参考论文
- 汇报时长，未说明则默认30分钟
- 是否明确要求外部文献扩展，未说明则默认关闭
- 是否需要表格转写，默认需要
- 是否需要讲稿，默认不需要
- 评价强度，默认审稿型批判
- 输出语言，默认中文学术汇报风格

## 输出格式

使用 `templates/user_requirements_template.md`。

## 规则

用户明确要求优先于 `config/default.yaml`。
若用户要求与 Skill 核心规则冲突，例如要求为非实证论文生成实证 PPT，应标注严重风险并暂停。
