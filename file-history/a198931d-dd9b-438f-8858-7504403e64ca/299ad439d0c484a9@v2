# CorpProject Basic CRUD 模板实现计划

> 创建日期: 2026-05-06
> 模块: ding-data-engine / project

---

## 1. 背景

根据设计规范 `2026-05-06-business-object-basic-crud-template.md`，需要将 `corp_project` 的标准 CRUD 操作剥离为独立的 Basic 模板文件。

**现有问题**：
- `corp_project-sqlmap.xml` 包含大量 JOIN 查询（与 flow、stage、customer 表关联）
- `corp_project-pg-sqlmap.xml` 包含定制 SQL（pg_insert、pg_update、pg_batch_insert、pg_deleteByCorp 等）
- 文件臃肿，难以维护

**解决方案**：
- 创建 `corp_project-basic-sqlmap.xml` - MySQL 标准 CRUD
- 创建 `corp_project-basic-pg-sqlmap.xml` - PostgreSQL 标准 CRUD（selective 更新 + 批量插入）
- 创建配套的 DAO、Service、Query 类

---

## 2. 适用条件确认

| 条件 | 状态 | 说明 |
|-----|------|------|
| **POJO 继承** | ✓ | CorpProject 继承 BusinessDeployTempPojo，符合 BusinessDeployBase sqlmap 设计 |
| **公共字段** | ✓ | 包含 BusinessDeployBase 定义的公共字段（corp_id, template_id, charger_id 等） |
| **分表策略** | ✓ | 使用企业级分表 CORP_SHARING_32 |
| **数据库类型** | ✓ | MySQL + PostgreSQL |

---

## 3. CorpProject 业务字段清单

### 3.1 基础字段 (CorpProject)

| 字段名 | 数据库列名 | 类型 |
|-------|-----------|------|
| projectName | project_name | String |
| projectNo | project_no | String |
| stageFlowSnapshotId | stage_flow_snapshot_id | Long |
| stageFlowCode | stage_flow_code | String |
| stageCode | stage_code | String |
| projectStatus | project_status | String |
| beginTime | begin_time | Date |
| endTime | end_time | Date |
| budget | budget | BigDecimal |
| remark | remark | String |
| attachmentUrl | attachment_url | String |
| contractGrossProfit | contract_gross_profit | BigDecimal |
| contractGrossProfitRate | contract_gross_profit_rate | BigDecimal |
| cashGrossProfit | cash_gross_profit | BigDecimal |
| cashGrossProfitRate | cash_gross_profit_rate | BigDecimal |
| payableTaxAmount | payable_tax_amount | BigDecimal |
| customerId | customer_id | Long |
| keepId | keep_id | Long |
| keepRecordStatus | keep_record_status | String |
| printCount | print_count | Integer |
| reimburseFlowStatus | reimburse_flow_status | String |
| flowLastApproveTime | flow_last_approve_time | Date |
| flowCurNodeApproverId | flow_cur_node_approver_id | String[] |
| flowCurNodeApproverDataId | flow_cur_node_approver_data_id | String[] |
| flowCurNodeName | flow_cur_node_name | String |
| aiMeetingRecordId | ai_meeting_record_id | Long |
| aiMeetingTime | ai_meeting_time | Date |
| aiMeetingCnfMethod | ai_meeting_cnf_method | String |
| aiMeetingReviewId | ai_meeting_review_id | Long |
| aiMeetingReviewRiskType | ai_meeting_review_risk_type | String |
| aiMeetingReviewPreview | ai_meeting_review_preview | String |
| sourcePlatform | source_platform | String |

### 3.2 扩展字段 (CorpProjectSO)

| 字段名 | 数据库列名 | 类型 |
|-------|-----------|------|
| stageName | stage_name | String |
| stageFlowName | stage_flow_name | String |
| customName | custom_name | String |
| keepRecordId | keep_record_id | String |
| keepTime | keep_time | Date |
| keepContent | keep_content | String |

---

## 4. 实现步骤

### Step 1: 创建 MySQL Basic Sqlmap

**文件**: `data-engine-dao/src/main/resources/mappers/project/corp_project-basic-sqlmap.xml`

**内容结构**：
```xml
<mapper namespace="CorpProject">
    <!-- resultMap 继承 BusinessDeployBase -->
    <resultMap id="corpProject" type="CorpProject" 
               extends="BusinessDeployBase.businessDeployBasePojo">
        <!-- 业务字段映射 -->
    </resultMap>
    
    <!-- base_col 引入公共列 -->
    <sql id="base_col">
        <include refid="BusinessDeployBase.common_col"/>,
        <!-- 业务字段列 -->
    </sql>
    
    <!-- 标准 CRUD sqlId -->
    <select id="querySingleBeanByKey">
    <delete id="deleteSingleBeanByKey">
    <delete id="deleteSingleBeanByKeys">
    <delete id="deleteSingleBeanByCorpId">
    <update id="updateSingleBeanByKey">
    <select id="querySingleBeanListWithPage">
    <select id="querySingleBeanListCount">
    <select id="querySingleBeanList">
    <insert id="insertSingleBean">
</mapper>
```

### Step 2: 创建 PostgreSQL Basic Sqlmap

**文件**: `data-engine-dao/src/main/resources/mappers/project/corp_project-basic-pg-sqlmap.xml`

**内容结构**：
```xml
<mapper namespace="CorpProject">
    <!-- 复用 MySQL 的 table_name、resultMap -->
    
    <!-- PostgreSQL 特有 sqlId -->
    <update id="pg_updateFullBeanByKey" databaseId="postgresql">
        <!-- 使用 selective 参数控制 -->
    </update>
    
    <insert id="pg_insertFullBeanByKey" databaseId="postgresql">
        <!-- ON CONFLICT DO NOTHING -->
    </insert>
    
    <insert id="pg_batchInsertFullBeanByKey" databaseId="postgresql">
        <!-- 批量插入 -->
    </insert>
</mapper>
```

### Step 3: 创建 MySQL Basic DAO

**文件**: `data-engine-dao/src/main/java/com/raycloud/yc/eco/ding/app/sr/project/dao/CorpProjectBasicDao.java`

**关键方法**：
- insertSingleBean
- querySingleBeanByKey
- deleteSingleBeanByKey
- deleteSingleBeanByKeys
- deleteSingleBeanByCorpId
- updateSingleBeanByKey
- querySingleBeanListWithPage
- querySingleBeanList
- querySingleBeanListCount

### Step 4: 创建 PostgreSQL Basic DAO

**文件**: `data-engine-dao/src/main/java/com/raycloud/yc/eco/ding/app/sr/project/dao/CorpProjectBasicPGDao.java`

**关键方法**：
- insertFullBeanByKey
- batchInsertFullBeanByKey
- deleteSingleBeanByKey（复用 MySQL sqlId）
- deleteSingleBeanByKeys（复用 MySQL sqlId）
- deleteSingleBeanByCorpId（复用 MySQL sqlId）
- updateFullBeanByKey（带 selective 参数）

### Step 5: 创建 MySQL Basic Service

**文件**: 
- `data-engine-dao/src/main/java/com/raycloud/yc/eco/ding/app/sr/project/service/CorpProjectBasicService.java`（接口）
- `data-engine-dao/src/main/java/com/raycloud/yc/eco/ding/app/sr/project/service/impl/CorpProjectBasicServiceImpl.java`（实现）

### Step 6: 创建 PostgreSQL Basic Service

**文件**: 
- `data-engine-dao/src/main/java/com/raycloud/yc/eco/ding/app/sr/project/service/CorpProjectBasicPGService.java`（接口）
- `data-engine-dao/src/main/java/com/raycloud/yc/eco/ding/app/sr/project/service/impl/CorpProjectBasicPGServiceImpl.java`（实现）

### Step 7: 创建 Basic Query

**文件**: `data-engine-dao/src/main/java/com/raycloud/yc/eco/ding/app/sr/project/query/CorpProjectBasicQuery.java`

**关键点**：
- 继承 BusinessDeployBaseQuery
- 只设置主表 tableId（去除 JOIN 相关的 flowTableId、stageTableId、customerTableId）
- 业务字段类型映射（不带表别名前缀）

---

## 5. 关键设计决策

### 5.1 sqlId 命名对照

**MySQL sqlId 原命名 → 新命名**：
| 原命名 | 新命名 |
|-------|-------|
| getCorpProjectByKey | querySingleBeanByKey |
| getCorpProjectListWithPage | querySingleBeanListWithPage |
| getCorpProjectListCount | querySingleBeanListCount |
| getCorpProjectList | querySingleBeanList |
| deleteByKey | deleteSingleBeanByKey |
| - | deleteSingleBeanByKeys（新增） |
| - | deleteSingleBeanByCorpId（新增） |
| updateCorpProjectByKey | updateSingleBeanByKey |
| insertCorpProject | insertSingleBean |

**PostgreSQL sqlId 原命名 → 新命名**：
| 原命名 | 新命名 |
|-------|-------|
| pg_updateCorpProjectByKey | pg_updateFullBeanByKey |
| pg_insertCorpProject | pg_insertFullBeanByKey |
| pg_bgatch_insertCorpProject | pg_batchInsertFullBeanByKey |

### 5.2 namespace 保持不变

- MySQL 和 PostgreSQL 共用 `namespace="CorpProject"`
- PostgreSQL 复用 MySQL 的 `table_name`、`resultMap`、DELETE sqlId

### 5.3 WHERE 条件顺序

- 统一使用 `corp_id=#{corpId} AND id=#{id}`（corp_id 在前）

---

## 6. 参考文件

| 文件 | 作用 |
|-----|------|
| `corp_visit_sign_record-basic-sqlmap.xml` | MySQL CRUD 模板参考 |
| `corp_visit_sign_record-basic-pg-sqlmap.xml` | PostgreSQL CRUD 模板参考 |
| `business_deploy_base-sqlmap.xml` | 公共 SQL fragment |
| `CorpProject.java` | 业务字段定义 |
| `CorpProjectSO.java` | 扩展字段定义 |

---

## 7. 验证方案

1. **编译验证**: 运行 `mvn compile` 确保无语法错误
2. **单元测试**: 使用现有项目的测试框架验证 CRUD 操作
3. **SQL 验证**: 检查生成的 SQL 是否正确（通过 MyBatis 日志）
4. **命名规范验证**: 确保 sqlId 符合设计规范

---

## 8. 文件清单

| 文件 | 状态 | 路径 |
|-----|------|------|
| `corp_project-basic-sqlmap.xml` | 新建 | `data-engine-dao/src/main/resources/mappers/project/` |
| `corp_project-basic-pg-sqlmap.xml` | 新建 | `data-engine-dao/src/main/resources/mappers/project/` |
| `CorpProjectBasicDao.java` | 新建 | `data-engine-dao/src/main/java/.../sr/project/dao/` |
| `CorpProjectBasicPGDao.java` | 新建 | `data-engine-dao/src/main/java/.../sr/project/dao/` |
| `CorpProjectBasicQuery.java` | 新建 | `data-engine-dao/src/main/java/.../sr/project/query/` |
| `CorpProjectBasicService.java` | 新建 | `data-engine-dao/src/main/java/.../sr/project/service/` |
| `CorpProjectBasicServiceImpl.java` | 新建 | `data-engine-dao/src/main/java/.../sr/project/service/impl/` |
| `CorpProjectBasicPGService.java` | 新建 | `data-engine-dao/src/main/java/.../sr/project/service/` |
| `CorpProjectBasicPGServiceImpl.java` | 新建 | `data-engine-dao/src/main/java/.../sr/project/service/impl/` |