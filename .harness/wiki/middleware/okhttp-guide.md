# OkHttp 使用指南

> 基于项目实际代码分析自动生成

## 1. 项目使用概况

- 依赖版本：`okhttp` 4.9.3 + `okhttp-sse` 4.9.3
- 核心模块：genie-backend
- 主要场景：作为统一 HTTP / SSE 客户端，用于调用 LLM 接口、genie-tool 工具服务（代码解释器、报告、DeepSearch、数据分析、文件工具）以及多智能体服务

## 2. 配置详情

### 依赖配置
```xml
<dependency>
    <groupId>com.squareup.okhttp3</groupId>
    <artifactId>okhttp</artifactId>
    <version>4.9.3</version>
</dependency>
<dependency>
    <groupId>com.squareup.okhttp3</groupId>
    <artifactId>okhttp-sse</artifactId>
    <version>4.9.3</version>
</dependency>
```

### 客户端配置（来源：OkHttpUtil）
- 普通客户端：connect 30s / read 60s / write 10s，连接池 `ConnectionPool(1000, 10min)`
- SSE 客户端：connect 30s / read 0（不超时，长连接），连接池 `ConnectionPool(1000, 10min)`
- 均为单例（双重检查锁），全局复用

## 3. 工具类与封装

| 类名 | 路径 | 关键方法 | 说明 |
|------|------|----------|------|
| `OkHttpUtil` | [`OkHttpUtil`](../../../genie-backend/src/main/java/com/jd/genie/agent/util/OkHttpUtil.java:18) | `getOkHttpClient` / `getSseOkHttpClient` / `postJsonBody` / `postNew` | 全局单例 HTTP/SSE 客户端与常用 POST 封装 |

各工具类（[`ReportTool`](../../../genie-backend/src/main/java/com/jd/genie/agent/tool/common/ReportTool.java:111)、[`DeepSearchTool`](../../../genie-backend/src/main/java/com/jd/genie/agent/tool/common/DeepSearchTool.java:106)、[`DataAnalysisTool`](../../../genie-backend/src/main/java/com/jd/genie/agent/tool/common/DataAnalysisTool.java:106)、[`CodeInterpreterTool`](../../../genie-backend/src/main/java/com/jd/genie/agent/tool/common/CodeInterpreterTool.java:92)、[`FileTool`](../../../genie-backend/src/main/java/com/jd/genie/agent/tool/common/FileTool.java:95)、[`LLM`](../../../genie-backend/src/main/java/com/jd/genie/agent/llm/LLM.java:559)）会按需自建带自定义超时的 `OkHttpClient.Builder`（因不同工具流式响应时长差异大）。

## 4. 使用规范（从代码模式推断）

- **单例复用**：通用场景使用 `OkHttpUtil` 单例客户端，避免频繁创建连接池
- **SSE 长连接**：流式响应（LLM、工具流式输出）使用 read timeout=0 的 SSE 客户端，避免长任务被读超时中断
- **超时差异化**：耗时较长的工具（代码解释、深搜、数据分析）自建 Builder 设置更长的 read timeout
- **异常处理**：`postJsonBody` 对非 2xx 响应抛 `RuntimeException`，调用方需捕获处理
- **资源释放**：使用 `try (Response response = ...)` 确保响应体关闭
- **序列化**：请求体统一 `application/json; charset=utf-8`，用 fastjson 序列化

## 5. 项目实际用法示例

### 示例 1: 通用 POST JSON（OkHttpUtil）
```java
// 来源: genie-backend/.../OkHttpUtil.java
public static String postJsonBody(String url, Map<String,String> headers, String jsonBody) {
    try (Response response = postNew(url, headers, jsonBody)) {
        if (!response.isSuccessful()) {
            throw new RuntimeException("调用接口" + url + "失败:" + response.message());
        }
        return Objects.requireNonNull(response.body()).string();
    }
}
```

### 示例 2: 工具自建长超时客户端
```java
// 来源: genie-backend/.../tool/common/CodeInterpreterTool.java
OkHttpClient client = new OkHttpClient.Builder()
    .connectTimeout(...)
    .readTimeout(...)   // 流式/长任务设更长超时
    .build();
```

## 6. 资源清单

OkHttp 为客户端库，无外部资源；目标地址（LLM base_url、工具服务地址）通过配置注入。

## 7. 注意事项

- SSE 客户端 read timeout=0 表示永不超时，需确保服务端会正常结束流，否则连接可能悬挂
- 连接池上限 1000，保活 10 分钟，高并发下需关注文件句柄与内存占用
- 不同工具各自 new Builder 会创建独立连接池，若工具调用频繁可考虑复用单例