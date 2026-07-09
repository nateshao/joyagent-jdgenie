# SQLite 使用指南

> 基于项目实际代码分析自动生成

## 1. 项目使用概况

- 依赖版本：`sqlmodel` >=0.0.24、`aiosqlite` >=0.21.0、`greenlet` >=3.2.3（SQLAlchemy 异步支持）
- 核心模块：genie-tool（Python 工具服务）
- 主要场景：工具服务本地持久化，如文件信息表（`FileInfo`），支持同步与异步两套引擎

## 2. 配置详情

### 依赖配置（pyproject.toml）
```toml
dependencies = [
    "aiosqlite>=0.21.0",
    "sqlmodel>=0.0.24",
    "greenlet>=3.2.3",
]
```

### 连接配置（来源：db_engine.py）
```python
SQLITE_DB_PATH = os.environ.get("SQLITE_DB_PATH", "autobots.db")

# 同步引擎（建表用）
engine = create_engine(f"sqlite:///{SQLITE_DB_PATH}", echo=True)

# 异步引擎（业务读写用）
async_engine = create_async_engine(
    f"sqlite+aiosqlite:///{SQLITE_DB_PATH}",
    poolclass=AsyncAdaptedQueuePool,
    pool_size=10,
    pool_recycle=3600,
    echo=False,
)
```

数据库文件路径通过环境变量 `SQLITE_DB_PATH` 配置，默认 `autobots.db`。

## 3. 工具类与封装

| 类名/函数 | 路径 | 关键方法 | 说明 |
|-----------|------|----------|------|
| `get_async_session` | [`db_engine.py`](../../../genie-tool/genie_tool/db/db_engine.py:33) | 异步 session 生成器 | 作为 FastAPI `Depends` 注入使用 |
| `init_db` | [`db_engine.py`](../../../genie-tool/genie_tool/db/db_engine.py:39) | `SQLModel.metadata.create_all` | 启动时建表 |
| `async_session_local` | [`db_engine.py`](../../../genie-tool/genie_tool/db/db_engine.py:30) | sessionmaker | 异步会话工厂 |

## 4. 使用规范（从代码模式推断）

- **同步/异步双引擎**：建表用同步 `engine`，业务读写用 `async_engine`（sqlite+aiosqlite）
- **连接池**：异步引擎使用 `AsyncAdaptedQueuePool`，pool_size=10，pool_recycle=3600s
- **依赖注入**：Service/API 层通过 `Depends(get_async_session)` 获取会话，`async with` 自动管理生命周期
- **ORM**：使用 SQLModel（Pydantic + SQLAlchemy），模型定义在 `genie_tool/db/` 下（如 `file_table.FileInfo`）

## 5. 项目实际用法示例

```python
# 来源: genie-tool/genie_tool/db/db_engine.py
async def get_async_session() -> AsyncGenerator[AsyncSession, None]:
    async with async_session_local() as session:
        yield session

def init_db():
    from genie_tool.db.file_table import FileInfo
    SQLModel.metadata.create_all(engine)
```

## 6. 资源清单

| 资源名 | 类型 | 用途 | 定义位置 |
|--------|------|------|----------|
| `autobots.db` | SQLite 文件 | 工具服务本地数据库 | 环境变量 `SQLITE_DB_PATH` 默认值 |
| `FileInfo` | 数据表模型 | 文件信息记录 | genie-tool/genie_tool/db/file_table.py |

## 7. 注意事项

- SQLite 为单文件数据库，适合单机/轻量场景，不适合高并发写入
- 同步引擎 `echo=True`，会打印 SQL 日志，生产可关闭以减少噪音
- 若多进程部署工具服务，需注意 SQLite 文件锁竞争问题