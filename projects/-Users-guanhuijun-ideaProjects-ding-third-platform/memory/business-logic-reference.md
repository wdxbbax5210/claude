---
name: business-logic-reference
description: 项目业务逻辑完整梳理文档的引用，供未来对话自动定位和查阅
type: reference
---

项目业务逻辑文档位于 `docs/business-logic.md`，涵盖以下内容：

- **项目概览**：钉钉第三方平台集成 e签宝电子签名服务，Spring Boot + Dubbo + MyBatis 架构
- **架构设计**：策略模式(ApiHandlerFactory) + 模板方法(AbsApiHandler) + 工厂模式(CallBackerFactory)
- **核心业务流程**：机构认证、个人认证、文件签署（上传→发起→签署→下载）、回调处理
- **API 接口清单**：16个 e签宝 API 的 Handler/Req/Rsp/HTTP方法/路径速查表
- **签名机制**：HmacSHA256 + Base64，签名字符串格式为 `{method}\n{accept}\n{Content-MD5}\n{contentType}\n{Date}\n{url}`
- **数据模型**：7张核心表（switch/flow_mapping/flow_task/org/org_auth_record/psn/psn_auth_record）
- **扩展指南**：添加新API的4步标准流程（枚举→Req→Rsp→Handler）

**How to apply:** 当用户提出与 e签宝 API 集成、业务流程、架构设计相关的问题时，先查阅 `docs/business-logic.md` 获取完整上下文，再进行回答或代码修改。
