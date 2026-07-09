# ClickHouse 使用指南

> 基于项目实际代码分析自动生成

## 1. 项目使用概况

- 依赖版本：`clickhouse-jdbc` 0.5.0 + `httpclient5` 5.2.1（通过 HTTP 与 ClickHouse 通信）
- 核心模块：genie-backend `com.jd.genie.data` 包（JDBC 连接、方言、SQL 解析）
- 主要场景：作为 Data Agent 的分析型数据源之一，与 MySQL/H2 并列，支持 NL2SQL 查询下发到 ClickHouse

## 2. 配置详情

### 依赖配置
```xml
<dependency>
    <groupId>com.clickhouse</groupId>
    <artifactId>clickhouse-jdbc</artifactId>
    <version>0.5.0</version>
</dependency>
<dependency>
    <groupId>org.apache.httpcomponents.client5</groupId>
    <artifactId>httpclient5</artifactId>
    <version>5.2.1</version>
</dependency>
```

### 连接配置
- ClickHouse 作为可动态注册的数据源，通过 [`JdbcConnectionConfig`](../../../genie-backend/src/main/java/com/jd/genie/data/jdbc/JdbcConnectionConfig.java) 传入 url/user/password 等
- URL 前缀 `jdbc:clickhouse://`，方言枚举见 [`DialectEnum`](../../../genie-backend/src/main/java/com/jd/genie/data/jdbc/dialect/DialectEnum.java:10)
- 连接池统一走 HikariCP（见 [`JdbcConnectionPoolFactory`](../../../genie-backend/src/main/java/com/jd/genie/data/jdbc/connection/JdbcConnectionPoolFactory.java:37)）

## 3. 工具类与封装

| 类名 | 路径 | 关键方法 | 说明 |
|------|------|----------|------|
| `DialectEnum` | [`DialectEnum`](../../../genie-backend/src/main/java/com/jd/genie/data/jdbc/dialect/DialectEnum.java:6) | `of` | 数据源方言枚举（MYSQL/H2/CLICKHOUSE） |
| `ClickhouseDialectFactory` | genie-backend/.../data/jdbc/dialect/clickhouse/ClickhouseDialectFactory.java | — | ClickHouse JDBC 方言工厂（SPI 加载） |
| `ClickhouseCatalogFactory` | genie-backend/.../data/jdbc/catalog/clickhouse/ClickhouseCatalogFactory.java | — | ClickHouse 元数据 Catalog 工厂 |
| `ClickHouseSqlDialect2` | genie-backend/.../data/sql/dialect/ClickHouseSqlDialect2.java | — | 基于 Calcite 的 ClickHouse SQL 方言 |

## 4. 使用规范（从代码模式推断）

- **连接池复用**：ClickHouse 数据源经 `createPooledDatasource` 创建 HikariDataSource，连接池名前缀 `dataAgent-connection-pool-`
- **方言适配**：ClickHouse 与 MySQL/H2 共用同一套 JDBC 抽象（Dialect + Catalog + SQL Dialect），新增方言按 SPI 工厂模式扩展
- **SQL 转换**：NL2SQL 生成的 SQL 经 Calcite 的 `ClickHouseSqlDialect` 转换为 ClickHouse 兼容语法
- **HTTP 通信**：官方推荐通过 HTTP 与 ClickHouse 服务通信（引入 httpclient5）

## 5. 项目实际用法示例

ClickHouse 数据源在 [`JdbcConnectionPoolFactory`](../../../genie-backend/src/main/java/com/jd/genie/data/jdbc/connection/JdbcConnectionPoolFactory.java:34) 中与 MYSQL、H2 走同一分支创建 Hikari 数据源：
```java
switch (connConfig.getJdbcDialect()) {
    case MYSQL:
    case H2:
    case CLICKHOUSE:
        datasourceWrapper.setDataSource(createHikariDatasource(connConfig, jdbcDialect));
        break;
    default:
        throw new JdbcBizException(...);
}
```

## 6. 资源清单

| 资源名 | 类型 | 用途 | 定义位置 |
|--------|------|------|----------|
| `jdbc:clickhouse://` | URL 前缀 | ClickHouse 连接标识 | [`DialectEnum`](../../../genie-backend/src/main/java/com/jd/genie/data/jdbc/dialect/DialectEnum.java:10) |

## 7. 注意事项

- ClickHouse 是分析型数据库，适合大批量聚合查询，不适合高频单行更新
- 方言、Catalog 均通过 SPI（Loader）加载，新增数据源类型需同步注册工厂
- 聚合函数识别依赖 `com.clickhouse.data.ClickHouseAggregateFunction`（见 SQL 解析的 HasAggVisitor）