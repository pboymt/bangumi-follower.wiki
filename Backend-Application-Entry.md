# 后端应用入口

---

## main.py

路径: `backend/src/main.py` (112 行)

生产环境主入口，创建 FastAPI 应用并整合所有组件。

### 日志初始化

```python
setup_logger(reset=True)
```

模块加载时重置日志配置，并构建 `uvicorn_logging_config` 让 uvicorn 复用相同的日志处理器。

### 生命周期管理

```python
@asynccontextmanager
async def lifespan(app: FastAPI):
    asyncio.create_task(program.startup())
    yield
    await program.stop()
```

- **启动**: 异步创建 `Program.startup()` 任务（非阻塞等待，允许 FastAPI 在后台初始化完成前开始接收请求）
- **关闭**: 等待 `program.stop()` 优雅停止所有后台循环

### 应用创建

| 组件 | 配置 |
|---|---|
| CORS | `allow_origins=[]`（禁止跨域），仅允许标准 REST 方法 |
| API 路由 | `v1` 路由挂载于 `/api` 前缀 |
| MCP 服务器 | 挂载于 `/mcp`，通过 SSE 传输实现 LLM 工具调用 |

### 海报图片服务

路径 `/posters/{path}`，从 `data/posters/` 目录提供海报图片。

**安全防护:** 路径穿越保护——解析后的绝对路径必须以后缀基础目录开头，否则返回 403。

### 生产/开发模式路由

| 模式 | 条件 | 行为 |
|---|---|---|
| **生产** | `VERSION != "DEV_VERSION"` | 挂载 `dist/assets`、`dist/images` 静态目录；使用 Jinja2 模板渲染 Vue SPA；兜底路由返回 `index.html` |
| **开发** | `VERSION == "DEV_VERSION"` | 根路径重定向到 `/docs`（FastAPI Swagger UI） |

### 启动入口

```python
if __name__ == "__main__":
    host = "::" if os.getenv("IPV6") else os.getenv("HOST", "0.0.0.0")
    uvicorn.run(app, host=host, port=settings.program.webui_port, log_config=uvicorn_logging_config)
```

- 支持 `IPV6` 环境变量切换 IPv6 绑定
- 端口由配置 `settings.program.webui_port` 控制
- 复用自定义日志配置

---

## dev_server.py

路径: `backend/src/dev_server.py` (47 行)

最小化开发服务器，专为前端 UI 测试设计，跳过下载器连通性检查。

### 与 main.py 的核心区别

| 特性 | main.py (生产) | dev_server.py (开发) |
|---|---|---|
| 下载器检查 | 启动时阻塞等待 qBittorrent | 完全跳过 |
| 数据库初始化 | `Program.startup()` 延迟执行 | 模块导入时立即建表+创建默认用户 |
| 路由范围 | 全部 11 个子路由 | 仅 auth/bangumi/config/log/rss/search 共 6 个 |
| program 路由 | 包含（启停/重启/状态） | **排除**（因依赖下载器） |
| `/status` 端点 | 由 program 路由提供 | 桩返回 `{"status": True, "version": "dev"}` |
| CORS 策略 | 禁止跨域（`origins=[]`） | 允许所有来源（`origins=["*"]`） |
| HTTP 方法 | 限制标准 REST 方法 | 允许所有方法 |
| 绑定地址 | `0.0.0.0`（或 `::`） | `127.0.0.1`（仅本地访问） |
| 端口 | `settings.program.webui_port` | 硬编码 `7892` |
| 前端服务 | Jinja2 模板 + 静态文件 | 不提供 |

### 设计意图

```python
"""Minimal dev server that skips downloader check for UI testing."""
```

前端开发者无需运行 qBittorrent 即可启动 API 服务进行 UI 开发。排除了 `program` 路由（其中包含 `GET /start` 等方法，会在 `Program.start()` 中反复尝试连接下载器）。

### 启动方式

```bash
python src/dev_server.py
# 服务运行于 http://127.0.0.1:7892
# 通过 http://127.0.0.1:7892/api/v1/status 验证
```
