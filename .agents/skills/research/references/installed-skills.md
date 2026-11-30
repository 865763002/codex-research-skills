# 已安装的科研专项技能

从当前环境的技能清单定位需要的 `SKILL.md` 并读取其执行要求。只读取与当前任务相关的条目。执行工具前核对所需依赖和访问条件。缺少适用技能或依赖时，沿用项目模块能完成的步骤，并说明实际采用的方法。

## ARS-Codex 工作流

从 `academic-research-suite` 的入口开始，按任务读取该适配器分配的工作流。常用入口和交接材料如下。

| 用户任务 | ARS 工作流文件 | 交接材料 |
| --- | --- | --- |
| 系统综述或 Meta 分析 | `ars/deep-research/WORKFLOW.md` | 研究问题、检索记录、纳入研究、风险评估和适用的综合方法 |
| 根据纳排标准筛选已有记录 | `ars/sr-screener/WORKFLOW.md` | 筛选协议、已有材料、纳排理由、冲突和计数 |
| 学术稿件撰写、修订或投稿前引文核查 | `ars/academic-paper/WORKFLOW.md` | 稿件版本、写作范围、已核对引文、已有结果和待补证据 |
| 稿件深度审稿或修订复核 | `ars/academic-paper-reviewer/WORKFLOW.md` | 稿件、定位明确的审稿意见、作者修改和复核状态 |
| 用户明确要求完整的研究到投稿流程 | `ars/academic-pipeline/WORKFLOW.md` | 研究问题、已完成的阶段、相应产物和未解决事项 |

项目入口负责串联用户当前要求的阶段。应用 ARS 时，从已有材料对应的阶段继续，并保留该阶段所需的证据与未决项。[Academic Research Skills](https://github.com/Imbad0202/academic-research-skills)

## K-Dense 科研工具

| 用户任务 | 已安装技能 | 适用范围 |
| --- | --- | --- |
| 核对论文元数据、DOI 或生成 BibTeX | `citation-management` | 查证书目信息、标识符与版本。需要判断引文能否支持某个论断时，继续核对论文原文。 |
| 设计随机化、区组或析因实验 | `experimental-design` | 处理分配、顺序和设计矩阵。模型对照与消融继续遵守项目数据契约。 |
| 样本量或统计功效分析 | `statistical-power` | 根据研究终点、设计、预期效应和目标功效估算，记录输入假设。 |
| 分析已有实验数据 | `statistical-analysis` | 选择检验、检查假设、计算效应量和区间，保留配对与分组结构。 |
| 生成和检查投稿图 | `scientific-visualization` | 依据原始数据、目标版面和导出要求生成或检查图表。 |

按任务所需选择具体工具与数据来源。[Scientific Agent Skills](https://github.com/K-Dense-AI/scientific-agent-skills)
