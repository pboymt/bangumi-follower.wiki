# `test/conftest.py` — 测试共享 Fixture

`conftest.py` 是测试套件的共享 fixture 定义文件（226 行），为 34 个测试文件提供数据库引擎、设置 mock、HTTP 客户端、下载器模拟等基础设施。所有 fixture 可通过 pytest 依赖注入直接使用。

---

## Fixture 总览

| Fixture | 作用域 | 用途 |
|---|---|---|
| `_clear_bangumi_cache` | autouse（每次测试前后） | 清除模块级缓存 |
| `db_engine` | session（会话级） | 内存 SQLite 引擎 |
| `db_session` | session | 内存 SQLite 会话 |
| `test_settings` | function | `Config()` 默认值 |
| `mock_settings` | function | 全局 patch `module.conf.settings` |
| `mock_qb_client` | function | AsyncMock 模拟 qBittorrent API |
| `app` | function | FastAPI 实例（含 v1 路由） |
| `authed_client` | function | `TestClient` + 模拟认证用户 |
| `unauthed_client` | function | `TestClient` 无认证 |
| `mock_program` | function | `MagicMock` 模拟 `Program` |
| `mock_webauthn` | function | `MagicMock` 模拟 WebAuthn 服务 |
| `mock_download_client` | function | `AsyncMock` 模拟 `DownloadClient` |

---

## 逐 Fixture 分析

### 数据库层

#### `_clear_bangumi_cache`（第 22-32 行）

```python
@pytest.fixture(autouse=True)
def _clear_bangumi_cache():
    _invalidate_bangumi_cache()
    yield
    _invalidate_bangumi_cache()
```

`autouse=True` — 每个测试自动执行。`BangumiDatabase.search_all()` 使用模块级 TTL 缓存，不同测试使用不同内存数据库时会有缓存污染。前后各清除一次。

#### `db_engine`（第 36-41 行）

```python
@pytest.fixture
def db_engine():
    engine = create_engine("sqlite://", echo=False)
    SQLModel.metadata.create_all(engine)
    yield engine
    SQLModel.metadata.drop_all(engine)
```

`sqlite://` — 纯内存数据库，无磁盘 I/O。`create_all` 建表，`drop_all` 清理。

#### `db_session`（第 45-48 行）

```python
@pytest.fixture
def db_session(db_engine):
    with Session(db_engine) as session:
        yield session
```

组合 `db_engine`，每个测试获得独立会话。

---

### 设置层

#### `test_settings`（第 57-59 行）

```python
@pytest.fixture
def test_settings():
    return Config()
```

返回 `Config()` 默认值。

#### `mock_settings`（第 63-67 行）

```python
@pytest.fixture
def mock_settings(test_settings):
    with patch("module.conf.settings", test_settings):
        with patch("module.conf.config.settings", test_settings):
            yield test_settings
```

双重 patch（`module.conf.settings` + `module.conf.config.settings`），确保配置读取全部指向 mock 对象。

---

### 下载器 Mock

#### `mock_qb_client`（第 76-101 行）

```python
@pytest.fixture
def mock_qb_client():
    client = AsyncMock()
    client.auth.return_value = True
    client.torrents_info.return_value = []
    client.torrents_files.return_value = []
    client.torrents_rename_file.return_value = True
    client.add_torrents.return_value = True
    ...
    return client
```

模拟 `QbDownloader` 的全部 API 方法：
- Auth：`auth()` / `logout()` / `check_host()`
- 种子：`torrents_info()` / `torrents_files()` / `torrents_rename_file()` / `add_torrents()` / `torrents_delete()` / `torrents_pause()` / `torrents_resume()`
- RSS：`rss_set_rule()` / `rss_add_feed()` / `rss_remove_item()` / `rss_get_feeds()`
- 其他：`get_app_prefs()` → `{"save_path": "/downloads"}` / `move_torrent()` / `set_category()` / `remove_rule()`

默认返回空列表/True/None，测试无需处理真实 qBittorrent 响应。

---

### HTTP 层

#### `app`（第 110-114 行）

```python
@pytest.fixture
def app():
    app = FastAPI()
    app.include_router(v1, prefix="/api")
    return app
```

FastAPI 实例挂载 `v1` 路由（前缀 `/api`）。每个测试独立实例。

#### `authed_client`（第 118-127 行）

```python
@pytest.fixture
def authed_client(app):
    async def mock_user():
        return "testuser"
    app.dependency_overrides[get_current_user] = mock_user
    client = TestClient(app)
    yield client
    app.dependency_overrides.clear()
```

覆盖 `get_current_user` 依赖，统一返回 `"testuser"`。测试中无需构造 JWT。测试后清理 dependency_overrides。

#### `unauthed_client`（第 131-133 行）

```python
@pytest.fixture
def unauthed_client(app):
    return TestClient(app)
```

无认证覆盖，测试 401/403 响应。

---

### 业务 Mock

#### `mock_program`（第 142-164 行）

```python
@pytest.fixture
def mock_program():
    program = MagicMock()
    program.is_running = True
    program.first_run = False
    program.startup = AsyncMock(return_value=None)
    program.start = AsyncMock(return_value=ResponseModel(...))
    program.stop = AsyncMock(return_value=ResponseModel(...))
    program.restart = AsyncMock(return_value=ResponseModel(...))
    program.check_downloader = AsyncMock(return_value=True)
    return program
```

模拟 `Program` 生命周期方法。`start`/`stop`/`restart` 返回真实 `ResponseModel`，测试可验证响应结构。

#### `mock_webauthn`（第 173-203 行）

```python
@pytest.fixture
def mock_webauthn():
    service = MagicMock()
    service.generate_registration_options.return_value = {
        "challenge": "test_challenge",
        "rp": {"name": "AutoBangumi", "id": "localhost"},
        ...
    }
    service.generate_authentication_options.return_value = {...}
    service.generate_discoverable_authentication_options.return_value = {...}
    service.verify_registration.return_value = MagicMock(...)
    service.verify_authentication.return_value = (True, 1)
    return service
```

模拟完整 WebAuthn 流程：
- 注册选项（`generate_registration_options`）
- 登录选项（`generate_authentication_options`）
- 可发现凭证选项（`generate_discoverable_authentication_options`）
- 注册验证 → 返回 mock credential
- 认证验证 → `(True, 1)`

验证调用会抛 `ValueError`（mock 未设置验证逻辑），需测试覆盖异常路径。

#### `mock_download_client`（第 212-226 行）

```python
@pytest.fixture
def mock_download_client():
    client = AsyncMock()
    client.get_torrent_info.return_value = [
        {"hash": "abc123", "name": "[TestGroup] Test Anime - 01.mkv",
         "state": "downloading", "progress": 0.5}
    ]
    client.pause_torrent.return_value = None
    client.resume_torrent.return_value = None
    client.delete_torrent.return_value = None
    return client
```

模拟 `DownloadClient` 的 4 个方法，`get_torrent_info` 返回预定义的测试种子列表。

---

## 依赖关系

| 导入 | 来源 |
|---|---|
| `pytest` | 第三方 |
| `AsyncMock`, `MagicMock`, `patch` | `unittest.mock` |
| `FastAPI`, `TestClient` | fastapi（第三方） |
| `Session`, `SQLModel`, `create_engine` | sqlmodel（第三方） |
| `v1` | module/api |
| `_invalidate_bangumi_cache` | module/database/bangumi |
| `Config` | module/models/config |
| `ResponseModel` | module/models |
| `get_current_user` | module/security/api |

---

## 设计特点

1. **`autouse` 缓存清理**：`_clear_bangumi_cache` 确保跨测试隔离，解决模块级缓存在不同内存数据库间的污染问题。

2. **认证依赖覆盖**：`authed_client` 通过 `app.dependency_overrides` 替换 `get_current_user`，测试中无需 mock JWT 或设置 Cookie。

3. **双重 `settings` patch**：`mock_settings` 同时 patch `module.conf.settings` 和 `module.conf.config.settings`，覆盖所有配置读取路径。

4. **异步 mock 统一**：所有 mock fixture 使用 `AsyncMock`（异步方法）或 `MagicMock`（同步方法），与 async test 兼容。

5. **作用域分级**：
   - `autouse`（每次测试）→ 缓存清理
   - `session` → 数据库引擎/会话（可跨测试复用）
   - `function` → 其他（独立隔离）

## 潜在问题

- `mock_webauthn.verify_registration` 返回 MagicMock，调用 `verify_registration()` 在任何输入下都成功，无法测试验证失败路径
- `mock_webauthn.verify_authentication` 永远返回 `(True, 1)`，无法测试认证失败场景
- `app` fixture 每次重建 FastAPI 实例（含路由注册），测试量增大时性能开销显著
- `db_session` 为 `session` 作用域，跨测试复用时需注意状态残留（当前由 `_clear_bangumi_cache` 缓解数据库查询缓存）
