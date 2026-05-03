# 科研相关 Skills 总览

更新时间：2026-05-03

## 这是什么

这个目录收纳了 9 个和科研工作高频相关的 core skills，偏向以下任务：

- 文献整理
- 统计建模
- 数据清洗
- 可视化
- 中文学术润色
- 录音转写
- 研究设计梳理

如果你是第一次打开这个仓库：

- 先看根目录 `README.md`
- 再看根目录 `使用指南.md`
- 需要细节时，再打开对应 skill 的 `SKILL.md`

## Skills 速查

| Skill | 主要用途 | 最适合你的场景 |
|---|---|---|
| `citation-management` | 文献元数据整理、BibTeX、查重 | 综述、论文参考文献、PubMed 文献清洗 |
| `statsmodels` | 回归、GLM、诊断、论文式统计报告 | 问卷分析、纵向数据、健康心理建模 |
| `seaborn` | 快速统计图、分布图、回归图、多面板图 | 论文初稿图、组会图、探索性分析 |
| `matplotlib` | 精修图表、投稿级出图、排版控制 | 最终论文图、行为实验图、答辩图 |
| `brainstorming` | 先澄清问题，再形成研究设计 | 开题、选题、变量设计、研究框架梳理 |
| `scikit-learn` | 分类、回归、聚类、降维、交叉验证 | 风险预测、特征筛选、个体差异分析 |
| `polars` | 快速清洗和整理大表 | 多波次数据、日志数据、批量合并 |
| `humanize-chinese` | 中文去 AI 味、降模板腔、学术润色 | 中文综述、申请书、答辩稿、计划书 |
| `audio-transcriber` | 录音转写、摘要、说话人区分、纪要 | 访谈、焦点小组、讲座、讨论录音 |

## 4 套常用 Workflow

### 1. 开题 / 文献综述

推荐组合：

- `brainstorming`
- `citation-management`
- `humanize-chinese`

典型顺序：

1. 用 `brainstorming` 把研究问题、变量、样本和非目标说清楚
2. 用 `citation-management` 整理 DOI / PMID / BibTeX
3. 用 `humanize-chinese` 把中文综述或开题材料改得更自然

### 2. 量化数据分析

推荐组合：

- `polars`
- `statsmodels`
- `seaborn`
- `matplotlib`

典型顺序：

1. 用 `polars` 合并、清洗、重塑数据
2. 用 `statsmodels` 建模并做诊断
3. 用 `seaborn` 快速画统计图
4. 用 `matplotlib` 精修成投稿级图片

### 3. 机器学习 / 预测建模

推荐组合：

- `polars`
- `scikit-learn`
- `seaborn`
- `matplotlib`

典型顺序：

1. 用 `polars` 清洗和构造特征
2. 用 `scikit-learn` 训练、验证、比较模型
3. 用 `seaborn` 看分布和表现
4. 用 `matplotlib` 出最终图

### 4. 访谈 / 质性材料整理

推荐组合：

- `audio-transcriber`
- `humanize-chinese`
- `citation-management`

典型顺序：

1. 用 `audio-transcriber` 转逐字稿并提摘要
2. 用 `humanize-chinese` 修整中文摘要或纪要
3. 用 `citation-management` 整理后续写作时要引用的文献

## 什么时候看根目录文档

- 你想先知道这个项目整体怎么用：看 `README.md`
- 你想直接复制提示词开始工作：看 `使用指南.md`
- 你已经确定任务类型，只想快速找 skill：看本文件

## 什么时候看原始 Skill 文件

- 你要看更细的规则、约束、步骤：打开对应目录下的 `SKILL.md`
- 你要看 `audio-transcriber` 的扩展资料：再进入它的 `README.md`、`CHANGELOG.md`、`examples/`、`references/`、`scripts/`
- 你只是第一次上手：先不要一上来就把所有 `SKILL.md` 全读一遍

## 目录说明

- `.agents/skills/<skill>/SKILL.md` 是原始 skill 行为定义
- `audio-transcriber` 目录额外带补充资料，其余 skill 当前以 `SKILL.md` 为主
- 如果 workflow 变化，优先更新根目录文档和本索引页
