# mvanhorn/last30days-skill — 把「人+钱投票」编码进 Agent 调研技能的深度调研（v4.9.0 重写版）

> **调研时间**：2026-12-07 ｜ **编号**：#248 ｜ **Stars**：81,379⭐ ｜ **Forks**：7,569 ｜ **Open Issues**：53
> **许可证**：MIT ｜ **默认分支主语言**：Python ｜ **末次推送**：2026-12-06 ｜ **仓库**：https://github.com/mvanhorn/last30days-skill
> **本次为全文重写**：旧稿（2026-07-31，55,428⭐）把「14 平台 + BYOK」当结论；v4 之后项目已加入 library/watchlist/feed、三步 host-judged discovery、source_status 失败语义、daemon 线程预算修复，且出现一手安全扫描与免费层实测批评，旧稿核心信息量已被推翻。

## 📌 一句话定位

一个装进 Claude Code / Codex / Cursor / Grok 等 50+ Agent 宿主的**调研技能包**：`/last30days <话题>` 并行搜近 30 天的 Reddit / X / YouTube / TikTok / HN / Polymarket / GitHub 等源，按真实互动量（upvote、播放、赔率成交量）排序并由宿主模型合成带引用简报——宣传语是「Google 聚合编辑，它搜索人」。

## ⭐ 项目亮点（差异化）

1. **排序信号不是 SEO 而是「注意力+资金」**：README 明示 1,500 upvote 的 Reddit 帖 > 无人读的博客，$66K 成交量的 Polymarket 赔率 > 评论员猜测。这个信号体系是它与普通 AI 搜索最本质的区别。
2. **v4 从「一次性报告」变成「可订阅情报库」**：`--store` 写 SQLite + `watchlist.py` 定时跑 + `briefing.py` 日/周摘要 + `library feed` 生成 `index.html` / Atom `feed.xml` / 每篇简报页，并支持离线 `library search` 与「From your library」被动上下文。旧稿完全没有这条线。
3. **发现模式强制三步走（LAW 11）**：`--discover --nominate-only` → `--judgments <file>` → `--finalize [--angles <file>]`，由**宿主模型**命名话题、判垃圾、评分、写 podcast/X 文章角度，不需要外部评审 API；引擎页脚统计**不许模型改写**（LAW 5）。
4. **失败语义被写成契约**：`Report.source_status` 区分 `no-results`（干净零命中）与 `partial` / `rate-limited` / `auth-failed` / `unreachable` / `timeout` / `schema-drift` / `skipped-unconfigured`；SKILL.md 明令**不得**把后者说成「X/Reddit 上没人讨论」。这是「AI 不许把抓取失败编成结论」的可落地范本。
5. **把踩过的坑写成可检索的故障档案**：`docs/solutions/` 有带 frontmatter（symptom/root_cause/resolution/related PR）的复盘，例如「ThreadPoolExecutor 的墙钟预算是假的」——这类工程记忆比 README 的功能表更有复用价值。

## 🏗️ 项目架构全景

```
skills/last30days/
├── SKILL.md                       # Agent 面向 prose 契约（source of truth，v4.9.0）⭐
├── scripts/
│   ├── last30days.py              # 引擎主入口（--plan / --discover / --store / --emit / --preflight）
│   ├── watchlist.py / briefing.py # 定时订阅 + 日/周摘要（v4 新增）
│   ├── evaluate_search_quality.py # 自评脚本（2700+ tests 见 README/CONTRIBUTING）
│   └── lib/
│       ├── pipeline.py            # 检索/富化管线（43 万字符单文件，见口碑批评）
│       ├── backends.py / cluster.py / competitors.py
│       ├── chrome_cookies.py      # macOS Chromium cookie 解密（AES-128-CBC）
│       └── cookie_paths.py / sqlite_snapshot.py
├── references/                    # discovery / library-queue / agent-mode 等路由文档
CONCEPTS.md                        # Entity grounding / Confidence floor / Nothing-solid 词汇表
docs/solutions/                    # 结构化故障复盘（logic-errors 等）⭐
.claude-plugin/ .codex-plugin/ .grok-plugin/ .agents/   # 一仓四清单，指向同一 skills/
```

**执行链**：话题 →（host WebSearch 解析实体）→ `--plan -` 用 heredoc 传 JSON 计划 → 并行抓取 → entity grounding 过滤离题 → cluster 跨平台合并 → 互动量排序 → 模型按 LAW 1–11 合成 → 引擎页脚逐字透传 → 可选落 SQLite / 库索引 / Atom feed。

**定位纪律**：AGENTS.md 明确「这是 Agent Skills 包不是 CLI 工具，产品是斜杠命令，Python 是实现」；README 又承认 CLI 可用于脚本/开发。两者不矛盾，但解释了为什么大量工程复杂度藏在脚本里而用户只看到一个命令。

## 💡 应用场景与启发（重点章节）

**可用场景**：
- **会前尽调**：`/last30days Peter Steinberger` 给出对方近 30 天的 PR 速率、X 争论、播客字幕——LinkedIn 上过期的职位信息的对立面。
- **竞品/技术选型**：`A vs B` 并排对比；discovery 模式无话题时从 Reddit 分类榜 / HN front+best / Digg 提名「值得研究什么」，宿主写角度。
- **被动情报订阅**：`--store` + watchlist + Atom feed，把「每次手动问」变成「RSS 式推送」；README 挂了社区 feed 展示帖（Issue #532）。
- **投资/舆情情绪扫描**：社群互动 + Polymarket 赔率组合视角（注意：热≠对）。

**给同类需求的启发**：
1. **把「失败状态」做成一等公民**：`no-results` 与 `rate-limited/auth-failed/schema-drift` 必须分开，且模型输出契约里写死「不许把后者讲成没结果」。任何 Agent 包装外部数据源的项目，这一条比多接 5 个源更重要。
2. **契约层/引擎层/判断层三层分工**：SKILL.md 管模型行为（LAW 1–11）、Python 管确定性计算（检索/评分/页脚）、LLM 管判断（命名/筛垃圾/写角度）。旧稿只说「SKILL.md 与引擎有契约」，v4 已把契约细化到「页脚必须逐字透传」「最多六条引用行」「Polymarket 只报赔率与变化不报成交额」。
3. **保守退化的相关性过滤**：entity grounding 命中只按实体头词，未命中给决定性降权；失败方向是「不罚」而不是「埋掉正确内容」。做搜索空间归因/错题归因时，这类「过滤器退化方向声明」可直接复用。
4. **墙钟预算 ≠ 进程退出**：`docs/solutions/` 记录 ThreadPoolExecutor 的非 daemon worker 会在解释器退出时被 join，`as_completed(timeout=)` 只约束消费者、`cancel_futures=True` 只取消未启动任务、`shutdown(wait=False)` 不断开线程——最终改用 daemon threads + semaphore + monotonic deadline。**任何给 Agent 加「最多跑 N 秒」的项目都应检查这一陷阱**。
5. **隐私边界写进权限声明**：SKILL.md 的 Security & Permissions 明说 cookie 读取需 `AGENTCOOKIE=on` 或 `BROWSER_CONSENT`，`--preflight` 不读 cookie 值、不写文件、不跑研究；`--employer/--linkedin/--email` 会把姓名与公司发给 Deepline 并消耗额度。

## 🧠 核心源码解读（克制代码量）

### 1. SKILL.md 的 LAW 5 / LAW 11：模型不许改写引擎产物

```markdown
**LAW 5 - ENGINE FOOTER PASS-THROUGH. EVERY QUERY TYPE. EVERY RUN.**
Relay only the engine's fenced `text` footer block, fence included ...
Preserve its `✅ All agents reported back!` emoji tree, statistics, and lines ...
Never invent a footer, saved path, source line, or replacement `## Notable Stats` block.

**LAW 11 - YOU ARE THE JUDGE. THE THREE-COMMAND DISCOVERY PROTOCOL IS MANDATORY...**
Run `--discover --nominate-only`, then `--discover --judgments <file>`,
then `--discover --finalize [--angles <file>]`.
```

这不是提示词修辞而是输出契约：统计数字只允许来自引擎，宿主只能贡献判断（命名/筛选/角度）。对比多数「让 AI 自己写研究报告」的项目，这里把**可审计性**放在了流畅度之前。

### 2. source_status 的失败语义（SKILL.md 第 183 行）

```text
`no-results` means clean completion with zero matches.
`partial`, `rate-limited`, `auth-failed`, `unreachable`, `timeout`,
`schema-drift`, `skipped-unconfigured`, and `error` do not establish
that a source was quiet. Never say "nothing on X/Reddit/YouTube" for those states.
```

页面脚注只有计数、没有结果状态；`doctor` 预测配置健康，`source_status` 报告本次运行，`doctor --postmortem` 从上次缓存读真实结果。三者分离避免了「配置看起来正常 → 就说平台没内容」的推断链。

### 3. chrome_cookies.py：不用第三方库解密 Chromium cookie

```python
CHROME_SALT = b"saltysalt"; CHROME_IV = b" " * 16
# PBKDF2(Keychain passphrase, saltysalt) -> 16B AES key
decrypted = _decrypt_aes128_cbc(ciphertext, aes_key, CHROME_IV)
# Chrome 130+ (db_version >= 24): strip 32-byte SHA-256 prefix
if db_version >= 24 and len(decrypted) >= 32:
    decrypted = decrypted[32:]
```

实现包含纯 Python AES-128-CBC 与 CommonCrypto 双路径、SQLite 快照复制（`-wal/-shm/-journal` 一并处理）、临时副本权限收紧，并覆盖 Chrome/Brave/Edge/Vivaldi/Opera/Arc/Dia。值得学的不是「绕过 API 收费墙」的做法，而是**把凭据读取做成可审计、可 opt-in、带平台版本适配**的工程纪律。

### 4. 预算修复（docs/solutions/…non-daemon-executor-threads…）

```python
# 反例：看起来有预算，实际只约束消费者
for future in as_completed(futures, timeout=budget_seconds): ...
executor.shutdown(wait=False, cancel_futures=True)   # 已在跑的 worker 不受影响
# 正解：daemon threads + semaphore 限并发 + queue 收结果 + monotonic deadline
```

该缺陷由 PR #816 的 Greptile P1 审查发现、v3.14.0 修复；单元测试全绿却漏掉进程生命周期行为——「结果导向测试碰不到进程退出路径」是很有价值的测试盲区案例。

## 🌐 全网口碑画像

- **智柴网《它 6 万 star，但被另一家 AI 平台判为「危险」》**（https://zhichai.net/topic/178634371?dynamic=1）：作者实机跑后称「号称免费 20 源，开箱只有 5 源能跑（reddit / HN / Polymarket / GitHub / grounding），11 源要 key、4 源要 CLI」，并称 `SKILL.md` frontmatter 的 `primaryEnv: SCRAPECREATORS_API_KEY` 指向收费服务；一次「研究 last30days 本身」的 110 条 Reddit 候选中仅 3 条拿到真实 upvote（2.7%）。这是**单一第三方实测**，与本报告读到的当前 SKILL.md（v4.9.0 已把 optionalEnv 展开、primaryEnv 仍为 SCRAPECREATORS_API_KEY）方向一致，但「2.7%」不可当作项目整体指标。
- **智码视界（alishangtian）长评**（https://alishangtian.com/article/user-8aa54aa555）：肯定「契约管行为、引擎管计算、LLM 管判断」与 11 条输出铁律；同时点名 `pipeline.py` 单文件 43 万字符、`lib` 超两百万字符导致贡献者上手成本高，前三贡献者占绝大多数提交；指出自动重排会拾取 shell 里的 `OPENAI_API_KEY` 把主题与候选摘要外发，隐私敏感用户需显式配置本地重排；并说明项目**没有公开检索质量 benchmark**（`evaluate_search_quality.py` 是自评脚本）。
- **Trending Reader / ssna 评测**（https://ssnai.com/mvanhorn_last30days-skill.html）：README 提到 2,700+ tests、175 merged PRs、15 releases，但没有吞吐量、隔离模型、服务端部署架构或 SLA；结论「不一定适合高并发、多租户、强 SLA 的企业级数据平台」。
- **52okp 上手笔记**（https://52okp.com/2652.html）：提醒「聚合全网讨论」是宣传口径，中文覆盖默认有限，需显式 `--search juejin` / `INCLUDE_SOURCES=juejin` 开掘金；强调简报是「可验证的线索清单」而非结论。
- **quibbler 解析**（http://quibbler.cn/post/1940）：梳理围墙花园现状（Google 不索引 Reddit 评论与 X 帖、ChatGPT 有 Reddit 合作但无 X/TikTok、Gemini 有 YouTube 无 Reddit、Claude 原生均不接入），解释项目为何选择「跨平台桥接」而非「再造搜索引擎」。
- **一手 Issue**：
  - [#1351](https://github.com/mvanhorn/last30days-skill/issues/1351)（2026-10-31，open）：ChatGPT Work 安装被拒「skill did not pass the safety scan」，用户明确说不是断言项目不安全，但拒绝信息未指明文件/行为——宿主平台安全扫描成为技能分发的新型不确定性。
  - [#1816](https://github.com/mvanhorn/last30days-skill/issues/1816)（2026-12-03，open）：`--discover --days=0 --mock --emit=json` 静默把窗口改成 30 天；命令退出 0，JSON 报 `window_days: 30`——「今天趋势」请求可能返回旧话题。
  - [#1787](https://github.com/mvanhorn/last30days-skill/issues/1787)：Windows 上 Reddit 会话失效，Python requests 403 而同 cookie 的 curl 成功；[#1823](https://github.com/mvanhorn/last30days-skill/issues/1823)：X 后端对多词主题用整串精确短语查询导致 0 结果。

## ⚔️ 竞品对比 + 核心研判

| 维度 | last30days | Perplexity | ChatGPT Search | 单点技能（humanizer 等） |
|------|-----------|-----------|----------------|--------------------------|
| 排序信号 | 真实互动 + 赔率成交量 | 网页相关性/编辑信号 | 合作源内检索 | 无 |
| 平台覆盖 | 10+ 源，需 key/CLI 解锁 | 网页为主 | Reddit 合作，X/TikTok 缺 | 单平台 |
| 运行位置 | 用户自己的 Agent 内 | SaaS | SaaS | 用户 Agent 内 |
| 时间窗口 | 强制近 30 天 | 不保证新鲜度 | 不保证 | 视实现 |
| 历史沉淀 | SQLite + library + Atom feed | 无本地库 | 无 | 无 |

**核心研判**：
- **它的真护城河不是「能搜 20 个平台」，而是把调研流程写成了可审计契约**：LAW 5 页脚逐字透传、LAW 9 引用社区原话、source_status 失败语义、三步 discovery 协议——这些让模型输出「可重跑、可核对、不许编」。这正是一般「AI 调研工具」最缺的部分。
- **最大风险恰是营销口径与实机覆盖的落差**：免费层能跑几源、upvote 数据完整率、宿主安全扫描是否放行，都决定新手第一印象；61K→81K star 的增长速度远高于工程质量稳定性。
- **适用边界**：适合「近 30 天社群动态」的线索发现与人物/公司尽调；**不适合**当作事实裁决器、企业级多租户数据平台或长期趋势研究（窗口天然看不见经典文献）。
- **可复制形态**：把本项目看成「Agent Skill = 数据源桥接器 + 审计契约」，可以做出论文版（arXiv/Semantic Scholar）、财报版（SEC/公告）、本地生活版（点评/小红书）的同类技能，但必须同时复制失败语义与引用纪律，否则只剩抓取脚本。

## 📂 关键文件路径速查

| 路径 | 作用 |
|------|------|
| `skills/last30days/SKILL.md` | v4.9.0 契约，LAW 1–11 / 三步 discovery / 权限边界 ⭐⭐ |
| `skills/last30days/scripts/last30days.py` | 引擎入口（`--plan -`、`--discover`、`--store`、`--emit`、`--preflight`） |
| `skills/last30days/scripts/lib/pipeline.py` | 检索与富化管线，43 万字符单文件（口碑批评点） |
| `skills/last30days/scripts/lib/chrome_cookies.py` | macOS Chromium cookie 解密，AES-128-CBC + v10 前缀处理 ⭐ |
| `skills/last30days/scripts/lib/cluster.py` | 跨平台同源事件合并 |
| `skills/last30days/scripts/watchlist.py` / `briefing.py` | 定时订阅与日/周摘要（v4 新能力） |
| `CONCEPTS.md` | Entity grounding / Confidence floor / Nothing-solid 词汇表 |
| `docs/solutions/logic-errors/non-daemon-executor-threads-defeat-wall-clock-budget.md` | 墙钟预算陷阱复盘 ⭐ |
| `.claude-plugin/` `.codex-plugin/` `.grok-plugin/` `.agents/` | 一仓四清单，多 Harness 分发 |
