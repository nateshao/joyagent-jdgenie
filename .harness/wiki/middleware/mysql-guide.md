# MySQL / H2 关系型数据库使用指南

> 基于项目实际代码分析自动生成

## 1. 项目使用概况

- 依赖版本：`mysql-connector-java` 5.1.47、`h2database`（Spring Boot 管理版本）、`HikariCP` 4.0.3、`mybatis-plus-spring-boot3-starter` 3.5.14
- 核心模块：genie-backend
- 主要场景：
  - 存储 Agent 的模型元数据（如 `ChatModelInfo`、`ChatModelSchema`），通过 MyBatis-Plus Mapper 访问
  - 默认使用 H2 内存库（MODE=MySQL），生产可切换到 MySQL

## 2. 配置详情

### 依赖配置
```xml
<dependency>
    <groupId>mysql</groupId>
    <artifactId>mysql-connector-java</artifactId>
    <version>5.1.47</version>
</dependency>
<dependency>
    <groupId>com.baomidou</groupId>
    <artifactId>mybatis-plus-spring-boot3-starter</artifactId>
    <version>3.5.14</version>
</dependency>
```

### 连接配置（来源：application.yml）
默认数据源为 H2 内存库，兼容 MySQL 语法：
```yaml
spring:
  datasource:
    driver-class-name: org.h2.Driver
    url: jdbc:h2:mem:genie;MODE=MySQL;DB_CLOSE_DELAY=-1;DB_CLOSE_ON_EXIT=FALSE;
    username: sa
    password:
  sql:
    init:
      schema-locations: classpath:db/schema.sql
      data-locations: classpath:db/data.sql
      mode: always
mybatis-plus:
  mapper-locations: classpath:mapper/*.xml
  configuration:
    map-underscore-to-camel-case: true
  global-config:
    db-config:
      id-type: auto
      logic-delete-field: yn
      logic-delete-value: 0
      logic-not-delete-value: 1
```

启动时通过 `db/schema.sql` 与 `db/data.sql` 初始化表结构与数据；Mapper XML 位于 `classpath:mapper/*.xml`。

## 3. 工具类与封装

| 类名 | 路径 | 关键方法 | 说明 |
|------|------|----------|------|
| `@MapperScan` | [`GenieApplication`](../../../genie-backend/src/main/java/com/jd/genie/GenieApplication.java) | — | 扫描 `com.jd.genie.mapper` 包下所有 Mapper |
| `ChatModelInfoMapper` | [`ChatModelInfoMapper`](../../../genie-backend/src/main/java/com/jd/genie/mapper/ChatModelInfoMapper.java) | 继承 MyBatis-Plus BaseMapper | 模型信息表 CRUD |
| `ChatModelSchemaMapper` | [`ChatModelSchemaMapper`](../../../genie-backend/src/main/java/com/jd/genie/mapper/ChatModelSchemaMapper.java) | 继承 MyBatis-Plus BaseMapper | 模型 Schema 表 CRUD |

## 4. 使用规范（从代码模式推断）

- **逻辑删除**：全局启用逻辑删除，字段为 `yn`（0=已删除，1=未删除），业务代码无需手写删除标记逻辑
- **命名规范**：数据库字段下划线命名，实体类驼峰命名，通过 `map-underscore-to-camel-case` 自动映射
- **主键策略**：`id-type: auto`，使用数据库自增主键
- **Mapper 组织**：接口用 `@Mapper` 注解，复杂 SQL 放 `mapper/*.xml`

## 5. 项目实际用法示例

Mapper 接口通过继承 MyBatis-Plus BaseMapper 获得基础 CRUD 能力，配合 `@MapperScan("com.jd.genie.mapper")` 自动注册。业务层直接注入 Mapper 即可使用。

## 6. 资源清单

| 资源名 | 类型 | 用途 | 定义位置 |
|--------|------|------|----------|
| `db/schema.sql` | 建表脚本 | 启动初始化表结构 | genie-backend/src/main/resources/db/schema.sql |
| `db/data.sql` | 数据脚本 | 启动初始化种子数据 | genie-backend/src/main/resources/db/data.sql |
| `mapper/*.xml` | MyBatis 映射 | SQL 映射文件 | genie-backend/src/main/resources/mapper/ |

## 7. 注意事项

- 默认 H2 为内存库（`mem`），重启数据丢失；生产环境需替换为持久化 MySQL 数据源
- H2 Console 默认开启（`/h2-console`），生产部署应关闭以避免安全风险
- MySQL 驱动为 5.x 版本，连接 8.x 服务端时需注意时区与 SSL 参数