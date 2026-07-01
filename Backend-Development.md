# 后端开发环境

> 基于 `backend/pyproject.toml` 与 `backend/dev.sh`，Python >= 3.13

---

## 依赖

### 运行时依赖

| 依赖 | 版本 | 用途 |
|---|---|---|
| `fastapi` | >=0.109.0 | Web 框架 |
| `uvicorn` | >=0.27.0 | ASGI 服务器 |
| `httpx[socks]` | >=0.25.0 | 异步 HTTP 客户端（SOCKS 代理支持） |
| `httpx-socks` | >=0.9.0 | SOCKS 代理适配 |
| `beautifulsoup4` | >=4.12.0 | HTML/XML 解析 |
| `sqlmodel` | >=0.0.14 | ORM（SQLAlchemy + Pydantic） |
| `sqlalchemy[asyncio]` | >=2.0.0 | 异步 SQL 引擎 |
| `aiosqlite` | >=0.19.0 | SQLite 异步驱动 |
| `pydantic` | >=2.0.0 | 数据校验 |
| `python-jose` | >=3.3.0 | JWT 编解码 |
| `passlib` | >=1.7.4 | 密码哈希 |
| `bcrypt` | >=4.0.1, <4.1 | bcrypt 加密算法 |
| `python-multipart` | >=0.0.6 | 表单数据解析 |
| `python-dotenv` | >=1.0.0 | 环境变量加载 |
| `Jinja2` | >=3.1.2 | 服务端模板渲染 |
| `openai` | >=1.54.3 | OpenAI / LLM 集成 |
| `semver` | >=3.0.1 | 语义版本号比较 |
| `sse-starlette` | >=1.6.5 | Server-Sent Events 推送 |
| `webauthn` | >=2.0.0 | WebAuthn 通行密钥认证 |
| `urllib3` | >=2.0.3 | HTTP 工具库 |
| `mcp[cli]` | >=1.8.0 | Model Context Protocol（LLM 工具调用） |

## 开发依赖

| 依赖 | 版本 | 用途 |
|---|---|---|
| `pytest` | >=8.0.0 | 测试框架 |
| `pytest-asyncio` | >=0.23.0 | 异步测试支持 |
| `pytest-mock` | >=3.12.0 | Mock 工具 |
| `ruff` | >=0.1.0 | Python linter |
| `black` | >=24.0.0 | 代码格式化 |
| `pre-commit` | >=3.0.0 | Git 钩子管理 |

## 格式化与 Lint 配置

- 行宽: 88
- 目标 Python: 3.13
- Ruff 规则: E（pycodestyle 错误）, F（pyflakes）, I（import 排序）
- Ruff 忽略: E501（行宽委托 black）, F401（允许未使用的 import）
- McCabe 复杂度上限: 10

## 测试配置

- 测试路径: `src/test`
- `asyncio_mode = "auto"`
- 自定义标记: `e2e`（需要 Docker 的集成测试）

## 包管理

- 使用 `uv` 包管理器，`package = false`（不作为 pip 可安装包发布）

## 开发脚本

路径: `backend/dev.sh`

功能: **一键初始化并启动开发环境**。

| 步骤 | 说明 |
|---|---|
| `python3 -m venv venv` | 创建虚拟环境 |
| `pip install -r requirements-dev.txt` | 通过清华镜像安装开发依赖 |
| `pre-commit install` | 安装 git 预提交钩子 |
| 创建 `config/` 目录 | 确保配置目录存在 |
| 生成 `module/__version__.py` | 若缺失则写入 `VERSION='DEV_VERSION'` |
| `uvicorn main:app --reload --port 7892` | 启动热重载开发服务器 |

> 注意: `uv` 是生产环境的包管理器（`uv.lock`），而 `dev.sh` 使用传统的 `pip` + `requirements-dev.txt` 来启动 `venv` 开发环境。
