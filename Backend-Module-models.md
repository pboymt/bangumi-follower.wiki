# 后端模块分析: models

> 路径: `backend/src/module/models/` (9 文件，共 ~600 行)  
> 定位: 数据模型层 — SQLModel 表定义 + Pydantic 请求/响应模型 + 非表数据类  
> 依赖: **无**（仅标准库 + pydantic + sqlmodel）

---

## 文件结构

```
models/
├── __init__.py     # 导出所有模型
├── bangumi.py      # Bangumi 表 + BangumiUpdate + Episode/Notification/SeasonInfo
├── rss.py          # RSSItem 表 + RSSUpdate
├── torrent.py      # Torrent 表 + TorrentUpdate + EpisodeFile/SubtitleFile
├── user.py         # User 表 + UserLogin/UserUpdate + Token/TokenData
├── passkey.py      # Passkey 表 + CRUD 请求/响应模型
├── config.py       # Config 嵌套配置模型（9 个子节）
├── api.py          # 通用 API 请求体
└── response.py     # 统一响应格式
```

---

## 表模型 (SQLModel, `table=True`)

共 5 个数据库表，通过 SQLModel 映射到 SQLite。

### bangumi — 番剧订阅表

**Python 定义:** `Bangumi(SQLModel, table=True)` — 字段 27 个

| # | 字段 | 类型 | Python | 约束 | 说明 |
|---|---|---|---|---|---|
| 1 | `id` | INTEGER | `int` | PK, AUTO | 主键 |
| 2 | `official_title` | TEXT | `str` | NOT NULL, DEFAULT 'official_title' | 番剧中文名 |
| 3 | `year` | TEXT | `Optional[str]` | — | 番剧年份 |
| 4 | `title_raw` | TEXT | `str` | NOT NULL, INDEX, DEFAULT 'title_raw' | 番剧原名（匹配用） |
| 5 | `season` | INTEGER | `int` | NOT NULL, DEFAULT 1 | 番剧季度 |
| 6 | `season_raw` | TEXT | `Optional[str]` | — | 季度原始名称 |
| 7 | `group_name` | TEXT | `Optional[str]` | — | 字幕组 |
| 8 | `dpi` | TEXT | `Optional[str]` | — | 分辨率 |
| 9 | `source` | TEXT | `Optional[str]` | — | 来源 (WEB-DL/BluRay) |
| 10 | `subtitle` | TEXT | `Optional[str]` | — | 字幕语言 |
| 11 | `eps_collect` | INTEGER | `bool` | NOT NULL, DEFAULT 0 | 是否已收齐全集 |
| 12 | `episode_offset` | INTEGER | `int` | NOT NULL, DEFAULT 0 | 集数偏移量 |
| 13 | `season_offset` | INTEGER | `int` | NOT NULL, DEFAULT 0 | 季度偏移量 |
| 14 | `filter` | TEXT | `str` | NOT NULL, DEFAULT '720,\\d+-\\d+' | 番剧过滤器（blocklist regex） |
| 15 | `rss_link` | TEXT | `str` | NOT NULL, DEFAULT '' | RSS 订阅链接 |
| 16 | `poster_link` | TEXT | `Optional[str]` | — | 海报链接 |
| 17 | `added` | INTEGER | `bool` | NOT NULL, DEFAULT 0 | 是否已在下载器中添加规则 |
| 18 | `rule_name` | TEXT | `Optional[str]` | — | RSS 规则名 |
| 19 | `save_path` | TEXT | `Optional[str]` | — | 保存路径 |
| 20 | `deleted` | INTEGER | `bool` | NOT NULL, DEFAULT 0, **INDEX** | 软删除标志 |
| 21 | `archived` | INTEGER | `bool` | NOT NULL, DEFAULT 0, **INDEX** | 归档标志 |
| 22 | `air_weekday` | INTEGER | `Optional[int]` | — | 放送星期 (0=周一~6=周日) |
| 23 | `weekday_locked` | INTEGER | `bool` | NOT NULL, DEFAULT 0 | 锁定星期（禁止自动覆盖） |
| 24 | `needs_review` | INTEGER | `bool` | NOT NULL, DEFAULT 0 | 需要人工审核 |
| 25 | `needs_review_reason` | TEXT | `Optional[str]` | — | 审核原因 |
| 26 | `suggested_season_offset` | INTEGER | `Optional[int]` | — | 建议季度偏移 |
| 27 | `suggested_episode_offset` | INTEGER | `Optional[int]` | — | 建议集数偏移 |
| 28 | `title_aliases` | TEXT | `Optional[str]` | — | 标题别名 (JSON 数组) |

**对应的 SQL:**

```sql
CREATE TABLE bangumi (
    id                      INTEGER       NOT NULL PRIMARY KEY AUTOINCREMENT,
    official_title          TEXT          NOT NULL DEFAULT 'official_title',
    year                    TEXT,
    title_raw               TEXT          NOT NULL DEFAULT 'title_raw',
    season                  INTEGER       NOT NULL DEFAULT 1,
    season_raw              TEXT,
    group_name              TEXT,
    dpi                     TEXT,
    source                  TEXT,
    subtitle                TEXT,
    eps_collect             INTEGER       NOT NULL DEFAULT 0,
    episode_offset          INTEGER       NOT NULL DEFAULT 0,
    season_offset           INTEGER       NOT NULL DEFAULT 0,
    filter                  TEXT          NOT NULL DEFAULT '720,\\d+-\\d+',
    rss_link                TEXT          NOT NULL DEFAULT '',
    poster_link             TEXT,
    added                   INTEGER       NOT NULL DEFAULT 0,
    rule_name               TEXT,
    save_path               TEXT,
    deleted                 INTEGER       NOT NULL DEFAULT 0,
    archived                INTEGER       NOT NULL DEFAULT 0,
    air_weekday             INTEGER,
    weekday_locked          INTEGER       NOT NULL DEFAULT 0,
    needs_review            INTEGER       NOT NULL DEFAULT 0,
    needs_review_reason     TEXT,
    suggested_season_offset INTEGER,
    suggested_episode_offset INTEGER,
    title_aliases           TEXT
);

CREATE INDEX ix_bangumi_title_raw ON bangumi (title_raw);
CREATE INDEX ix_bangumi_deleted ON bangumi (deleted);
CREATE INDEX ix_bangumi_archived ON bangumi (archived);
```

---

### rssitem — RSS 订阅源表

**Python 定义:** `RSSItem(SQLModel, table=True)` — 字段 8 个

| # | 字段 | 类型 | Python | 约束 | 说明 |
|---|---|---|---|---|---|
| 1 | `id` | INTEGER | `int` | PK, AUTO | 主键 |
| 2 | `name` | TEXT | `Optional[str]` | — | 订阅源名称 |
| 3 | `url` | TEXT | `str` | NOT NULL, INDEX, DEFAULT 'https://mikanani.me' | RSS 链接 |
| 4 | `aggregate` | INTEGER | `bool` | NOT NULL, DEFAULT 0 | 是否聚合模式 |
| 5 | `parser` | TEXT | `str` | NOT NULL, DEFAULT 'mikan' | 解析器类型 |
| 6 | `enabled` | INTEGER | `bool` | NOT NULL, DEFAULT 1 | 是否启用 |
| 7 | `connection_status` | TEXT | `Optional[str]` | — | 连接状态 |
| 8 | `last_checked_at` | TEXT | `Optional[str]` | — | 上次检查时间 |
| 9 | `last_error` | TEXT | `Optional[str]` | — | 上次错误信息 |

**对应的 SQL:**

```sql
CREATE TABLE rssitem (
    id                INTEGER  NOT NULL PRIMARY KEY AUTOINCREMENT,
    name              TEXT,
    url               TEXT     NOT NULL DEFAULT 'https://mikanani.me',
    aggregate         INTEGER  NOT NULL DEFAULT 0,
    parser            TEXT     NOT NULL DEFAULT 'mikan',
    enabled           INTEGER  NOT NULL DEFAULT 1,
    connection_status TEXT,
    last_checked_at   TEXT,
    last_error        TEXT
);

CREATE INDEX ix_rssitem_url ON rssitem (url);
```

---

### torrent — 种子记录表

**Python 定义:** `Torrent(SQLModel, table=True)` — 字段 8 个

| # | 字段 | 类型 | Python | 约束 | 说明 |
|---|---|---|---|---|---|
| 1 | `id` | INTEGER | `int` | PK, AUTO | 主键 |
| 2 | `bangumi_id` | INTEGER | `Optional[int]` | FK → bangumi.id | 关联番剧 |
| 3 | `rss_id` | INTEGER | `Optional[int]` | FK → rssitem.id, **INDEX** | 关联 RSS 源 |
| 4 | `name` | TEXT | `str` | NOT NULL, DEFAULT '' | 种子显示名 |
| 5 | `url` | TEXT | `str` | NOT NULL, **INDEX**, DEFAULT 'https://example.com/torrent' | 种子链接 / magnet |
| 6 | `homepage` | TEXT | `Optional[str]` | — | 番剧主页 |
| 7 | `downloaded` | INTEGER | `bool` | NOT NULL, DEFAULT 0 | 是否已下载 |
| 8 | `qb_hash` | TEXT | `Optional[str]` | **INDEX** | qBittorrent info hash |

**对应的 SQL:**

```sql
CREATE TABLE torrent (
    id          INTEGER  NOT NULL PRIMARY KEY AUTOINCREMENT,
    bangumi_id  INTEGER  REFERENCES bangumi(id),
    rss_id      INTEGER  REFERENCES rssitem(id),
    name        TEXT     NOT NULL DEFAULT '',
    url         TEXT     NOT NULL DEFAULT 'https://example.com/torrent',
    homepage    TEXT,
    downloaded  INTEGER  NOT NULL DEFAULT 0,
    qb_hash     TEXT
);

CREATE INDEX ix_torrent_url ON torrent (url);
CREATE INDEX ix_torrent_rss_id ON torrent (rss_id);
CREATE INDEX ix_torrent_qb_hash ON torrent (qb_hash);
```

---

### user — 用户表

**Python 定义:** `User(SQLModel, table=True)` — 字段 3 个

| # | 字段 | 类型 | Python | 约束 | 说明 |
|---|---|---|---|---|---|
| 1 | `id` | INTEGER | `int` | PK, AUTO | 主键 |
| 2 | `username` | TEXT | `str` | NOT NULL, DEFAULT 'admin', min_length=4, max_length=20, regex `^[a-zA-Z0-9_]+$` | 用户名 |
| 3 | `password` | TEXT | `str` | NOT NULL, DEFAULT '', min_length=8 | bcrypt 哈希密码 |

**对应的 SQL:**

```sql
CREATE TABLE user (
    id       INTEGER NOT NULL PRIMARY KEY AUTOINCREMENT,
    username TEXT    NOT NULL DEFAULT 'admin',
    password TEXT    NOT NULL DEFAULT ''
);
```

> SQLite 不原生支持 CHECK 约束中的正则，`min_length`/`max_length`/`regex` 由 Pydantic 在应用层验证。

---

### passkey — WebAuthn 通行密钥表

**Python 定义:** `Passkey(SQLModel, table=True)`, `__tablename__ = "passkey"` — 字段 13 个

| # | 字段 | 类型 | Python | 约束 | 说明 |
|---|---|---|---|---|---|
| 1 | `id` | INTEGER | `int` | PK, AUTO | 主键 |
| 2 | `user_id` | INTEGER | `int` | FK → user.id, **INDEX** | 所属用户 |
| 3 | `name` | TEXT | `str` | NOT NULL, min_length=1, max_length=64 | 设备名 (如 "iPhone 15") |
| 4 | `credential_id` | TEXT | `str` | NOT NULL, **UNIQUE, INDEX** | WebAuthn 凭据 ID (Base64URL) |
| 5 | `public_key` | TEXT | `str` | NOT NULL | CBOR 编码公钥 (Base64) |
| 6 | `sign_count` | INTEGER | `int` | NOT NULL, DEFAULT 0 | 签名计数器（防克隆） |
| 7 | `aaguid` | TEXT | `Optional[str]` | — | 认证器 AAGUID |
| 8 | `transports` | TEXT | `Optional[str]` | — | 传输方式 JSON 数组 |
| 9 | `created_at` | TIMESTAMP | `datetime` | NOT NULL, DEFAULT `now()` | 创建时间 |
| 10 | `last_used_at` | TIMESTAMP | `Optional[datetime]` | — | 最后使用时间 |
| 11 | `backup_eligible` | INTEGER | `bool` | NOT NULL, DEFAULT 0 | 是否支持多设备备份 |
| 12 | `backup_state` | INTEGER | `bool` | NOT NULL, DEFAULT 0 | 备份状态 |

**对应的 SQL:**

```sql
CREATE TABLE passkey (
    id               INTEGER   NOT NULL PRIMARY KEY AUTOINCREMENT,
    user_id          INTEGER   NOT NULL REFERENCES user(id),
    name             TEXT      NOT NULL,
    credential_id    TEXT      NOT NULL,
    public_key       TEXT      NOT NULL,
    sign_count       INTEGER   NOT NULL DEFAULT 0,
    aaguid           TEXT,
    transports       TEXT,
    created_at       TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    last_used_at     TIMESTAMP,
    backup_eligible  INTEGER   NOT NULL DEFAULT 0,
    backup_state     INTEGER   NOT NULL DEFAULT 0
);

CREATE UNIQUE INDEX ix_passkey_credential_id ON passkey (credential_id);
CREATE INDEX ix_passkey_user_id ON passkey (user_id);
```

---

## 外键关系总览

```
passkey.user_id ──→ user.id
torrent.bangumi_id ──→ bangumi.id
torrent.rss_id ──→ rssitem.id
```

---

## 非表模型

### bangumi.py — 数据类与 Pydantic 模型

#### Episode (dataclass, slots=True)

| 字段 | 类型 | 说明 |
|---|---|---|
| `title_en` | `Optional[str]` | 英文标题 |
| `title_zh` | `Optional[str]` | 中文标题 |
| `title_jp` | `Optional[str]` | 日文标题 |
| `season` | `int` | 季数 |
| `season_raw` | `str` | 原始季名称 |
| `episode` | `int` | 集号 |
| `sub` | `str` | 字幕语言 |
| `group` | `str` | 字幕组 |
| `resolution` | `str` | 分辨率 |
| `source` | `str` | 来源 |

`raw_parser` 和 `OpenAIParser` 的输出格式。

#### SeasonInfo (dataclass, slots=True)

| 字段 | 类型 | 说明 |
|---|---|---|
| `official_title` | `str` | 官方标题 |
| `title_raw` | `str` | 原始标题 |
| `season` | `int` | 季数 |
| `season_raw` | `str` | 原始季名称 |
| `group` | `str` | 字幕组 |
| `filter` | `list \| None` | 过滤器 |
| `episode_offset` | `int \| None` | 集数偏移 |
| `season_offset` | `int \| None` | 季度偏移 |
| `dpi` | `str` | 分辨率 |
| `source` | `str` | 来源 |
| `subtitle` | `str` | 字幕 |
| `added` | `bool` | 是否已添加 |
| `eps_collect` | `bool` | 是否已收齐 |

#### Notification (BaseModel)

| 字段 | 类型 | 说明 |
|---|---|---|
| `official_title` | `str` | 番剧名 |
| `season` | `int` | 季度 |
| `episode` | `int` | 集数 |
| `poster_path` | `Optional[str]` | 海报路径 |

重命名完成后传递给通知系统的负载。

#### BangumiUpdate (SQLModel, 非表)

与 `Bangumi` 字段相同但全部可选（不含 `id`），用于 `PATCH /bangumi/update/{id}` 局部更新。

### torrent.py — 文件元数据

#### EpisodeFile (BaseModel)

| 字段 | 类型 | 验证 | 说明 |
|---|---|---|---|
| `media_path` | `str` | — | 文件路径 |
| `group` | `str \| None` | — | 字幕组 |
| `title` | `str` | — | 标题 |
| `season` | `int` | — | 季数 |
| `episode` | `int \| float` | — | 集数 |
| `suffix` | `str` | regex `\.(mkv\|mp4\|MKV\|MP4)$` | 文件后缀 |

#### SubtitleFile (BaseModel)

| 字段 | 类型 | 验证 | 说明 |
|---|---|---|---|
| `media_path` | `str` | — | 文件路径 |
| `group` | `str \| None` | — | 字幕组 |
| `title` | `str` | — | 标题 |
| `season` | `int` | — | 季数 |
| `episode` | `int \| float` | — | 集数 |
| `language` | `str` | regex `(zh\|zh-tw)` | 字幕语言 |
| `suffix` | `str` | regex `\.(ass\|srt\|ASS\|SRT)$` | 文件后缀 |

#### TorrentUpdate (SQLModel, 非表)

仅 `downloaded: bool` 字段，用于标记种子已下载。

### user.py — 认证模型

| 模型 | 字段 | 用途 |
|---|---|---|
| `UserLogin` | `username: str`, `password: str(min_length=8)` | 登录请求体 |
| `UserUpdate` | `username?`, `password?`（含校验） | 更新账户请求体 |
| `Token` | `token: str`, `token_type: str` | JWT 响应 |
| `TokenData` | `username: str \| None` | JWT payload |

### passkey.py — WebAuthn 模型

| 模型 | 字段 | 用途 |
|---|---|---|
| `PasskeyCreate` | `name`, `attestation_response: dict` | 注册请求 |
| `PasskeyList` | `id`, `name`, `created_at`, `last_used_at`, `backup_eligible`, `aaguid` | 前端列表（无敏感数据） |
| `PasskeyDelete` | `passkey_id: int` | 删除请求 |
| `PasskeyAuthStart` | `username?` | 认证开始（可发现凭据可选） |
| `PasskeyAuthFinish` | `username?`, `credential: dict` | 认证完成 |

### api.py — 通用 API 请求体

| 模型 | 字段 | 用途 |
|---|---|---|
| `RssLink` | `rss_link: str` | RSS 分析/收集/订阅请求 |
| `AddRule` | `title: str`, `season: int` | 添加规则 |
| `ChangeConfig` | `config: dict` | 配置更新 |
| `ChangeRule` | `rule: dict` | 规则更新 |

### response.py — 统一响应

| 模型 | 字段 | 用途 |
|---|---|---|
| `ResponseModel` | `status`, `status_code`, `msg_en`, `msg_zh`, `data?` | 完整响应（含 HTTP 状态码和数据） |
| `APIResponse` | `status`, `msg_en`, `msg_zh` | 简单响应（仅状态和消息） |

---

## Config 嵌套模型结构

```
Config
├── Program              (rss_time, rename_time, webui_port)
├── Downloader           (type, host_, username_, password_, path, ssl)
│   └── 凭据通过 property 展开 ${VAR} 环境变量
├── RSSParser            (enable, filter[], language)
├── BangumiManage        (enable, eps_complete, rename_method, group_tag, remove_bad_torrent)
├── Log                  (debug_enable)
├── Proxy                (enable, type, host, port, username_, password_)
│   └── 凭据同样支持环境变量展开
├── Notification         (enable, providers[], 含旧版兼容迁移)
│   └── NotificationProvider
│       ├── type, enabled
│       ├── token_, chat_id_           (通用凭据)
│       ├── webhook_url_              (discord/wecom)
│       ├── server_url_               (gotify/bark)
│       ├── device_key_ / user_key_ / api_token_  (bark/pushover)
│       ├── template                  (webhook 自定义模板)
│       └── url_                      (通用 webhook)
├── ExperimentalOpenAI   (enable, api_key, api_base, api_type, model, ...)
└── Security             (login_whitelist[], login_tokens[], mcp_whitelist[], mcp_tokens[])
```

**关键设计:**
- 凭据字段尾加 `_` 存储原始值，通过 property 调用 `expandvars()` 展开 `${VAR}`，支持 Docker 容器环境变量注入
- `Notification` 含 `@model_validator` 自动将旧版单提供者配置迁移到新版多提供者格式
- `Security` 的 whitelist 为空列表语义不同: login=允许所有，mcp=拒绝所有
