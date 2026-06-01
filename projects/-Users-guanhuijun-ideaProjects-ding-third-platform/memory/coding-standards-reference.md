---
name: coding-standards-reference
description: 项目编码规范的引用，供未来对话按需查阅
type: reference
---

项目编码规范正式文档位于 `docs/standards/coding-standards.md`，核心要点：

- **策略类（Handler/CallBacker）**：类注释含 @author/@date/@description/@see，使用 @Component 注解
- **DTO 模型类**：必须使用 @Data + @ApiModel + @ApiModelProperty 注解，实现 Serializable
- **命名规范**：策略类用 XxxCallBacker/XxxApiHandler 后缀，DTO 用 Info/Payload/Request/Response 后缀
- **代码组织**：导入顺序为 Java标准库 → 第三方库 → 项目内部包
- **参考模板**：`AuthFlowDetailApiHandler.java`（Handler）、`AuthorizedInfo.java`（DTO）

**How to apply:** 当创建新的 Handler/CallBacker/DTO 类时，先查阅 `docs/standards/coding-standards.md` 获取完整规范，确保代码风格一致。
