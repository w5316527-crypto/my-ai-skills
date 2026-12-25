# my-ai-skills

精选 AI Agent Skills：逐项评审、中文备注与实践记录。

这里只保存逐项确认后收录的技能，不是上游仓库的完整镜像。

## 仓库结构

- `skills/`：保留上游原始技能文件与目录结构。
- `notes/`：中文评审备注，记录用途、亮点、适用场景和本地化建议。

## 已收录技能

| 技能 | 分类 | 中文备注 | 收录理由 |
| --- | --- | --- | --- |
| `grill-me` + `grilling` | Productivity | [查看备注](notes/grill-me.md) | 在动手前分轮澄清目标、边界与取舍，减少需求理解偏差。 |
| `handoff` | Productivity | [查看备注](notes/handoff.md) | 将当前工作压缩成可续接的交接文档，适合长任务换窗口或更换助手。 |
| `teach` | Productivity | [查看备注](notes/teach.md) | 围绕真实目标持续教学，保存学习进度，并通过短课程和练习促进长期掌握。 |
| `to-questionnaire` | Productivity | [查看备注](notes/to-questionnaire.md) | 将需要他人补充或裁定的信息差整理成结构清楚、方便回答的问卷。 |
| `wait-what` | Productivity | [查看备注](notes/wait-what.md) | 在没听懂时补充缺失背景，用更简单且术语统一的方式重新解释。 |
| `writing-for-agents` | Productivity | [查看备注](notes/writing-for-agents.md) | 指导编写结构清楚、按需加载、完成标准可核验的 AI 规则与技能文档。 |
| `grill-with-docs` + `domain-modeling` | Engineering | [查看备注](notes/grill-with-docs.md) | 在追问方案的同时沉淀统一术语和关键决策，适合长期演进的项目。 |
| `wayfinder` | Engineering | [查看备注](notes/wayfinder.md) | 将跨会话、路线不清的大项目整理为决策地图，区分当前决策、未明确问题与范围外事项。 |
| `retro` | Engineering | [查看备注](notes/retro.md) | 基于真实会话记录复盘助手环境，区分应补自动检查、应改规则与应精简的内容。 |
| `prototype` | Engineering | [查看备注](notes/prototype.md) | 用可丢弃、可点击的原型验证业务状态模型或比较不同界面方案，再决定是否进入正式实现。 |
| `diagnosing-bugs` | Engineering | [查看备注](notes/diagnosing-bugs.md) | 先建立能抓住具体故障的反馈回路，再最小化复现、验证假设、修复并回归。 |
| `research` | Engineering | [查看备注](notes/research.md) | 依据一手资料开展调研，将逐项结论及来源整理成可保存、可回查的 Markdown 报告。 |
| `tdd` | Engineering | [查看备注](notes/tdd.md) | 通过公开边界和独立预期，以先红后绿的小循环建立可靠行为测试。 |

## 来源与许可

- 上游项目：[mattpocock/skills](https://github.com/mattpocock/skills)
- 原始技能遵循 MIT License，版权与许可声明见 [LICENSE](LICENSE)。
- 中文备注用于个人评审与后续适配，不代表上游已经包含这些建议。
