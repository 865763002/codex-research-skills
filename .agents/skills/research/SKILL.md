---
name: research
description: 统筹科研工作流。适用于论文检索、飞书和 Zotero 论文入库、精读与文库整理、综述、创新构思、模型与实验、绘图、写作、审稿和引文核查，以及串联这些科研环节。
---

# 科研助手

## 选择并执行模块

1. 优先执行用户点名的模块。用户也可以用中文描述目标，按下表匹配交付物。
2. 以本文件所在目录为基准，打开所选模块的 `SKILL.md`，按正文执行。每次只读当前任务需要的模块。模块是同一技能目录下的兄弟目录，也可用表里的命令独立调用。
3. 涉及多步时，按依赖顺序执行。将上一步已经拿到的论文清单、原文证据、配置、评估口径、结果表或稿件交给下一步。用户在对话中指定新模块时，沿用相关材料并执行新请求。
4. 优先利用当前会话已提供的文件和可用工具。需要补查时使用适合任务的检索、论文读取、代码或数据分析工具。正文、数据或工具无法取得时，继续完成有依据的部分，注明缺失项及其对结论的影响。
5. 交付内容保留可复核的出处、文件路径或实验口径。标明哪些结论来自已核对的来源、哪些是待验证假设。产物格式与实际处理范围以用户请求为准。

遇到系统综述、参考文献核查、样本量估算、统计检验或投稿绘图时，按[专项技能索引](references/installed-skills.md)选择当前环节需要的已安装技能。

## 模块索引

| 交付目标 | 独立调用 | 模块说明 |
| --- | --- | --- |
| 按主题获得论文清单 | `$paper-search` | [论文检索](../paper-search/SKILL.md) |
| 把指定论文登记到用户提供的飞书表格并归档至 Zotero | `$paper-intake` | [论文入库](../paper-intake/SKILL.md) |
| 从指定论文提取方法、结果和局限，或整理 Zotero 已有条目和分类 | `$paper-reading` | [论文精读与 Zotero 整理](../paper-reading/SKILL.md) |
| 跨论文比较并形成文献综述 | `$literature-review` | [文献综述](../literature-review/SKILL.md) |
| 从证据和现有工作的限制提出研究假设 | `$research-innovation` | [科研创新点挖掘](../research-innovation/SKILL.md) |
| 设计网络结构和实现接口 | `$model-design` | [网络模型设计](../model-design/SKILL.md) |
| 制定对照、消融和评估方案 | `$experiment-design` | [实验设计](../experiment-design/SKILL.md) |
| 核对指标并解释已有实验结果 | `$experiment-analysis` | [实验结果分析](../experiment-analysis/SKILL.md) |
| 生成论文图表或结构示意图 | `$scientific-drawing` | [科研绘图](../scientific-drawing/SKILL.md) |
| 依据已有证据撰写或重写论文 | `$academic-writing` | [学术论文撰写](../academic-writing/SKILL.md) |
| 在保留原意的前提下编辑学术英语 | `$academic-polishing` | [学术英语润色](../academic-polishing/SKILL.md) |
| 以审稿人的视角评阅稿件 | `$paper-reviewer` | [模拟审稿](../paper-reviewer/SKILL.md) |
| 核对书目、正文引文和文献证据 | `$citation-check` | [参考文献核查](../citation-check/SKILL.md) |

如果技能选择器有同名的 `literature-review`，用 `$research 文献综述` 会打开上表链接指向的项目模块。

## 串联示例

- “论文入库，题目或 DOI 是……，本次飞书目标链接是……”使用论文入库模块。如果用户还要求精读并保存 Zotero 笔记，在确认 Zotero 条目后交给论文精读模块。
- “查肿瘤分割的近期论文，精读最相关的三篇并整理研究空白”依次使用论文检索、论文精读、文献综述和科研创新点挖掘。
- “结合当前代码设计改进网络和消融方案”依次使用网络模型设计和实验设计。用户要求论证新颖性时，先核对相关工作。
- “分析这份逐病例结果，画图并写 Results”依次使用实验结果分析、科研绘图和学术论文撰写。三个环节沿用同一份经核对的结果和统计口径。
