# D4Vinci/Scrapling 深度调研

> 调研日期：2026-12-11 ｜ 仓库：https://github.com/D4Vinci/Scrapling ｜ 实时星标：**108,901**（Forks 11,467 / Open Issues 19）
> 许可：BSD-3-Clause ｜ 主语言：Python ｜ 默认分支：main ｜ 最后推送：2026-12-08（活跃）｜ 首次创建：2024-10-13
> 本次为**全文重写**：旧稿（2026-11-03，92.6k⭐）源码仅一段 `Fetcher.get()` 公开 API 示例、口碑零可点击外链，未触及任何内部实现。本版实读 6 个核心源文件 + 抓取 25 条一手 Issue + 5 个第三方来源。

---

## 一、项目定位（一句话）

Scrapling 是一个**把「静态请求 / 隐身浏览器 / 自适应解析 / 并发爬虫」收进同一个 Python 库**的现代抓取框架，核心卖点是**网站改版后选择器失效时靠结构相似度自动找回元素（Adaptive Parsing）**，并原生提供 MCP server + Agent Skill 让 AI Agent 把「浏览+抽取」当工具调用。

---

## 二、项目亮点（差异化，开篇先看）

1. **自适应解析（Adaptive Parsing）是真正护城河**：记录目标元素在 DOM 树中的拓扑特征（父节点标签分布、兄弟节点数量/类型、文本统计轮廓），改版后用相似度打分自动重定位——第三方实测对轻微 DOM 漂移容忍度约 85%（`altsol.tw`），但一手 Issue #574 承认目标元素被删除时在结构相似元素上只有 **47–69%** 准确率（已修）。
2. **三层 Fetcher 覆盖静态到动态**：`Fetcher`（基于 httpx，HTTP/3 + TLS 指纹模拟）→ `StealthyFetcher`（浏览器指纹随机化，过 Cloudflare/Akamai）→ `DynamicFetcher`（完整 Playwright 渲染、执行 JS、拦截 XHR）；Spider Engine 支持 Multi-Session，只对需要渲染的页面启动浏览器。
3. **内置 Cloudflare Turnstile/Interstitial 求解器**（`_stealth.py`，约 40KB）：基于 **patchright**（Playwright 的 stealth fork）实现，三态识别（embedded / non-interactive / interactive）+ 类人化点击延迟与坐标微抖动，这在开源爬虫库里是稀缺能力。
4. **生产级 Spider Engine**：AutoThrottle 按响应延迟动态调整每域名 delay、断网可 checkpoint 暂停/恢复（pickle 原子落盘）、代理轮换可插拔策略 + 线程安全、七类代理错误识别。
5. **Agent-native**：MCP server（`/mcp`）+ 官方 Agent Skill + CLI + 交互 shell，让框架可被 LLM 编排；也因此暴露了新的攻击面（见 §六 Issue #616）。

---

## 三、核心架构（克制呈现）

`scrapling/` 包按「抓取 → 引擎 → 解析 → 爬虫 → AI/集成」分层（真实树 886 项）：

```
scrapling/
  fetchers/     requests.py / stealth_chrome.py        两类抓取器
  engines/      static.py / _browsers/（_stealth/_page/_network/_remote）
                toolbelt/（fingerprints / proxy_rotation / navigation / convertor）
  core/         shell.py / storage.py / translator.py / mixins.py / ai/（server.py + snapshot_search）
  parser.py     60KB 解析核心：CSS/XPath/文本/正则 + 自适应重定位 + 干净 Markdown
  spiders/      engine / scheduler / checkpoint / throttle / proxy / robotstxt / templates/
  cli.py        agent-skill/   integrations/
```

**数据流**：`Fetcher.get(url)` 统一入口 → 返回支持 `.css()/.xpath()` 链式抽取的 Response → 需要渲染/过盾时切 StealthyFetcher/DynamicFetcher → Spider 层负责调度、限速、断点、导出。关键设计是**「抓取器」与「引擎/解析/爬虫」解耦**：新增一种后端只需加一个 fetcher，业务层 API 不变。

---

## 四、应用场景与启发（重点章节）

- **反爬 + 高频改版站点**：自适应解析 + 隐身浏览器把「页面一改就挂 / 五秒盾卡死」两个痛点一起缓解。适合电商价格监控、舆情聚合、竞品页面追踪这类"目标不稳定"的采集。
- **给 AI 数据管线喂料**：MCP server + Agent Skill + `clean Markdown` 输出，让 LLM agent 把「浏览+抽取」当工具调用，直接喂 RAG。这是**把工具 Agent-native 化**的标准姿势，值得任何想被 AI 编排的 SaaS 借鉴。
- **架构启发（可复用）**：
  1. **fetcher 解耦**：把「怎么把页面拿回来」与「怎么抽数据」分层，新增后端零成本。
  2. **AutoThrottle 的公平性约束**（见 §五）：限速算法里用 `max(..., current_delay)` 明确"封禁永不加速"，这是反爬对抗里容易被忽略的正确性细节。
  3. **checkpoint 的原子落盘 + 失败清理**：长任务容错的标准工程做法，可直接抄到任何批处理/爬虫系统。
  4. **为 Agent 暴露能力的同时做威胁建模**：Scrapling 的 MCP 路径遍历漏洞（§六）是所有"给 Agent 开文件/命令能力"的工具的前车之鉴。

---

## 五、源码深度解读（实读 6 个核心文件）

**1) AutoThrottle（`spiders/throttle.py`，限速正确性）**
按延迟反馈调整每域名 delay，核心公式与"永不加速"约束：

```python
BLOCK_BACKOFF_FACTOR = 2.0
target_delay = latency / self.target_concurrency          # 目标并发下的期望延迟
new_delay = max((current_delay + target_delay) / 2, target_delay)  # 与当前值取均值
if not ok:                                                # 被封禁时
    penalty = retry_after if retry_after is not None else current_delay * BLOCK_BACKOFF_FACTOR
    new_delay = max(new_delay, penalty, current_delay)     # 封禁永不使 delay 下降
new_delay = min(max(new_delay, floor), self.max_delay)     # 夹在 spider 自设 floor 与 max 之间
```

`parse_retry_after()` 同时支持**秒数**与 **HTTP-date**（用 `email.utils.parsedate_to_datetime`，无时区时按 RFC 9110 §5.6.7 补 UTC），解析失败返回 `None` 而非抛错——这是把 RFC 细节落到代码的教科书写法。

**2) Cloudflare 求解器（`engines/_browsers/_stealth.py`，约 40KB）**
`_cloudflare_solver()` 的三态处理 + 类人化交互（每个细节都在对抗机器人检测）：

```python
# 5 秒 deadline + 51 次轮询，每 5 次才重新检测一次页面内容
deadline = monotonic() + 5
for poll in range(51):
    if not poll % 5 or monotonic() >= deadline:
        challenge_type = self._detect_cloudflare(ResponseFactory._get_page_content(page))
    ...
# checkbox 点击：随机延迟 100-200ms 模拟人类
iframe.locator('input[type="checkbox"]').click(timeout=10000, delay=randint(100, 200))
# 手动勾选坐标：在 bounding box 上加 26-28 / 25-27 px 微抖动
captcha_x, captcha_y = outer_box["x"] + randint(26, 28), outer_box["y"] + randint(25, 27)
page.mouse.click(captcha_x, captcha_y, delay=randint(100, 200), button="left")
```

求解失败时以 `_attempts + 1` 递归重试，上限 `__CF_MAX_SOLVE_ATTEMPTS__`，超限则原样返回页面。底层用 `patchright.sync_api`（非标准 Playwright），从依赖层就把自动化痕迹抹掉。

**3) Checkpoint（`spiders/checkpoint.py`，断点续爬）**
`CheckpointData` 存 `requests` 列表 + `seen` 字节集合（去重 URL 的哈希），落盘用 pickle 最高协议 + 临时文件原子替换 + 异常清理：

```python
temp_path = self._checkpoint_path.with_suffix(".tmp")
serialized = pickle.dumps(data, protocol=pickle.HIGHEST_PROTOCOL)
async with await anyio.open_file(temp_path, "wb") as f:
    await f.write(serialized)
await temp_path.replace(self._checkpoint_path)   # 原子替换，防半写文件
except Exception:
    if await temp_path.exists(): await temp_path.unlink()  # 失败清理
```

`load()` 在解析失败时 "starting fresh" 返回 `None` 而非崩溃——容错优先于数据完整。注意 pickle 载体意味着 checkpoint 文件**不可跨不可信来源加载**（反序列化风险）。

**4) ProxyRotator（`engines/toolbelt/proxy_rotation.py`，代理轮换）**
线程安全（ threading.Lock 包住策略调用）、`__slots__` 省内存、以 `server|username` 作 O(1) 索引键；`_PROXY_ERROR_INDICATORS` 收录 7 类错误特征（`net::err_proxy` / `net::err_tunnel` / `connection refused/reset/timed out` / `failed to connect` / `could not resolve proxy`）用于区分"代理挂了"与"目标站拒绝"。

**5) Adaptive Parsing（`parser.py`，60KB 核心）**
基于结构拓扑相似度的模糊定位：记录父层标签分布、兄弟节点数量/类型、文本统计轮廓，改版后打分选最匹配节点。一手 Issue #588 新增 "opt-in text floor"（自适应重定位的文本相似度下限），#574 是准确性核心争议（见 §六）。

---

## 六、社区口碑画像（5 个真实来源 + 一手 Issue）

**第三方评测（均标注单一来源口径）**
- [altsol.tw《從零搭建生產級爬蟲》](https://altsol.tw/scrapling-vs-scrapy-playwright-web-scraping-selection)：三层 Fetcher 架构详解，实测对轻微 DOM 漂移容忍度约 **85%**，认为"AI 输出就就绪度"是 Scrapling 相对 Scrapy/Playwright 的领先点。
- [six.club《让反爬系统看不见你》](https://six.club/article/45373)：以"58k star、日增 1486"记录早期热度（注：当前已 108.9k，数字过时），定位为 Scrapy(太重)/BS4(只是解析器)/Playwright(像操作浏览器) 之间的"聪明中间层"。
- [foreverwebs.com](https://foreverwebs.com/blog/what-is-scrapling-python-web-scraping)：给出选型分工表——BS4 入门、Scrapy 大规模稳定、Playwright 浏览器自动化、Scrapling 少换工具+常遇改版；pypistats 近 30 天下载 BS4≈2.9 亿 / Scrapy≈430 万 / **Scrapling≈92 万**；明确质疑 README 的"解析快数百倍"跑分（测的是 5000 嵌套元素解析，非真实爬虫瓶颈）。
- CSDN《Scrapling 与 Playwright 对比》（搜索结果未返回文章直链，据搜索摘要）：拆解"784 倍"是对标 BeautifulSoup 的 HTML 解析速度而非总体爬取；自建 4 核 8G 实测静态页 Scrapling 约 Playwright 5–10 倍速度、内存峰值 45MB vs 350MB；提醒轻量渲染内核对 WebSocket/WebGL/Canvas 有上限，复杂场景仍需完整浏览器。
- `altsol.tw/day6`：Spider Engine checkpoint 支持 SQLite/PostgreSQL/Redis 存状态，第 8 万页崩溃可从断点恢复。

**一手 Issue（最高价值，来自真实抓取）**
- **#616 MCP server 路径遍历（安全）**：`browser_save_state` / `browser_load_state` 两个 MCP 工具存在路径遍历，可任意覆盖宿主机文件并劫持会话状态——这是"给 Agent 暴露文件能力"的典型攻击面，值得所有 MCP 工具作者警惕。
- **#574 自适应重定位准确性**：目标元素被删除后，在结构相似元素上得分仅 **47–69%**（已 closed 修复）；#588 随后加入 opt-in text floor。
- **#524 Cloudflare 求解器性能**：点击后 `_wait_for_networkidle(page)` 无 timeout，每次尝试浪费约 60 秒（已 closed）——与 §五代码里带 timeout 的版本对照，说明这段是近期才修的。
- 其他活跃 issue：#611 自适应开启时逗号分隔选择器返回重复项、#617 `find_all()` 对 tag 名迭代器抛 TypeError、#599 `find_similar` 对相同属性值跳过 SequenceMatcher 的性能优化。

---

## 七、竞品对比 + 核心研判

| 维度 | Scrapling | Scrapy | Playwright | requests+BS4 |
|---|---|---|---|---|
| JS 渲染 | ✅ 三层 Fetcher | 需插件 | ✅ 全浏览器 | ❌ |
| 自适应解析 | ✅ 结构相似度 | ❌ | ❌ | ❌ |
| Cloudflare 求解 | ✅ 内置 | 弱 | 需 stealth | ❌ |
| 大规模爬取 | ✅ Spider+AutoThrottle | ✅ 王者 | 中 | ❌ |
| 断点续爬 | ✅ checkpoint | 需扩展 | ❌ | ❌ |
| Agent/MCP 入口 | ✅ | ❌ | ❌ | ❌ |
| 许可 | BSD-3-Clause | BSD | Apache-2.0 | 混合 |

**核心研判**
- ✅ **价值**：不是某单点替代品，而是"想做网页数据抽取的统一工具箱"。自适应解析 + Agent-native 入口是差异化护城河，三层 Fetcher + 生产级 Spider Engine 让它能从脚本平滑长成系统。最适合目标站点常改版/有反爬、且希望把抽取喂给 AI agent 的团队。
- ⚠️ **风险**：①自适应解析准确性在目标被删时仍不完美（官方自己打分 47–69%）；②MCP 路径遍历暴露 Agent 化工具的安全代价；③轻量渲染内核对 WebSocket/WebGL/Canvas 有上限，复杂场景仍需退回完整浏览器；④"解析快数百倍"是特定 benchmark，不可当通用结论。
- 🔮 **趋势**：从"爬虫库"向"Agent 数据获取层"演进（MCP + Agent Skill + AI 辅助解析目录 `core/ai/`）。这类"可被智能体编排的数据工具"会随 Agent 生态扩张而受益，但其安全边界（路径遍历、pickle 反序列化）也会同步放大，选型时必须一并评估。

---

## 八、关键文件路径速查

| 路径 | 作用 |
|---|---|
| `scrapling/parser.py`（60KB） | 解析核心：CSS/XPath/文本/正则 + 自适应重定位 + Markdown |
| `scrapling/fetchers/requests.py` / `stealth_chrome.py` | 静态/隐身两类抓取器 |
| `scrapling/engines/_browsers/_stealth.py`（40KB） | Cloudflare 求解器 + patchright 隐身会话（核心亮点） |
| `scrapling/engines/toolbelt/proxy_rotation.py` | 代理轮换（线程安全 + 7 类错误识别） |
| `scrapling/engines/toolbelt/fingerprints.py` | 浏览器指纹模拟 |
| `scrapling/spiders/throttle.py` | AutoThrottle 限速（Retry-After / 永不加速约束） |
| `scrapling/spiders/checkpoint.py` | 断点续爬（pickle + 原子替换） |
| `scrapling/spiders/engine.py` / `scheduler.py` | Spider 调度引擎 |
| `scrapling/core/ai/` | AI 辅助解析 / snapshot search / MCP server |
| `AI_POLICY.md` | 合规边界（公开非个人数据、尊重 robots、不绕登录/付费墙） |
