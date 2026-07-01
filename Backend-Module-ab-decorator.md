# 后端模块分析: ab_decorator

> 路径: `backend/src/module/ab_decorator/` (2 文件，61+23 行)  
> 定位: 装饰器工具集合 — 超时控制、重试、异常安全、互斥锁  
> 依赖: **无**（仅使用标准库 `asyncio`/`functools`/`logging`/`signal` + 外部包 `httpx`）

---

## 文件结构

```
ab_decorator/
├── __init__.py     # 导出 4 个装饰器
└── timeout.py      # timeout 装饰器实现
```

---

## `__init__.py` — 4 个导出装饰器

### timeout

从 `timeout.py` 重新导出。基于 Unix `SIGALRM` 信号的同步超时装饰器（见下文）。

### qb_connect_failed_wait

**用途:** qBittorrent 连接失败自动重试。

**行为:**
| 重试次数 | 等待时间 |
|---|---|
| 第 1 次 | 5s |
| 第 2 次 | 15s |
| 第 3 次 | 45s |
| 第 4 次 | 120s |
| 第 5 次 | 300s |

捕获的异常: `ConnectionError`, `TimeoutError`, `OSError`, `httpx.ConnectError`, `httpx.TimeoutException`, `httpx.RequestError`。

**使用场景:** `DownloadClient` 中装饰 `prefs_init`、`get_app_prefs`、`torrents_info`、`torrents_files` 等方法。

### api_failed

**用途:** 安全包装 API 调用，捕获所有异常并记录警告。

```python
@api_failed
async def some_api_call():
    ...
```

任何 `Exception` 都会被捕获，不会向上传播。用于"尽力而为"的网络请求。

### locked

**用途:** 基于 `asyncio.Lock()` 的互斥锁装饰器。

```python
@locked
async def critical_section():
    ...
```

使用模块级 `_lock = asyncio.Lock()` 单例，确保同一时刻只有一个协程执行被装饰的函数。

---

## `timeout.py` — Unix 信号超时

> ⚠️ 仅适用于 Unix/Linux 系统（依赖 `signal.SIGALRM`）

```python
def timeout(seconds):
    def decorator(func):
        def wrapper(*args, **kwargs):
            signal.signal(signal.SIGALRM, handler)  # 注册超时信号处理器
            signal.alarm(seconds)                    # 设置定时器
            try:
                result = func(*args, **kwargs)
            finally:
                signal.alarm(0)                      # 取消定时器
            return result
        return wrapper
    return decorator
```

超时时抛出 `TimeoutError("Function timed out.")`。

**局限性:**
- 仅支持同步函数（async 函数不适用）
- 依赖 Unix 信号机制，Windows 不支持
- 不可与 asyncio 事件循环混用（SIGALRM 会中断事件循环）

---

## 设计模式分析

| 模式 | 体现 |
|---|---|
| **装饰器模式** | 4 个导出均为装饰器，通过 `@functools.wraps` 保持原函数签名 |
| **指数退避重试** | `qb_connect_failed_wait` 使用递增延迟 `[5,15,45,120,300]` |
| **互斥锁（Guard）** | `locked` 基于 `asyncio.Lock()` 保护临界区 |

## 使用统计

通过 `grep -r` 在模块中搜索使用情况:

| 装饰器 | 使用位置 |
|---|---|
| `qb_connect_failed_wait` | `downloader/client/qb_downloader.py` (4 处: `prefs_init`, `get_app_prefs`, `torrents_info`, `torrents_files`) |
| `api_failed` | `downloader/client/qb_downloader.py` |
| `locked` | `downloader/client/qb_downloader.py` |
| `timeout` | 未在模块内找到使用（可能用于外部脚本或同步操作） |

> 数据来自 `grep -rn "from module.ab_decorator\|@qb_connect_failed_wait\|@api_failed\|@locked\|@timeout" src/module/`

所有装饰器均被 `downloader` 模块消费，与设计意图一致——提升 qBittorrent 客户端在网络不稳定环境下的健壮性。
