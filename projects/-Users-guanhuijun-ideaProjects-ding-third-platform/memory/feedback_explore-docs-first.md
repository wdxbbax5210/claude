---
name: 优先读文档再分析代码
description: 探索项目上下文时，应优先读取已有的文档（如 docs/business-logic.md），文档覆盖不到的部分再去分析代码结构，避免并行做两件重复的事
type: feedback
---

探索项目上下文时，优先读取已有文档（如 `docs/business-logic.md`），文档中已有的信息不要再通过代码分析重复获取。只有文档未覆盖的部分才去分析代码。

**Why:** 用户指出 `docs/business-logic.md` 已包含完整的项目结构、API 清单、Handler 模式等信息，并行读取文档和 Agent 探索代码产生了冗余工作。

**How to apply:** 探索上下文时，先读文档，再根据缺失部分有针对性地分析代码。不要默认并行做两件事。
