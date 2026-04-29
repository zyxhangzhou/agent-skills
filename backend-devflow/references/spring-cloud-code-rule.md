# SpringCloud微服务项目项目规范指南

## 1. 项目概述

本文档描述了SpringCloud微服务项目的代码规范、架构模式、命名约定和项目组织结构等，用于指导开发者编写符合项目风格的代码。

## 2. 技术栈规范

### 2.1 核心框架
| 技术 | 版本 | 说明 |
|------|------|------|
| Spring Boot | 2.7.x | 基础框架 |
| Spring Cloud | 2021.x | 微服务框架 |
| MyBatis-Plus | 3.5.x | ORM框架 |
| Redis(Redisson) | 3.17.x | 缓存框架 |

### 2.2 项目管理
| 技术 | 说明 |
|------|------|
| Maven | 项目构建管理 |
| Git | 版本控制 |

### 2.3 其他组件
| 技术 | 版本 | 说明 |
|------|------|------|
| Swagger/Knife4j | 3.0.x | API文档 |
| SLF4J/Logback | - | 日志框架 |
| Hutool | 5.8.x | 工具类库 |

## 3. 项目结构规范

### 3.1 模块划分
```
project-root/
    ├── service-name-parent/  (聚合 POM)
    │   ├── pom.xml
    │   ├── service-name-api/ (API 模块)
    │   │   ├── pom.xml
    │   │   └── src/main/java/com/example/modules/servicename/api/
    │   │       ├── constant/
    │   │       ├── enums/
    │   │       ├── exception/
    │   │       ├── feign/ (Feign 客户端接口, 可含 fallback 工厂)
    │   │       ├── req/ (请求 DTOs/VOs)
    │   │       └── vo/ (响应 VOs)
    │   └── service-name/ (业务实现模块)
    │       ├── pom.xml
    │       ├── src/main/java/com/example/modules/servicename/
    │       │   ├── aspect/
    │       │   ├── config/
    │       │   ├── constant/
    │       │   ├── controller/ (RestControllers)
    │       │   ├── dao/ (or mapper/ for MyBatis interfaces)
    │       │   ├── domain/ (or entity/)
    │       │   ├── dto/ (Data Transfer Objects for internal use)
    │       │   ├── enums/
    │       │   ├── exception/
    │       │   ├── manager/
    │       │   ├── service/
    │       │   │   └── impl/
    │       │   ├── util/
    │       │   └── YourApplication.java (Spring Boot主启动类)
    │       └── src/main/resources/
    │           ├── application.yml
    │           ├── bootstrap.yml
    │           ├── META-INF/
    │           ├── static/
    │           ├── templates/
    │           └── mapper/ (MyBatis XML mappers, e.g., UserMapper.xml)
    └── micro-common-parent/ (通用模块)
        ├── micro-common/ (通用工具、实体等)
        └── micro-common-web/ (Web 相关通用配置)         # 父 POM 文件
```

### 3.2 分层架构
```mermaid
graph TD
    A[API层] --> B[Controller层]
    B --> C[Service层]
    C --> D[Manager层]
    D --> E[DAO层]
    E --> F[Entity层]
```

## 4. 命名规范

### 4.1 类命名规范

| 类型 | 规范 | 示例 |
|------|------|------|
| Controller | XxxController | UserController |
| Service | XxxService | UserService |
| Manager | XxxManager | UserManager |
| Entity | Xxx | User |
| DTO/VO | XxxDTO/XxxVO | UserDTO, UserVO |
| 接口 | XxxApi | UserApi |
| 枚举 | XxxEnum | UserErrorCodeEnum |

### 4.2 方法命名规范

| 操作类型 | 前缀 | 示例 |
|----------|------|------|
| 查询 | get/query/find/list/search | getByEmail() |
| 更新 | update | updateUser() |
| 创建 | create/save | createUser() |
| 删除 | delete/remove | deleteUser() |
| 布尔判断 | is/has | isForbiddenUser() |

## 5. 代码规范

### 5.1 通用规范

#### 类注释模板
```java
/**
 * 类描述
 *
 * @author username
 * @since 2024/1/1
 */
```

#### 方法注释模板
```java
/**
 * 方法描述
 *
 * @param param1 参数1说明
 * @return 返回值说明
 */
```

### 5.2 代码格式
- 使用4个空格缩进
- 类成员顺序：常量 > 属性 > 构造方法 > 普通方法
- 方法参数不超过5个，建议使用DTO封装
- 代码行长度不超过120个字符

### 5.3 最佳实践
- 使用lombok简化代码
- 使用Optional避免空指针
- 使用Stream API优化集合操作
- 使用@Validated进行参数校验

## 6. 测试规范

### 6.1 测试类命名
- 测试类放在对应的 `src/test/java` 目录下
- 与被测类保持相同包路径
- 类名为 `被测类名Test`

### 6.2 测试方法规范
```java
@Test
@DisplayName("测试场景描述")
void methodName_Scenario_ExpectedBehavior() {
    // given - 准备测试数据

    // when - 执行测试方法

    // then - 验证测试结果
}
```

## 7. 数据库规范

### 7.1 表设计规范
- 表名使用小写字母，下划线分隔
- 必须包含id、create_time、update_time等基础字段
- 所有字段必须有注释
- 使用utf8mb4字符集

### 7.2 索引规范
- 主键使用自增id
- 唯一索引名：uk_字段名
- 普通索引名：idx_字段名
- 联合索引最左原则

### 7.3 SQL规范
- 禁止使用SELECT *
- 禁止使用子查询
- 使用LIMIT限制查询结果集
- 建议单表数据量控制在1000万以内

## 8. 统一响应规范

### 8.1 基础响应对象
- 统一响应对象：com.example.modules.common.vo.ResponseVO
- 代码： [responsevo-template.md](../templates/responsevo-template.md)

### 8.2 分页请求对象
- 分页查询基类：com.example.modules.common.req.PageQuery

### 8.3 分页响应对象
- 分页响应对象：com.example.modules.common.vo.Pager
- 代码： [pager-template.md](../templates/pager-template.md)

### 8.4 响应规范说明

1. 响应码规范
   - 200: 成功
   - 400: 请求参数错误
   - 401: 未授权
   - 403: 权限不足
   - 404: 资源不存在
   - 500: 系统错误
   - 业务错误码: 5位数字，前两位为模块编号

2. 分页参数规范
   - pageNumber: 从1开始
   - pageSize: 默认10，最大1000
   - 支持排序参数：sort(字段名)、order(asc/desc)

3. 响应消息规范
   - 成功响应不需要message
   - 失败响应必须包含有意义的错误消息
   - 消息内容应该简洁明了，面向用户友好


## 9. 分层代码规范

### 9.1 API 设计规范

1. 请求对象：使用 `XxxReq` 命名，放在 `req` 包下
2. 响应对象：使用 `XxxVO` 命名，放在 `vo` 包下
3. 统一响应格式：使用 `ResponseVO<T>` 封装响应
4. 使用@FeignClient注解，定义Feign客户端，接口方法标注URI地址
5. 示例： [spring-api-template.md](../templates/spring-api-template.md)

### 9.2 控制器规范

1. 控制器类必须继承 `BaseController`
2. 使用 `@RestController` 注解
3. 实现对应的 API 接口
4. 方法返回统一使用 `ResponseVO.success()` 或 `ResponseVO.error()`
5. 分页请求对象必须继承 `PageQuery`
6. 示例： [spring-controller-template.md](../templates/spring-controller-template.md)

### 9.3 服务层规范

1. 使用 `@Service` 注解
2. 核心服务可继承 `CoreService`
3. 依赖注入使用 `@Resource` 或 `@Autowired`
4. 事务方法使用 `@Transactional(rollbackFor = Exception.class)`
5. Service 层为具体实现类，无需定义 Service Interface
6. manager层响应
7. 示例： [spring-service-template.md](../templates/spring-service-template.md)

### 9.4 Manager代码规范

1. Manager类必须继承 `CrudServiceImpl`
2. 使用 `@Repository` 注解
3. 示例： [spring-manage-template.md](../templates/spring-manage-template.md)

### 9.5 Entity实体类代码规范

1. Manager类必须继承 `DynamicTableEntity`
2. 使用 @TableName、@TableId、@TableField 注解
3. 添加字段常量，方便在查询时使用
4. 示例： [spring-entity-template.md](../templates/spring-entity-template.md)


### 9.6 异常处理规范

使用 `BizException` 处理业务异常，错误码使用对应的枚举类

```java
if(trialLog != null) { // 已试用过
    throw new BizException(XxxErrorCodeEnum.DUPLICATE_DISTRIBUTE_TRIAL);
}
```
