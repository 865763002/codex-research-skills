# Codex Research Skills

面向 Codex 的科研技能集，覆盖论文检索、飞书与 Zotero 入库、论文精读、模型和实验设计、科研绘图、写作与审稿。可以使用 `$research` 串联多个步骤，也可以直接调用单个技能。

## 快速开始

```bash
git clone https://github.com/865763002/codex-research-skills.git
cd codex-research-skills
```

在 Codex 中打开克隆后的目录。使用 Codex CLI 时，可在该目录运行 `codex`。Codex 从项目的 [`.agents/skills/`](.agents/skills) 加载技能，每个模块的入口是 `SKILL.md`。[Codex 技能加载说明](https://learn.chatgpt.com/docs/build-skills)

```text
$research 检索近期的医学图像分割论文，精读最相关的三篇并整理成证据矩阵。
$experiment-analysis 核对这份逐病例结果中的 Dice 和 HD95，再解释模型间的差异。
$paper-intake 把这篇论文登记到本次指定的飞书表格 <链接>，并归档至 Zotero。论文 DOI 为 <DOI>。
```

## 技能索引

| 阶段 | 技能 | 用途 |
| --- | --- | --- |
| 综合 | [`$research`](.agents/skills/research/SKILL.md) | 根据目标选择模块，按需要交接文献、数据和稿件 |
| 文献 | [`$paper-search`](.agents/skills/paper-search/SKILL.md) | 按主题检索论文，核对版本和出处 |
| 文献 | [`$paper-intake`](.agents/skills/paper-intake/SKILL.md) | 核对书目并去重，登记到飞书，归档条目和 PDF 到 Zotero |
| 文献 | [`$paper-reading`](.agents/skills/paper-reading/SKILL.md) | 精读论文，按条目或分类整理 Zotero 书目字段、中文笔记和标签 |
| 文献 | [`$literature-review`](.agents/skills/literature-review/SKILL.md) | 用证据矩阵比较研究并撰写综述 |
| 研究方案 | [`$research-innovation`](.agents/skills/research-innovation/SKILL.md) | 从研究空白提出可检验的假设 |
| 研究方案 | [`$model-design`](.agents/skills/model-design/SKILL.md) | 设计网络结构、数据流、张量接口和验证方案 |
| 研究方案 | [`$experiment-design`](.agents/skills/experiment-design/SKILL.md) | 规划数据划分、基线、消融和评估口径 |
| 实验与表达 | [`$experiment-analysis`](.agents/skills/experiment-analysis/SKILL.md) | 核对指标、样本对齐和统计结果 |
| 实验与表达 | [`$scientific-drawing`](.agents/skills/scientific-drawing/SKILL.md) | 绘制实验结果图、架构图和流程图 |
| 实验与表达 | [`$academic-writing`](.agents/skills/academic-writing/SKILL.md) | 依据证据起草或修改论文章节 |
| 投稿前 | [`$academic-polishing`](.agents/skills/academic-polishing/SKILL.md) | 保留技术含义并润色学术英语 |
| 投稿前 | [`$paper-reviewer`](.agents/skills/paper-reviewer/SKILL.md) | 模拟评议稿件，给出带定位的修改意见 |
| 投稿前 | [`$citation-check`](.agents/skills/citation-check/SKILL.md) | 核查书目、引用对应关系和来源对论断的支持程度 |

如已安装同名的 `literature-review`，可用 `$research 文献综述 …` 指定本项目的综述模块。

## 接入与目录

- [飞书与 Zotero 接入](docs/integrations.md)包含连接要求和入库示例。飞书目标由用户在每次入库时提供。
- [专项技能索引](.agents/skills/research/references/installed-skills.md)说明如何按需调用已安装的 ARS-Codex、引文管理、统计分析和可视化工具。
- [`.agents/skills/`](.agents/skills)包含可直接加载的模块以及各模块的支持文件。

## 参考项目

- 学术工作流的组织参考 [Academic Research Skills](https://github.com/Imbad0202/academic-research-skills)。
- 面向具体任务的技能索引和科研工具选择参考 [Scientific Agent Skills](https://github.com/K-Dense-AI/scientific-agent-skills)。
- Zotero 条目匹配、结构化笔记和标签整理参考 [Zotero Paper Review](https://github.com/Jin1Xu/zotero-paper-review)。
