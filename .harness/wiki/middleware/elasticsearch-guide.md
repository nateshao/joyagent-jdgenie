# Elasticsearch 使用指南

> 基于项目实际代码分析自动生成

## 1. 项目使用概况

- 依赖版本：backend `elasticsearch-rest-high-level-client` 7.6.2；tool `elasticsearch` 7.17.12（Python）
- 核心模块：genie-backend（ESUtil / 相关 Service）、genie-tool（table_rag/es_client）
- 主要场景：Data Agent 中的列值全文检索（列值同步 + Schema 召回），使用 ik 中文分词

## 2. 配置详情

### 依赖配置
```xml
<dependency>
    <groupId>org.elasticsearch.client</groupId>
    <artifactId>elasticsearch-rest-high-level-client</artifactId>
    <version>7.6.2</version>
</dependency>
```

### 连接配置
- backend：通过 `autobots.data-agent.es-config` 注入，配置项见 [`EsConfig`](../../../genie-backend/src/main/java/com/jd/genie/config/data/EsConfig.java:6)：`enable`、`host`、`user`、`password`；客户端由 [`Es7HighLevelClientConfig`](../../../genie-backend/src/main/java/com/jd/genie/config/data/Es7HighLevelClientConfig.java:12) 以 Bean `dataAgentEsClient` 提供，超时 30000ms
- tool：通过环境变量 `TR_ES_CONFIGS_HOST`、`TR_ES_CONFIGS_USER`、`TR_ES_CONFIGS_PASSWORD`、`TR_ES_CONFIGS_INDEX` 注入
- 鉴权：backend 使用 HTTP Basic Auth（Base64 编码 user:password 放入 Authorization Header）

## 3. 工具类与封装

| 类名 | 路径 | 关键方法 | 说明 |
|------|------|----------|------|
| `ESUtil` | [`ESUtil`](../../../genie-backend/src/main/java/com/jd/genie/util/ESUtil.java:34) | `buildRestClient` / bulk 写入 / 索引管理 | backend ES 客户端构建与批量操作工具，默认批量大小 1000，带 indexExistMap 缓存 |
| `ElasticsearchClient` | [`es_client.py`](../../../genie-tool/genie_tool/tool/table_rag/es_client.py:28) | `search_body` / `query_by_customize` / `insert` / `delete` / `get_mapping` | tool 侧 ES 封装，含 8 线程池，用 helpers.bulk 批量读写 |

## 4. 使用规范（从代码模式推断）

- **分词器**：中文字段统一使用 `ik_max_word` 分析器（index 与 search 一致）
- **批量操作**：backend 默认批量大小 1000（`DEFAULT_BATCH_SIZE`），tool 使用 `helpers.bulk`
- **索引存在性缓存**：backend 用 `ConcurrentHashMap` 缓存索引是否存在，减少重复检查
- **超时配置**：backend 连接/socket/请求超时统一 30000ms
- **别名机制**：列值索引通过别名 `genie_model_column_value_alias` 访问，便于索引重建切换

## 5. 项目实际用法示例

### 示例 1: 构建 RestHighLevelClient（backend）
```java
// 来源: genie-backend/.../ESUtil.java
RestClientBuilder builder = RestClient.builder(httpHostArray)
    .setRequestConfigCallback(b -> b
        .setConnectTimeout(timeout)
        .setSocketTimeout(timeout)
        .setConnectionRequestTimeout(timeout))
    .setDefaultHeaders(headers)   // 含 Basic Auth
    .setPathPrefix(pathPrefix);
return new RestHighLevelClient(builder);
```

### 示例 2: 列值检索（tool，ik 分词 + terms 过滤）
```python
# 来源: genie-tool/genie_tool/tool/table_rag/es_client.py
body = {
    "size": size,
    "query": {"bool": {
        "must": {"match": {"value": {"query": query, "analyzer": "ik_max_word"}}},
        "filter": [{"terms": {"modelCode": model_code_list, "boost": 1}}]
    }},
    "sort": [{"_score": {"order": "desc"}}]
}
doc = self._client.search(index=index, body=body)
```

## 6. 资源清单

| 资源名 | 类型 | 用途 | 定义位置 |
|--------|------|------|----------|
| `genie_model_column_value` | index | 存储模型列值供检索 | [`DataAgentConstants`](../../../genie-backend/src/main/java/com/jd/genie/config/data/DataAgentConstants.java:13) |
| `genie_model_column_value_alias` | alias | 列值索引别名 | [`DataAgentConstants`](../../../genie-backend/src/main/java/com/jd/genie/config/data/DataAgentConstants.java:15) |

列值索引 mapping 关键字段：`modelCode`(keyword)、`columnId`(keyword)、`value`(text/ik_max_word)、`synonyms`(keyword)；分片 10、副本 2。

## 7. 注意事项

- ES 集群需安装 IK 分词插件，否则 `ik_max_word` 分析器不可用
- backend（7.6.2）与 tool（7.17.12）客户端版本不同，需确保服务端版本兼容两者
- Basic Auth 凭据通过配置注入，代码中未硬编码