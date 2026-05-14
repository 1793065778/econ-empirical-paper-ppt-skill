# Prompt 06：外部文献与话题扩展

## 触发条件

只有用户明确要求以下任一内容时启动：

- 补充文献
- 扩展话题
- 顶刊对比
- 加入外部研究
- 汇报需要更深的文献背景

默认不启动。

## 任务

生成：

1. `outputs/literature_request.md`
2. `outputs/literature_results.md`
3. `outputs/topic_expansion.md`
4. `outputs/ppt_blueprint_extension.md`

## 外部文献 Skill 交接

先生成 `literature_request.md`，交给 CNKI / Google Scholar / 文献检索 Skill。

文献检索要求：

- 默认3—5篇
- Google Scholar + CNKI 双通道
- 每篇必须有：题名、作者、期刊、年份、链接或 DOI
- 信息不完整不得进入正式 PPT

## literature_results.md 检查

只做基础真实性检查：

- 是否有题名
- 是否有作者
- 是否有期刊
- 是否有年份
- 是否有链接或 DOI

## topic_expansion.md 内容

1. 目标论文所属大话题
2. 研究脉络图
3. 3—5篇高水平文献矩阵
4. 与目标论文比较
5. 未来研究方向

## ppt_blueprint_extension.md 页面结构

控制在3—5页：

1. 从目标论文到研究话题
2. 高水平文献对比矩阵
3. 目标论文不足与改进方向
4. 可选：未来研究方向
5. 可选：综合启发

## 禁止

- 不得把扩展模块写成普通文献综述
- 不得加入信息不完整的文献
- 不得编造 DOI 或链接
- 不得让外部文献喧宾夺主
