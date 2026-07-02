# `database` — 数据库引擎与仓储层

`database` 是后端的持久化层，基于 SQLModel（SQLAlchemy + Pydantic）管理 SQLite 数据库。提供同步引擎（主要 CRUD）+ 异步引擎（WebAuthn Passkey），内置 9 步版本化迁移系统。12 个文件依赖此模块。

---

## 模块文件总览

| 文件 | 职责 |
|---|---|
| `__init__.py` | 公开接口：导出 `Database`、`engine` |
| `engine.py` | 同步/异步 SQLite 引擎、PRAGMA foreign_keys 监听 |
| `combine.py` | `Database(Session)` 组合类 + 9 版迁移系统 + NULL 填充 |
| `bangumi.py` | `BangumiDatabase` — 番剧 CRUD、智能匹配、别名管理（693 行，最复杂） |
| `rss.py` | `RSSDatabase` — RSS 订阅源 CRUD |
| `torrent.py` | `TorrentDatabase` — 种子记录 CRUD + qb_hash 关联 |
| `user.py` | `UserDatabase` — 用户认证/管理 |
| `passkey.py` | `PasskeyDatabase` — WebAuthn 通行密钥管理（异步） |

---

## 逐文件代码分析

### `engine.py` — SQLite 引擎

#### 双引擎设计（第 9-16 行）

```python
engine = create_engine(DATA_PATH)                    # 同步引擎，供 Session 使用

ASYNC_DATA_PATH = DATA_PATH.replace("sqlite:///", "sqlite+aiosqlite:///")
async_engine = create_async_engine(ASYNC_DATA_PATH)   # 异步引擎，供 PasskeyDatabase 使用
async_session_factory = sessionmaker(async_engine, class_=AsyncSession, expire_on_commit=False)
```

- 同步引擎：`sqlite:///data/data.db`，供 `Database` 及其子仓储使用
- 异步引擎：`sqlite+aiosqlite:///data/data.db`，供 `PasskeyDatabase` 使用

#### PRAGMA foreign_keys（第 19-30 行）

```python
@event.listens_for(engine, "connect")
def _set_sqlite_fk_sync(dbapi_conn, connection_record):
    cursor = dbapi_conn.cursor()
    cursor.execute("PRAGMA foreign_keys=ON")
    cursor.close()
```

SQLite 默认外键约束关闭，每次连接时通过 `PRAGMA` 启用。

---

### `combine.py` — Database 组合类 + 迁移系统

#### `Database(Session)` 组合模式（第 116-123 行）

```python
class Database(Session):
    def __init__(self, engine=e):
        self.engine = engine
        super().__init__(engine)
        self.rss = RSSDatabase(self)          # 委托 RSS CRUD
        self.torrent = TorrentDatabase(self)  # 委托 Torrent CRUD
        self.bangumi = BangumiDatabase(self)  # 委托 Bangumi CRUD
        self.user = UserDatabase(self)        # 委托 User CRUD
```

继承 `sqlmodel.Session` 获得事务能力，同时组合 4 个子仓储。典型用法：

```python
db = Database()
db.bangumi.add(bangumi)
db.rss.add(rss_item)
db.commit()
```

#### 迁移系统架构（第 26-113 行）

`CURRENT_SCHEMA_VERSION = 9`, `MIGRATIONS` 列表。

**`run_migrations()`（第 165-228 行）** — 核心迁移流程：

```python
current = self._get_schema_version()
for version, description, statements in MIGRATIONS:
    if version <= current:
        continue
    needs_run = True
    # 检查列是否已存在（兼容手动添加的情况）
    if "bangumi" in tables and version == 1:
        columns = [col["name"] for col in inspector.get_columns("bangumi")]
        if "air_weekday" in columns:
            needs_run = False
    ...
    if needs_run:
        for stmt in statements:
            conn.execute(text(stmt))
        self._set_schema_version(version)
```

**幂等保护：** 每条迁移执行前先检测目标列/表是否存在，已存在则跳过。支持从任意版本升级到最新。

#### 9 版迁移摘要

| 版本 | 描述 | 操作 |
|---|---|---|
| 1 | 番剧表加 `air_weekday` | `ALTER TABLE bangumi ADD COLUMN` |
| 2 | RSS 连接状态 | 3 列：`connection_status`、`last_checked_at`、`last_error` |
| 3 | WebAuthn Passkey 表 | `CREATE TABLE passkey` + 2 索引 |
| 4 | 番剧归档 | `archived` 列 |
| 5 | 偏移重构 | `offset` → `episode_offset`、加 `season_offset`、`needs_review`、`needs_review_reason` |
| 6 | 种子 qb_hash | `qb_hash` 列 + 索引 |
| 7 | 建议偏移 | `suggested_season_offset`、`suggested_episode_offset` |
| 8 | 标题别名 | `title_aliases` JSON 列 |
| 9 | 星期锁定 | `weekday_locked` 列 |

#### `_fill_null_with_defaults()`（第 257-318 行）

```python
for model in TABLE_MODELS:
    for field_name, field_info in model.model_fields.items():
        if field_info.is_required() and field_name == "id": continue
        if field_name not in db_columns: continue
        has_default, default_value = self._get_field_default(field_info)
        if not has_default: continue
        if default_value is None and self._is_optional_field(model, field_name): continue
        # UPDATE table SET field = default WHERE field IS NULL
```

迁移后自动将 `NULL` 值填充为模型定义的默认值。布尔值转为 `0/1` 适配 SQLite。

#### `migrate()`（第 323-344 行）— 全量重建迁移

```python
def migrate(self):
    bangumi_data = self.bangumi.search_all()
    user_data = self.exec("SELECT * FROM user").all()
    self.drop_table()
    self.create_table()
    self.bangumi.add_all(readd_bangumi)
```

导出全部数据 → 删表重建 → 重新导入。用于跨大版本不兼容 schema 变更。

---

### `bangumi.py` — 番剧仓储（核心）

#### 模块级缓存（第 67-76 行）

```python
_bangumi_cache: list[Bangumi] | None = None
_bangumi_cache_time: float = 0
_BANGUMI_CACHE_TTL: float = 300.0  # 5 分钟

def _invalidate_bangumi_cache():
    global _bangumi_cache, _bangumi_cache_time
    _bangumi_cache = None
    _bangumi_cache_time = 0
```

`search_all()` 的 LRU 缓存在内存中，每次写入操作（add/update/delete）调用 `_invalidate_bangumi_cache()`。

#### 重复检测（第 180-189 行）

```python
def _is_duplicate(self, data: Bangumi) -> bool:
    statement = select(Bangumi).where(
        and_(Bangumi.title_raw == data.title_raw, Bangumi.group_name == data.group_name)
    )
    return result.scalar_one_or_none() is not None
```

组合键 `(title_raw, group_name)` 决定唯一性——同一个字幕组对同一标题只能有一条记录。

#### 语义重复合并（第 83-129 行）

```python
def find_semantic_duplicate(self, data: Bangumi) -> Optional[Bangumi]:
    candidates = self.session.execute(select(Bangumi).where(
        Bangumi.official_title == data.official_title
    )).scalars().all()

    for candidate in candidates:
        is_semantic_match = (
            candidate.dpi == data.dpi                # 相同分辨率
            and candidate.subtitle == data.subtitle  # 相同字幕类型
            and candidate.source == data.source      # 相同来源
            and _groups_are_similar(candidate.group_name, data.group_name)
        )
        if is_semantic_match:
            return candidate
```

当字幕组中途改名时（如 "LoliHouse" → "LoliHouse&动漫国字幕组"），通过官方标题 + 画质 + 字幕 + 来源 + 组名相似度判断是否为同一番剧。

**组名相似度（第 15-41 行）：**

```python
_normalize_group_name(): 移除 &×_- 统一小写
_groups_are_similar():  精确/子串/规范化后互相包含
```

处理场景：`"LoliHouse"` ≈ `"LoliHouse&动漫国字幕组"`、`"字幕组A×字幕组B"` ≈ `"字幕组A"`

#### `add(data: Bangumi)`（第 191-215 行）

```python
def add(self, data: Bangumi) -> bool:
    if self._is_duplicate(data): return False          # 精确重复跳过
    semantic_match = self.find_semantic_duplicate(data)
    if semantic_match:
        self.add_title_alias(semantic_match.id, data.title_raw)  # 合并为别名
        return False
    self.session.add(data)
    self.session.commit()
    return True
```

三路分支：精确重复 → 跳过；语义重复 → 添加别名；新番→ 插入。

#### `add_all(datas: list[Bangumi])`（第 217-298 行）

批量导入优化：

```python
# Step 1: 一次查询所有精确重复
conditions = [and_(Bangumi.title_raw == tr, Bangumi.group_name == gn) for tr, gn in keys_to_check]
statement = select(Bangumi.title_raw, Bangumi.group_name).where(or_(*conditions))

# Step 2: 逐条检查语义重复
# Step 3: 批次内去重（同类标题多次出现）
```

将 `N` 条独立 query 合并为 1 次，检查 `N` 条精确重复；批内自去重防同批次重复。

#### `match_list(torrent_list, rss_link)`（第 412-462 行）

RSS 条目自动匹配番剧的核心算法：

```python
title_index: dict[str, Bangumi] = {}
for m in match_datas:
    title_index[m.title_raw] = m
    for alias in _get_aliases_list(m):
        title_index[alias] = m

sorted_titles = sorted(title_index.keys(), key=len, reverse=True)
pattern = "|".join(re.escape(title) for title in sorted_titles)
title_regex = re.compile(pattern)

for torrent in torrent_list:
    match = title_regex.search(torrent.name)
```

构建 `title_raw + 别名` 的索引字典，按标题长度降序编译为正则（最长优先匹配），一次扫描即可匹配所有条目。匹配到的自动追加 `rss_link`。

#### `match_torrent(torrent_name)`（第 464-490 行）

种子文件 → Bangumi 匹配，取最长匹配片段以提高精确度：

```python
for bangumi in match_datas:
    for pattern in self.get_all_title_patterns(bangumi):
        if pattern in torrent_name:
            if len(pattern) > best_match_len:
                best_match = bangumi
```

#### `match_by_save_path(save_path)`（第 552-599 行）

反向查找：保存路径 → Bangumi。处理 Windows/Unix 路径分隔符差异和尾部斜杠变化。

#### 其他查询方法

| 方法 | 用途 |
|---|---|
| `not_complete()` | 获取 `eps_collect=False` 的番剧（待收集） |
| `not_added()` | 获取未添加到下载器的番剧 |
| `get_needs_review()` | 获取需要人工审核偏移的番剧 |
| `get_active_for_scan()` | 获取 `deleted=False AND archived=False` 的可扫描番剧 |
| `search_rss(rss_link)` | 通过 RSS 链接查找关联番剧 |
| `search_ids(ids)` | 批量 ID 查询 |
| `search_official_title(title)` | 精确匹配官方标题 |
| `match_poster(name)` | 通过 `instr` 模糊匹配海报 |

#### 别名管理（第 44-64、131-178 行）

```python
def _get_aliases_list(bangumi) -> list[str]:
    return json.loads(bangumi.title_aliases) if bangumi.title_aliases else []

def _set_aliases_list(bangumi, aliases):
    bangumi.title_aliases = json.dumps(list(dict.fromkeys(aliases)), ensure_ascii=False)
```

`title_aliases` 字段存储 JSON 数组字符串。`add_title_alias()` 在语义重复时自动追加新标题，去重且保持顺序。

#### `get_all_title_patterns(bangumi)`（第 172-178 行）

```python
def get_all_title_patterns(self, bangumi):
    patterns = [bangumi.title_raw]
    patterns.extend(_get_aliases_list(bangumi))
    return patterns
```

统一返回 `[title_raw, alias1, alias2, ...]`，用于匹配时的多模式查询。

#### 偏移相关方法

| 方法 | 用途 |
|---|---|
| `set_needs_review(id, reason, ...)` | 标记需人工审核并记录建议偏移 |
| `clear_needs_review(id)` | 清除审核标记 |
| `set_weekday(id, weekday)` | 手动设置播出星期 + 锁定标记 |

---

### `rss.py` — RSS 订阅源仓储

标准 CRUD + 批量操作：

| 方法 | 用途 |
|---|---|
| `add(data: RSSItem)` | 去重添加（URL 唯一） |
| `add_all(data: list[RSSItem])` | 批量去重插入 |
| `update(id, data: RSSUpdate)` | 部分更新 |
| `enable / disable / enable_batch / disable_batch` | 启用/禁用订阅源 |
| `search_id / search_all` | 查询 |
| `search_active()` | 查询所有启用源 |
| `search_aggregate()` | 查询启用且聚合的源 |
| `delete / delete_all` | 删除 |

`RSSItem` 去重键为 `url`。

---

### `torrent.py` — 种子记录仓储

| 方法 | 用途 |
|---|---|
| `add / add_all / update / update_all` | CRUD |
| `search(id) / search_all` | 查询 |
| `search_rss(rss_id)` | 按 RSS 源 ID 查询 |
| `check_new(torrents_list)` | 检查种子列表是否为新（通过 URL） |
| `search_by_qb_hash / search_by_qb_hashes` | 按 qBittorrent hash 查找 |
| `search_by_url(url)` | 按 URL 查找 |
| `update_qb_hash(torrent_id, qb_hash)` | 关联种子与下载器 hash |
| `delete_by_bangumi_id(bangumi_id)` | 删除某番剧关联的所有种子记录 |

`check_new()` 用于 RSS 引擎过滤已下载过的种子：

```python
def check_new(self, torrents_list):
    urls = [t.url for t in torrents_list]
    statement = select(Torrent.url).where(Torrent.url.in_(urls))
    existing_urls = set(result.scalars().all())
    return [t for t in torrents_list if t.url not in existing_urls]
```

---

### `user.py` — 用户仓储

```python
class UserDatabase:
    def get_user(username) -> User                  # 按用户名查询，404 抛出 HTTPException
    def auth_user(user) -> ResponseModel            # 密码验证（返回统一响应模型）
    def update_user(username, update_user) -> User  # 更新用户信息
    def add_default_user()                          # 首次运行时创建 admin/adminadmin
```

**`add_default_user()`（第 71-87 行）：**

```python
def add_default_user(self):
    users = list(self.session.exec(select(User)).all())
    if len(users) != 0:
        return
    user = User(username="admin", password=get_password_hash("adminadmin"))
    self.session.add(user)
    self.session.commit()
```

首次启动时自动创建默认管理员 `admin / adminadmin`，密码用 `security.jwt.get_password_hash()`（bcrypt）加密。

---

### `passkey.py` — WebAuthn 通行密钥仓储（异步）

```python
class PasskeyDatabase:
    def __init__(self, session: AsyncSession):        # 使用异步 session

    async def create_passkey(passkey) -> Passkey       # 创建凭证
    async def get_passkey_by_credential_id(id)          # 按 credential_id 查找（认证用）
    async def get_passkeys_by_user_id(user_id)          # 获取用户所有凭证
    async def get_passkey_by_id(id, user_id)            # 获取特定凭证（带权限检查）
    async def update_passkey_usage(passkey, count)      # 更新签名计数 + 最后使用时间
    async def delete_passkey(id, user_id) -> bool       # 删除凭证

    def to_list_model(passkey) -> PasskeyList           # 转安全展示模型
```

仅在 `security/auth_strategy.py` 和 `api/passkey.py` 中通过 `async_session_factory` 获取 `AsyncSession` 后使用。

---

## 对外依赖

| 文件 | 导入 | 来源 |
|---|---|---|
| `engine.py` | `DATA_PATH` | conf |
| `combine.py` | `Bangumi, User` | models |
| `combine.py` | `Passkey` | models/passkey |
| `combine.py` | `RSSItem` | models/rss |
| `combine.py` | `Torrent` | models/torrent |
| `bangumi.py` | `Bangumi, BangumiUpdate` | models |
| `rss.py` | `RSSItem, RSSUpdate` | models |
| `torrent.py` | `Torrent` | models |
| `user.py` | `ResponseModel` | models |
| `user.py` | `User, UserUpdate` | models/user |
| `user.py` | `get_password_hash, verify_password` | **security/jwt** |
| `passkey.py` | `Passkey, PasskeyList` | models/passkey |

全依赖：**`conf` + `models` + `security`**

---

## 内部依赖关系

```
database/
├── __init__.py → combine.py (Database)
│              → engine.py (engine)
│
├── engine.py → conf (DATA_PATH)
│
├── combine.py
│   ├── engine.py (engine)
│   ├── bangumi.py (BangumiDatabase)
│   ├── rss.py (RSSDatabase)
│   ├── torrent.py (TorrentDatabase)
│   ├── user.py (UserDatabase)
│   └── models (Bangumi, User, Passkey, RSSItem, Torrent)
│
├── bangumi.py → models (Bangumi, BangumiUpdate)

├── rss.py → models (RSSItem, RSSUpdate)
├── torrent.py → models (Torrent)
├── user.py → models (ResponseModel, User, UserUpdate)
│          └─→ security/jwt (get_password_hash, verify_password)
└── passkey.py → models/passkey (Passkey, PasskeyList)
```

---

## 消费方汇总

| 消费方 | 文件 | 导入内容 |
|---|---|---|
| **rss** | `engine.py` | `Database`, `engine` |
| **manager** | `torrent.py`, `renamer.py` | `Database` |
| **core** | `offset_scanner.py` | `Database` |
| **security** | `api.py`, `auth_strategy.py` | `Database`, `async_session_factory`, `PasskeyDatabase` |
| **notification** | `manager.py`, `notification.py` | `Database` |
| **api** | `bangumi.py`, `downloader.py`, `passkey.py`, `setup.py` | `Database`, `async_session_factory`, `PasskeyDatabase` |
| **checker** | (通过 `checker.py` 间接) | — |

---

## 设计特点

1. **组合 + 继承**：`Database(Session)` 继承 SQLModel Session 获得事务能力，组合 4 个专有仓储。复用同一 session 确保跨表事务一致性。

2. **双引擎设计**：同步引擎（SQLModel Session）供主要 CRUD；异步引擎（aiosqlite AsyncSession）供 WebAuthn Passkey 操作，避免阻塞事件循环。

3. **版本化迁移**：9 版顺序迁移，幂等检测（列存在则跳过），从旧版本可一步升级到最新。

4. **NULL 填充**：迁移后自动将已存在记录的 `NULL` 字段填充为模型默认值，避免新代码对旧数据的兼容性问题。

5. **语义去重**：`(title_raw, group_name)` 精确去重 + `dpi/subtitle/source/group` 语义模糊匹配 + 标题别名自动合并。

6. **标题别名系统**：字幕组中途改标题时自动合并为别名，`match_list` 和 `match_torrent` 同时匹配原名和别名。

7. **最长优先匹配**：`match_list` 按标题长度降序编译正则，`match_torrent` 取最长匹配，减少歧义。

8. **模块级缓存**：`search_all()` 5 分钟 TTL 缓存，写入操作自动失效。缓存对象从 session 中 `expunge` 防止跨请求 `DetachedInstanceError`。

## 潜在问题

- `user.py:get_user()` / `update_user()` 直接抛出 `HTTPException`（FastAPI 依赖），破坏仓储层与 Web 框架的解耦
- `user.py` 使用 `session.exec()`（SQLModel 方法），而其他仓储使用 `session.execute()`（SQLAlchemy 方法），不一致
- `bangumi.py` 中 `not_added()` 的 `or_` 条件包含 `rule_name.is_(None)` 和 `save_path.is_(None)`，但新 `Bangumi` 记录的默认值可能非 None（取决于模型默认值定义）
- `migrate()` 全量重建在数据量大时可能导致长时间不可用
- `_bangumi_cache` 在分布式部署中不会自动失效（单进程缓存）
- `passkey.py` 中 `update_passkey_usage` 缺少 `await self.session.refresh(passkey)` 调用，后续操作可能持旧数据
