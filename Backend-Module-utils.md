# 后端模块分析: utils

> 路径: `backend/src/module/utils/` (4 文件，共 ~40 行)  
> 定位: 通用工具函数 — 图片缓存、JSON 文件读写
> 依赖: **无**（仅标准库 + httpx）

---

## 文件结构

```
utils/
├── __init__.py          # 导出 save_image, load_image
├── cache_image.py       # 图片 MD5 哈希缓存
├── json_config.py       # JSON 文件读写 + HTTP GET
└── bangumi_data.py      # 空占位（仅 logger）
```

---

## `cache_image.py` — 图片缓存

### save_image(img, suffix) → str

```python
def save_image(img, suffix):
    img_hash = hashlib.md5(img).hexdigest()[0:8]
    image_path = f"data/posters/{img_hash}.{suffix}"
    with open(image_path, "wb") as f:
        f.write(img)
    return f"posters/{img_hash}.{suffix}"
```

- 对图片二进制内容取 MD5 前 8 位作为文件名
- 保存到 `data/posters/` 目录
- 返回相对路径 `posters/{hash}.{suffix}`（供 `main.py` 的 `/posters/{path}` 路由提供访问）

### load_image(img_path) → bytes | None

- 从 `data/{img_path}` 读取图片二进制
- 路径为空时返回 `None`

**调用方:**

| 调用者 | 用途 |
|---|---|
| `parser/analyser/tmdb_parser.py` | TMDB 下载海报后缓存 |
| `parser/analyser/mikan_parser.py` | Mikan 爬取海报后缓存 |
| `update/cross_version.py` | 旧版数据迁移时缓存海报 |
| `notification/providers/telegram.py` | 推送通知时加载海报 |
| `notification/plugin/telegram.py` | 同上（旧版插件） |

---

## `json_config.py` — JSON 配置持久化

### load(filename) → dict

```python
def load(filename):
    with open(filename, "r", encoding="utf-8") as f:
        return json.load(f)
```

### save(filename, obj)

```python
def save(filename, obj):
    with open(filename, "w", encoding="utf-8") as f:
        json.dump(obj, f, indent=4, separators=(",", ": "), ensure_ascii=False)
```

格式化输出: indent=4，逗号和冒号后带空格，Unicode 不转义。

### get(url) — HTTP GET（未使用）

```python
async def get(url):
    async with httpx.AsyncClient() as client:
        req = await client.get(url)
        return req.json()
```

暂未被任何模块调用。

**调用方:**

| 调用者 | 用途 |
|---|---|
| `conf/search_provider.py` | 读取/持久化搜索提供者配置 |
| `update/data_migration.py` | 读取旧版 `data.json` 迁移数据 |

---

## `bangumi_data.py` — 空占位

```python
import logging
logger = logging.getLogger(__name__)
```

仅初始化了 logger，无任何导出或功能代码。搜索 `bangumi_data` 的结果均为变量名中的字符串匹配，非实际引用此模块。**可视为预留/废弃文件。**

---

## 设计分析

| 特性 | 说明 |
|---|---|
| **纯函数工具** | 无类、无状态，均为模块级函数 |
| **自包含** | 仅依赖标准库（`json`, `hashlib`）+ `httpx`，不依赖项目其他模块 |
| **简单直接** | 每个函数 2-10 行，无复杂逻辑 |

### 与 `network` 模块的区别

| | `utils/json_config.py` | `network/request_url.py` |
|---|---|---|
| 定位 | 通用工具 | HTTP 基础设施 |
| 客户端 | 每次调用创建新 `httpx.AsyncClient` | 共享模块级单例客户端 |
| 代理支持 | 无 | SOCKS5/HTTP 代理 |
| 重试 | 无 | 3 次重试 |
| 使用场景 | 简单 JSON 读取 | RSS 拉取、搜索等核心网络请求 |
