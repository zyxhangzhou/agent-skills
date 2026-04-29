# 设计文档模板

## 文档信息
- **用户故事ID**: {PQYO-xxxx}
- **功能名称**: {功能名称}
- **版本**: v1.0
- **创建日期**: {日期}

## 需求概述

### 核心需求
- 需求1: {描述}
- 需求2: {描述}

### 业务规则
| 编号 | 规则 | 说明 |
|------|------|------|
| BR-1 | {规则名} | {规则描述} |

### 验收标准
| 编号 | 场景 | Given | When | Then |
|------|------|-------|------|------|
| AC-1 | {场景} | {前置条件} | {操作} | {预期结果} |

## 微服务归属

**归属服务**: {service-name}
**归属原因**: {为什么放这个服务}

**聚合层变更**: {是否需要改聚合服务，不需要则写"无"}

## 模块拆分

### 模块列表

| 模块 | 职责 | 涉及实体 |
|------|------|----------|
| {模块1} | {职责描述} | {实体列表} |
| {模块2} | {职责描述} | {实体列表} |

### 依赖关系

```mermaid
graph TD
    A[红包预设管理] --"createPreset()"--> B[红包校验]
    B --"checkBalance()"--> C[用户服务]
    A --"queryPreset()"--> D[红包记录查询]
```

### 依赖说明
- {模块1} 依赖 {模块2}: 调用 `{方法名}` —— 传递 `{参数/数据}`，获取 `{返回值}`

## 需求追溯矩阵

> 确保每一条业务规则和验收标准都有明确的模块归属，无遗漏、无冗余。

### 业务规则 → 模块

| 编号 | 规则 | 负责模块 |
|------|------|----------|
| BR-1 | {规则描述} | {模块名} |
| BR-2 | {规则描述} | {模块名} |

### 验收标准 → 模块

| 编号 | 场景 | 负责模块 |
|------|------|----------|
| AC-1 | {场景描述} | {模块名} |
| AC-2 | {场景描述} | {模块名} |

## 数据库设计

### 表1: {table_name}

```sql
CREATE TABLE {table_name} (
    id BIGINT PRIMARY KEY AUTO_INCREMENT COMMENT '主键ID',
    {field1} {type} {constraint} COMMENT '{说明}',
    {field2} {type} {constraint} COMMENT '{说明}',
    create_time DATETIME DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
    update_time DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间'
) COMMENT '{表说明}';
```

### 索引设计
| 索引名 | 类型 | 字段 | 说明 |
|--------|------|------|------|
| uk_{field} | UNIQUE | {field} | {说明} |
| idx_{field} | NORMAL | {field} | {说明} |

## API设计

### 接口1: {功能描述}

- **URL**: `{GET/POST} /api/{resource}/{action}`
- **请求参数**:
  ```json
  {
    "param1": "类型 - 说明"
  }
  ```
- **响应**:
  ```json
  {
    "code": 200,
    "data": {
      "field1": "类型 - 说明"
    }
  }
  ```

## 核心类设计

### 调用链

```mermaid
sequenceDiagram
    participant C as Controller
    participant S as Service
    participant M as Manager
    participant D as DAO

    C->>S: {方法名}
    S->>M: {方法名}
    M->>D: {方法名}
    D-->>M: {返回}
    M-->>S: {返回}
    S-->>C: {返回}
```

### 类列表

| 层级 | 类名 | 职责 |
|------|------|------|
| Entity | {XxxEntity} | {对应哪张表} |
| Manager | {XxxManager} | {数据访问封装} |
| Service | {XxxService} | {业务逻辑} |
| Controller | {XxxController} | {REST接口} |
| API | {XxxApi} | {Feign接口} |

## 错误处理

| 错误码 | 枚举值 | 说明 |
|--------|--------|------|
| {5位码} | {ErrorCodeEnum名} | {场景描述} |
