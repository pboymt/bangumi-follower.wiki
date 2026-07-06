# `test/` — 测试套件概述

`test/` 是 Auto_Bangumi 后端的测试套件，共 **37 个测试文件**（含 `__init__.py`、`conftest.py`、`factories.py`），**E2E 子目录** 5 个文件，总计约 **12,900+ 行**。使用 `pytest` + `pytest-asyncio` 运行，支持单元测试、集成测试和 Docker 端到端测试。

---

## 配置

`pyproject.toml`：

```toml
[tool.pytest.ini_options]
testpaths = ["src/test"]
pythonpath = ["src"]
asyncio_mode = "auto"
markers = [
    "e2e: End-to-end integration tests (require Docker)",
]
```

- 自动发现 `src/test` 下的测试
- `asyncio_mode = "auto"` — 异步测试自动检测
- `src` 在 `pythonpath` 中，测试文件直接 `from module.xxx import` 导入

---

## 运行方式

```bash
cd backend
uv run pytest                          # 全部测试（跳过 e2e）
uv run pytest -m e2e                   # 仅 E2E 测试（需 Docker）
uv run pytest src/test/test_renamer.py  # 单文件
```

---

## 目录结构

```
test/
├── __init__.py          # import module（确保模块可导入）
├── conftest.py          # 共享 fixture（DB/设置/模拟客户端/App）
├── factories.py         # 测试数据工厂（Bangumi/Torrent/RSSItem/Config/Passkey）
├── test_*.py            # 34 个单元/集成测试文件
│
└── e2e/                 # 端到端测试（需 Docker）
    ├── __init__.py
    ├── conftest.py      # 启动 qBittorrent + mock RSS 容器
    ├── mock_rss_server.py
    ├── Dockerfile.mock-rss
    ├── docker-compose.test.yml
    └── test_e2e_workflow.py
```

---

## 基础设施

### `conftest.py`（226 行）— 共享 Fixture

| Fixture | 类型 | 用途 |
|---|---|---|
| `_clear_bangumi_cache` | autouse | 每次测试前后清除模块级缓存 |
| `db_engine` | session | 内存 SQLite 引擎 |
| `db_session` | session | 内存 SQLite 会话 |
| `test_settings` | function | `Config()` 默认值 |
| `mock_settings` | function | `patch module.conf.settings` |
| `mock_qb_client` | function | `AsyncMock` 模拟 qBittorrent API |
| `app` | function | FastAPI 实例（含 `v1` 路由） |
| `authed_client` | function | `TestClient` + 模拟认证用户 |
| `unauthed_client` | function | `TestClient` 无认证 |
| `mock_program` | function | `MagicMock` 模拟 `Program` |
| `mock_webauthn` | function | `MagicMock` 模拟 WebAuthn 服务 |
| `mock_download_client` | function | `AsyncMock` 模拟 `DownloadClient` |

### `factories.py`（87 行）

5 个工厂函数，为测试创建带有合理默认值的模型实例：

| 工厂 | 返回类型 | 关键默认值 |
|---|---|---|
| `make_bangumi()` | `Bangumi` | `Test Anime`, S1, 1080p, Mikan RSS |
| `make_torrent()` | `Torrent` | `[TestGroup] Test Anime Raw - 01.mkv` |
| `make_rss_item()` | `RSSItem` | `Mikan RSS, aggregate=True` |
| `make_config()` | `Config` | 默认配置 + `**overrides` |
| `make_passkey()` | `Passkey` | 测试凭据 ID/公钥 |

---

## 单元测试分类

### 1. 认证与安全（6 个文件，~1,100 行）

| 文件 | 行数 | 测试内容 |
|---|---|---|
| `test_auth.py` | 323 | JWT 令牌创建/解码、密码哈希、`active_user` 管理、登录/登出流程 |
| `test_api_auth.py` | 282 | `/auth/login` / `/auth/refresh` / `/auth/logout` / `/auth/update` 端点 |
| `test_api_passkey.py` | 495 | Passkey 注册/认证/列表/删除端点 |
| `test_mcp_security.py` | 230 | `_is_allowed` CIDR 匹配、`McpAccessMiddleware`、缓存清理 |

### 2. 配置（2 个文件，~1,070 行）

| 文件 | 行数 | 测试内容 |
|---|---|---|
| `test_config.py` | 510 | 配置加载/保存、环境变量覆盖、默认值、旧版迁移 |
| `test_api_config.py` | 571 | `/config/get`（掩码）、`/config/update`（恢复）、`_sanitize_dict`、`_restore_masked` |

### 3. 数据库（1 个文件，581 行）

| 文件 | 行数 | 测试内容 |
|---|---|---|
| `test_database.py` | 581 | RSS CRUD、Bangumi CRUD、Torrent 记录、排序搜索、缓存失效 |

### 4. 下载器（3 个文件，~1,210 行）

| 文件 | 行数 | 测试内容 |
|---|---|---|
| `test_download_client.py` | 360 | `DownloadClient` 初始化、RSS 规则设置、种子添加/重命名 |
| `test_qb_downloader.py` | 449 | `QbDownloader` 构建、SSL/Scheme 逻辑、Auth、错误处理 |
| `test_mock_downloader.py` | 429 | `MockDownloader` 状态管理、API 合约 |
| `test_api_downloader.py` | 435 | `/downloader/torrents` 端点、暂停/恢复/删除/标签 |

### 5. 解析器（5 个文件，~1,200 行）

| 文件 | 行数 | 测试内容 |
|---|---|---|
| `test_raw_parser.py` | 364 | `raw_parser.analyse()` — 标题正则解析 |
| `test_title_parser.py` | 27 | `TitleParser` — 集成解析流程 |
| `test_torrent_parser.py` | 141 | `torrent_parser` — 种子文件名解析 |
| `test_path_parser.py` | 145 | 路径解析（跨平台 `/\`） |
| `test_openai.py` | 73 | `OpenAIParser` — LLM 辅助标题解析 |
| `test_tmdb.py` | 13 | `tmdb_parser` — TMDB API 查询 |

### 6. RSS 引擎（3 个文件，~750 行）

| 文件 | 行数 | 测试内容 |
|---|---|---|
| `test_rss_engine_new.py` | 334 | RSS 拉取、种子匹配、刷新、添加（新版实现） |
| `test_rss_engine.py` | 17 | 跳过（标记 `pytest.mark.skip`，需网络） |
| `test_api_rss.py` | 314 | `/rss` 端点 CRUD、刷新、分析、订阅 |

### 7. 重命名器（1 个文件，1,024 行）

| 文件 | 行数 | 测试内容 |
|---|---|---|
| `test_renamer.py` | 1,024 | `gen_path`（5 种命名方案/偏移）、`rename_file`、`rename_collection`、`_batch_lookup_offsets`、`_parse_bangumi_id_from_tags`、完整 `rename` 流程 |

### 8. MCP（3 个文件，~1,210 行）

| 文件 | 行数 | 测试内容 |
|---|---|---|
| `test_mcp_tools.py` | 600 | `_bangumi_to_dict`、`_dispatch` 路由、10 个工具处理函数 |
| `test_mcp_resources.py` | 380 | `handle_resource` 4 个 URI 分发 |
| `test_mcp_security.py` | 230 | CIDR 白名单、Bearer Token、缓存清理 |

### 9. API 端点（5 个文件，~1,670 行）

| 文件 | 行数 | 测试内容 |
|---|---|---|
| `test_api_bangumi.py` | 223 | 番剧 CRUD 端点 |
| `test_api_bangumi_extended.py` | 327 | 归档/刷新元数据/偏移量建议/`detect-offset`/`needs-review` |
| `test_api_program.py` | 216 | 启动/停止/重启/状态端点 |
| `test_api_log.py` | 125 | 日志读取/清空端点 |
| `test_api_search.py` | 165 | SSE 搜索/搜索源配置端点 |

### 10. 迁移（1 个文件，508 行）

| 文件 | 行数 | 测试内容 |
|---|---|---|
| `test_migration.py` | 508 | 3.1→3.2 配置迁移、版本检测、跨版本数据迁移 |

### 11. 通知（1 个文件，332 行）

| 文件 | 行数 | 测试内容 |
|---|---|---|
| `test_notification.py` | 332 | 提供者注册、`NotificationManager`、8 个提供者实现测试 |

### 12. 搜索器（1 个文件，125 行）

| 文件 | 行数 | 测试内容 |
|---|---|---|
| `test_searcher.py` | 125 | `search_url` URL 构造、关键词处理 |

### 13. 路径（1 个文件，216 行）

| 文件 | 行数 | 测试内容 |
|---|---|---|
| `test_path.py` | 216 | `TorrentPath` 保存路径生成、文件分类、解析 |

### 14. Bug 回归（1 个文件，559 行）

| 文件 | 行数 | 测试内容 |
|---|---|---|
| `test_issue_bugs.py` | 559 | GitHub Issues #974/#976/#977/#986 回归测试 |

### 15. 集成测试（1 个文件，370 行）

| 文件 | 行数 | 测试内容 |
|---|---|---|
| `test_integration.py` | 370 | 真实 DB + Mock 外部依赖的端到端流程 |

### 16. 设置向导（1 个文件，299 行）

| 文件 | 行数 | 测试内容 |
|---|---|---|
| `test_setup.py` | 299 | 设置状态、下载器/RSS/通知测试、完成流程 |

---

## E2E 测试

```bash
cd backend && uv run pytest -m e2e -v
```

需 Docker，自动启动 qBittorrent + Mock RSS 服务器，执行完整工作流：

```
设置向导 → 认证 → 配置 → RSS → 番剧 → 下载器 → 程序 → 日志 → 搜索 → 通知 → 凭据更新 → 清理
```

| 文件 | 行数 | 内容 |
|---|---|---|
| `e2e/conftest.py` | 180 | Docker Compose 管理 + 子进程启动 AutoBangumi |
| `e2e/test_e2e_workflow.py` | 668 | 14 阶段顺序执行端到端流程 |
| `e2e/mock_rss_server.py` | 34 | 模拟 RSS 服务器（固定返回已知测试种子） |

---

## 代码统计

| 类别 | 文件数 | 代码行 |
|---|---|---|
| API 端点测试 | 5 | ~1,670 |
| 重命名器 | 1 | 1,024 |
| 下载器 | 4 | ~1,650 |
| 认证与安全 | 6 | ~1,100 |
| 配置 | 2 | ~1,070 |
| MCP | 3 | ~1,210 |
| 解析器 | 6 | ~1,200 |
| 数据库 | 1 | 581 |
| 迁移 | 1 | 508 |
| Bug 回归 | 1 | 559 |
| RSS 引擎 | 3 | ~750 |
| 集成/设置/路径/搜索/通知 | 5 | ~1,340 |
| E2E | 3 | ~1,000 |
| 基础设施 | 3 | 313 |
| **总计** | **42** | **~14,200** |

---

## 设计特点

1. **内存 SQLite**：`db_engine` fixture 使用 `sqlite://`（内存数据库），每个测试独立引擎，不污染环境。

2. **缓存自动清理**：`_clear_bangumi_cache` autouse fixture 在每次测试前后清除模块级缓存，防止跨测试状态泄漏。

3. **Mock 基础设施完备**：
   - `mock_qb_client` — 模拟 qBittorrent 所有 API 方法（AsyncMock）
   - `mock_program` — 模拟 `Program` 启动/停止/重启
   - `mock_webauthn` — 模拟 WebAuthn 挑战/验证全流程
   - `mock_download_client` — 模拟 `DownloadClient` 作为 async context manager

4. **`authed_client` vs `unauthed_client`**：两个 TestClient fixture 分别测试认证和未认证场景，依赖覆盖无需手动 mock。

5. **Bug 回归测试**：`test_issue_bugs.py` 按 Issue 编号组织，明确标记 current vs expected behavior，便于跟踪修复进度。

6. **E2E Docker 编排**：`e2e/conftest.py` 自动管理 Docker Compose 生命周期，测试文件按定义顺序执行 14 阶段管线。

## 潜在问题

- `test_rss_engine.py` 整个文件被 `pytest.mark.skip` 标记为跳过，无有效测试覆盖旧版 RSS 引擎
- `test_tmdb.py` 仅 13 行，且调用真实 TMDB API（无 mock），依赖于网络和 API Key，不适合 CI
- `test_title_parser.py` 仅 27 行，覆盖范围极为有限
- `test_integration.py` 的 mock 粒度较粗，部分真实调用路径未被验证
- E2E 测试硬编码端口 `7892`，与主应用默认端口冲突，无法并行运行
