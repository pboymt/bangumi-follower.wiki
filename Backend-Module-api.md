# `api` — FastAPI 路由层

`api` 是后端的 HTTP API 路由层，将 `core`、`manager`、`rss`、`searcher`、`security` 等底层模块的功能以 RESTful 端点暴露给前端（Vue SPA）和 MCP 客户端。所有路由注册到 `v1` APIRouter，挂载于 `/v1` 前缀。

---

## 模块文件总览

| 文件 | 路由前缀 | 职责 |
|---|---|---|
| `__init__.py` | — | 组装 `v1` APIRouter |
| `auth.py` | `/auth` | 登录/登出/令牌刷新/用户更新 |
| `passkey.py` | `/passkey` | WebAuthn Passkey 注册、认证、列表、删除 |
| `program.py` | `/` | 程序启动/停止/重启/状态/关机 |
| `bangumi.py` | `/bangumi` | 番剧 CRUD、批量操作、归档、海报、偏移量检测 |
| `config.py` | `/config` | 配置读写（敏感字段掩码） |
| `downloader.py` | `/downloader` | 下载器种子管理、标签 |
| `rss.py` | `/rss` | RSS 源 CRUD、刷新、分析、订阅 |
| `search.py` | `/search` | SSE 搜索、搜索源配置 |
| `setup.py` | `/setup` | 首次设置向导（下载器/RSS/通知测试 + 完成） |
| `notification.py` | `/notification` | 通知提供者测试 |
| `log.py` | `/log` | 日志读取 / 清空 |
| `response.py` | — | `u_response()` 工具函数 |

---

## 逐文件代码分析

### `__init__.py` — 路由注册中心

```python
v1 = APIRouter(prefix="/v1")
v1.include_router(auth_router)
v1.include_router(passkey_router)
v1.include_router(log_router)
v1.include_router(program_router)   # 无 prefix！注册于 /v1/start, /v1/stop 等
v1.include_router(bangumi_router)
v1.include_router(config_router)
v1.include_router(downloader_router)
v1.include_router(rss_router)
v1.include_router(search_router)
v1.include_router(setup_router)
v1.include_router(notification_router)
```

`program_router` 无 `prefix` 参数，其端点直接挂载在 `/v1` 下。

---

### `auth.py` — 认证 API

```python
router = APIRouter(prefix="/auth", tags=["auth"])
_TOKEN_EXPIRY_DAYS = 1
_TOKEN_MAX_AGE = 86400
```

#### `_issue_token(username, response)`（第 26-32 行）

```python
def _issue_token(username: str, response: Response) -> dict:
    token = create_access_token(data={"sub": username}, expires_delta=timedelta(days=1))
    response.set_cookie(key="token", value=token, httponly=True, max_age=86400)
    return {"access_token": token, "token_type": "bearer"}
```

同时设置 HttpOnly Cookie（浏览器）和返回 bearer token（编程客户端）。

| 端点 | 方法 | 功能 | 鉴权 |
|---|---|---|---|
| `/auth/login` | POST | 用户名密码登录 | `check_login_ip` |
| `/auth/refresh_token` | GET | 刷新 JWT + 更新时间戳 | `get_current_user` |
| `/auth/logout` | GET | 清除 cookie + 从 `active_user` 移除 | `get_current_user` |
| `/auth/update` | POST | 修改凭据（用户名/密码） | `get_current_user` |

---

### `passkey.py` — WebAuthn Passkey API

完整的 WebAuthn 流程，支持可发现凭证（Discoverable Credential）。

#### `_get_webauthn_from_request(request)`（第 33-56 行）

从请求头推断 WebAuthn origin：
```
1. Origin header（浏览器自动发送）
2. Referer header 回退
3. Host + X-Forwarded-Proto 回退
```

| 端点 | 方法 | 功能 |
|---|---|---|
| `/passkey/register/options` | POST | 生成注册 challenge |
| `/passkey/register/verify` | POST | 验证并保存 passkey |
| `/passkey/auth/options` | POST | 生成登录 challenge（支持 username/可发现凭证模式） |
| `/passkey/auth/verify` | POST | Passkey 登录验证 |
| `/passkey/list` | GET | 列出用户所有 passkey |
| `/passkey/delete` | POST | 删除 passkey |

---

### `program.py` — 程序生命周期 API

```python
program = Program()  # 模块级单例
router = APIRouter(tags=["program"])  # 无 prefix
```

| 端点 | 方法 | 功能 |
|---|---|---|
| `/start` | GET | 启动后台任务 |
| `/stop` | GET | 停止后台任务 |
| `/restart` | GET | 重启后台任务 |
| `/status` | GET | 返回 `status`, `version`, `first_run` |
| `/shutdown` | GET | 停止 + `os.kill(SIGINT)` 关闭进程 |
| `/check/downloader` | GET | 下载器连通性检查 |

---

### `bangumi.py` — 番剧管理 API

383 行，19 个端点。

#### Pydantic 模型

| 模型 | 字段 |
|---|---|
| `OffsetSuggestion` | `suggested_offset: int`, `reason: str`（旧版） |
| `TMDBSummary` | `title`, `total_seasons`, `season_episode_counts`, `status`, `virtual_season_starts` |
| `OffsetSuggestionDetail` | `season_offset`, `episode_offset`, `reason`, `confidence: Literal["high","medium","low"]` |
| `SetWeekdayRequest` | `weekday: Optional[int]` |
| `DetectOffsetRequest` | `title`, `parsed_season`, `parsed_episode` |
| `DetectOffsetResponse` | `has_mismatch`, `suggestion`, `tmdb_info` |

#### 端点汇总

| 端点 | 方法 | 功能 |
|---|---|---|
| `/bangumi/get/all` | GET | 全部番剧 |
| `/bangumi/get/{id}` | GET | 单条番剧 |
| `/bangumi/update/{id}` | PATCH | 更新番剧 |
| `/bangumi/delete/{id}` | DELETE | 删除番剧（可选删文件） |
| `/bangumi/delete/many/` | DELETE | 批量删除 |
| `/bangumi/disable/{id}` | DELETE | 禁用番剧 |
| `/bangumi/disable/many/` | DELETE | 批量禁用 |
| `/bangumi/enable/{id}` | GET | 启用番剧 |
| `/bangumi/refresh/poster/all` | GET | 全部刷新海报 |
| `/bangumi/refresh/poster/{id}` | GET | 单条刷新海报 |
| `/bangumi/refresh/calendar` | GET | 刷新放送表 |
| `/bangumi/reset/all` | GET | 清空所有番剧 |
| `/bangumi/archive/{id}` | PATCH | 归档 |
| `/bangumi/unarchive/{id}` | PATCH | 取消归档 |
| `/bangumi/refresh/metadata` | GET | 刷新 TMDB 元数据 |
| `/bangumi/suggest-offset/{id}` | GET | 建议偏移量 |
| `/bangumi/detect-offset` | POST | 检测偏移量差异（前端订阅前调用） |
| `/bangumi/dismiss-review/{id}` | POST | 清除检查标记 |
| `/bangumi/needs-review` | GET | 待检查的番剧 |
| `/bangumi/{id}/weekday` | PATCH | 设置放送日 |

`detect-offset` 是前端在订阅新番前预先检查是否需要偏移的端点。

---

### `config.py` — 配置 API

#### 敏感字段掩码（第 13-54 行）

```python
_SENSITIVE_KEYS = ("password", "api_key", "token", "secret")

def _sanitize_dict(d: dict) -> dict:
    """递归掩码敏感字段值"""
    ...

def _restore_masked(incoming: dict, current: dict) -> dict:
    """将掩码值替换为当前配置中的真实值"""
    ...
```

**GET `/config/get`** — 返回配置（敏感字段为 `"********"`）
**PATCH `/config/update`** — 更新配置（掩码值自动恢复为原值）

---

### `downloader.py` — 下载器管理 API

| 端点 | 方法 | 功能 |
|---|---|---|
| `/downloader/torrents` | GET | 下载器种子列表 |
| `/downloader/torrents/pause` | POST | 暂停种子 |
| `/downloader/torrents/resume` | POST | 恢复种子 |
| `/downloader/torrents/delete` | POST | 删除种子 |
| `/downloader/torrents/tag` | POST | 为种子打 `ab:ID` 标签 |
| `/downloader/torrents/tag/auto` | POST | 自动打标签 |

**`/torrents/tag`** 在 `renamer._parse_bangumi_id_from_tags` 中用于偏移量查找。

**`/torrents/tag/auto`** 自动批处理：对 `Bangumi` 分类中所有无 `ab:` 标签的种子，按 torrent_name → save_path 二级匹配后添加标签。

---

### `rss.py` — RSS 管理 API

| 端点 | 方法 | 功能 |
|---|---|---|
| `/rss` | GET | RSS 源列表 |
| `/rss/add` | POST | 添加 RSS 源 |
| `/rss/enable/many` | POST | 批量启用 |
| `/rss/delete/{id}` | DELETE | 删除 |
| `/rss/delete/many` | POST | 批量删除 |
| `/rss/disable/{id}` | PATCH | 禁用 |
| `/rss/disable/many` | POST | 批量禁用 |
| `/rss/update/{id}` | PATCH | 更新 |
| `/rss/refresh/all` | GET | 全部刷新 |
| `/rss/refresh/{id}` | GET | 单条刷新 |
| `/rss/torrent/{id}` | GET | RSS 源的种子列表 |
| `/rss/analysis` | POST | RSS → Bangumi 解析 |
| `/rss/collect` | POST | RSS 收集种子 |
| `/rss/subscribe` | POST | RSS 订阅番剧 |

---

### `search.py` — 搜索 API

| 端点 | 方法 | 功能 |
|---|---|---|
| `/search/bangumi` | GET | SSE 流式搜索 |
| `/search/provider` | GET | 搜索源列表 |
| `/search/provider/config` | GET | 搜索源配置（URL 模板） |
| `/search/provider/config` | PUT | 更新搜索源配置 |

`/search/bangumi` 返回 `EventSourceResponse`，前端逐条接收搜索结果。

---

### `setup.py` — 首次设置向导

343 行，完整的 **3 步验证 + 1 步完成** 设置流程。

#### 哨兵保护（第 25-31 行）

```python
def _require_setup_needed():
    if SENTINEL_PATH.exists():
        raise HTTPException(status_code=403, detail="Setup already completed.")
    if VERSION != "DEV_VERSION" and settings.dict() != Config().dict():
        raise HTTPException(status_code=403, detail="Setup already completed.")
```

`config/.setup_complete` 哨兵文件 + 配置未修改为默认值。

#### URL 安全校验（第 34-52 行）

```python
def _validate_url(url: str):
    # 仅允许 http/https
    # DNS 解析 → 检查 IP 是否为 private/reserved/loopback
```

SSRF 防护：拒绝私有/回环地址。

#### 端点汇总

| 端点 | 方法 | 功能 |
|---|---|---|
| `/setup/status` | GET | 是否需要设置 |
| `/setup/test-downloader` | POST | 测试 qBittorrent 连接 |
| `/setup/test-rss` | POST | 测试 RSS URL |
| `/setup/test-notification` | POST | 测试通知 |
| `/setup/complete` | POST | 保存配置 + 创建用户 + 添加 RSS + 创建哨兵文件 |

**`/setup/test-downloader`** 详细检测流程：
```
1. HTTP GET → 检查响应含 "qbittorrent"/"vuetorrent"
2. POST /api/v2/auth/login → 验证凭据
3. 403 → IP 被封禁
4. 200 + ok → 成功
```

**`/setup/complete`** 完整流程：
```
1. 更新默认用户 "admin" 的凭据
2. 保存下载器配置 + 通知配置
3. 可选添加 RSS 源
4. 创建哨兵文件
```

---

### `notification.py` — 通知测试 API

| 端点 | 方法 | 功能 |
|---|---|---|
| `/notification/test` | POST | 测试已保存的通知（按索引） |
| `/notification/test-config` | POST | 测试未保存的通知配置 |

---

### `log.py` — 日志 API

```python
_TAIL_BYTES = 512 * 1024  # 512 KB
```

| 端点 | 方法 | 功能 |
|---|---|---|
| `/log` | GET | 返回日志文件末尾 512KB（text/plain） |
| `/log/clear` | GET | 清空日志文件 |

`/log` 使用 `f.seek` 截取尾部数据，丢弃第一行不完整行。

---

### `response.py` — 响应工具

```python
def u_response(response_model: ResponseModel):
    return JSONResponse(
        status_code=response_model.status_code,
        content={"msg_en": response_model.msg_en, "msg_zh": response_model.msg_zh},
    )
```

将 `ResponseModel` 转换为 FastAPI `JSONResponse`。

---

## 依赖关系

### 对外依赖

| 文件 | 导入 | 来源 |
|---|---|---|
| `__init__.py` | FastAPI | 第三方 |
| `auth.py` | `APIResponse`, `User`, `UserUpdate` | models |
| `auth.py` | `active_user`, `auth_user`, `check_login_ip`, `get_current_user`, `update_user_info` | security/api |
| `auth.py` | `create_access_token`, `decode_token` | security/jwt |
| `passkey.py` | `async_session_factory`, `PasskeyDatabase` | database |
| `passkey.py` | `APIReponse`, `PasskeyCreate/AuthStart/AuthFinish/Delete/List` | models/passkey |
| `passkey.py` | `User` | models/user |
| `passkey.py` | `active_user`, `get_current_user` | security/api |
| `passkey.py` | `PasskeyAuthStrategy` | security/auth_strategy |
| `passkey.py` | `create_access_token` | security/jwt |
| `passkey.py` | `get_webauthn_service` | security/webauthn |
| `program.py` | `VERSION` | conf |
| `program.py` | `Program` | **core** |
| `program.py` | `APIReponse` | models |
| `program.py` | `UNAUTHORIZED`, `get_current_user` | security/api |
| `bangumi.py` | `settings` | conf |
| `bangumi.py` | `Database` | database |
| `bangumi.py` | `TorrentManager` | manager |
| `bangumi.py` | `APIReponse`, `Bangumi`, `BangumiUpdate` | models |
| `bangumi.py` | `detect_offset_mismatch`, `tmdb_parser` | parser/analyser |
| `bangumi.py` | `UNAUTHORIZED`, `get_current_user` | security/api |
| `config.py` | `settings` | conf |
| `config.py` | `APIReponse`, `Config` | models |
| `config.py` | `UNAUTHORIZED`, `get_current_user` | security/api |
| `downloader.py` | `Database` | database |
| `downloader.py` | `DownloadClient` | downloader |
| `downloader.py` | `get_current_user` | security/api |
| `rss.py` | `DownloadClient` | downloader |
| `rss.py` | `SeasonCollector` | manager |
| `rss.py` | `APIReponse`, `Bangumi`, `RSSItem`, `RSSUpdate`, `Torrent` | models |
| `rss.py` | `RSSAnalyser`, `RSSEngine` | rss |
| `rss.py` | `UNAUTHORIZED`, `get_current_user` | security/api |
| `search.py` | `get_provider`, `save_provider` | conf/search_provider |
| `search.py` | `Bangumi` | models |
| `search.py` | `SEARCH_CONFIG`, `SearchTorrent` | searcher |
| `search.py` | `UNAUTHORIZED`, `get_current_user` | security/api |
| `setup.py` | `VERSION`, `settings` | conf |
| `setup.py` | `Config`, `ResponseModel` | models |
| `setup.py` | `ProviderConfig` | models/config |
| `setup.py` | `RequestContent` | network |
| `setup.py` | `PROVIDER_REGISTRY` | notification |
| `setup.py` | `get_password_hash` | security/jwt |
| `notification.py` | `ProviderConfig` | models/config |
| `notification.py` | `NotificationManager` | notification |
| `notification.py` | `get_current_user` | security/api |
| `log.py` | `LOG_PATH` | conf |
| `log.py` | `APIReponse` | models |
| `log.py` | `UNAUTHORIZED`, `get_current_user` | security/api |

全依赖：**`conf` + `core` + `database` + `downloader` + `manager` + `models` + `network` + `notification` + `parser` + `rss` + `searcher` + `security`**

### 内部依赖

```
api/
├── __init__.py → auth, bangumi, config, downloader, log, passkey,
│                 program, rss, search, setup, notification
│
├── response.py → models (ResponseModel)
│
├── auth.py     → models, security/api, security/jwt
├── passkey.py  → database, models, security/* (api, auth_strategy, jwt, webauthn)
├── program.py  → conf, core, models, security/api
├── bangumi.py  → conf, database, manager, models, parser, security/api
├── config.py   → conf, models, security/api
├── downloader.py → database, downloader, security/api
├── rss.py      → downloader, manager, models, rss, security/api
├── search.py   → conf, models, searcher, security/api
├── setup.py    → conf, models, network, notification, security/jwt
├── notification.py → models, notification, security/api
└── log.py      → conf, models, security/api
```

---

## 端点总表（58 个端点）

| 路由 | 方法 | 模块 | 鉴权 |
|---|---|---|---|
| `/v1/auth/login` | POST | auth | `check_login_ip` |
| `/v1/auth/refresh_token` | GET | auth | `get_current_user` |
| `/v1/auth/logout` | GET | auth | `get_current_user` |
| `/v1/auth/update` | POST | auth | `get_current_user` |
| `/v1/passkey/register/options` | POST | passkey | `get_current_user` |
| `/v1/passkey/register/verify` | POST | passkey | `get_current_user` |
| `/v1/passkey/auth/options` | POST | passkey | 无 |
| `/v1/passkey/auth/verify` | POST | passkey | 无 |
| `/v1/passkey/list` | GET | passkey | `get_current_user` |
| `/v1/passkey/delete` | POST | passkey | `get_current_user` |
| `/v1/start` | GET | program | `get_current_user` |
| `/v1/stop` | GET | program | `get_current_user` |
| `/v1/restart` | GET | program | `get_current_user` |
| `/v1/status` | GET | program | `get_current_user` |
| `/v1/shutdown` | GET | program | `get_current_user` |
| `/v1/check/downloader` | GET | program | `get_current_user` |
| `/v1/bangumi/get/all` | GET | bangumi | `get_current_user` |
| `/v1/bangumi/get/{id}` | GET | bangumi | `get_current_user` |
| `/v1/bangumi/update/{id}` | PATCH | bangumi | `get_current_user` |
| `/v1/bangumi/delete/{id}` | DELETE | bangumi | `get_current_user` |
| `/v1/bangumi/delete/many/` | DELETE | bangumi | `get_current_user` |
| `/v1/bangumi/disable/{id}` | DELETE | bangumi | `get_current_user` |
| `/v1/bangumi/disable/many/` | DELETE | bangumi | `get_current_user` |
| `/v1/bangumi/enable/{id}` | GET | bangumi | `get_current_user` |
| `/v1/bangumi/refresh/poster/all` | GET | bangumi | `get_current_user` |
| `/v1/bangumi/refresh/poster/{id}` | GET | bangumi | `get_current_user` |
| `/v1/bangumi/refresh/calendar` | GET | bangumi | `get_current_user` |
| `/v1/bangumi/reset/all` | GET | bangumi | `get_current_user` |
| `/v1/bangumi/archive/{id}` | PATCH | bangumi | `get_current_user` |
| `/v1/bangumi/unarchive/{id}` | PATCH | bangumi | `get_current_user` |
| `/v1/bangumi/refresh/metadata` | GET | bangumi | `get_current_user` |
| `/v1/bangumi/suggest-offset/{id}` | GET | bangumi | `get_current_user` |
| `/v1/bangumi/detect-offset` | POST | bangumi | `get_current_user` |
| `/v1/bangumi/dismiss-review/{id}` | POST | bangumi | `get_current_user` |
| `/v1/bangumi/needs-review` | GET | bangumi | `get_current_user` |
| `/v1/bangumi/{id}/weekday` | PATCH | bangumi | `get_current_user` |
| `/v1/config/get` | GET | config | `get_current_user` |
| `/v1/config/update` | PATCH | config | `get_current_user` |
| `/v1/downloader/torrents` | GET | downloader | `get_current_user` |
| `/v1/downloader/torrents/pause` | POST | downloader | `get_current_user` |
| `/v1/downloader/torrents/resume` | POST | downloader | `get_current_user` |
| `/v1/downloader/torrents/delete` | POST | downloader | `get_current_user` |
| `/v1/downloader/torrents/tag` | POST | downloader | `get_current_user` |
| `/v1/downloader/torrents/tag/auto` | POST | downloader | `get_current_user` |
| `/v1/rss` | GET | rss | `get_current_user` |
| `/v1/rss/add` | POST | rss | `get_current_user` |
| `/v1/rss/enable/many` | POST | rss | `get_current_user` |
| `/v1/rss/delete/{id}` | DELETE | rss | `get_current_user` |
| `/v1/rss/delete/many` | POST | rss | `get_current_user` |
| `/v1/rss/disable/{id}` | PATCH | rss | `get_current_user` |
| `/v1/rss/disable/many` | POST | rss | `get_current_user` |
| `/v1/rss/update/{id}` | PATCH | rss | `get_current_user` |
| `/v1/rss/refresh/all` | GET | rss | `get_current_user` |
| `/v1/rss/refresh/{id}` | GET | rss | `get_current_user` |
| `/v1/rss/torrent/{id}` | GET | rss | `get_current_user` |
| `/v1/rss/analysis` | POST | rss | `get_current_user` |
| `/v1/rss/collect` | POST | rss | `get_current_user` |
| `/v1/rss/subscribe` | POST | rss | `get_current_user` |
| `/v1/search/bangumi` | GET | search | `get_current_user` |
| `/v1/search/provider` | GET | search | `get_current_user` |
| `/v1/search/provider/config` | GET | search | `get_current_user` |
| `/v1/search/provider/config` | PUT | search | `get_current_user` |
| `/v1/setup/status` | GET | setup | 无 |
| `/v1/setup/test-downloader` | POST | setup | 无 |
| `/v1/setup/test-rss` | POST | setup | 无 |
| `/v1/setup/test-notification` | POST | setup | 无 |
| `/v1/setup/complete` | POST | setup | 无 |
| `/v1/notification/test` | POST | notification | `get_current_user` |
| `/v1/notification/test-config` | POST | notification | `get_current_user` |
| `/v1/log` | GET | log | `get_current_user` |
| `/v1/log/clear` | GET | log | `get_current_user` |

---

## 消费方汇总

| 消费方 | 用途 |
|---|---|
| **main.py** | `app.include_router(v1)` — 注册到 FastAPI 主应用 |
| **mcp/tools.py** | `from module.api.program import program` — 获取运行状态 |
| **mcp/resources.py** | `from module.api.program import program` — 获取运行状态 |
| **dev_server.py** | 独立开发服务器导入部分路由 |
| **test_passkey_server.py** | 独立 Passkey 测试服务器 |
| **test_*.py** | 测试文件导入路由和工具函数 |

---

## 设计特点

1. **全路由鉴权**：除 `/setup/*` 和 `/passkey/auth/*` 外，所有端点依赖 `get_current_user`。配置掩码在传输安全之外额外保护敏感字段。

2. **`u_response` 统一响应格式**：`response.py` 将 `ResponseModel` 转换为 `JSONResponse`，确保 `msg_en` / `msg_zh` 双语言格式一致。

3. **敏感字段掩码**：`_sanitize_dict` / `_restore_masked` 递归处理配置字典，前端永远看不到密码/token/secret 明文，更新时自动从当前配置恢复掩码值。

4. **SSRF 保护**：`setup.py` 的 `_validate_url` 解析 URL → DNS 解析 → 检查 IP 是否为私有/保留/回环地址。

5. **哨兵文件保护**：设置向导完成后创建 `config/.setup_complete`，防止重复设置。DEV_VERSION 模式下不检查配置默认值。

6. **`program` 模块级单例**：`api/program.py` 在模块层级创建 `Program()` 实例。MCP 模块通过延迟导入引用它，避免循环依赖。

7. **SE EventSourceResponse**：`/search/bangumi` 使用 SSE 流式返回搜索结果，前端逐条渲染。

## 潜在问题

- `program.py` 的 `program` 模块级单例在导入时立即构造，`Program.__init__` 中不执行异步操作（安全），但若导入顺序不当可能导致 `ProgramStatus` 初始化时 `_tasks_started` 状态错误
- `auth.py` 中 `active_user[username] = datetime.now()` 无过期清理机制，`active_user` 字典可能随时间增长
- `bangumi.py` 中 `delete/many/` 和 `disable/many/` 的末尾斜杠 `many/` 与其他端点不一致（RSS 端点是 `many` 无斜杠）
- `config.py` 的 `_restore_masked` 假设 `current` 配置中包含所有掩码键，若已掩码的配置项后来被移除，`_MASK` 字符串会被保留
- `setup.py` 中 `config_obj = Config.parse_obj(config_dict)` 后 `settings.__dict__.update(config_obj.__dict__)` 直接操作内部 `__dict__`，绕过 `settings` 的 setter 逻辑
- `/shutdown` 使用 `os.kill(os.getpid(), signal.SIGINT)` 强行关闭进程，不会触发 FastAPI lifespan shutdown 事件
- `/rss/collect` 端点接受 `link` 参数来自 `data.rss_link` 字符串而非请求体字段 — 但 `collect_season` 方法期望 `link` 参数，而 `rss_link` 可能是逗号分隔的多个链接
