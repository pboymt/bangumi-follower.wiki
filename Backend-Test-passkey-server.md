# `test_passkey_server.py` — Passkey 开发测试服务器

`test_passkey_server.py` 是位于源代码根目录的独立测试服务器，用于 **Passkey（WebAuthn）功能的开发与调试**。它使用真实的认证和 Passkey 路由，但跳过了 `core` 的启动检测（下载器检查），提供一个轻量级的测试环境。

---

## 文件结构与代码分析

### 导入（第 6-12 行）

```python
import uvicorn
from fastapi import FastAPI
from module.api.auth import router as auth_router
from module.api.passkey import router as passkey_router
from module.database import Database
from module.update.startup import first_run
```

- 直接导入 `auth` 和 `passkey` 路由（非 `v1` APIRouter）
- 不依赖 `core` / `manager` / `rss` 等模块

### 应用创建与路由挂载（第 14-18 行）

```python
app = FastAPI(title="AutoBangumi Passkey Test")
app.include_router(auth_router, prefix="/api/v1")
app.include_router(passkey_router, prefix="/api/v1")
```

两个路由均挂载在 `/api/v1` 前缀下，与主应用的 `/v1` 不同。auth 路由提供登录/令牌刷新，passkey 路由提供 WebAuthn 全流程。

### `startup` 事件（第 21-27 行）

```python
@app.on_event("startup")
async def startup():
    with Database() as db:
        db.create_table()
        db.user.add_default_user()
```

启动时建表 + 创建默认用户。使用 `Database` 直接操作（比 `first_run` 更轻量，不创建海报目录）。

### 根路径（第 29-31 行）

```python
@app.get("/")
def index():
    return {"status": "Passkey test server running"}
```

健康检查端点。

### 入口点（第 34-35 行）

```python
if __name__ == "__main__":
    uvicorn.run(app, host="0.0.0.0", port=7892)
```

监听所有接口（`0.0.0.0`），端口 `7892`。与主应用的 `7892` 端口冲突风险？实际上测试服务器设计为**独立运行**，不与其他实例并存。

---

## 运行方式

```bash
uv run python test_passkey_server.py
```

---

## 依赖关系

| 导入 | 来源 |
|---|---|
| `uvicorn` | 第三方 |
| `FastAPI` | 第三方 |
| `auth_router` | module/api/auth |
| `passkey_router` | module/api/passkey |
| `Database` | module/database |
| `first_run` | module/update/startup（未使用） |

全依赖：**`api/auth` + `api/passkey` + `database`**

---

## 消费方

无。该文件是独立的测试入口点，由开发者手动运行。

---

## 设计特点

1. **最小依赖**：仅导入 `auth`、`passkey` 路由和 `Database`，完全避开 `core`、`manager`、`notification` 等启动消耗大的模块。

2. **与主应用隔离**：使用独立的 `FastAPI` 实例和端口，不干扰主服务。

3. **真实的 Passkey 流程**：`passkey_router` 中的 WebAuthn 端点与生产环境完全相同，可在此服务器上调试挑战/响应/凭据存储全流程。

## 潜在问题

- 端口 `7892` 与主应用默认端口相同，若主应用正在运行则启动失败
- 启动时仅建表和创建默认用户，不创建海报目录、不初始化 RSS 引擎等，部分需要这些依赖的端点可能异常
- 导入的 `first_run` 在第 12 行引入但从未使用，属于死代码
