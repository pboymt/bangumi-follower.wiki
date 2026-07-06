# `update` — 启动 & 升级 & 数据迁移模块

`update` 是后端的生命周期管理模块，负责版本检测、数据库迁移、数据导入、首次启动等任务。它包装 `RSSEngine` 的数据库操作，为 `core/program.py` 提供"排好序的升级管线"。

---

## 模块文件总览

| 文件 | 职责 |
|---|---|
| `__init__.py` | 导出全部公共接口 |
| `version_check.py` | 版本号比较 — `semver` 按 minor 判断是否跨版本 |
| `cross_version.py` | 跨版本迁移 — 3.0→3.1（海报 + RSS 迁移）、3.1→3.2（表迁移）、图片缓存 |
| `data_migration.py` | 旧版 `data.json` 导入 — 从旧版扁平 JSON 迁移入 SQLite |
| `startup.py` | 首次启动 / 常规启动 — 建表 + 迁移 + 默认用户 + 目录 |
| `rss.py` | 更新主 RSS 订阅链接（API 端点用） |

---

## 逐文件代码分析

### `version_check.py` — 版本号检测

```python
def version_check() -> tuple[bool, int | None]:
```

版本存储文件 `VERSION_PATH`（默认 `data/version.json`）以追加方式记录每次启动的版本号。

**返回值语义：**

| 情况 | `need_update` | `last_minor` |
|---|---|---|
| `DEV_VERSION` / `local` | `True`（跳过） | `None` |
| 首次运行（文件不存在） | `False`（需要首次） | `None` |
| minor 相同 | `True`（无需升级） | `None` |
| major 跨版本 / minor 递增 | `False` | 上次 minor 版本号 |

关键逻辑（第 28 行）：
```python
if now_ver.minor == last_ver.minor:
    return True, None         # 同 minor → 无需升级
```
只有 minor 版本变化才触发迁移。同 minor 版本的热修复补丁（patch）被视为兼容。

---

### `startup.py` — 启动入口

#### `start_up()`（第 9-13 行）

```python
def start_up():
    with RSSEngine() as engine:
        engine.create_table()
        engine.run_migrations()
        engine.user.add_default_user()
```

常规启动管线：建表 → 运行待处理迁移 → 添加默认用户。

#### `first_run()`（第 16-21 行）

```python
def first_run():
    with RSSEngine() as engine:
        engine.create_table()
        engine.run_migrations()
        engine.user.add_default_user()
    POSTERS_PATH.mkdir(parents=True, exist_ok=True)
```

相比 `start_up()` 多一步创建海报存储目录 `POSTERS_PATH`。数据库文件不存在时由 `core/program.py` 调用。

---

### `data_migration.py` — 旧版数据兼容

Auto_Bangumi 早期版本使用 `data.json`（扁平 JSON）存储已订阅番组和 RSS 链接，`data_migration.py` 将其一次性导入 SQLite。

```python
def data_migration():
    if not LEGACY_DATA_PATH.exists():
        return False
    old_data = json_config.load(LEGACY_DATA_PATH)
    infos = old_data["bangumi_info"]      # list[dict]
    rss_link = old_data["rss_link"]         # string
    new_data = [Bangumi(**info, rss_link=rss_link) for info in infos]
    with RSSEngine() as engine:
        engine.bangumi.add_all(new_data)
        engine.add_rss(rss_link)
    LEGACY_DATA_PATH.unlink(missing_ok=True)   # 导入后删除旧文件
```

`LEGACY_DATA_PATH` 定义在 `conf/__init__.py`：`Path("data/data.json")`。

**迁移流程：**
1. 检查旧文件 `data/data.json` 是否存在
2. 加载所有番组和 RSS 链接
3. 每个 `Bangumi` 对象注入 `rss_link`（旧版 RSS 链接统一字段）
4. 批量写入 SQLite + 添加 RSS 订阅
5. 删除旧文件，标记迁移完成

`database_migration()`（第 22-24 行）是对 `RSSEngine.migrate()` 的简单包装，仅执行数据库迁移。

---

### `cross_version.py` — 跨版本升级管线

#### `from_30_to_31()`（第 13-35 行）

3.0.x → 3.1.x 迁移，两件事：

**① 修复海报 URL（第 15-28 行）：**
```python
bangumis = db.bangumi.search_all()
for bangumi in bangumis:
    if bangumi.poster_link:
        rss_link = bangumi.rss_link.split(",")[-1]
        if rss_link not in rss_pool and not re.search(r"\d+.\d+.\d+.\d+", rss_link):
            rss_pool.append(rss_link)
        root_path = parse_url(rss_link).host
        if "://" not in bangumi.poster_link:
            bangumi.poster_link = f"https://{root_path}{bangumi.poster_link}"
```

旧版本海报 URL 可能是相对路径（如 `/poster/xxx.jpg`），需要补全为绝对 URL（`https://mikanani.me/poster/xxx.jpg`）。

**去重逻辑：** 将唯一的 RSS 链接收入 `rss_pool`（排除包含 IP 地址的链接），为下一步做准备。

**② 从 RSS 链接恢复 RSS 源（第 30-35 行）：**
```python
for rss in rss_pool:
    if "mybangumi" in rss.lower():
        aggregate = True
    else:
        aggregate = False
    await db.add_rss(rss_link=rss, aggregate=aggregate)
```

#### `from_31_to_32()`（第 38-43 行）

```python
async def from_31_to_32():
    with RSSEngine() as db:
        db.create_table()
        db.run_migrations()
```

3.1.x → 3.2.x 迁移：重建表结构 + 运行待处理迁移。独立于常规 `start_up` 管线。

#### `run_migrations()`（第 46-49 行）

```python
def run_migrations():
    with RSSEngine() as db:
        db.run_migrations()
```

仅执行待处理迁移（`db.run_migrations()`），不重建表。

#### `cache_image()`（第 52-63 行）

```python
async def cache_image():
    with RSSEngine() as db:
        bangumis = db.bangumi.search_all()
        async with RequestContent() as req:
            for bangumi in bangumis:
                if bangumi.poster_link:
                    img = await req.get_content(bangumi.poster_link)
                    suffix = bangumi.poster_link.split(".")[-1]
                    img_path = save_image(img, suffix)
                    bangumi.poster_link = img_path
        db.bangumi.update_all(bangumis)
```

将所有线上的海报图片下载到本地，更新数据库中的 `poster_link` 为本地路径。`save_image()` 由 `module.utils` 提供。

---

### `rss.py` — 更新 RSS 订阅链接

```python
def update_main_rss(rss_link: str):
    with RSSEngine() as engine:
        engine.add_rss(rss_link, "main", True)
```

API 端点调用此函数更新主 RSS 订阅源。

---

## 依赖关系

### 对外依赖

| 文件 | 导入 | 来源 |
|---|---|---|
| `version_check.py` | `VERSION`, `VERSION_PATH` | conf |
| `data_migration.py` | `LEGACY_DATA_PATH` | conf |
| `data_migration.py` | `Bangumi` | models |
| `data_migration.py` | `RSSEngine` | rss |
| `data_migration.py` | `json_config` | utils |
| `startup.py` | `POSTERS_PATH` | conf |
| `startup.py` | `RSSEngine` | rss |
| `cross_version.py` | `RequestContent` | network |
| `cross_version.py` | `RSSEngine` | rss |
| `cross_version.py` | `save_image` | utils |
| `rss.py` | `RSSEngine` | rss |

全依赖：**`conf` + `models` + `network` + `rss` + `utils`**

### 内部依赖

```
update/
├── __init__.py → cross_version.py, data_migration.py, startup.py, version_check.py
│
├── version_check.py  → conf
├── startup.py        → conf, rss
├── data_migration.py → conf, models, rss, utils
├── cross_version.py  → network, rss, utils
└── rss.py            → rss
```

**无循环依赖**，`update` 不依赖 `core`、`api` 等上层模块。

---

## 消费方汇总

| 消费方 | 导入内容 | 用途 |
|---|---|---|
| **core/program.py** | `cache_image`, `data_migration`, `first_run`, `from_30_to_31`, `from_31_to_32`, `run_migrations`, `start_up` | `startup()` 方法编排完整启动管线 |
| **checker/checker.py** | `version_check` | 检查是否需要版本升级 |
| **test_passkey_server.py** | `first_run` | 测试用 |

---

## 启动管线全流程

```
Program.startup()
 │
 ├─ 数据库不存在 → first_run()         [建表 + 迁移 + 默认用户 + 海报目录]
 │
 ├─ 旧版 data.json 存在 → data_migration()  [导入 + 删除旧文件]
 │
 ├─ 版本变更 且 last_minor == 0 → from_30_to_31()  [海报修复 + RSS 恢复]
 ├─ 版本变更 且 任意 → from_31_to_32()  [重建表 + 迁移]
 ├─ 同版本 → run_migrations()          [仅执行待处理迁移]
 │
 └─ 图片未缓存 → cache_image()         [下载海报到本地]
    → Program.start()
```

---

## 设计特点

1. **渐进式迁移管线**：每个跨版本迁移函数独立编写，`core/program.py` 按顺序调用。同一版本内的 patch 版本使用 `run_migrations()` 兼容。

2. **幂等设计**：`first_run` / `start_up` / `run_migrations` 均可重复调用，SQLite 的 `CREATE TABLE IF NOT EXISTS` 和迁移记录表保证安全。

3. **旧版兼容一次性迁移**：`data.json` 导入后删除源文件，确保仅执行一次。`from_30_to_31` 同理，基于版本号触发。

4. **版本文件防回退**：`version_check.py` 仅在高 minor 版本时写入新版本号，低版本覆盖时返回 `True`（跳过升级），避免回退后错误触发迁移。

5. **海报本地缓存**：`cache_image()` 将远程海报下载到 `POSTERS_PATH`，`bangumi.poster_link` 更新为本地路径，减少后续 HTTP 依赖。

## 潜在问题

- `from_30_to_31()` 中 `re.search(r"\d+.\d+.\d+.\d+", rss_link)` 的 `.` 未转义，实际匹配任意字符而非仅句点，可能导致 RSS 链接被意外排除
- `version_check()` 逻辑：首次运行时文件不存在返回 `(False, None)`，但 `core/program.py` 中 `if need_update:` 判断会认为"无需更新"；实际情况是数据库文件不存在时先于版本检查处理，此路径无影响
- `from_31_to_32()` 创建新表的 `db.create_table()` 会覆盖旧表定义（如新增列），但 `db.run_migrations()` 中的迁移脚本需保证数据完整性
- `cache_image()` 串行下载所有海报，没有并发控制和超时重试，大番组库时可能阻塞启动
