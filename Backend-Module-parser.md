# `parser` — 标题解析模块

`parser` 是后端的标题解析引擎，负责将 RSS 种子标题、文件名等非结构化文本解析为结构化番剧信息（季、集、字幕组、分辨率等），并通过 TMDB 获取官方元数据。6 个模块使用 `parser` 功能。

---

## 模块文件总览

| 文件 | 职责 |
|---|---|
| `__init__.py` | 公开接口：导出 `TitleParser` |
| `title_parser.py` | `TitleParser` 外观 — 整合所有解析策略 |
| `analyser/__init__.py` | 导出 5 个 analyser：`raw_parser`, `OpenAIParser`, `mikan_parser`, `tmdb_parser`, `torrent_parser` |
| `analyser/raw_parser.py` | 正则解析流水线 — 核心解析逻辑（219 行） |
| `analyser/tmdb_parser.py` | TMDB API 查询 + 虚拟季检测 + 已播出集数统计（325 行） |
| `analyser/mikan_parser.py` | Mikan Project 页面爬虫 — 获取海报和官方标题 |
| `analyser/openai.py` | OpenAI/Azure OpenAI LLM 解析 — 备选方案 |
| `analyser/bgm_parser.py` | Bangumi.tv API 搜索 — 轻量（15 行） |
| `analyser/bgm_calendar.py` | Bangumi.tv 放送日历 — 匹配播出星期 |
| `analyser/torrent_parser.py` | 种子文件路径解析 — 提取剧集信息（156 行） |
| `analyser/offset_detector.py` | TMDB 数据对比检测季/集偏移（135 行） |

---

## 逐文件代码分析

### `title_parser.py` — 外观 (Facade)

`TitleParser` 是一个纯静态方法的类，无构造函数逻辑。它将各 analyser 统一在单一接口下。

#### `raw_parser(raw: str) -> Bangumi | None`（第 60-110 行）

核心方法，将 RSS 标题原始文本解析为 `Bangumi` 对象。

**第一层 — LLM 与正则分流（第 64-72 行）：**

```python
if settings.experimental_openai.enable:
    gpt = OpenAIParser(**kwargs)
    episode_dict = gpt.parse(raw, asdict=True)
    episode = Episode(**episode_dict)
else:
    episode = raw_parser(raw)
    if episode is None:
        return None
```

当 `experimental_openai.enable = True` 时走 LLM 解析，否则走正则解析。

**第二层 — 语言优先级标题选择（第 74-89 行）：**

```
titles = {"zh": episode.title_zh, "en": episode.title_en, "jp": episode.title_jp}
title_raw = episode.title_en or episode.title_zh or episode.title_jp
if titles[language]:          official_title = titles[language]
elif titles["zh"]:            official_title = titles["zh"]
elif titles["en"]:            official_title = titles["en"]
elif titles["jp"]:            official_title = titles["jp"]
else:                         official_title = title_raw
```

用户配置的 `language` 优先级最高，其次固定 fallback 链 zh → en → jp → raw。

**第三层 — `Bangumi` 对象构造（第 95-107 行）：**

```python
return Bangumi(
    official_title=official_title,
    title_raw=title_raw,
    season=_season,
    season_raw=episode.season_raw,
    group_name=episode.group,
    dpi=episode.resolution,
    source=episode.source,
    subtitle=episode.sub,
    eps_collect=False if episode.episode > 1 else True,
    offset=0,
    filter=",".join(settings.rss_parser.filter),
)
```

关键逻辑：`eps_collect` 根据集数决定——`episode > 1` 时 `False`，意味着番剧第一集（ep=1）会自动触发收集模式。

#### `tmdb_parser(title, season, language)`（第 34-43 行）

```python
async def tmdb_parser(title, season, language):
    tmdb_info = await tmdb_parser(title, language)    # 调用同名 analyser 函数
    if tmdb_info:
        tmdb_season = tmdb_info.last_season if tmdb_info.last_season else season
        return tmdb_info.title, tmdb_season, tmdb_info.year, tmdb_info.poster_link
    return title, season, None, None
```

将 TMDB 返回的 `TMDBInfo` 解构为 `(title, season, year, poster)` 元组。TMDB 季号优于 RSS 解析的季号。

#### `tmdb_poster_parser(bangumi)`（第 46-57 行）

仅用于更新已存在的 Bangumi 对象的海报链接，不更改标题/季数。

#### `torrent_parser(torrent_path, torrent_name, season, file_type)`（第 22-31 行）

直接委托给 `analyser/torrent_parser.py` 的 `torrent_parser` 函数。

#### `mikan_parser(homepage)`（第 113-114 行）

```python
async def mikan_parser(homepage) -> tuple[str, str]:
    return await mikan_parser(homepage)
```

委托给 `analyser/mikan_parser.py`，返回 `(poster_link, official_title)`。

---

### `analyser/raw_parser.py` — 正则解析流水线

核心流程：`raw_parser()` → `process()`，一条 9 步流水线。

#### 入口 `raw_parser(raw)`（第 202-210 行）

```python
def raw_parser(raw: str) -> Episode | None:
    ret = process(raw)
    if ret is None:
        return None
    name_en, name_zh, name_jp, season, sr, episode, sub, dpi, source, group = ret
    return Episode(name_en, name_zh, name_jp, season, sr, episode, sub, group, dpi, source)
```

#### `process(raw_title)` — 9 步流水线（第 158-199 行）

**Step 1 — 预处理：** `pre_process()` 将中文括号 `【】` 统一为 `[]`。

**Step 2 — 提取组名：** `get_group()` 通过 `re.split(r"[\[\]]", name)` 取第一个方括号内容。

```python
"[动漫国字幕组&LoliHouse] Title - 01 [WebRip]"  →  group = "动漫国字幕组&LoliHouse"
```

**Step 3 — 正则匹配主结构：** `TITLE_RE`（第 9-11 行）

```python
TITLE_RE = re.compile(
    r"(.*?|\[.*])((?: ?-) ?\d+ |\[\d+]|\[\d+.?[vV]\d]|第\d+[话話集]|\[第?\d+[话話集]]|\[\d+.?END]|[Ee][Pp]?\d+)(.*)"
)
```

三段捕获：`(season_info)(episode_info)(other)`。支持 7 种集数格式：`- 01`、`[01]`、`[01v2]`、`第01话`、`[第01话]`、`[01END]`、`EP01`。

**Step 4 — Fallback：** `_fallback_parse()`（第 24-33 行）

当 `TITLE_RE` 匹配失败时尝试两个备用模式：
- ` (\d+) ?(?=\[)` — 方括号前的数字
- `\[(\d+)\(\d+\)\]` — `[02(57)]` 格式

**Step 5 — 前缀处理：** `prefix_process()`（第 61-74 行）

```python
def prefix_process(raw, group):
    raw = re.sub(f".{re.escape(group)}.", "", raw)    # 移除组名
    raw_process = PREFIX_RE.sub("/", raw)              # 非字母数字/中日韩字符 → "/"
    arg_group = raw_process.split("/")
    for arg in arg_group:
        if re.search(r"新番|月?番", arg) and len(arg) <= 5:
            raw = re.sub(f".{re.escape(arg)}.", "", raw)   # 移除"新番"类前缀
        elif re.search(r"港澳台地区", arg):
            raw = re.sub(f".{re.escape(arg)}.", "", raw)   # 移除"港澳台地区"前缀
```

`PREFIX_RE = re.compile(r"[^\w\s\u4e00-\u9fff\u3040-\u309f\u30a0-\u30ff-]")` — 匹配非单词/空格/中日韩/假名字符。

**Step 6 — 季处理：** `season_process()`（第 77-101 行）

```python
season_rule = r"S\d{1,2}|Season \d{1,2}|[第].[季期]"
name_season = re.sub(r"[\[\]]", " ", name_season)
seasons = re.findall(season_rule, name_season)
if not seasons:
    return name_season, "", 1          # 默认第 1 季
```

支持 `S01`、`Season 1`、`第1季`、`第1期`、`第一部`（中文数字映射）。

**Step 7 — 名称处理：** `name_process()`（第 104-135 行）

将标题按 `/`、双空格、`_`、`-` 分割为多语言名称，通过 Unicode 范围判断语言：
- `[\u4e00-\u9fa5]` → 中文
- `[\u0800-\u4e00]` → 日文（假名扩展）
- `[a-zA-Z]{3,}` → 英文

**Step 8 — 标签提取：** `find_tags()`（第 138-149 行）

从剩余信息 `other` 中通过正则提取：
- 字幕：`[简繁日字幕]|CH|BIG5|GB`
- 分辨率：`1080|720|2160|4K`
- 来源：`B-Global|[Bb]aha|[Bb]ilibili|AT-X|Web`

`clean_sub()` 移除后缀 `_MP4` / `_MKV`。

**Step 9 — 集号提取：** `EPISODE_RE.search(episode_info)` 取第一个数字。

#### Episode 数据类

```python
class Episode:
    title_en, title_zh, title_jp: 三语标题
    season: int                    # 解析出的季号
    season_raw: str                # 原始季标识
    episode: int                   # 集号
    sub: str                       # 字幕信息
    group: str                     # 字幕组
    resolution: str                # 分辨率
    source: str                    # 来源
```

---

### `analyser/tmdb_parser.py` — TMDB API 元数据

#### `TMDBInfo` 数据类（第 22-44 行）

```python
@dataclass
class TMDBInfo:
    id: int
    title: str                # 本地化标题（如中文名）
    original_title: str       # 原名
    season: list[dict]        # 所有季信息
    last_season: int          # 最新季号
    year: str                 # 首播年份
    poster_link: str          # 海报本地路径
    series_status: str        # "Ended" / "Returning Series" / ...
    season_episode_counts: dict[int, int]     # 每季已播集数
    virtual_season_starts: dict[int, list[int]]  # 虚拟季起始集号
```

`get_offset_for_season(season)` 计算季偏移——当 RSS 使用绝对编号时（如 S02E18 实为 S02E05），返回负偏移值（`-sum(prev_seasons_episodes)`）。

#### 主入口 `tmdb_parser(title, language, test)`（第 202-319 行）

搜索→筛选→详情→海报 LRU 缓存流程图：

```python
# Level 1 — 缓存检查
cache_key = f"{title}:{language}"
if cache_key in _tmdb_cache: return _tmdb_cache[cache_key]

# Level 2 — 搜索 TV 节目
async with RequestContent() as req:
    url = search_url(title)      # GET /3/search/tv
    contents = await req.get_json(url)

# Level 3 — 空格移除后重试（搜索含空格标题时常见）
if not contents:
    url = search_url(title.replace(" ", ""))
    contents_resp = await req.get_json(url)

# Level 4 — 筛选动画（genre id == 16）
for content in contents:
    if await is_animation(cid, language, req):
        matched_id = cid; break
if matched_id is None:
    _tmdb_cache[cache_key] = None; return None

# Level 5 — 获取详情 + 季信息
url_info = info_url(matched_id, language)
info_content = await req.get_json(url_info)

# Level 6 — 获取每季播出情况
episode_results = await asyncio.gather(*[
    get_season_episode_air_dates(matched_id, sn, language, req)
    for sn, _ in season_nums
])
```

**虚拟季检测（`detect_virtual_seasons`，第 101-137 行）：**

当同一 TMDB 季中存在 >6 个月的空播间隔时，标记为虚拟季分界点。如 `[1, 29]` 表示第 1 集到第 28 集为 part 1，第 29 集起为 part 2。

```python
for i in range(1, len(episodes)):
    days_diff = (episodes[i]["air_date"] - episodes[i-1]["air_date"]).days
    if days_diff > gap_days:          # 默认 gap_months=6 → ~180 天
        virtual_season_starts.append(curr_ep["episode_number"])
```

**季号提取（`get_season`，第 185-199 行）：**

排除无播出日期和"特别篇"的季，按播出日期降序排列，取最近一年内且有对应季号的季。无季号匹配则返回总季数。

**LRU 缓存：** `OrderedDict` 实现，上限 512 条，超过时淘汰最久未用的。

#### `get_aired_episode_count()`（第 140-182 行）

对比每集 `air_date` 与 `today`，统计已播出的集数。用于"Returning Series"类节目判断集号是否合理。

---

### `analyser/mikan_parser.py` — Mikan Project 爬虫

```python
async def mikan_parser(homepage):
    if homepage in _mikan_cache:
        return _mikan_cache[homepage]
    async with RequestContent() as req:
        content = await req.get_html(homepage)              # 获取 Mikan 页面 HTML
        soup = BeautifulSoup(content, "html.parser")
        poster_div = soup.find("div", {"class": "bangumi-poster"}).get("style")
        official_title = soup.select_one(
            'p.bangumi-title a[href^="/Home/Bangumi/"]'
        ).text
        official_title = re.sub(r"第.*季", "", official_title).strip()   # 移除"第2季"
        poster_path = poster_div.split("url('")[1].split("')")[0]
        poster_path = poster_path.split("?")[0]
        img = await req.get_content(f"https://{root_path}{poster_path}")
        poster_link = save_image(img, suffix)               # 保存到本地
        result = (poster_link, official_title)
        _mikan_cache[homepage] = result
        return result
```

通过解析 Mikan 番剧页面的 HTML 提取：
- `div.bangumi-poster` 的 `style` 属性中提取海报 URL
- `p.bangumi-title a[href^="/Home/Bangumi/"]` 提取官方标题（去除"第X季"尾缀）
- 海报下载后通过 `utils.save_image()` 缓存到本地

`_mikan_cache` 为内存字典缓存，无大小限制。

---

### `analyser/openai.py` — LLM 解析

#### `OpenAIParser` 初始化（第 36-75 行）

```python
def __init__(self, api_key, api_base, model, api_type, **kwargs):
    if api_type == "azure":
        self.client = AzureOpenAI(api_key, base_url=api_base, azure_deployment=..., api_version=...)
    else:
        self.client = OpenAI(api_key, base_url=api_base)
```

同时支持 OpenAI 和 Azure OpenAI。Azure 需要额外的 `deployment_id` 和 `api_version` 参数。

#### `parse(text, prompt, asdict)`（第 77-118 行）

```python
def parse(self, text, prompt=None, asdict=True):
    params = self._prepare_params(text, prompt or DEFAULT_PROMPT)
    with ThreadPoolExecutor(max_workers=1) as worker:
        future = worker.submit(self.client.beta.chat.completions.parse, **params)
        resp = future.result()
        result = resp.choices[0].message.parsed
```

**关键点：** 使用 `ThreadPoolExecutor` 将 OpenAI SDK 的同步调用放到异步上下文中运行。

**`_prepare_params()`（第 120-151 行）：**

```python
params = dict(
    model=self.model,
    messages=[
        dict(role="system", content=prompt),
        dict(role="user", content=text),
    ],
    response_format=Episode,     # Pydantic 模型作为结构化输出 schema
    temperature=0,                # 确定性输出
)
```

使用 OpenAI 的 [Structured Outputs](https://platform.openai.com/docs/guides/structured-outputs) 功能（`response_format` 参数），要求模型输出符合 `Episode` Pydantic schema。

**`Episode` schema（第 14-24 行）：**

```python
class Episode(BaseModel):
    title_en: Optional[str]
    title_zh: Optional[str]
    title_jp: Optional[str]
    season: str         # 注意：这里 season 是字符串，与 raw_parser 不同
    season_raw: str
    episode: str        # episode 也是字符串
    sub: str
    group: str
    resolution: str
    source: str
```

**DEFAULT_PROMPT（第 27-32 行）：**

标准的 system 角色提示词，要求模型从非结构化文本提取结构化 JSON 数据，不捏造信息。

---

### `analyser/bgm_parser.py` — Bangumi.tv 搜索

```python
async def bgm_parser(title):
    url = f"https://api.bgm.tv/search/subject/{title}?responseGroup=large"
    async with RequestContent() as req:
        contents = await req.get_json(url)
        return contents[0] if contents else None
```

极简实现——返回 Bangumi.tv 搜索结果的第一条。此函数在模块中**未被任何文件引用**，属于遗留代码。

---

### `analyser/bgm_calendar.py` — Bangumi.tv 放送日历

#### `fetch_bgm_calendar()`（第 10-40 行）

```python
async def fetch_bgm_calendar():
    async with RequestContent() as req:
        data = await req.get_json(BGM_CALENDAR_URL)   # GET https://api.bgm.tv/calendar
    items = []
    for day_group in data:
        weekday = day_group.get("weekday", {}).get("id") - 1  # 1-7 → 0-6 (Mon-Sun)
        for item in day_group.get("items", []):
            items.append({
                "name": item.get("name", ""),          # 日文标题
                "name_cn": item.get("name_cn", ""),    # 中文标题
                "air_weekday": weekday,
            })
    return items
```

Bangumi.tv 的 `/calendar` 返回按星期分组的当季放送列表。

#### `match_weekday(official_title, title_raw, calendar_items)`（第 43-88 行）

两级匹配策略：

**第一轮 — 精确匹配：**
1. `name_cn == official_title`（中文名精确匹配）
2. `name == title_raw 或 name == official_title`（日文名精确匹配）

**第二轮 — 子串匹配（至少 4 字符）：**
1. 中文标题互相包含
2. 日文标题互相包含

匹配逻辑中 `len >= 4` 阈值防止短词误匹配。

---

### `analyser/torrent_parser.py` — 种子文件路径解析

#### `torrent_parser()` — 缓存封装（第 73-93 行）

```python
cache_key = (torrent_path, torrent_name, season, file_type)
if cache_key in _parser_cache:
    _parser_cache.move_to_end(cache_key)
    return _parser_cache[cache_key]
result = _torrent_parser_impl(torrent_path, torrent_name, season, file_type)
_parser_cache[cache_key] = result
```

LRU 缓存 (`OrderedDict`)，上限 512 条。

#### `_torrent_parser_impl()` — 核心实现（第 96-138 行）

**第一步：** 取文件 basename

```python
media_path = get_path_basename(torrent_path)     # Path(torrent_path).name
```

**第二步：** 依次尝试 5 条正则规则（`COMPILED_RULES`，第 16-24 行）

```python
RULES = [
    r"(.*) - (\d{1,4}(?:\.\d{1,2})?(?!\d|p))(?:v\d{1,2})?(?: )?(?:END)?(.*)",
    r"(.*)[\[\ E](\d{1,4}(?:\.\d{1,2})?)(?:v\d{1,2})?(?: )?(?:END)?[\]\ ](.*)",
    r"(.*)\[(?:第)?(\d{1,4}(?:\.\d{1,2})?)[话集話](?:END)?\](.*)",
    r"(.*)第?(\d{1,4}(?:\.\d{1,2})?)[话話集](?:END)?(.*)",
    r"(.*)(?:S\d{2})?EP?(\d{1,4}(?:\.\d{1,2})?)(.*)",
]
```

支持含小数的集号（如 `48.5`）。

**第三步：** `get_group()` 从 group1 提取组名，`get_season_and_title()` 从余下部分提取季号。

**第四步：** 按 `file_type` 返回 `EpisodeFile` 或 `SubtitleFile`。

```python
if file_type == "media":
    return EpisodeFile(media_path, group, title, season, episode, suffix)
elif file_type == "subtitle":
    language = get_subtitle_lang(media_path)
    return SubtitleFile(media_path, group, title, season, language, episode, suffix)
```

#### `get_subtitle_lang()`（第 66-70 行）

```python
SUBTITLE_LANG = {
    "zh-tw": ["tc", "cht", "繁", "zh-tw"],
    "zh": ["sc", "chs", "简", "zh"],
}
```

通过文件名关键词判断字幕语言（繁/简）。

---

### `analyser/offset_detector.py` — 季/集偏移检测

#### `OffsetSuggestion` 数据类（第 13-19 行）

```python
@dataclass
class OffsetSuggestion:
    season_offset: int                    # 季偏移量
    episode_offset: int | None            # 集偏移量（仅有虚拟季时设置）
    reason: str                           # 人类可读原因
    confidence: Literal["high", "medium", "low"]
```

#### `detect_offset_mismatch()`（第 22-135 行）

**检测逻辑：**

```python
if parsed_season > tmdb_info.last_season:
    # RSS 季号超出 TMDB 最大季号 → 需要季偏移
    suggested_season_offset = tmdb_info.last_season - parsed_season
    target_season = parsed_season + suggested_season_offset

    if target_season in tmdb_info.virtual_season_starts:
        # 该 TMDB 季有虚拟季分割
        vs_starts = tmdb_info.virtual_season_starts[target_season]
        suggested_episode_offset = vs_starts[virtual_season_index] - 1
```

例如：字幕组将 28 集长篇按放送间隔分为 S1(1-28) 和 S2(29-)，但 TMDB 将其登记为单季 28 集。此时 `suggested_season_offset = 1 - 2 = -1`（将 S2 映射回 S1），`suggested_episode_offset = 29 - 1 = 28`（S2E01 → S1E29）。

**补充检查：** 当调整后的集号超出 TMDB 该季已播出集数时，根据 `series_status` 降低可信度（"Returning Series" 取 `medium`，其余 `high`）。

---

## 对外依赖

| 文件 | 导入 | 来源 |
|---|---|---|
| `title_parser.py` | `settings` | conf |
| `title_parser.py` | `Bangumi, Episode` | models |
| `openai.py` | `Bangumi` | models |
| `raw_parser.py` | `Episode` | models |
| `torrent_parser.py` | `EpisodeFile, SubtitleFile` | models |
| `tmdb_parser.py` | `TMDB_API` | conf |
| `tmdb_parser.py` | `RequestContent` | network |
| `tmdb_parser.py` | `save_image` | utils |
| `mikan_parser.py` | `RequestContent` | network |
| `mikan_parser.py` | `save_image` | utils |
| `bgm_parser.py` | `RequestContent` | network |
| `bgm_calendar.py` | `RequestContent` | network |

总依赖：`conf` + `models` + `network` + `utils`

---

## 内部依赖关系

```
parser/
├── __init__.py → title_parser.py
│
├── title_parser.py
│   ├── conf (settings)
│   ├── models (Bangumi, Episode)
│   ├── analyser/raw_parser.py  (raw_parser)
│   ├── analyser/tmdb_parser.py (tmdb_parser)
│   ├── analyser/mikan_parser.py (mikan_parser)
│   ├── analyser/openai.py      (OpenAIParser)
│   └── analyser/torrent_parser.py (torrent_parser)
│
├── analyser/__init__.py
│   ├── mikan_parser.py → network (RequestContent), utils (save_image)
│   ├── openai.py       → models (Bangumi)
│   ├── raw_parser.py   → models (Episode)
│   ├── tmdb_parser.py  → conf (TMDB_API), network (RequestContent), utils (save_image)
│   └── torrent_parser.py → models (EpisodeFile, SubtitleFile)
│
├── analyser/bgm_parser.py    → network (RequestContent)  【无人引用】
├── analyser/bgm_calendar.py  → network (RequestContent)
└── analyser/offset_detector.py → analyser/tmdb_parser.py (TMDBInfo)
```

---

## 消费方汇总

| 消费方 | 用途 |
|---|---|
| `rss/analyser.py` | `TitleParser` — RSS 条目解析为 Bangumi 对象 |
| `manager/renamer.py` | `TitleParser.torrent_parser` — 重命名时解析种子文件路径 |
| `manager/torrent.py` | `TitleParser` + `bgm_calendar` + `tmdb_parser` — 种子管理 |
| `core/offset_scanner.py` | `tmdb_parser` + `detect_offset_mismatch` — 季/集偏移自动检测 |
| `api/bangumi.py` | `tmdb_parser` + `detect_offset_mismatch` — 手动触发偏移检测 |
| `searcher/searcher.py` | `tmdb_parser` — 搜索时获取 TMDB 元数据 |

---

## 设计特点

1. **多策略解析**：正则（主力）+ LLM（备选）+ 多种 fallback 模式，覆盖各式字幕组命名风格。

2. **三语标题分离**：`name_process()` 通过 Unicode 范围自动区分中/日/英标题，配合 `settings.rss_parser.language` 选择优先语言。

3. **TMDB 缓存**：LRU 缓存（512 条）减少重复 API 调用；虚拟季检测解决字幕组分季与 TMDB 官方分季不一致问题。

4. **LLM 结构化输出**：使用 OpenAI `response_format` 参数 + Pydantic schema 确保模型输出符合预期结构。

5. **正则规则优先级**：`TITLE_RE` → `FALLBACK_EP_PATTERNS` 两级 fallback，覆盖 `- 01`、`[01]`、`第01话`、`EP01`、`02(57)` 等各种格式。

6. **季偏移自动检测**：`offset_detector` 对比 RSS 解析结果与 TMDB 数据，自动推荐季和集的偏移量。

7. **LRU 加速**：`tmdb_parser` 和 `torrent_parser` 均使用 `OrderedDict` LRU 缓存避免重复计算。

## 潜在问题

- `bgm_parser.py` 定义但**未被引用**（可能是未来功能或遗留代码）
- `OpenAIParser` 使用 `ThreadPoolExecutor` 运行同步 OpenAI SDK，线程池 `max_workers=1` 限制了并发
- `mikan_parser` 的 `_mikan_cache` 无大小限制，可能内存泄漏
- `raw_parser` 的 `PREFIX_RE` 移除"新番"类前缀的逻辑可能误删标题中的正常内容
- `torrent_parser` 的 `COMPILED_RULES` 不匹配纯数字开头的文件名（如 `01.mp4`）
- Mikan 爬虫强依赖 HTML 结构（特定 class 和 CSS selector），Mikan 改版后可能失效
