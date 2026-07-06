# `test/factories.py` — 测试数据工厂

`factories.py`（87 行）提供 5 个工厂函数，为测试创建带有合理默认值的模型实例。每个函数接受 `**overrides` 关键字参数覆盖任意字段。

---

## 工厂函数总览

| 工厂 | 返回类型 | 行数 | 默认用途 |
|---|---|---|---|
| `make_bangumi()` | `Bangumi` | 22 | 已订阅番剧 |
| `make_torrent()` | `Torrent` | 8 | RSS 种子 |
| `make_rss_item()` | `RSSItem` | 10 | RSS 源 |
| `make_config()` | `Config` | 6 | 默认配置 |
| `make_passkey()` | `Passkey` | 16 | WebAuthn 凭据 |

---

## 逐函数分析

### `make_bangumi(**overrides) → Bangumi`（第 10-33 行）

```python
def make_bangumi(**overrides) -> Bangumi:
    defaults = dict(
        official_title="Test Anime",
        year="2024",
        title_raw="Test Anime Raw",
        season=1,
        season_raw="",
        group_name="TestGroup",
        dpi="1080p",
        source="Web",
        subtitle="CHT",
        eps_collect=False,
        offset=0,
        filter="720",
        rss_link="https://mikanani.me/RSS/test",
        poster_link="/test/poster.jpg",
        added=True,
        rule_name="[TestGroup] Test Anime S1",
        save_path="/downloads/Bangumi/Test Anime (2024)/Season 1",
        deleted=False,
    )
    defaults.update(overrides)
    return Bangumi(**defaults)
```

创建一个完整的已订阅番剧模拟对象。关键默认值：
- 番剧名 `Test Anime`，2024 年，S1
- 字幕组 `TestGroup`，1080p，Web 片源，CHT 字幕
- filter `720`（排除 720p 版本）
- save_path 模拟真实目录结构
- 已标记 `added=True`，`deleted=False`

### `make_torrent(**overrides) → Torrent`（第 36-45 行）

```python
def make_torrent(**overrides) -> Torrent:
    defaults = dict(
        name="[TestGroup] Test Anime Raw - 01 [1080p].mkv",
        url="https://example.com/test.torrent",
        homepage="https://mikanani.me/Home/Episode/test",
        downloaded=False,
    )
    defaults.update(overrides)
    return Torrent(**defaults)
```

模拟 RSS 种子项。文件名包含字幕组、标题、集数、画质，与 `make_bangumi` 的默认值匹配。`downloaded=False`。

### `make_rss_item(**overrides) → RSSItem`（第 48-58 行）

```python
def make_rss_item(**overrides) -> RSSItem:
    defaults = dict(
        name="Test RSS Feed",
        url="https://mikanani.me/RSS/MyBangumi?token=test",
        aggregate=True,
        parser="mikan",
        enabled=True,
    )
    defaults.update(overrides)
    return RSSItem(**defaults)
```

模拟 Mikan RSS 源。`aggregate=True`（聚合 RSS），`parser="mikan"`，已启用。

### `make_config(**overrides) → Config`（第 61-67 行）

```python
def make_config(**overrides) -> Config:
    config = Config()
    for key, value in overrides.items():
        if hasattr(config, key):
            setattr(config, key, value)
    return config
```

基于 `Config()` 默认值，仅覆盖显式传入的顶层字段。不处理嵌套属性（如 `downloader.host`）。

### `make_passkey(**overrides) → Passkey`（第 70-86 行）

```python
def make_passkey(**overrides) -> Passkey:
    defaults = dict(
        id=1,
        user_id=1,
        name="Test Passkey",
        credential_id="test_credential_id_base64url",
        public_key="test_public_key_base64",
        sign_count=0,
        aaguid="00000000-0000-0000-0000-000000000000",
        transports='["internal"]',
        created_at=datetime.now(timezone.utc),
        last_used_at=None,
        backup_eligible=False,
        backup_state=False,
    )
    defaults.update(overrides)
    return Passkey(**defaults)
```

模拟 WebAuthn Passkey 凭据。包含 WebAuthn 所需全部字段：`credential_id`、`public_key`、`sign_count`、`aaguid`、`transports`。

---

## 依赖关系

| 导入 | 来源 |
|---|---|
| `datetime`, `timezone` | 标准库 |
| `Bangumi`, `RSSItem`, `Torrent` | module/models |
| `Config` | module/models/config |
| `Passkey` | module/models/passkey |

---

## 设计特点

1. **`**overrides` 模式**：每个工厂接受任意关键字参数覆盖默认值，测试代码只需指定与默认不同的字段：
   ```python
   make_bangumi(official_title="葬送のフリーレン", season=2)
   ```

2. **字段间一致性**：`make_bangumi` 与 `make_torrent` 的默认值互相匹配（相同的字幕组、标题前缀、画质），集成测试中可以直接配对使用。

3. **无副作用**：工厂函数仅构造模型实例，不写入数据库、不操作文件系统。

4. **轻量级 Passkey**：使用 Base64 URL 编码的测试凭据 ID 和公钥，不涉及真实 WebAuthn 加密操作。

## 潜在问题

- `make_config` 只处理**顶层**属性，无法覆盖嵌套字段（如 `downloader.host`、`rss_parser.language`），需要单独 `setattr`
- `make_passkey` 的 `credential_id` 和 `public_key` 使用固定测试字符串，不满足真实 WebAuthn 格式要求（需 base64url 编码），仅适用于不验证凭据格式的测试
- `make_bangumi` 的 `poster_link` 使用相对路径 `/test/poster.jpg`，需要外部处理（`cache_image`）才能转为绝对路径
