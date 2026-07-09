# Apache Calcite 使用指南

> 基于项目实际代码分析自动生成

## 1. 项目使用概况

- 依赖版本：`calcite-core` 1.34.0
- 核心模块：genie-backend `com.jd.genie.data.sql` 包
- 主要场景：NL2SQL 场景下的 SQL 解析、方言转换、SQL 结构分析（如聚合识别），支撑将大模型生成的 SQL 适配到不同目标数据库方言（MySQL / H2 / ClickHouse）

## 2. 配置详情

### 依赖配置
```xml
<dependency>
    <groupId>org.apache.calcite</groupId>
    <artifactId>calcite-core</artifactId>
    <version>1.34.0</version>
</dependency>
```

Calcite 作为内嵌 SQL 处理库使用，无独立服务与连接配置。

## 3. 工具类与封装

| 类名 | 路径 | 关键方法 | 说明 |
|------|------|----------|------|
| `SqlParserUtils` | [`SqlParserUtils`](../../../genie-backend/src/main/java/com/jd/genie/data/sql/SqlParserUtils.java) | SQL 解析 | 基于 Calcite 的 SQL 解析入口 |
| `SqlDialectUtil` | [`SqlDialectUtil`](../../../genie-backend/src/main/java/com/jd/genie/data/sql/dialect/SqlDialectUtil.java:9) | 方言选择 | 根据数据源类型返回对应 Calcite SqlDialect |
| `ClickHouseSqlDialect2` | [`ClickHouseSqlDialect2`](../../../genie-backend/src/main/java/com/jd/genie/data/sql/dialect/ClickHouseSqlDialect2.java) | — | 扩展 Calcite `ClickHouseSqlDialect` |
| `HasAggVisitor` | [`HasAggVisitor`](../../../genie-backend/src/main/java/com/jd/genie/data/sql/HasAggVisitor.java) | SQL 树访问 | 判断 SQL 是否含聚合函数 |

## 4. 使用规范（从代码模式推断）

- **方言映射**：通过 `SqlDialectUtil` 按方言枚举选择 Calcite `SqlDialect`，ClickHouse 使用自定义 `ClickHouseSqlDialect2.DEFAULT`
- **SQL 分析**：使用 Calcite 的 Visitor 模式（如 `HasAggVisitor`）遍历 SQL 语法树做结构判断
- **解析与重写**：NL2SQL 生成的 SQL 先经 Calcite 解析、校验，再按目标方言序列化

## 5. 项目实际用法示例

```java
// 来源: genie-backend/.../data/sql/dialect/SqlDialectUtil.java
switch (dialect) {
    case CLICKHOUSE -> ClickHouseSqlDialect2.DEFAULT;
    // 其他方言...
}
```

## 6. 资源清单

Calcite 为纯代码库，无外部资源（索引/topic/集合）。

## 7. 注意事项

- Calcite SQL 解析对语法较严格，大模型生成的非标准 SQL 可能解析失败，需做异常兜底
- ClickHouse 方言在 Calcite 内置基础上做了扩展（`ClickHouseSqlDialect2`），升级 Calcite 版本时需回归验证方言输出
- 与 JDBC 层的 `DialectEnum` 是两套概念：JDBC 层管连接/驱动，Calcite 层管 SQL 语法转换