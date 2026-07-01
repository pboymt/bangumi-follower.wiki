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

### user.py — 认证模型体系

`user.py` 定义了 5 个模型，覆盖从数据库存储到 JWT 令牌的完整认证链路。

#### User (SQLModel, table=True)

```python
class User(SQLModel, table=True):
    id: int = Field(default=None, primary_key=True)
    username: str = Field("admin", min_length=4, max_length=20, regex=r"^[a-zA-Z0-9_]+$")
    password: str = Field("", min_length=8)
```

| 特性 | 说明 |
|---|---|
| 默认账户 | `admin` / `adminadmin`（首次启动时由 `add_default_user()` 创建） |
| 用户名约束 | 4-20 字符，仅允许字母数字下划线 |
| 密码约束 | 最少 8 字符，存储为 bcrypt 哈希（由 `security/jwt.py` 中的 `get_password_hash()` 处理） |
| 验证层级 | SQLite 不原生支持 regex/min_length，Pydantic 在应用层校验 |

#### UserLogin (SQLModel)

```python
class UserLogin(SQLModel):
    username: str
    password: str = Field(..., min_length=8)
```

**使用链路:** `POST /api/v1/auth/login` → `api/auth.py` 接收此模型 → 调用 `database/user.py: auth_user()` → 验证 bcrypt 哈希 → 发放 JWT。

`password` 字段使用 `Field(...)` 表示必填（无默认值），`min_length=8` 确保空字符串被拒绝。

#### UserUpdate (SQLModel)

```python
class UserUpdate(SQLModel):
    username: Optional[str] = Field(None, min_length=4, max_length=20, regex=r"^[a-zA-Z0-9_]+$")
    password: Optional[str] = Field(None, min_length=8)
```

两个字段均为 `Optional`，支持仅更新用户名或仅更新密码的局部更新。

**使用链路:** `POST /api/v1/auth/update` → `api/auth.py` → `database/user.py: update_user()` → 若提供了新密码则 bcrypt 加密 → 持久化。

#### Token (BaseModel)

```python
class Token(BaseModel):
    token: str
    token_type: str
```

登录成功后的 JWT 响应体。`token` 为 JWT 字符串，`token_type` 固定为 `"bearer"`。

在 `api/auth.py` 的 `/login` 端点中构造:

```python
return {
    "token": create_access_token(data={"sub": user.username}),
    "token_type": "bearer",
}
```

#### TokenData (BaseModel)

```python
class TokenData(BaseModel):
    username: str | None = None
```

JWT 的 `sub` 声明解码后的结构体，在 `security/jwt.py: decode_token()` 中用于承载解析出的用户名。

---

### passkey.py — WebAuthn 通行密钥模型

实现 WebAuthn/FIDO2 无密码认证，支持可发现凭据（discoverable credentials / passkeys）。

#### Passkey (SQLModel, table=True) — 数据库表

```python
__tablename__ = "passkey"
```

| 字段分组 | 字段 | WebAuthn 规范对应 | 说明 |
|---|---|---|---|
| **关联** | `id` | — | PK |
| | `user_id` | — | FK → user.id, INDEX |
| **标识** | `name` | — | 用户自定义设备名 ("iPhone 15 Pro") |
| **核心凭据** | `credential_id` | `credential.rawId` → Base64URL | UNIQUE + INDEX，用于查找对应凭据 |
| | `public_key` | `credential.response.publicKey` (CBOR) | Base64 编码的 COSE_Key |
| | `sign_count` | `credential.response.signCount` | **防克隆攻击**: 每次认证时递增，服务端比对 |
| **认证器信息** | `aaguid` | `credential.response.getAuthenticatorData().aaguid` | 标识认证器型号（如 Apple 的 "Apple Passkey Manager"） |
| | `transports` | `credential.response.transports` | JSON 数组: `["usb", "nfc", "ble", "internal"]` |
| **审计** | `created_at` | — | `datetime.now(timezone.utc)` |
| | `last_used_at` | — | 每次认证后更新 |
| **备份状态** | `backup_eligible` | `credential.response.flags.BE` | 是否为多设备凭据（如 iCloud Keychain） |
| | `backup_state` | `credential.response.flags.BS` | 当前备份是否已创建 |

**WebAuthn 注册流程中的数据流:**

```
浏览器: navigator.credentials.create({publicKey: ...})
  → 返回 PublicKeyCredential
    → credential.rawId              → Passkey.credential_id (Base64URL 编码)
    → credential.response.publicKey → Passkey.public_key (CBOR → Base64)
    → credential.response.attestation → 由 webauthn 库验证
```

#### PasskeyCreate (BaseModel)

```python
class PasskeyCreate(BaseModel):
    name: str = Field(min_length=1, max_length=64)
    attestation_response: dict
```

`POST /api/v1/passkey/register/verify` 的请求体。`attestation_response` 是浏览器 `navigator.credentials.create()` 返回的完整响应字典，由 `webauthn` 库在服务端验证。

#### PasskeyList (BaseModel)

```python
class PasskeyList(BaseModel):
    id: int
    name: str
    created_at: datetime
    last_used_at: Optional[datetime]
    backup_eligible: bool
    aaguid: Optional[str]
```

返回给前端的凭据列表，**不含敏感数据**（`credential_id`、`public_key`、`sign_count`）。由 `database/passkey.py: to_list_model()` 从表模型转换。

#### PasskeyDelete (BaseModel)

```python
class PasskeyDelete(BaseModel):
    passkey_id: int
```

`POST /api/v1/passkey/delete` 请求体。

#### PasskeyAuthStart (BaseModel)

```python
class PasskeyAuthStart(BaseModel):
    username: Optional[str] = None  # Optional for discoverable credentials
```

`POST /api/v1/passkey/auth/options` 请求体。`username` 可选:
- **有 username**: 服务端生成 `allowCredentials` 列表，限制特定凭据
- **无 username**: 可发现凭据模式，由浏览器/设备自动选择

#### PasskeyAuthFinish (BaseModel)

```python
class PasskeyAuthFinish(BaseModel):
    username: Optional[str] = None
    credential: dict
```

`POST /api/v1/passkey/auth/verify` 请求体。`credential` 是浏览器 `navigator.credentials.get()` 返回的完整响应，由 `PasskeyAuthStrategy` 验证签名并更新 `sign_count`。

---

### api.py — API 请求体定义

```python
class RssLink(BaseModel):
    rss_link: str

class AddRule(BaseModel):
    title: str
    season: int

class ChangeConfig(BaseModel):
    config: dict

class ChangeRule(BaseModel):
    rule: dict
```

> ⚠️ 这 4 个模型虽然在 `models/api.py` 中定义，但在 v3.2.4 的代码库中**未被任何模块导入或使用**。对应的 API 端点直接在路由函数中使用原始参数而非这些模型。可视为**遗留定义**或为后续重构预留。

---

### response.py — 统一响应格式

后端所有 API 响应统一使用这两个模型，确保中英双语消息的一致格式。

#### ResponseModel — 完整响应

```python
class ResponseModel(BaseModel):
    status: bool
    status_code: int
    msg_en: str
    msg_zh: str
    data: dict | None = None
```

| 字段 | 类型 | 示例 | 说明 |
|---|---|---|---|
| `status` | `bool` | `true` | 操作是否成功 |
| `status_code` | `int` | `200` | HTTP 状态码（调用方可通过 `api/response.py: u_response()` 转为实际状态码） |
| `msg_en` | `str` | `"Success"` | 英文消息 |
| `msg_zh` | `str` | `"成功"` | 中文消息 |
| `data` | `dict \| None` | `{"version": "3.2.4"}` | 可选负载数据 |

**使用方式:**

```python
# 在业务代码中构造 ResponseModel
return ResponseModel(
    status=True,
    status_code=200,
    msg_en="Bangumi deleted.",
    msg_zh="番剧已删除。",
    data={"bangumi_id": _id},
)

# 在 API 路由中将 ResponseModel 转为 JSONResponse
from module.api.response import u_response
return u_response(result)  # 根据 status_code 设置 HTTP 状态码
```

`u_response()` 在 `api/response.py` 中实现:

```python
def u_response(response_model: ResponseModel) -> JSONResponse:
    return JSONResponse(
        status_code=response_model.status_code,
        content={
            "status": response_model.status,
            "msg_en": response_model.msg_en,
            "msg_zh": response_model.msg_zh,
            "data": response_model.data,
        },
    )
```

**使用统计:** `ResponseModel` 在 `module/manager/torrent.py` 中被大量使用（约 30+ 处），每个方法返回双语状态消息。`api/` 层的路由通过 `u_response()` 包装后返回给客户端。

#### APIResponse — 简化响应

```python
class APIResponse(BaseModel):
    status: bool
    msg_en: str
    msg_zh: str
```

不含 `status_code` 和 `data`，用于不需要状态码和负载的简单操作响应。

**使用方式:** 作为 FastAPI 的 `response_model` 装饰器参数，用于 OpenAPI 文档生成:

```python
@router.get("/refresh/poster/all", response_model=APIResponse)
async def refresh_all_posters():
    ...
    return {"status": True, "msg_en": "Posters refreshed.", "msg_zh": "海报已刷新。"}
```

**使用统计:** 仅 `api/bangumi.py` 中约 9 个端点使用 `response_model=APIResponse`。

---

## Config 嵌套模型结构

路径: `models/config.py` (266 行)

9 个 Pydantic 子模型通过 `Config` 根模型聚合，构成应用的完整配置结构。配置文件为 `config/config.json`（生产）或 `config/config_dev.json`（开发）。

### 层次总览

```
Config
├── Program              (调度时间 + WebUI 端口)
├── Downloader           (下载客户端连接)
├── RSSParser            (RSS 解析过滤)
├── BangumiManage        (文件整理与重命名)
├── Log                  (日志级别)
├── Proxy                (HTTP/SOCKS 代理)
├── Notification         (通知推送，含旧版迁移)
│   └── NotificationProvider[]  (多提供者列表)
├── ExperimentalOpenAI   (AI 标题解析)
└── Security             (访问控制白名单)
```

### 各子模型详情

#### Program — 调度与端口

| 字段 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `rss_time` | `int` | `900` | RSS 轮询间隔（秒） |
| `rename_time` | `int` | `60` | 重命名循环间隔（秒） |
| `webui_port` | `int` | `7892` | Web 管理界面端口 |

#### Downloader — 下载客户端

| 字段 | 类型 | 默认值 | 别名 | 说明 |
|---|---|---|---|---|
| `type` | `str` | `"qbittorrent"` | — | 下载器类型 |
| `host_` | `str` | `"172.17.0.1:8080"` | `"host"` | 下载器地址（Docker 默认网桥 IP） |
| `username_` | `str` | `"admin"` | `"username"` | 登录用户名 |
| `password_` | `str` | `"adminadmin"` | `"password"` | 登录密码 |
| `path` | `str` | `"/downloads/Bangumi"` | — | 下载保存路径 |
| `ssl` | `bool` | `false` | — | 是否启用 HTTPS |

**环境变量展开:**
```python
@property
def host(self) -> str:
    return _expand(self.host_)   #  "$HOST" → os.environ["HOST"]
```

尾随下划线字段存储原始值（可能含 `${VAR}`），property 同名（不含 `_`）通过 `os.path.expandvars()` 展开。序列化时 `by_alias=True` 输出无下划线名称。

#### RSSParser — RSS 解析

| 字段 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `enable` | `bool` | `true` | 启用 RSS 解析 |
| `filter` | `list[str]` | `["720", "\\d+-\\d+"]` | 过滤器关键词（blocklist regex） |
| `language` | `str` | `"zh"` | 首选标题语言 |

#### BangumiManage — 文件整理

| 字段 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `enable` | `bool` | `true` | 启用番剧管理（重命名+整理） |
| `eps_complete` | `bool` | `false` | 补全缺失剧集 |
| `rename_method` | `str` | `"pn"` | 重命名方法（pn/advance/normal） |
| `group_tag` | `bool` | `false` | 文件名中是否包含字幕组标签 |
| `remove_bad_torrent` | `bool` | `false` | 下载完成后是否删除种子文件 |

#### Log — 日志

| 字段 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `debug_enable` | `bool` | `false` | 启用调试日志 |

#### Proxy — 代理

| 字段 | 类型 | 默认值 | 别名 | 说明 |
|---|---|---|---|---|
| `enable` | `bool` | `false` | — | 启用代理 |
| `type` | `str` | `"http"` | — | 代理类型 (http/socks5) |
| `host` | `str` | `""` | — | 代理主机 |
| `port` | `int` | `0` | — | 代理端口 |
| `username_` | `str` | `""` | `"username"` | 代理用户名 |
| `password_` | `str` | `""` | `"password"` | 代理密码 |

同样支持 `_expand()` 环境变量展开。

#### Notification — 通知配置

**自动旧版迁移:**
```python
@model_validator(mode="after")
def migrate_legacy_config(self) -> "Notification":
    if self.type and not self.providers:
        legacy_provider = NotificationProvider(
            type=self.type, enabled=True,
            token=self.token_ or "", chat_id=self.chat_id_ or "",
        )
        self.providers = [legacy_provider]
    return self
```

当旧配置 `type` 存在但新格式 `providers` 为空时，自动包裹为 `NotificationProvider` 列表。

| 字段 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `enable` | `bool` | `false` | 启用通知推送 |
| `providers` | `list[NotificationProvider]` | `[]` | 通知提供者列表 |
| `type` | `Optional[str]` | `None` | **[已弃用]** 旧版单提供者类型 |
| `token_` | `Optional[str]` | `None` | **[已弃用]** 旧版 token |
| `chat_id_` | `Optional[str]` | `None` | **[已弃用]** 旧版 chat_id |

##### NotificationProvider — 通知提供者

| 字段 | 类型 | 默认值 | 别名 | 说明 | 适用渠道 |
|---|---|---|---|---|---|
| `type` | `str` | **必填** | — | 提供者类型 | 全部 |
| `enabled` | `bool` | `true` | — | 启用状态 | 全部 |
| `token_` | `Optional[str]` | `None` | `"token"` | 认证令牌 | telegram, discord |
| `chat_id_` | `Optional[str]` | `None` | `"chat_id"` | 聊天/频道 ID | telegram |
| `webhook_url_` | `Optional[str]` | `None` | `"webhook_url"` | Webhook URL | discord, wecom |
| `server_url_` | `Optional[str]` | `None` | `"server_url"` | 服务器 URL | gotify, bark |
| `device_key_` | `Optional[str]` | `None` | `"device_key"` | 设备密钥 | bark |
| `user_key_` | `Optional[str]` | `None` | `"user_key"` | 用户密钥 | pushover |
| `api_token_` | `Optional[str]` | `None` | `"api_token"` | API 令牌 | pushover |
| `template` | `Optional[str]` | `None` | — | 自定义消息模板 | webhook |
| `url_` | `Optional[str]` | `None` | `"url"` | 通用 URL | webhook |

所有以 `_` 结尾的字段均通过 property 支持 `${VAR}` 环境变量展开。

#### ExperimentalOpenAI — AI 解析

| 字段 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `enable` | `bool` | `false` | 启用 OpenAI 标题解析 |
| `api_key` | `str` | `""` | API 密钥 |
| `api_base` | `str` | `"https://api.openai.com/v1"` | API 端点 |
| `api_type` | `Literal["azure", "openai"]` | `"openai"` | API 类型 |
| `api_version` | `str` | `"2023-05-15"` | API 版本（仅 Azure） |
| `model` | `str` | `"gpt-3.5-turbo"` | 模型名（OpenAI 模式） |
| `deployment_id` | `str` | `""` | 部署 ID（Azure 模式） |

**`api_base` 字段校验器:**
```python
@field_validator("api_base")
@classmethod
def validate_api_base(cls, value: str) -> str:
    if value == "https://api.openai.com/":
        return "https://api.openai.com/v1"  # 自动修正尾部斜杠路径
    return value
```

#### Security — 访问控制

| 字段 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `login_whitelist` | `list[str]` | `[]` | 登录 IP/CIDR 白名单，**空 = 允许所有** |
| `login_tokens` | `list[str]` | `[]` | 绕过登录认证的 Bearer Token |
| `mcp_whitelist` | `list[str]` | `[]` | MCP IP/CIDR 白名单，**空 = 拒绝所有 IP** |
| `mcp_tokens` | `list[str]` | `[]` | MCP Bearer Token 认证 |

**关键语义差异:** `login_whitelist` 为空时允许所有 IP 登录；`mcp_whitelist` 为空时拒绝所有 IP 访问（但 `mcp_tokens` 仍可工作）。

### 根模型 Config

```python
class Config(BaseModel):
    program: Program = Program()
    downloader: Downloader = Downloader()
    rss_parser: RSSParser = RSSParser()
    bangumi_manage: BangumiManage = BangumiManage()
    log: Log = Log()
    proxy: Proxy = Proxy()
    notification: Notification = Notification()
    experimental_openai: ExperimentalOpenAI = ExperimentalOpenAI()
    security: Security = Security()
```

**序列化行为覆写:**
```python
def model_dump(self, *args, by_alias=True, **kwargs):
    return super().model_dump(*args, by_alias=by_alias, **kwargs)

def dict(self, *args, by_alias=True, **kwargs):
    return self.model_dump(*args, by_alias=by_alias, **kwargs)
```

默认 `by_alias=True`，使带别名的字段（如 `host_` → `host`）在序列化时使用无下划线名称，对外暴露的 JSON 配置不包含尾随下划线。

### `_expand()` 环境变量展开机制

```python
from os.path import expandvars

def _expand(value: str | None) -> str:
    return expandvars(value) if value else ""
```

| 存储值 | 环境变量 | 展开结果 |
|---|---|---|
| `"$HOST"` | `HOST=192.168.1.100:8080` | `"192.168.1.100:8080"` |
| `"${USER}_${PASS}"` | `USER=admin`, `PASS=secret` | `"admin_secret"` |
| `"adminadmin"` | —（无变量语法） | `"adminadmin"` |
| `None` | — | `""` |

**设计意图:** 支持 Docker 容器通过环境变量注入凭据，避免敏感信息硬编码在 `config.json` 中。`conf/config.py` 中的 `ENV_TO_ATTR` 映射和 `Settings` 类的 `__init__` 进一步将 `AB_*` 前缀的环境变量注入到配置模型中。

### 配置加载链路

```
config.json/环境变量
  → conf/const.py: DEFAULT_SETTINGS（出厂默认值）
  → conf/config.py: Settings.__init__()
    → 读取 JSON 文件
    → 调用 _migrate_old_config()（处理旧版字段重命名）
    → 环境变量覆盖（ENV_TO_ATTR 映射）
    → 保存回 config.json
  → models/config.py: Config（Pydantic 校验与默认值填充）
```
