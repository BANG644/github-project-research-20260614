---
title: firecrawl/firecrawl 深度调研
date: 2026-12-12
stars: 219393
forks: 11563
license: AGPL-3.0
language: TypeScript + Rust native core
created: 2024-04-15
pushed: 2026-12-11
source: https://github.com/firecrawl/firecrawl
status: 已 Star
type: AI 联网基础设施 / Web 数据 API
---

# 🔬 firecrawl/firecrawl — 全方位深度调研

> 调研日期：2026-12-12 ｜ 星标：219,393 ⭐（旧稿 140,338，暴涨 79K，已过时）｜ Fork：11,563 ｜ 协议：**AGPL-3.0** ｜ 默认分支：main ｜ 实时状态：极活跃（pushed 2026-12-11）｜ Open Issues：918
>
> ⚠️ **本次为全文重写旧账（#128）**：旧稿（2026-06-28）把 Firecrawl 描述成 TypeScript 多引擎爬虫 + 异步任务，源码章节读的是 `scrapeURL/engines/index.ts`。而 2026 下半年项目最重要的架构动作——**新增 Rust 原生核心（`firecrawl-core`：URL 过滤/robots.txt/sitemap 解析/零数据保留遥测/类型状态宏）+ NuQ（"Nuq" 队列）原生 worker**——旧稿完全没有。本稿以真实 Rust 源码、一手 Issue 与第三方定价/许可核查重建。

## 📌 一句话定位

**给 AI Agent 用的"网页知识基础设施"**——把任意网页/整站转成 LLM 直接可用的 Markdown 或结构化 JSON，通过统一 API 提供 scrape / crawl / search / interact / parse / monitor 能力，并托管 MCP server 让 Agent 自接入。云版本 + AGPL-3.0 开源自托管双轨。标语已从"爬虫 API"升级为"knowledge infrastructure to make your agents smarter"。

## ⭐ 项目亮点（差异化，README 之外）

1. **Rust 原生核心已落地**：`apps/api/native/crates/firecrawl-core/`（含 `crawler.rs` 46KB、`parsers/`、`telemetry/`）+ `firecrawl-kinded-macro`，把 URL 过滤、robots.txt、sitemap 解析、PDF 解析（Issue #4961 把 FirePDF 移植到 Rust parser）、ZDR 遥测下沉到 Rust，通过 NAPI 暴露给 Node 层。这是从"TS 爬虫"到"Rust 内核 + TS 编排"的架构升级。
2. **零数据保留（ZDR）做进遥测层**：`telemetry/zdr.rs` 定义 `zero_data_retention` 字段/span 属性，用 `ZdrLayer`/`ZdrContextMarker` 让采样器即使遇到缺失属性的 span 也能丢弃——把"合规承诺"变成代码里的强制机制。
3. **Kinded 类型状态宏**：`#[kinded(noun="parser")]` 把 enum 变成带判别式的 tagged union，自动派生 `Kinded`/`Serialize`/`Deserialize`/`ts_rs::TS`，并给 `KindedSet` 挂类型化 option 访问器——**Rust 类型定义自动生成 TS 类型**，是跨语言 API 一致性的一手工程解法。
4. **默认输出即 LLM-ready**：Markdown 默认、JSON 结构化（+4 credits），官方称比原始 HTML 省 67% token；keyless 模式无需账号/API key 即可试 scrape/search/interact。MCP 安装量 40 万+（旧稿数据，当期以官网为准）。
5. **NuQ 队列 + 原生 worker**：一手 Issue #6096（open）"add firecrawl-worker with a NuQ prefetch role"、#1984 "nuq"，说明原生层正把任务队列/prefetch 也搬进 Rust。

## 🏗️ 核心架构全景

```
firecrawl/  (1572 文件)
├── apps/
│   ├── api/                   主服务（TypeScript + native/ Rust）
│   │   ├── native/crates/
│   │   │   ├── firecrawl-core/        ← Rust 原生核心（本次重点）
│   │   │   │   ├── crawler.rs          URL 过滤/robots/sitemap/深度/作用域
│   │   │   │   ├── parsers/{pdf,document}.rs
│   │   │   │   ├── telemetry/{zdr,propagation,properties,scope}.rs
│   │   │   │   ├── types/{kinded,input,context,error,...}.rs
│   │   │   │   └── napi_exports/        ← 暴露给 Node 的绑定
│   │   │   └── firecrawl-kinded-macro/  ← #[kinded] 过程宏
│   │   └── src/                        路由/控制器/v1+v2 API/auth/billing
│   └── …                       web/dashboard 等
├── skills/ firecrawl-skills/ firecrawl-cli-skills/  Agent Skill 与 CLI
├── firecrawl-workflows/       工作流编排
├── examples/ (154) / img/ / .github/
├── AGENTS.md SELF_HOST.md docker-compose.yaml LICENSE README.md
```

架构判断：**"TS 编排层 + Rust 计算内核"**——TS 负责 API 路由、鉴权、计费、任务编排；Rust 负责 URL/robots/sitemap/PDF 这些高频、可并行、需要严格语义的纯计算。Issue #6058/#6054（"complete modular service architecture"、"extract limits, jobStore, auth, billing module slots"）显示 TS 侧也在做模块化服务拆分，与 native 层分工渐清。

## 💡 应用场景与启发（重点章节）

**典型场景**：AI Agent / Deep Research 抓外部资料；RAG 知识库从任意 URL 灌数据；竞品/价格/工单监控；让 AI 登录并操作需要交互的页面（`/interact`）；本地 PDF/Word/Excel 转 Markdown 进 LLM。

**四点真启发**：

1. **"把策略逻辑下沉到原生层"的边界选择**：URL 是否该抓、robots.txt 怎么解、sitemap 嵌套几层、URL hash 是否算路由——这些看似简单的判断，在百万级页面上就是性能与正确性的关键。Firecrawl 用 Rust 实现并用 NAPI 暴露，让 TS 只做编排。做大规模爬虫/ETL 时，这个"计算密集部分下沉"的边界值得参考。
2. **跨语言类型一致性用代码生成解决**：`#[kinded]` 宏同时生成 Rust 判别式与 TS 类型（`ts_rs::TS`），避免"Rust 加了一个 variant，TS 忘了改"的经典 bug。这是所有"多语言 SDK + 统一 schema"项目的解题思路。
3. **合规承诺要能被执行才叫机制**：ZDR 不是写在隐私政策里，而是做成 span 属性 + 采样器层——即使调用方忘了打属性，marker 也能让 span 被丢弃。把"不记录数据"从约定变成强制，这是工程化的合规。
4. **keyless 模式的产品价值**：无账号/API key 即可试用 scrape/search/interact，把"接入摩擦"降到零——对想让 Agent 自动发现并接入你的 API 的场景（MCP），这是很实际的卡位。

## 🧠 核心源码深度解读（真实 Rust 源码，非示意骨架）

> 以下均来自 2026-12-11 main 分支真实文件，代码经节选（保留关键行）。

### §1 爬取作用域与 URL 深度（`apps/api/native/crates/firecrawl-core/src/crawler.rs:143-222`）

Rust 端显式复刻 TS 的 `getCrawlScope()`（注释："Keep in sync with getCrawlScope() in apps/api/src/lib/crawl-scope.ts"）——这是双实现项目的典型约束：

```rust
struct CrawlScope { prefix: String, exact: Option<String> }

fn crawl_scope(initial_url: &Url) -> CrawlScope {
  let path = initial_url.path();
  if path.ends_with('/') {
    let trimmed = path.trim_end_matches('/');
    if trimmed.is_empty() { return CrawlScope { prefix: "/".into(), exact: None }; }
    return CrawlScope { prefix: format!("{trimmed}/"), exact: Some(trimmed.into()) };
  }
  let last_slash = path.rfind('/').map_or(0, |i| i + 1);
  if DOCUMENT_SEGMENT.is_match(&path[last_slash..]) {   // URL 末段像 .pdf/.html 等文档
    return CrawlScope { prefix: path[..last_slash].into(), exact: None };
  }
  CrawlScope { prefix: format!("{path}/"), exact: Some(path.into()) }
}

fn is_within_crawl_scope(path: &str, scope: &CrawlScope) -> bool {
  scope.exact.as_deref() == Some(path) || path.starts_with(&scope.prefix)
}

fn get_url_depth(path: &str) -> u32 {
  path.split('/').filter(|s| !s.is_empty() && *s != "index.php" && *s != "index.html").count() as u32
}
```

两个细节：① `exact` 同时保留"目录自身"与"`prefix` 以斜杠结尾"，避免 `/blog` 被 `/blog2` 误纳入——这是爬虫作用域的经典 off-by-one；② 深度统计显式忽略 `index.php`/`index.html`，让"带 index 的等价 URL"深度一致。

`no_sections()` 对 `#` fragment 的判断也不是"有 # 就丢"：`hash_part.len() > 1 && hash_part.contains('/')` 才视为路由（如 `/page#/detail` 保留），否则当锚点丢弃。

### §2 robots.txt 解析的双 UA 回退（`crawler.rs:281-293`）

```rust
if ignore_robots_txt || robots_txt.is_empty() { /* 允许 */ }
if let Some(ua) = robots_user_agent {
  return Robot::new(ua, robots_txt.as_bytes()).ok();
}
Robot::new("FireCrawlAgent", robots_txt.as_bytes()).ok()
  .or_else(|| Robot::new("FirecrawlAgent", robots_txt.as_bytes()).ok())
```
用 `texting_robots::Robot`；默认先试 `FireCrawlAgent`，再回退大小写变体 `FirecrawlAgent`——因为站点 rule 里的 UA 名大小写不统一，这是一个很具体的实战补丁。

### §3 Kinded 宏：一份 enum 生成 Rust/TS 两侧类型（`firecrawl-kinded-macro/src/lib.rs`）

```rust
/// Turns an enum into a `Kinded` tagged union: derives its discriminant enum,
/// implements `Kinded`, `Serialize`, `Deserialize`, and `ts_rs::TS`, and hangs
/// typed option accessors off its `KindedSet`.
/// - `default`: variants a KindedSet holds when none are given.
/// - `kind`: discriminant enum name, defaulting to `{Enum}Kind`.
#[proc_macro_attribute]
pub fn kinded(args: TokenStream, input: TokenStream) -> TokenStream { /* ... */ }
```
约束：variant 要么无字段，要么是"恰好一个 options struct 的 tuple variant"（`kinded variants must either take no fields, or be a tuple variant holding exactly one options struct`）。用 `strum::EnumDiscriminants` 生成判别式。这保证 Rust 层新增 variant 时，TS SDK 类型同步生成，不会漂移。

### §4 零数据保留遥测（`telemetry/zdr.rs`）

```rust
const ZDR_FIELD_NAME: &str = "zero_data_retention";
fn is_zdr_kv(kv: &KeyValue) -> bool {
  is_zdr_field(kv.key.as_str()) && kv.value != Value::Bool(false)
}
pub struct ZdrLayer;  // 采样层：inherited || visitor.is_zdr → 丢弃 span
```
字段名同时支持 `zero_data_retention` 与 `*.zero_data_retention` 后缀两种形态；`ZdrFieldVisitor` 对 bool/str/i64/u64/f64 等所有标量类型都检测。这不是文档承诺，是执行路径。

## 📐 架构决策与设计哲学

- **AGPL-3.0 + 云版附加功能**：README 明说云版本"includes additional features"，自托管可用但功能不对等；AGPL 对公司"改代码当服务跑"有传染义务，是选型时的硬约束（见口碑）。
- **native/ 与 TS 双实现需手工同步**：`crawler.rs` 注释直写"Keep in sync with … crawl-scope.ts"——这是当前架构的隐性维护成本。
- **模块化服务拆分进行中**：Issue #6054/#6058 从 TS 侧抽出 limits/jobStore/auth/billing module slots；#4612 "safe mode"；#4549 "propagate Redis errors and bound bulk commands"（防御性工程）。
- **Agent-first 分发**：`skills/`、`firecrawl-skills/`、`firecrawl-cli-skills/`、`firecrawl-workflows/` 多套 Agent skill，plus hosted MCP server。

## 🌐 全网口碑画像（真实来源，厂商自评与独立来源分开）

> 数字/评价均标注来源；厂商自评与独立核查分开，立场 biased 处已标注。

**① 独立第三方核查（Stork.AI, 2026-11-09）**：逐项列出定价——Free 1,000 credits/月、Hobby $19、Standard $99/10万 credits、Growth $399、Scale $749；1 credit/页，JSON 输出 +4 credits（即 5×），搜索 2 credits/10 结果。明确指出 Firecrawl 是 **AGPL-3.0**、Crawl4AI 是 Apache-2.0；"改代码后作为服务运行"的 AGPL 义务是部分公司寻找替代的主因。并诚实声明"未亲手测试，成本是按公开套餐算的"。[来源](https://stork.ai/blog/firecrawl-alternatives-2026)

**② 厂商自评横评（firecrawl.dev 博客，立场 biased，需标注）**：《Best web scraping APIs in 2026》——承认同类工具的共性缺点（学习曲线陡、文档混乱、定价不适配小项目）；自家卖点是"默认返回 LLM-ready Markdown、比原始 HTML 省 67% token、MCP 原生、keyless"。自评里"付费档从免费直接跳到 $499/月"与另一篇"Standard $99"口径不一，反映套餐在 2026 年多次调整，**引用具体价格务必以当期官网为准**。[来源](https://firecrawl.dev/blog/best-web-scraping-api)

**③ 厂商对比页（firecrawl.dev vs Crawl4AI）**：Crawl4AI 是 Python-only 库（Apache-2.0，自托管、要自己管 Playwright/代理/LLM key），Firecrawl 是托管 API（多语言 SDK + search + interact + monitor）；结论"要控制选 Crawl4AI，要省 DevOps 选 Firecrawl"。立场自评，数字需交叉验证。[来源](https://www.firecrawl.dev/alternatives/firecrawl-vs-crawl4ai)

**④ 一手 Issue 洞见**：#6096（open, "native firecrawl-worker with NuQ prefetch role"）、#4961（FirePDF 移植 Rust parser）、#4616（open, 33 评论, structured keyless feedback）、#4612（safe mode）、#4549（Redis 错误传播与批量命令限幅）、#6058/#6054（模块化服务架构）。这些说明项目重心在"native 化 + 模块化 + 防御性"。

**研判**：Firecrawl 的口碑分层很清晰——**AI 工作流里"省事"的价值被公认，但许可（AGPL）、成本（JSON 5×）、硬站点通过率是被反复质疑的三点**。厂商博客里的横评可看趋势，但定价/许可结论以第三方核查与仓库 LICENSE 为准。

## ⚔️ 竞品对比

| 工具 | 形态/许可 | 输出 | 优势 | 短板 |
|---|---|---|---|---|
| **Firecrawl** | 托管 API + 自托管（AGPL-3.0） | Markdown/JSON 默认 LLM-ready | keyless/MCP/search/interact 全栈、多语言 SDK | JSON 5× credits、AGPL 义务、硬站点需代理 |
| **Crawl4AI** | Python 库（Apache-2.0） | Markdown + LLM 抽取 | 免费自托管、完全可控 | 自己管 Playwright/代理/LLM key，Python-only |
| **Jina Reader** | 免费基础服务 | URL→干净文本 | 零配置，单 URL 场景极简 | 无整站 crawl/search |
| **ScrapingBee / Scrape.do** | 代理型 API | HTML/JSON | 单页抓取便宜、代理池 | 需自己解析成 LLM 输入 |
| **Bright Data / Oxylabs** | 企业代理/解锁 | HTML/JSON | 150M+ IP、120+ 预置 scraper、硬站点通过率 | 昂贵、非 AI-native 输出 |
| **Tavily / Exa** | Agent 搜索 API | 搜索结果 | 搜索场景更贴合 | 不是整站 crawler |

选择建议：AI/RAG 灌数据且要省 DevOps → Firecrawl；纯 Python 团队要最大控制 → Crawl4AI；只要单页干净文本 → Jina Reader；硬反爬站点 → Bright Data/Oxylabs；只需搜索 → Tavily/Exa。企业自托管前先让法务过 AGPL。

## 🎯 核心研判

- **不可替代价值**：把"网页→LLM 可用数据"的商品化做到极致（默认 Markdown、MCP 原生、keyless 零摩擦），加上 search/interact 形成"Agent 的网页入口"心智。
- **架构判断**：Rust native core 的落地让它在性能敏感的 URL/sitemap/robots 处理上拉开与纯 TS 竞品的差距；但双实现同步（`keep in sync` 注释）是技术债，需持续投入。
- **最大风险**：AGPL 许可 + 云版功能不对等 + JSON 5× 成本，在"开源替代"叙事下是持续被攻击的点；硬站点通过率仍依赖外部代理生态。
- **一句话**：Firecrawl 已从"爬虫 API"进化为"Agent 的网页知识层"，但它的开源承诺（AGPL）与商业模式（云增值/credits）之间的张力，会是接下来最值得观察的路线问题。

## 📂 关键文件路径速查

| 路径 | 说明 |
|---|---|
| `apps/api/native/crates/firecrawl-core/src/crawler.rs` | Rust URL 过滤/robots/sitemap/作用域/深度（本次源码重点） |
| `apps/api/native/crates/firecrawl-core/src/parsers/{pdf,document}.rs` | Rust 文档解析（FirePDF 移植） |
| `apps/api/native/crates/firecrawl-core/src/telemetry/zdr.rs` | 零数据保留遥测层 |
| `apps/api/native/crates/firecrawl-core/src/types/kinded.rs` + `firecrawl-kinded-macro/src/lib.rs` | Kinded 类型状态宏（Rust↔TS 类型同步） |
| `apps/api/native/crates/firecrawl-core/src/napi_exports/` | Node 绑定出口 |
| `apps/api/src/lib/crawl-scope.ts` | TS 侧 crawl scope（与 Rust 双实现，需 keep in sync） |
| `apps/api/src/controllers/v2/{crawl,crawl-status}.ts` | 异步 crawl 任务与状态查询 |
| `skills/` `firecrawl-skills/` `firecrawl-cli-skills/` `firecrawl-workflows/` | Agent skill 与工作流 |
| `SELF_HOST.md` / `docker-compose.yaml` / `LICENSE` | 自托管指南 / 编排 / AGPL-3.0 |

## 🔗 参考来源

- [https://github.com/firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) （仓库、Rust 源码与 Issue，抓取 2026-12-11）
- [https://stork.ai/blog/firecrawl-alternatives-2026](https://stork.ai/blog/firecrawl-alternatives-2026) （独立定价/许可核查，2026-11-09）
- [https://firecrawl.dev/blog/best-web-scraping-api](https://firecrawl.dev/blog/best-web-scraping-api) （厂商自评横评，立场已标注）
- [https://www.firecrawl.dev/alternatives/firecrawl-vs-crawl4ai](https://www.firecrawl.dev/alternatives/firecrawl-vs-crawl4ai) （厂商对比页，立场已标注）
