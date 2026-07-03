# `notification` — 通知推送模块

`notification` 是后端的通知推送层，支持 8 种推送渠道（Telegram / Discord / Bark / ServerChan / 企业微信 / Gotify / Pushover / Webhook）。包含旧版单渠道插件系统和新版多渠道 Provider 注册系统。

---

## 模块文件总览

| 文件/目录 | 职责 |
|---|---|
| `__init__.py` | 导出 `NotificationManager`、`PostNotification`、`NotificationProvider`、`PROVIDER_REGISTRY` |
| `base.py` | `NotificationProvider(RequestContent, ABC)` 抽象基类 |
| `manager.py` | `NotificationManager` — 多渠道推送编排 |
| `notification.py` | `PostNotification` — 旧版单渠道推送 |
| `providers/` | 新版 8 个 Provider 实现 + 注册表 |
| `plugin/` | 旧版 4 个 Plugin 实现 |

---

## 架构概览：新旧两套系统并存

| 方面 | 旧版 (plugin) | 新版 (provider) |
|---|---|---|
| 配置方式 | `settings.notification.type` + 单一 token/chat_id | `settings.notification.providers[]` 列表 |
| 渠道数 | 单渠道 | 多渠道并行 |
| 基类 | `RequestContent` | `NotificationProvider(RequestContent, ABC)` |
| 入口 | `PostNotification` | `NotificationManager` |
| 勾选 | 仍可通过 `notification.py` 使用 | 推荐方式 |

**自动迁移：** `Config` 模型中的 `@model_validator(migrate_legacy_config)` 检测旧格式并自动转换为新格式。

---

## 逐文件代码分析

### `base.py` — 抽象基类

```python
class NotificationProvider(RequestContent, ABC):
    @abstractmethod
    async def send(self, notification: Notification) -> bool: ...

    @abstractmethod
    async def test(self) -> tuple[bool, str]: ...

    def _format_message(self, notify: Notification) -> str:
        return (
            f"番剧名称：{notify.official_title}\n"
            f"季度： 第{notify.season}季\n"
            f"更新集数： 第{notify.episode}集"
        )
```

继承 `RequestContent` 获得 HTTP 能力。`_format_message` 提供默认中文消息模板，子类可覆盖。

---

### `manager.py` — 多渠道编排

#### 初始化与 Provider 加载（第 21-42 行）

```python
class NotificationManager:
    def __init__(self):
        self.providers: list["NotificationProvider"] = []
        self._load_providers()

    def _load_providers(self):
        for cfg in settings.notification.providers:
            if not cfg.enabled:
                continue
            provider_cls = PROVIDER_REGISTRY.get(cfg.type.lower())
            if provider_cls:
                provider = provider_cls(cfg)
                self.providers.append(provider)
```

根据 `settings.notification.providers` 列表逐个实例化启用的 Provider。

#### `send_all(notification)`（第 57-88 行）

```python
async def send_all(self, notification: Notification):
    if not self.providers:
        return

    await self._get_poster(notification)       # 异步获取海报

    async def send_to_provider(provider):
        async with provider:
            await provider.send(notification)

    await asyncio.gather(
        *[send_to_provider(p) for p in self.providers],
        return_exceptions=True,
    )
```

- **并行发送**：所有渠道 `asyncio.gather` 同时推送
- **异常隔离**：`return_exceptions=True` 避免一个渠道失败拖垮全部
- **异步上下文**：`async with provider` 自动管理 `RequestURL` 的共享客户端生命周期

#### `_get_poster(notification)`（第 44-55 行）

```python
async def _get_poster(self, notification):
    if notification.poster_path:
        return

    def _get_poster_sync():
        with Database() as db:
            data = db.bangumi.search_official_title(notification.official_title)
            if data:
                notification.poster_path = data.poster_link

    await asyncio.to_thread(_get_poster_sync)
```

通过 `asyncio.to_thread` 将同步数据库查询移到线程池执行，不阻塞事件循环。

#### `test_provider(index)` / `test_provider_config(config)`（第 90-130 行）

```python
async def test_provider(self, index: int) -> tuple[bool, str]:
    provider = self.providers[index]
    async with provider:
        return await provider.test()

@staticmethod
async def test_provider_config(config: "ProviderConfig") -> tuple[bool, str]:
    provider_cls = PROVIDER_REGISTRY.get(config.type.lower())
    provider = provider_cls(config)
    async with provider:
        return await provider.test()
```

`test_provider()` 测试已保存的第 i 个渠道；`test_provider_config()` 测试未保存的配置。

---

### `notification.py` — 旧版单渠道推送

```python
def getClient(type: str):
    if type.lower() == "telegram":    return TelegramNotification
    elif type.lower() == "server-chan": return ServerChanNotification
    elif type.lower() == "bark":      return BarkNotification
    elif type.lower() == "wecom":     return WecomNotification
    else:                             return None

class PostNotification:
    def __init__(self):
        Notifier = getClient(settings.notification.type)
        self.notifier = Notifier(
            token=settings.notification.token,
            chat_id=settings.notification.chat_id,
        )

    async def send_msg(self, notify: Notification) -> bool:
        await asyncio.to_thread(self._get_poster_sync, notify)
        await self.notifier.post_msg(notify)
```

单渠道模式：从 `settings.notification.type` 选择一种渠道。`_get_poster_sync` 使用 `bangumi.match_poster()`（基于 `instr` 模糊匹配）而非 `search_official_title`。

---

### `providers/__init__.py` — Provider 注册表

```python
PROVIDER_REGISTRY: dict[str, type["NotificationProvider"]] = {
    "telegram":   TelegramProvider,
    "discord":    DiscordProvider,
    "bark":       BarkProvider,
    "server-chan": ServerChanProvider,
    "serverchan":  ServerChanProvider,     # 别名
    "wecom":      WecomProvider,
    "gotify":     GotifyProvider,
    "pushover":   PushoverProvider,
    "webhook":    WebhookProvider,
}
```

通过字符串查找 Provider 类。`"serverchan"` 兼容无连字符写法。

---

### Provider 实现一览

所有 Provider 继承 `NotificationProvider(RequestContent, ABC)`，需实现 `send()` 和 `test()`。

#### TelegramProvider（第 16-58 行）

```python
class TelegramProvider(NotificationProvider):
    def __init__(self, config):
        token = config.token
        self.chat_id = config.chat_id
        self.photo_url = f"https://api.telegram.org/bot{token}/sendPhoto"
        self.message_url = f"https://api.telegram.org/bot{token}/sendMessage"

    async def send(self, notification):
        text = self._format_message(notification)
        data = {"chat_id": self.chat_id, "caption": text, "disable_notification": True}
        photo = load_image(notification.poster_path)
        if photo:
            resp = await self.post_files(self.photo_url, data, files={"photo": photo})
        else:
            resp = await self.post_data(self.message_url, data)
        return resp.status_code == 200
```

有海报时走 `sendPhoto`（带图片消息），无海报时走 `sendMessage`（纯文本）。

#### DiscordProvider（第 15-61 行）

```python
class DiscordProvider(NotificationProvider):
    def __init__(self, config):
        self.webhook_url = config.webhook_url

    async def send(self, notification):
        embed = {
            "title": f"📺 {notification.official_title}",
            "description": f"**季度:** 第{notification.season}季\n**集数:** 第{notification.episode}集",
            "color": 0x00BFFF,
        }
        if notification.poster_path and notification.poster_path != "https://mikanani.me":
            embed["thumbnail"] = {"url": notification.poster_path}
        data = {"embeds": [embed]}
        resp = await self.post_data(self.webhook_url, data)
        return resp.status_code in (200, 204)
```

使用 Discord Embed 消息格式，深天蓝（`0x00BFFF`）颜色，海报作为缩略图。硬编码 emoji `📺`。

#### BarkProvider（第 15-55 行）

```python
class BarkProvider(NotificationProvider):
    DEFAULT_SERVER = "https://api.day.app"

    def __init__(self, config):
        self.device_key = config.device_key or config.token    # 兼容新旧字段
        server_url = config.server_url or self.DEFAULT_SERVER
        self.notification_url = f"{server_url.rstrip('/')}/push"
```

支持自定义 Bark 服务器（自建场景）。

#### WebhookProvider + 模板引擎（第 28-98 行）

```python
DEFAULT_TEMPLATE = json.dumps({
    "title": "{{title}}",
    "season": "{{season}}",
    "episode": "{{episode}}",
    "poster_url": "{{poster_url}}",
}, ensure_ascii=False)

class WebhookProvider(NotificationProvider):
    def __init__(self, config):
        self.url = config.url
        self.template = config.template or DEFAULT_TEMPLATE

    def _render_template(self, notification):
        replacements = {
            "{{title}}": notification.official_title,
            "{{season}}": str(notification.season),
            "{{episode}}": str(notification.episode),
            "{{poster_url}}": notification.poster_path or "",
        }
        for pattern, value in replacements.items():
            escaped_value = value.replace("\\", "\\\\").replace('"', '\\"')
            rendered = rendered.replace(pattern, escaped_value)
        return json.loads(rendered)
```

支持用户自定义 JSON 模板，`{{变量}}` 替换。JSON 解析失败时降级为默认结构。支持任意 2xx 状态码视为成功。

#### ServerChanProvider（第 15-48 行）

```python
class ServerChanProvider(NotificationProvider):
    def __init__(self, config):
        token = config.token
        self.notification_url = f"https://sctapi.ftqq.com/{token}.send"
```

推送微信通知（通过 Server酱服务），使用 `title` + `desp` 格式。

#### GotifyProvider（第 15-63 行）

```python
class GotifyProvider(NotificationProvider):
    def __init__(self, config):
        server_url = config.server_url.rstrip("/")
        self.token = config.token
        self.notification_url = f"{server_url}/message?token={self.token}"
```

支持自定义自建 Gotify 服务器。设置 `priority=5`（最高优先级），海报通过 `extras` 中的 `bigImageUrl` 传递。Markdown 内容。

#### PushoverProvider（第 15-69 行）

```python
class PushoverProvider(NotificationProvider):
    API_URL = "https://api.pushover.net/1/messages.json"

    def __init__(self, config):
        self.user_key = config.user_key
        self.api_token = config.api_token
```

海报作为附加链接（`url` + `url_title`）发送。测试响应包含错误解析（从 JSON 提取 `errors` 数组）。

#### WecomProvider（第 21-68 行）

```python
class WecomProvider(NotificationProvider):
    DEFAULT_POSTER = "https://article.biliimg.com/bfs/article/..."

    def __init__(self, config):
        self.notification_url = config.webhook_url or config.chat_id    # 兼容旧字段
        self.token = config.token
```

使用企业微信的 news 消息类型。无海报时使用默认 B 站图片兜底。

---

### Plugin 旧版实现

`plugin/` 下的 4 个类（`TelegramNotification`、`BarkNotification`、`ServerChanNotification`、`WecomNotification`）继承 `RequestContent` 而非 `NotificationProvider`。接口为 `post_msg(notify)` 而非 `send(notify)`。

#### SlackNotification — 疑似 BUG（第 9-27 行）

```python
class SlackNotification(RequestContent):
    def __init__(self, token, **kwargs):
        super().__init__()
        self.token = token
        self.notification_url = "https://api.day.app/push"    # ← Bark 的 URL

    async def post_msg(self, notify):
        data = {"title": notify.official_title, "body": text, "device_key": self.token}
```

`SlackNotification` 的 URL 写成了 `api.day.app`（Bark 服务），日志输出也是 `"Bark notification"`。这实际上是一个被复制粘贴后未修改的类——它从未在 `plugin/__init__.py` 中导出，也未被 `getClient()` 引用，因此不影响运行。

---

## 依赖关系

### 对外依赖

| 文件 | 导入 | 来源 |
|---|---|---|
| `base.py` | `Notification` | models/bangumi |
| `base.py` | `RequestContent` | network |
| `manager.py` | `settings` | conf |
| `manager.py` | `Database` | database |
| `manager.py` | `Notification` | models/bangumi |
| `notification.py` | `settings` | conf |
| `notification.py` | `Database` | database |
| `notification.py` | `Notification` | models |
| 各 provider | `Notification` | models/bangumi |
| 各 provider | `NotificationProvider` | base |
| 各 plugin | `Notification` | models |
| 各 plugin | `RequestContent` | network |
| 各 plugin | `load_image` | utils |

全依赖：**`conf` + `models` + `network` + `database` + `utils`**

### 内部依赖

```
notification/
├── __init__.py → manager.py, notification.py, base.py, providers/__init__.py
│
├── base.py → network (RequestContent), models (Notification)
│
├── manager.py → conf, database, models, providers/__init__.py (PROVIDER_REGISTRY)
│
├── notification.py → conf, database, models, plugin/__init__.py
│
├── providers/__init__.py
│   ├── telegram.py → base, models, utils
│   ├── discord.py  → base, models
│   ├── bark.py     → base, models
│   ├── server_chan.py → base, models
│   ├── wecom.py    → base, models
│   ├── gotify.py   → base, models
│   ├── pushover.py → base, models
│   └── webhook.py  → base, models
│
└── plugin/__init__.py → (legacy plugins)
    └── telegram.py, bark.py, server_chan.py, wecom.py → models, network
    └── slack.py → models, network  【未导出，URL 指向 Bark】
```

---

## 消费方汇总

| 消费方 | 导入内容 |
|---|---|
| **core/sub_thread.py** | `NotificationManager` |
| **api/notification.py** | `NotificationManager` |
| **core/program.py** | `PostNotification` |
| **api/setup.py** | 间接使用 |

---

## 设计特点

1. **新旧两套共存**：旧 `PostNotification`（plugin）与新版 `NotificationManager`（provider）可同时存在，通过配置模型自动迁移桥接。

2. **策略模式 + 注册表**：`PROVIDER_REGISTRY` 字典支持运行时按字符串查找 Provider 类，新增渠道只需在注册表添加一行。

3. **海报延迟加载**：通知发送前通过 `asyncio.to_thread` 异步查询数据库获取海报路径，不阻塞事件循环。

4. **并发推送**：`send_all` 用 `asyncio.gather` 并发推送所有渠道，`return_exceptions=True` 保证单渠道失败不影响其他。

5. **测试接口统一**：所有 Provider 实现 `test()` → `(bool, str)`，`manager` 的 `test_provider_config()` 支持配置保存前测试。

## 潜在问题

- **SlackNotification 错误实现**：`plugin/slack.py` 的 URL 错误写为 Bark 的 `api.day.app`，日志也标为 Bark。但该文件未在 `plugin/__init__.py` 中导出，不影响运行
- **旧版 `notification.py` 与新版 `manager.py` 重复逻辑**：`_get_poster`（manager）和 `_get_poster_sync`（notification）功能重叠，匹配方法不同（`search_official_title` vs `match_poster` 的 `instr`）
- `WebhookProvider` 的 `_render_template` JSON 转义仅处理反斜杠和双引号，未处理换行符等控制字符
- `BarkProvider` 中 `device_key = config.device_key or config.token` 可能意外使用 API token 作为设备密钥
- `PushoverProvider` 的 `url_title` 硬编码为 "查看海报"，不支持自定义
- Plugin 旧版类未实现 `__aenter__`/`__aexit__`，但 `PostNotification` 的 `__aenter__` 委托给 `self.notifier.__aenter__()`——若无实现会抛出 `AttributeError`
