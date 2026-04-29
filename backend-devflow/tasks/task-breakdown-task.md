# 任务拆解指引

## 1. 理解设计

- **输入**: 设计文档（design.md）和 SQL DDL（sql.md）
- **行动**:
    - 通读设计文档，理解所有模块的职责和交互关系
    - 确认数据库变更范围（新建表 vs 修改现有表）
    - 识别跨模块依赖和跨服务依赖

## 2. 拆解原则

### 2.1 拆解粒度

每个任务应该是**一个可独立完成和验证的最小工作单元**。

- **合适**: 创建 RedpackPreset 实体和 Manager（1个Entity + 1个Manager）
- **太细**: 创建 RedpackPreset 实体（只有1个文件，没必要单独成任务）
- **太粗**: 实现红包模块所有代码（无法跟踪进度）

### 2.2 标准任务类型

按以下标准顺序组织任务：

| 类型 | 说明 | 依赖 |
|------|------|------|
| 数据库 | 执行DDL建表、修改表结构 | 无 |
| Entity + Manager | 创建实体类和对应Manager | 数据库任务 |
| Service | 创建业务逻辑Service | Entity + Manager |
| API | 创建Feign API接口定义 | Service（知道方法签名） |
| Controller | 创建REST控制器，实现API接口 | Service + API |
| 聚合层 | 在聚合服务中添加Feign调用（如需要） | API |
| 测试 | 编写单元测试和集成测试 | 对应的Service/Controller |

### 2.3 任务描述规范

每个任务应包含：

```
### 任务 {N}: {简短标题}

**类型**: Entity+Manager / Service / API / Controller / 测试
**所属模块**: {对应 design.md 中的模块名}
**对应需求**: BR-x, AC-y, AC-z  （对应 design.md 需求追溯矩阵中的编号）
**描述**: 具体要做什么
**涉及文件**:
- 新建: path/to/NewFile.java
- 新建: path/to/AnotherFile.java
**前置任务**: {依赖的任务编号，无则写"无"}
**验收标准**:
- {具体的验收条件}
```

## 3. 拆解示例

以"红包预设管理"模块为例：

```
### 任务 1: 创建红包预设数据库表
**类型**: 数据库
**所属模块**: 红包预设管理
**对应需求**: BR-1（红包模板必须包含金额范围）, AC-1（创建红包预设并保存）
**描述**: 执行DDL创建 redpack_preset 表
**涉及文件**:
- sql.md (DDL已设计)
**前置任务**: 无
**验收标准**:
- 表结构符合设计文档
- 索引正确创建

### 任务 2: 创建 RedpackPreset 实体和 Manager
**类型**: Entity + Manager
**所属模块**: 红包预设管理
**对应需求**: BR-1, AC-1, AC-2（编辑红包预设）
**描述**: 创建实体类 RedpackPreset 和数据访问层 RedpackPresetManager
**涉及文件**:
- 新建: interaction-service/.../entity/RedpackPreset.java
- 新建: interaction-service/.../manager/RedpackPresetManager.java
- 新建: interaction-service/.../dao/auto/RedpackPresetAutoDao.java
**前置任务**: 任务1
**验收标准**:
- 实体类字段与DDL一致
- Manager继承CrudServiceImpl，提供基础CRUD

### 任务 3: 创建 RedpackPresetService
**类型**: Service
**所属模块**: 红包预设管理
**对应需求**: BR-1（金额范围校验）, BR-2（重复检测）, AC-1~AC-4
**描述**: 实现红包预设的业务逻辑（创建、编辑、删除、查询、复制）
**涉及文件**:
- 新建: interaction-service/.../service/RedpackPresetService.java
**前置任务**: 任务2
**验收标准**:
- 支持预设的CRUD操作
- 包含参数校验和业务规则校验

### 任务 4: 创建红包预设 API 接口
**类型**: API
**描述**: 定义红包预设的Feign API接口、请求和响应对象
**涉及文件**:
- 新建: interaction-service-api/.../api/service/RedpackPresetApi.java
- 新建: interaction-service-api/.../api/req/RedpackPresetCreateReq.java
- 新建: interaction-service-api/.../api/req/RedpackPresetUpdateReq.java
- 新建: interaction-service-api/.../api/vo/RedpackPresetVO.java
**前置任务**: 任务3
**验收标准**:
- API接口定义完整
- 请求/响应对象字段与设计一致

### 任务 5: 创建 RedpackPresetController
**类型**: Controller
**描述**: 实现红包预设的REST接口
**涉及文件**:
- 新建: interaction-service/.../controller/RedpackPresetController.java
**前置任务**: 任务3, 任务4
**验收标准**:
- Controller实现API接口
- 正确委托Service处理

### 任务 6: 编写单元测试
**类型**: 测试
**描述**: 为 RedpackPresetService 编写单元测试
**涉及文件**:
- 新建: interaction-service/.../test/RedpackPresetServiceTest.java
**前置任务**: 任务3
**验收标准**:
- 覆盖核心业务场景
- 测试通过
```

## 4. 输出

使用 [templates/tasks-template.md](../templates/tasks-template.md) 生成 `{project-root}/docs/implementation/{story-id}/tasks.md`，包含：
- 所有任务的有序列表（含依赖关系 mermaid 图）
- 每个任务的类型、描述、涉及文件、前置依赖、验收标准
- 按类型的任务数量统计
