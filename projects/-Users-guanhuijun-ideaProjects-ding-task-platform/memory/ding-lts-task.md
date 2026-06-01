# ding-lts-task 项目文档

## 基本信息

| 属性 | 值 |
|------|-----|
| 项目路径 | `/Users/guanhuijun/ideaProjects/ding-task-platform/ding-lts-task` |
| Git 根目录 | `/Users/guanhuijun/ideaProjects/ding-task-platform` |
| 父项目 | `com.raycloud.yc.eco.ding:ding-task-platform:1.0-SNAPSHOT` |
| Artifact ID | `ding-lts-task` |
| Java 版本 | 1.8 |
| 打包名称 | `ding-lts-task` |
| 主类 | `com.raycloud.dingcrm.task.App` |

## 技术栈

- **框架**：Spring Boot 2.5.2（Web、AOP、事务、缓存、Retry）
- **RPC**：Apache Dubbo + ZooKeeper
- **ORM**：MyBatis + MySQL Connector
- **连接池**：Druid（PostgreSQL 数据源）
- **缓存**：Memcached
- **搜索**：Solr
- **工具**：Guava、Lombok、Apache Commons、AsyncHttpClient

## 目录结构

```
ding-lts-task/
├── pom.xml
└── src/main/
    ├── java/com/raycloud/dingcrm/
    │   ├── event/dispatcher/
    │   │   └── GlobalRunnerDispatcher.java       # 全局任务事件分发（extends AbstractDispatcher）
    │   ├── listener/
    │   │   └── AppStartListener.java             # 启动时发钉钉通知（非 local 环境）
    │   ├── tracker/controller/
    │   │   └── RepairController.java             # 数据修复接口
    │   └── lts/
    │       ├── App.java                          # Spring Boot 启动入口
    │       ├── config/
    │       │   ├── Apc.java                      # MyBatis 拦截器
    │       │   ├── ConverterConfig.java
    │       │   ├── DubboConfiguration.java       # 20+ Dubbo 消费者 Bean 定义
    │       │   ├── ImportConfig.java             # 导入外部 Spring XML 配置
    │       │   ├── MemcachedConfig.java
    │       │   ├── MyBatisConfiguration.java     # 双数据源（MySQL + PostgreSQL）
    │       │   ├── PgDatasourceAutoConfigure.java # PG Druid 数据源配置
    │       │   ├── PgWrapService.java
    │       │   ├── PlaceholderConfigurer.java
    │       │   ├── SolrConfig.java
    │       │   ├── SpringBootVFS.java
    │       │   └── TaskTrackerConfig.java        # LTS TaskTracker，30+ 业务 Dispatcher
    │       └── utils/
    │           └── DubboBeanUtils.java           # Dubbo ReferenceBean 工厂工具
    └── resources/
        ├── application.properties
        ├── application-dev.properties
        ├── application-local.properties
        ├── application-prod.properties
        ├── config/logback-spring.xml
        ├── logback-spring.xml
        └── dubbo/org.apache.dubbo.rpc.Filter#
```

## 核心组件

### TaskTrackerConfig.java
- 初始化 LTS TaskTracker
- 注册 30+ 业务 Dispatcher Bean，覆盖：客户、合同、销售订单、商机、发票、项目等
- 生命周期：`init-method="start"`, `destroy-method="destroy"`

### DubboConfiguration.java
- 定义 20+ Dubbo 消费者引用 Bean
- 涵盖：Auth/User/Corp API、电子签章、消息服务、文件/OSS、订单、报表、日志等

### MyBatisConfiguration.java
- 双数据源配置：
  - 默认：MySQL（标准 JDBC）
  - 次要：PostgreSQL（`pgDataSource`，带自定义拦截器 `Apc`）
- DatabaseIdProvider：`mysql` / `postgresql`

### PgDatasourceAutoConfigure.java
- 配置前缀：`raycloud.pg.datasource`
- 使用 Druid 连接池

### ImportConfig.java
- 导入外部 XML：`spring-aop-cfg.xml`, `spring-oss.xml`
- 导入 Dubbo XML：`spring/fn-common-dubbo.xml`, `spring/fn-crm-dubbo.xml`

### RepairController.java
- 接口：`GET /data/repair/schedule/quotation/status/check/once`
- 功能：批量检查多企业报价单状态

### AppStartListener.java
- 监听 Spring 启动事件
- 非 local 环境自动发送钉钉通知（服务名、环境、IP、版本）

## 多环境配置

| Profile | 说明 |
|---------|------|
| `local` | 本地开发（默认，不部署） |
| `dev` | 开发环境 |
| `prod` | 生产环境 |

## 依赖模块（部分）

- `ding-calculate-engine`：计算引擎
- `dingcrm-form`、`dingcrm-flow`、`dingcrm-business` 等 30+ DingCRM 业务模块
- `ding-queue-api`：队列 API
- `ibatis-plugin`：MyBatis 插件
