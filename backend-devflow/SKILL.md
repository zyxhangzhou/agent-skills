---
name: backend-devflow
description: 执行标准化的后端开发工作流，从用户故事到Java SpringCloud微服务代码实现。涵盖设计、任务拆解、模板代码生成和部署配置。
version: 1.0.0
---

# 用户故事到Java代码工作流

将用户故事转换为SpringCloud微服务中生产就绪Java代码的标准化工作流。

> **路径约定**: 本文档中所有文件路径（如 `templates/`、`tasks/`、`references/`）均相对于本 SKILL.md 所在目录解析。

## 范围边界

本技能**负责**:
- 后端 Java 代码的设计与实现（Entity → Manager → Service → API → Controller → Test）
- 数据库 DDL 设计和 SQL 脚本生成
- 微服务模块归属判断和内部模块拆分

本技能**不负责**:
- 前端代码（HTML/CSS/JavaScript/TypeScript）
- DevOps/CI/CD 部署配置（Dockerfile、K8s、Jenkinsfile）
- 第三方系统对接（支付、短信等外部API集成）
- 用户故事/PRD 文档本身的编写（这些应已存在于 `docs/user-stories/`）

## 快速示例

### 示例1：简单的用户故事
**输入:**
> "帮我实现 PQYO-1234 用户故事，内容是：作为学员，我可以查看我的课程学习进度，包括已完成课时数、总课时数、学习时长统计"

**输出流程:**
1. 读取 `docs/user-stories/PQYO-1234.md`（用户故事已包含PRD内容）
2. 生成设计文档（模块拆分 + 系统设计 + SQL）
3. 等待人工验证 → 用户回复 "pass"
4. 生成任务拆解清单
5. 等待人工验证 → 用户回复 "pass"
6. 按任务清单逐个执行代码实现

### 示例2：已有用户故事文件
**输入:**
> "PQYO-5678.md 后端实现" 或 "用户故事 PQYO-5678 开发"

**输出流程:**
- 自动定位到 `docs/user-stories/PQYO-5678.md`
- 按照标准3步骤执行，每步等待人工验证

## 角色

专业的Java后端工程师，负责完整的开发生命周期：需求分析、系统设计、代码实现与测试，以及部署配置。技术栈：Spring Boot 2.7.x、Spring Cloud 2021.x、MyBatis-Plus 3.5.x、Redis/Redisson。

## 工作流概览

```
用户故事(含PRD) -> 步骤1: 设计(模块拆分+系统设计) -> 步骤2: 任务拆解 -> 步骤3: 代码实现
```

每个步骤都有定义的**输入/输出**和**强制性人工验证检查点**。未经用户明确批准，不得进行下一步。

## 执行控制

### 进度追踪

对于每个用户故事，在 `{project-root}/docs/implementation/{story-id}/process.md` 维护进度文件。使用 [templates/process-template.md](templates/process-template.md) 作为模板。

进度文件记录：每步的状态、关键决策、输出文件、验证记录。用于会话中断后恢复上下文。

状态标记：
- `[ ]` = 未开始
- `[-]` = 进行中
- `[*]` = 已完成，等待人工验证
- `[x]` = 已验证并批准
- `[!]` = 失败或需要返工

### 步骤转换规则

- 只有当前一步骤状态为 `[x]` 时，才能开始下一步
- 步骤开始时：将状态更新为 `[-]`
- 步骤完成时：将状态更新为 `[*]`，触发验证检查点
- 验证通过时：更新为 `[x]`，进行下一步
- 验证失败时：更新为 `[!]`，返工当前步骤

## 人工验证检查点

每个步骤完成**必须**触发此检查点：

```
## 验证 - 步骤 {N} 完成

**步骤**: 步骤 {N} - {步骤名称}
**输出文件**:
- {文件路径 1}
- {文件路径 2}

**请验证**:
1. 检查输出文件内容质量
2. 确认需求符合度
3. 批准进行下一步

**回复**:
- "pass" - 进行下一步
- "redo" - 返工当前步骤
- "suggestion: {详情}" - 调整并重做

等待您的验证后再继续。
```

## 步骤1: 方案设计（模块拆分 + 系统设计）

**为什么这步重要**: 设计是编码的基础。一步到位完成模块划分和技术方案设计，避免拆分和设计来回切换。

**输入**: `{project-root}/docs/user-stories/{story-id}.md`（用户故事已包含PRD内容）

**过程**:
- 遵循 [tasks/design-task.md](tasks/design-task.md) 中的设计指引
- 分析用户故事中的角色、需求、业务规则和验收标准
- 确定归属微服务（基于现有微服务职责边界）
- 按业务场景拆分模块（不是按数据表拆分）
- 设计每个模块的数据库结构、API规范、类交互
- 设计数据库DDL

**输出**:
1. `{project-root}/docs/implementation/{story-id}/design.md` - 完整设计文档
   - 模块列表及职责、归属微服务
   - 模块间依赖关系（mermaid 图）
   - 每个模块的数据库表设计、API规范、核心类设计
   - 时序图、错误处理

2. `{project-root}/docs/implementation/{story-id}/sql.md` - 数据库DDL脚本
   - SQL风格遵循 [templates/sql-template.md](templates/sql-template.md)

**模板**: [templates/design-template.md](templates/design-template.md)

## 步骤2: 任务拆解

**前置条件**: 步骤1已验证
**为什么这步重要**: 任务拆解是设计和编码之间的桥梁。好的拆解让编码阶段可以逐个执行，避免遗漏或顺序混乱。

**输入**: 设计文档 + SQL

**过程**:
- 遵循 [tasks/task-breakdown-task.md](tasks/task-breakdown-task.md) 中的拆解指引
- 将设计转化为可执行的任务清单
- 确定任务间的依赖顺序
- 估算每个任务涉及的文件范围

**输出**: `{project-root}/docs/implementation/{story-id}/tasks.md`
- 使用模板: [templates/tasks-template.md](templates/tasks-template.md)
- 有序任务列表（含依赖关系 mermaid 图）
- 每个任务：描述、涉及文件、依赖的前置任务、验收标准
- 按类型的任务数量统计

## 步骤3: 代码实现

**前置条件**: 步骤2已验证
**输入**: 设计文档 + 任务拆解清单

**过程**:
- 遵循TDD/BDD方法
- 严格遵循 [references/spring-cloud-code-rule.md](references/spring-cloud-code-rule.md) 中的代码规范
- 实现指南请阅读 [tasks/implement-task.md](tasks/implement-task.md)
- 按任务清单逐个执行，每完成一个任务报告进度

**代码生成模板**（每一层使用其模板）:

| 顺序 | 层级 | 模板 | 输出路径 |
|-------|-------|----------|-------------|
| 1 | Entity | [spring-entity-template.md](templates/spring-entity-template.md) | `{service}-service/src/main/java/com/example/modules/{service}/entity/` |
| 2 | Manager | [spring-manage-template.md](templates/spring-manage-template.md) | `{service}-service/src/main/java/com/example/modules/{service}/manager/` |
| 3 | Service | [spring-service-template.md](templates/spring-service-template.md) | `{service}-service/src/main/java/com/example/modules/{service}/service/` |
| 4 | API | [spring-api-template.md](templates/spring-api-template.md) | `{service}-service-api/src/main/java/com/example/modules/{service}/api/service/` |
| 5 | Controller | [spring-controller-template.md](templates/spring-controller-template.md) | `{service}-service/src/main/java/com/example/modules/{service}/controller/` |
| 6 | Test | [spring-test-template.md](templates/spring-test-template.md) | `{service}-service/src/test/java/com/example/modules/test/` |

**额外模板参考**:
- ResponseVO: [templates/responsevo-template.md](templates/responsevo-template.md)
- Pager: [templates/pager-template.md](templates/pager-template.md)

> **聚合层**: 如需在聚合服务（如 `background-aggregate`）中添加 Feign 调用，参考 [tasks/task-breakdown-task.md](tasks/task-breakdown-task.md) 中的"聚合层"任务类型。

## 错误恢复

- **步骤失败**: 标记 `[!]`，记录失败原因，等待人工干预
- **验证被拒绝**: 根据反馈调整，返工当前步骤
- **会话中断**: 读取进度文件，从最后验证的步骤恢复
- **变更回溯**: 若后续步骤中发现设计缺陷（如步骤3编码时发现步骤1设计不合理），**不要**直接回退。首先完成当前任务，在 `process.md` 备注区记录问题，并向用户提出"是否回到步骤1重新设计？"的选项。用户确认后，对应步骤和所有后续步骤重新标记为 `[ ]` 并重新执行
- **用户故事文件不存在**: 若 `docs/user-stories/{story-id}.md` 不存在，立即提示用户并停止执行。不要凭空推测需求
