# 中间件使用 Wiki

> 基于项目实际代码分析自动生成
> 生成时间：2026-07-09
> 说明：本文档为自动扫描项目代码与配置生成，可能随代码演进而过时。

## 项目概述

joyagent-jdgenie 是一个多语言 Agent 系统，包含：

- **genie-backend**（Java 17 / Spring Boot 3.2.2）：Agent 主服务，承载多智能体编排、Data Agent（NL2SQL / 向量召回）等能力
- **genie-tool**（Python 3.11 / FastAPI）：工具服务，提供代码解释器、报告生成、DeepSearch、Table RAG 等
- **genie-client**（Python / FastAPI）：MCP 客户端服务
- **ui**（React / Vite）：前端

中间件主要集中在 genie-backend 与 genie-tool 两个模块。

## 中间件索引

### 数据存储
- [MySQL / H2 关系型数据库](./mysql-guide.md) — 业务元数据存储（H2 内存库默认，MySQL 生产可选），MyBatis-Plus + HikariCP
- [ClickHouse](./clickhouse-guide.md) — Data Agent 分析型数据源，通过 JDBC + Calcite 方言适配接入
- [SQLite](./sqlite-guide.md) — genie-tool 工具服务本地持久化（文件信息表），SQLModel + aiosqlite

### 检索与向量
- [Qdrant 向量数据库](./qdrant-guide.md) — Schema / SOP 语义召回，backend gRPC 客户端 + tool Python 客户端
- [Elasticsearch](./elasticsearch-guide.md) — 列值全文检索（ik 分词），backend RestHighLevelClient + tool Python 客户端

### SQL 引擎
- [Apache Calcite](./calcite-guide.md) — NL2SQL 场景下的 SQL 解析、方言转换与校验

### 网络通信
- [OkHttp](./okhttp-guide.md) — backend 统一 HTTP / SSE 客户端封装，用于 LLM 调用与工具服务调用

## 核心规范速查

| 类别 | 规范 |
|------|------|
| 数据源配置 | backend 统一通过 `autobots.data-agent` 前缀（[`DataAgentConfig`](../../../genie-backend/src/main/java/com/jd/genie/config/data/DataAgentConfig.java:12)）注入 Qdrant/ES/DB/模型配置 |
| 连接池 | JDBC 数据源统一走 HikariCP，连接池名前缀 `dataAgent-connection-pool-` |
| 逻辑删除 | MyBatis-Plus 全局逻辑删除字段 `yn`（0 删除 / 1 未删除） |
| 向量维度 | 向量维度 1024，距离度量 Cosine（余弦相似度） |
| ES 资源命名 | 索引 `genie_model_column_value`，别名 `genie_model_column_value_alias`，分词 `ik_max_word` |
| Qdrant 集合命名 | Schema 集合 `genie_model_schema`，SOP 集合 `sop_plan` |
| 凭据管理 | ES/Qdrant/DB 凭据均通过配置文件或环境变量注入，代码中不硬编码 |

## 未使用 / 未发现的中间件

以下常见中间件在项目中未发现使用：Redis、Kafka/RocketMQ/RabbitMQ 等消息队列、Nacos/Apollo 等配置中心、Sentinel/Hystrix 等限流熔断、XXL-Job/Quartz 等定时任务框架。项目内的服务间通信主要通过 HTTP（OkHttp）与 MCP 协议完成。