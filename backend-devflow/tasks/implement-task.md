# 代码实现任务

## 1. 准备

- **输入**: 设计文档（design.md）、SQL脚本（sql.md）、任务拆解清单（tasks.md）
- **行动**:
    - 读取 tasks.md，理解所有任务及其依赖关系
    - 读取 design.md，确认数据库表结构、API规范、类设计
    - 如果任务拆解中的文件路径不明确，补充完整路径

## 2. 按任务清单执行

严格按 tasks.md 中的任务顺序执行。每完成一个任务：

1. 在 `process.md` 的步骤3表格中，将该任务的状态从 `[ ]` 更新为 `[x]`，并在"说明"列填写简要完成情况，例如：
   ```
   | 任务1: 创建红包预设数据库表 | `[x]` | DDL已执行，表创建成功 |
   ```
2. 简要报告当前进度（已完成 N/M 个任务）

### 执行顺序

对每个任务，按以下层级顺序生成代码：

1. **Entity** — 使用 `templates/spring-entity-template.md`
2. **Manager** — 使用 `templates/spring-manage-template.md`
3. **DAO** — AutoDao 接口
4. **Service** — 使用 `templates/spring-service-template.md`
5. **API** — 使用 `templates/spring-api-template.md`
6. **Controller** — 使用 `templates/spring-controller-template.md`
7. **Test** — 使用 `templates/spring-test-template.md`

## 3. 代码规范

- 严格遵循 [references/spring-cloud-code-rule.md](../references/spring-cloud-code-rule.md)
- 代码风格与归属微服务中现有代码保持一致
- 统一使用 ResponseVO<T> 封装响应
- 分页查询继承 PageQuery
- 业务异常使用 BizException + ErrorCodeEnum

## 4. 完成报告

所有任务执行完成后，输出总结：

```
## 实现完成

**用户故事**: {story-id}
**归属服务**: {service-name}
**任务统计**: {N}个任务全部完成

**新增文件**:
- {文件1}
- {文件2}
- ...

**数据库变更**:
- {表1}: 新建
- {表2}: 新建

**需求覆盖度**:
| 需求编号 | 类型 | 覆盖任务 | 核心实现类 |
|----------|------|----------|-----------|
| BR-1 | 业务规则 | 任务3 | XxxService.validateXxx() |
| AC-1 | 验收标准 | 任务3, 任务6 | XxxServiceTest.shouldXxx() |
| AC-2 | 验收标准 | 任务4, 任务6 | XxxServiceTest.shouldXxx() |

> 未覆盖的需求编号（如有）: {无 / BR-x, AC-y — 原因}
```
