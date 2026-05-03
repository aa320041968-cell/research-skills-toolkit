# 科研相关 Skill 工具箱

Codex-first research skill toolkit for Chinese-speaking researchers.  
A shareable set of skills, workflows, and prompt entrypoints for common research tasks.

这个仓库把常见科研场景拆成可复用的 `skills + workflow + 提示词入口`，目标是让你打开仓库后，几分钟内就知道该怎么提任务、该看哪份说明、该走哪条工作流。

这是一份面向分享的 curated public edition，不是某个个人科研工作台的完整镜像。

## 这是什么

- 一个偏 `Codex + AGENTS + skills` 生态的科研工具箱
- 一个面向中文科研用户的可复用工作流仓库
- 一个把“文献整理、统计分析、机器学习、访谈转写、中文润色、研究设计梳理”整合到一起的入口项目

完整说明看 [使用指南](./使用指南.md)。  
Skill 导航看 [`.agents/skills/README.md`](./.agents/skills/README.md)。  
Agent 协作规则看 [`AGENTS.md`](./AGENTS.md)。

## 适合谁

- 想把 AI 当科研助手来用，但不想每次从零写提示词的人
- 想把常见科研任务拆成稳定 workflow 的人
- 想在 `Codex` 类环境里复用研究技能、项目规则和工作流入口的人

## 支持的 4 类科研场景

| 场景 | 推荐 workflow |
|---|---|
| 开题 / 文献综述 | `brainstorming` -> `citation-management` -> `humanize-chinese` |
| 量化数据分析 | `polars` -> `statsmodels` -> `seaborn` -> `matplotlib` |
| 机器学习预测 | `polars` -> `scikit-learn` -> `seaborn` -> `matplotlib` |
| 访谈与质性整理 | `audio-transcriber` -> `humanize-chinese` -> `citation-management` |

## 3 分钟开始

1. 把这个仓库放进你的 `Codex` 工作区，或直接在支持 `AGENTS.md` / `skills` 的代理环境里打开。
2. 优先阅读本页，然后按需要继续看 [使用指南](./使用指南.md)。
3. 直接复制下面一条提示词，把你的数据、文本或研究问题替换进去。

## 直接复制的 3 条提示词

### 1. 通用入口

```text
请你自动判断需要用什么 skill / workflow，直接完成这个科研任务：[把任务写在这里]
```

### 2. 量化数据分析

```text
请自动判断合适 workflow。
根据我的数据完成统计分析并生成图表。
数据文件：[文件路径]
Y = [因变量]
X = [自变量]
covariates = [协变量]
请给出：
1. 合适模型和理由
2. 可运行代码
3. 结果解释
4. 可发表风格图表
```

### 3. 研究设计梳理

```text
请自动判断合适 workflow。
我有一个研究想法，请不要直接给方案，先一步一步问我问题，帮我明确：
1. 研究目标
2. 变量
3. 样本
4. 限制条件
5. 非目标
```

## 仓库结构

- [`README.md`](./README.md)：GitHub 首页入口，先看这个
- [`使用指南.md`](./使用指南.md)：完整中文使用手册，含复制即用模板
- [`AGENTS.md`](./AGENTS.md)：给 Codex 类代理的项目规则和路由提示
- [`.agents/skills/README.md`](./.agents/skills/README.md)：9 个核心 skills 的总览和 workflow 索引
- `.agents/skills/<skill>/SKILL.md`：每个 skill 的原始行为说明

补充说明：
`audio-transcriber` 目录里的 `README.md`、`CHANGELOG.md`、`examples/`、`references/`、`scripts/` 是补充材料，不是新手主入口。

## 包含哪些 Skills

- `audio-transcriber`
- `brainstorming`
- `citation-management`
- `humanize-chinese`
- `matplotlib`
- `polars`
- `scikit-learn`
- `seaborn`
- `statsmodels`

每个 skill 的适用场景、常见调用法和推荐组合，统一写在 [Skill 总览](./.agents/skills/README.md) 和 [使用指南](./使用指南.md) 里。

## 使用提醒

- 这些 skill 是工作流说明，不是“自动保证正确”的黑箱。
- 关键结论、关键引用、关键统计结果都需要人工复核。
- 涉及访谈录音、被试信息、医疗或心理健康数据时，先确认隐私、伦理与数据安全要求。

## License

本仓库使用 [MIT License](./LICENSE)。

你可以在保留许可证的前提下 fork、改造、再分发这个项目。
