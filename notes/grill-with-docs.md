# grill-with-docs：边追问边沉淀术语与关键决策

## 收录结论

已收录。适合有固定项目目录、需要跨会话维护统一术语和关键决策的长期项目。

## 组成与依赖

- `grill-with-docs`：手动入口。
- `grilling`：分轮追问规则，此前已经收录。
- `domain-modeling`：维护 `GLOSSARY.md` 和 ADR，并附两份格式模板。

三者一起使用才能完整运行；本仓库没有重复添加已经存在的 `grilling`。

## 核心亮点

1. **统一项目语言**：发现模糊、冲突或一词多义时，明确规范叫法并写入术语表。
2. **用场景测试边界**：通过具体和边缘场景检查概念关系，不停留在“大家似乎都懂”。
3. **核对说法与实现**：当用户描述与代码或配置不一致时，明确指出矛盾。
4. **即时沉淀已确认术语**：术语解决后就更新，而不是积压到讨论结束。
5. **克制地记录 ADR**：只有难以逆转、缺少背景会令人困惑且存在真实取舍的决定才记录。
6. **支持多个上下文**：通过 `GLOSSARY-MAP.md` 区分不同业务领域的术语和决策。

## 适合我的场景

- 统一“制度原文、HR 裁定、补充信息、现行口径”等项目术语。
- 区分“同步制度、同步技能、发布、热更新、回归”的具体含义。
- 记录 V2 唯一知识源、FAQ 优先和留档不检索等关键决定的原因。
- 多窗口协作时减少不同会话对同一概念的不同理解。

## 使用注意与本地化建议

- **只记录已确认内容**：术语和决定仍在讨论时，不应写成既定事实。
- **术语表不是规格文档**：实现步骤、待办和配置细节不应塞进 `GLOSSARY.md`。
- **临时讨论不必使用**：没有固定项目目录或不需要留下文档时，`grill-me` 更轻量。
- **ADR 不宜泛滥**：容易逆转或没有真实取舍的普通决定不需要记录。
- 当前仓库保留上游原文；上述内容只是适配备注，不代表已经修改或安装技能。

## 文件清单

- `skills/engineering/grill-with-docs/SKILL.md`
- `skills/engineering/grill-with-docs/agents/openai.yaml`
- `skills/engineering/domain-modeling/SKILL.md`
- `skills/engineering/domain-modeling/ADR-FORMAT.md`
- `skills/engineering/domain-modeling/GLOSSARY-FORMAT.md`
- `skills/engineering/domain-modeling/agents/openai.yaml`
- 既有依赖：`skills/productivity/grilling/`

## 来源与许可

- 上游仓库：https://github.com/mattpocock/skills
- 收录版本：https://github.com/mattpocock/skills/commit/de544d8daf3a6da0c6e55fee8b0c136bef0b1b8e
- 许可证：MIT，版权与许可声明保存在仓库根目录 `LICENSE`。
