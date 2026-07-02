# `security` — 认证与安全模块

`security` 是后端的安全基础设施，提供 JWT 令牌管理、密码哈希、IP 白名单、WebAuthn 通行密钥（Passkey）认证三层安全机制。空 `__init__.py` 不导出任何内容，各子文件由 api 模块直接引用。

---

## 模块文件总览

| 文件 | 职责 |
|---|---|
| `__init__.py` | 空文件，不导出任何内容 |
| `jwt.py` | JWT 令牌创建/验证 + bcrypt 密码哈希 + 密钥自动生成 |
| `api.py` | FastAPI 依赖注入：`get_current_user`、`check_login_ip` + 活跃用户会话管理 |
| `auth_strategy.py` | 认证策略模式：`PasskeyAuthStrategy` 统一密码/Passkey 认证接口 |
| `webauthn.py` | WebAuthn 核心业务逻辑：注册/认证选项生成 + 响应验证（369 行） |

---

## 逐文件代码分析

### `jwt.py` — JWT + 密码哈希

#### 密钥管理（第 8-20 行）

```python
_SECRET_PATH = Path("config/.jwt_secret")

def _load_or_create_secret() -> str:
    if _SECRET_PATH.exists():
        return _SECRET_PATH.read_text().strip()
    secret = secrets.token_hex(32)          # 64 字符 hex
    _SECRET_PATH.parent.mkdir(parents=True, exist_ok=True)
    _SECRET_PATH.write_text(secret)
    return secret

app_pwd_key = _load_or_create_secret()
```

首次运行时生成 256 位随机密钥并持久化到 `config/.jwt_secret`，后续启动读取同一密钥确保持续性。

#### JWT 令牌（第 28-58 行）

```python
def create_access_token(data: dict, expires_delta: timedelta | None = None):
    to_encode = data.copy()
    expire = datetime.now(timezone.utc) + (expires_delta or timedelta(minutes=1440))
    to_encode.update({"exp": expire})
    return jwt.encode(to_encode, app_pwd_key, algorithm="HS256")

def decode_token(token: str):
    try:
        return jwt.decode(token, app_pwd_key, algorithms=["HS256"])
    except JWTError:
        return None

def verify_token(token: str):
    token_data = decode_token(token)
    if token_data is None:
        return None
    expires = token_data.get("exp")
    if datetime.now(timezone.utc) >= datetime.fromtimestamp(expires, tz=timezone.utc):
        raise JWTError("Token expired")
    return token_data
```

默认有效期 **1440 分钟（24 小时）**。`verify_token` 在过期时抛出 `JWTError`（而非返回 None），供上层区分"无效 token"与"token 已过期"。

#### 密码哈希（第 62-67 行）

```python
app_pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")

def verify_password(plain_password, hashed_password):
    return app_pwd_context.verify(plain_password, hashed_password)

def get_password_hash(password):
    return app_pwd_context.hash(password)
```

使用 `passlib` + `bcrypt` 算法。`deprecated="auto"` 自动处理 bcrypt 版本升级。

---

### `api.py` — FastAPI 安全依赖

#### 开发模式绕过（第 17-22 行）

```python
try:
    from module.__version__ import VERSION
except ImportError:
    VERSION = "DEV_VERSION"

DEV_AUTH_BYPASS = VERSION == "DEV_VERSION"
```

`DEV_VERSION` 模式下完全绕过认证（`get_current_user` 返回 `"dev_user"`）。

#### `check_login_ip(request)`（第 25-38 行）

```python
def check_login_ip(request: Request):
    whitelist = settings.security.login_whitelist
    if not whitelist:
        return                          # 空列表 = 允许全部
    client_host = request.client.host if request.client else None
    if not client_host or not _is_allowed(client_host, whitelist):
        raise HTTPException(status_code=403, detail="IP not in login whitelist")
```

委托给 `module.mcp.security._is_allowed()` 进行 CIDR 匹配。

#### `get_current_user(request, token)`（第 41-63 行）

三层认证优先级，短路返回：

```python
# 第 1 层: 开发模式绕过
if DEV_AUTH_BYPASS:
    return "dev_user"

# 第 2 层: Bearer Token（请求头 Authorization: Bearer xxx）
auth_header = request.headers.get("authorization", "")
if auth_header.startswith("Bearer "):
    api_token = auth_header[7:]
    if api_token and api_token in settings.security.login_tokens:
        return "api_token_user"

# 第 3 层: JWT Cookie
payload = verify_token(token)
username = payload.get("sub") if payload else None
if not username or username not in active_user:
    raise UNAUTHORIZED
return username
```

**`active_user` 字典（第 15 行）：**

```python
active_user: dict[str, datetime] = {}
```

内存字典存储已登录用户 → 最近登录时间。**登录状态不持久化，服务重启后所有 session 失效。** 登出只需从 `active_user` 中删除该用户。

#### `get_token_data(token)`（第 66-73 行）

```python
async def get_token_data(token: str = Depends(oauth2_scheme)):
    payload = verify_token(token)
    if not payload:
        raise HTTPException(status_code=401, detail="invalid token")
    return payload
```

供需要 OAuth2 Bearer token payload 的 API 使用（如 WebAuthn 流程）。

#### `update_user_info(user_data, current_user)`（第 76-83 行）

```python
def update_user_info(user_data: UserUpdate, current_user):
    with Database() as db:
        db.user.update_user(current_user, user_data)
```

更新用户密码等信息。使用 `with Database()` 上下文管理器自动管理 session。

#### `auth_user(user)`（第 86-92 行）

```python
def auth_user(user: User):
    with Database() as db:
        resp = db.user.auth_user(user)
        if resp.status:
            active_user[user.username] = datetime.now()
        return resp
```

登录成功后记录活跃用户。

---

### `auth_strategy.py` — 认证策略模式

#### `AuthStrategy` 抽象基类（第 15-32 行）

```python
class AuthStrategy(ABC):
    @abstractmethod
    async def authenticate(self, username: str | None, credential: dict) -> ResponseModel:
        pass
```

策略接口：接收用户名（可选，用于可发现凭证模式）和凭证字典，返回统一 `ResponseModel`。

#### `PasskeyAuthStrategy`（第 35-135 行）

**认证流程（5 步）：**

```python
async def authenticate(self, username, credential):
    # 1. 提取 credential_id
    raw_id = credential.get("rawId")
    credential_id_str = self.webauthn_service.base64url_encode(
        self.webauthn_service.base64url_decode(raw_id)
    )

    # 2. 查找 passkey
    async with async_session_factory() as session:
        passkey_db = PasskeyDatabase(session)
        passkey = await passkey_db.get_passkey_by_credential_id(credential_id_str)

    # 3. 获取用户
    result = await session.execute(select(User).where(User.id == passkey.user_id))
    user = result.scalar_one_or_none()

    # 4. 验证 username 一致性（如果提供）
    if username and user.username != username:
        return ResponseModel(status=401, ...)

    # 5. 验证 WebAuthn 签名
    if username:
        new_sign_count = self.webauthn_service.verify_authentication(username, credential, passkey)
    else:
        new_sign_count = self.webauthn_service.verify_discoverable_authentication(credential, passkey)
    await passkey_db.update_passkey_usage(passkey, new_sign_count)
```

支持两种模式：
- **用户名模式（username-based）**：用户先输入用户名，然后认证
- **可发现凭证模式（discoverable credentials）**：无需用户名，Passkey 本身携带用户身份

---

### `webauthn.py` — WebAuthn 服务

封装 `py_webauthn` 库，管理 challenge 生命周期并提供注册/认证接口。

#### `WebAuthnService` 初始化（第 38-52 行）

```python
class WebAuthnService:
    def __init__(self, rp_id: str, rp_name: str, origin: str):
        self.rp_id = rp_id          # 依赖方 ID，如 "localhost"
        self.rp_name = rp_name      # 依赖方名称，如 "AutoBangumi"
        self.origin = origin        # 前端 origin，如 "http://localhost:5173"
        self._CHALLENGE_TTL = 300   # challenge 有效期 5 分钟
        self._CHALLENGE_MAX = 100   # challenge 缓存上限
        self._challenges: dict[str, tuple[bytes, float, str]] = {}
```

#### Challenge 管理（第 54-86 行）

```python
def _store_challenge(self, logical_key: str, challenge: bytes):
    self._cleanup_expired()                                # 清除过期（TTL 300s）
    if len(self._challenges) >= self._CHALLENGE_MAX:
        oldest = min(self._challenges, key=lambda k: self._challenges[k][1])
        del self._challenges[oldest]                        # LRU 淘汰
    b64key = self.base64url_encode(challenge)
    self._challenges[b64key] = (challenge, time.time(), logical_key)

def _pop_challenge_by_key(self, logical_key: str) -> bytes | None:
    # 按 logical_key 取出并删除（用于用户名模式）
def _pop_challenge_by_value(self, challenge: bytes) -> bytes | None:
    # 按 challenge 值取出并删除（用于可发现凭证模式）
```

`logical_key` 格式：`reg_{username}` / `auth_{username}` / `auth_discoverable_{hash}`。

#### 注册流程（第 90-187 行）

```python
def generate_registration_options(self, username, user_id, existing_passkeys):
    exclude_credentials = [...]           # 已有凭证 → excludeCredentials
    options = generate_registration_options(
        rp_id=self.rp_id,
        rp_name=self.rp_name,
        user_id=str(user_id).encode(),
        user_name=username,
        exclude_credentials=exclude_credentials,
        authenticator_selection=AuthenticatorSelectionCriteria(
            resident_key=ResidentKeyRequirement.REQUIRED,   # 要求 resident key
            user_verification=UserVerificationRequirement.PREFERRED,
        ),
        supported_pub_key_algs=[COSEAlgorithmIdentifier.ECDSA_SHA_256, ...],
    )
    self._store_challenge(f"reg_{username}", options.challenge)
    return json.loads(options_to_json(options))

def verify_registration(self, username, credential, device_name):
    expected_challenge = self._pop_challenge_by_key(f"reg_{username}")
    verification = verify_registration_response(
        credential, expected_challenge, self.rp_id, self.origin
    )
    return Passkey(
        credential_id=self.base64url_encode(verification.credential_id),
        public_key=base64.b64encode(verification.credential_public_key).decode(),
        sign_count=verification.sign_count,
        aaguid=verification.aaguid,
        backup_eligible=(verification.credential_device_type == CredentialDeviceType.MULTI_DEVICE),
        backup_state=verification.credential_backed_up,
    )
```

`resident_key=REQUIRED` 确保 Passkey 支持无用户名登录。

#### 认证流程（第 191-329 行）

**生成选项：**
- `generate_authentication_options(username, passkeys)` — 用户名模式，携带 `allowCredentials`
- `generate_discoverable_authentication_options()` — 可发现模式，`allowCredentials` 为 None

**验证签名：**
- `verify_authentication(username, credential, passkey)` — 按 `auth_{username}` 查找 challenge
- `verify_discoverable_authentication(credential, passkey)` — 遍历所有 `auth_discoverable_*` challenge

#### 辅助方法（第 333-354 行）

```python
def base64url_encode(self, data: bytes) -> str:
    return base64.urlsafe_b64encode(data).decode().rstrip("=")

def base64url_decode(self, data: str) -> bytes:
    padding = 4 - len(data) % 4
    if padding != 4:
        data += "=" * padding
    return base64.urlsafe_b64decode(data)

def _parse_transports(self, transports_json):
    # 将 JSON 字符串解析为 AuthenticatorTransport 列表
```

#### 全局服务实例（第 357-369 行）

```python
_webauthn_services: dict[str, WebAuthnService] = {}

def get_webauthn_service(rp_id, rp_name, origin):
    key = f"{rp_id}:{origin}"
    if key not in _webauthn_services:
        _webauthn_services[key] = WebAuthnService(rp_id, rp_name, origin)
    return _webauthn_services[key]
```

缓存 `(rp_id, origin)` → 实例，确保 challenge 状态不丢失。

---

## 对外依赖

| 文件 | 导入 | 来源 |
|---|---|---|
| `api.py` | `settings` | conf |
| `api.py` | `Database` | database |
| `api.py` | `_is_allowed` | **mcp/security** |
| `api.py` | `User, UserUpdate` | models |
| `api.py` | `verify_token` | jwt（自身） |
| `auth_strategy.py` | `async_session_factory` | database/engine |
| `auth_strategy.py` | `PasskeyDatabase` | database/passkey |
| `auth_strategy.py` | `ResponseModel, User` | models |
| `webauthn.py` | `Passkey` | models/passkey |

全依赖：**`conf` + `database` + `mcp` + `models`**

---

## 内部依赖关系

```
security/
├── __init__.py （空）
│
├── jwt.py （无模块依赖 — 仅标准库 + jose + passlib）
│
├── api.py
│   ├── jwt.py (verify_token)
│   ├── conf (settings)
│   ├── database (Database)
│   └── mcp.security (_is_allowed)
│
├── auth_strategy.py
│   ├── database.engine (async_session_factory)
│   ├── database.passkey (PasskeyDatabase)
│   └── models (ResponseModel, User)
│
└── webauthn.py → models/passkey (Passkey)
```

---

## 消费方汇总

| 消费方 | 导入内容 |
|---|---|
| **api/auth.py** | `active_user`, `check_login_ip`, `get_current_user`, `UNAUTHORIZED`, `create_access_token`, `decode_token` |
| **api/passkey.py** | `active_user`, `get_current_user`, `PasskeyAuthStrategy`, `create_access_token`, `get_webauthn_service` |
| **api/bangumi.py, api/config.py, api/downloader.py, api/log.py, api/notification.py, api/program.py, api/rss.py, api/search.py** | `get_current_user`, `UNAUTHORIZED` |
| **api/setup.py** | `get_password_hash` |
| **database/user.py** | `get_password_hash`, `verify_password` |

---

## 设计特点

1. **三层认证**：开发绕过 → Bearer Token → JWT Cookie，按优先级短路返回。开发环境无需登录。

2. **内存活跃会话**：`active_user` 字典管理已登录用户。无持久化、无 Redis、重启即失效。简单可靠的单机方案。

3. **密钥自动生成**：`config/.jwt_secret` 首次运行自动创建 256 位随机密钥。后续复用，不依赖环境变量。

4. **Passkey 完整支持**：WebAuthn 注册/认证/可发现凭证全流程，resident key 支持无用户名登录。

5. **Challenge 生命周期管理**：5 分钟 TTL + LRU 淘汰（上限 100），`_store_challenge` / `_pop_challenge_by_key` 配套使用。

6. **策略模式**：`AuthStrategy` 抽象基类 + `PasskeyAuthStrategy` 具体实现，未来可扩展密码策略、OAuth 策略等。

## 潜在问题

- `active_user` 字典不持久化、不支持分布式部署，服务重启后所有登录状态丢失
- `DEV_AUTH_BYPASS` 基于 `VERSION == "DEV_VERSION"` 判断，`DEV_VERSION` 构建的生产镜像可能意外开启绕过
- `verify_discoverable_authentication()` 遍历所有 `auth_discoverable_*` challenge 只取第一个匹配，若同时有多个未完成的认证流程会混淆
- `base64url_decode` 的 padding 补齐逻辑在输入含 `=` 时可能出错（`4 - len%4` 可能为 0，此时不应加 padding）
- `get_current_user` 中 `active_user` 只在登录时记录，无定期清理机制——用户永远不会自动登出
- `auth_strategy.py` 中的 `self.webauthn_service` 类型为 `object`，缺少类型注解（实际为 `WebAuthnService`）
