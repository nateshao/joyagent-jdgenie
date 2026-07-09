# Qdrant 向量数据库使用指南

> 基于项目实际代码分析自动生成

## 1. 项目使用概况

- 依赖版本：backend `io.qdrant:client` 1.10.0（gRPC）+ `protobuf-java` 3.25.1；tool `qdrant-client` 1.5（Python）
- 核心模块：genie-backend（QdrantService）、genie-tool（qdrant_utils）
- 主要场景：
  - backend：Data Agent 中存储/召回模型 Schema 向量，集合 `genie_model_schema`
  - tool：SOP（标准作业流程）语义召回，集合 `sop_plan`

## 2. 配置详情

### 依赖配置
```xml
<dependency>
    <groupId>io.qdrant</groupId>
    <artifactId>client</artifactId>
    <version>1.10.0</version>
</dependency>
```

### 连接配置
- backend：通过 `autobots.data-agent.qdrant-config` 注入，配置项见 [`QdrantConfig`](../../../genie-backend/src/main/java/com/jd/genie/config/data/QdrantConfig.java:6)：`enable`、`host`、`port`、`apiKey`、`embeddingUrl`
- tool：通过环境变量 `QDRANT_HOST`、`QDRANT_PORT`、`QDRANT_API_KEY` 注入
- 连接方式：均使用 gRPC（`prefer_grpc=True` / `QdrantGrpcClient`），TLS 关闭（`https=false`）

## 3. 工具类与封装

| 类名 | 路径 | 关键方法 | 说明 |
|------|------|----------|------|
| `QdrantService` | [`QdrantService`](../../../genie-backend/src/main/java/com/jd/genie/service/QdrantService.java:34) | `createCosineCollection` / `search` / `upsertVectors` / `scroll` / `deleteByFilterSync` | backend 向量操作统一入口，实现 `InitializingBean`/`DisposableBean` 管理客户端生命周期 |
| `QdrantRecall` | [`qdrant_utils.py`](../../../genie-tool/genie_tool/util/qdrant_utils.py:82) | `insert` / `search` / `delete` / `_ensure_collection` | tool 侧向量召回封装，自动建集合 |
| `EmbeddingClient` | [`qdrant_utils.py`](../../../genie-tool/genie_tool/util/qdrant_utils.py:32) | `get_vector` / `get_vector_batch` | 调用 embedding 服务生成向量 |

## 4. 使用规范（从代码模式推断）

- **向量维度**：统一 1024 维，距离度量 `Cosine`（余弦相似度）
- **异步/超时**：backend 全部使用 `xxxAsync().get(timeout, timeUnit)` 模式，search 提供可选超时参数与 `scoreThreshold`
- **集合幂等创建**：先 `isCollectionExist` / `get_collection` 判断，不存在再创建
- **批量校验**：`upsertVectors` 严格校验 vector 与 payload 数量一致，否则抛异常
- **limit 上限**：backend 检索 limit 上限 `maxLimitSize = 5000`
- **资源释放**：backend 通过 `destroy()` 关闭客户端连接

## 5. 项目实际用法示例

### 示例 1: 创建 Cosine 集合（backend）
```java
// 来源: genie-backend/.../QdrantService.java
public void createCosineCollection(String collectionName, int dimension) {
    if (isCollectionExist(collectionName)) return;
    client.createCollectionAsync(collectionName,
        Collections.VectorParams.newBuilder()
            .setDistance(Collections.Distance.Cosine)
            .setSize(dimension).build()).get();
}
```

### 示例 2: 向量检索（backend）
```java
// 来源: genie-backend/.../QdrantService.java
Points.SearchPoints.Builder req = Points.SearchPoints.newBuilder();
req.setCollectionName(collectionName);
req.addAllVector(vector);
req.setLimit(Math.min(limit, maxLimitSize));
if (scoreThreshold != null) req.setScoreThreshold(scoreThreshold);
return client.searchAsync(req.build()).get(timeout, timeUnit);
```

### 示例 3: 语义召回（tool）
```python
# 来源: genie-tool/genie_tool/util/qdrant_utils.py
results = self.client.search(
    collection_name=self.collection_name,
    query_vector=query_vector,
    query_filter=query_filter,
    limit=self.qdrant_limit,
    score_threshold=self.qd_threshhold,
)
```

## 6. 资源清单

| 资源名 | 类型 | 用途 | 定义位置 |
|--------|------|------|----------|
| `genie_model_schema` | collection | 存储模型 Schema 向量 | [`DataAgentConstants`](../../../genie-backend/src/main/java/com/jd/genie/config/data/DataAgentConstants.java:11) |
| `sop_plan` | collection | 存储 SOP 计划向量 | genie-tool/genie_tool/util/qdrant_utils.py（test 示例） |

## 7. 注意事项

- backend 与 tool 使用不同版本 Qdrant 客户端（1.10 vs 1.5），升级服务端时需同时兼容两侧
- `apiKey` 为空时 backend 会以无鉴权方式连接，生产环境应配置 apiKey
- payload 转换（`transPayloadMap`）有 100 层递归深度保护，避免深层嵌套导致栈溢出