# koala73/worldmonitor 深度调研

> 调研日期：2026-12-11 ｜ 仓库：https://github.com/koala73/worldmonitor ｜ 实时星标：**92,163**（Forks 14,430 / Open Issues 349）
> 许可：AGPL-3.0 ｜ 主语言：TypeScript ｜ 默认分支 main ｜ 最后推送：2026-12-10（活跃）｜ 创建：2026-01-08
> 今日状态：**GitHub Trending 周榜在榜**（本周约 +12,615⭐ 的第三方记录）。本次为**全文重写**：旧稿（2026-08-03，78k⭐）源码章节为每个目录一句话描述、无一行真实代码，口碑零外链。本版实读真实 proto 契约 + 抓取 25 条一手 Issue + 第三方来源。

---

## 一、项目定位（一句话）

worldmonitor 是一个**开源实时全球情报仪表盘**——把 AI 聚合的新闻、地缘冲突、航空/航运、能源管道、金融市场、国家风险等信号画进一张可交互地图，同时以 MCP server + REST API + CLI + 多语言 SDK 暴露给 Agent，一句话：把"今天世界在发生什么"做成可订阅、可查询、可嵌入的实时情报层。

---

## 二、项目亮点（差异化，开篇先看）

1. **协议即契约，规模罕见**：真实树 11,822 项，**290 个 `.proto` + 35 个 gRPC service**，用 **sebuf HTTP 注解**让同一份 proto 同时生成 gRPC 与 REST 接口，前后端/CLI/SDK 共用一份真理源。
2. **Agent-native 情报源**：原生 `/mcp` MCP server + OpenAPI REST + CLI（`npx worldmonitor`）+ Python/Ruby/Go 零依赖 SDK——生来就是"给 AI 编排的实时数据"。
3. **单代码库驱动 6 个垂直站点**：world / tech / finance / commodity / happy / energy 共享一套源码靠配置切换——大型前端多租户变体工程范本。
4. **双地图引擎 + 50+ 图层**：3D 地球（globe.gl + Three.js）与 WebGL 平面地图（deck.gl + MapLibre GL）并存；情报图层细到 7500/7600/7700 航空遇险信号、航运咽喉、天然气管道真实 GEM 路由。
5. **隐私出口 + 商业门控并存**：支持 Ollama 本地推理无需 API key；同时 proto 里明确标注 `PRO-gated` 端点（如航班价格搜索）——开源+商业双轨写进契约层。

---

## 三、核心架构（克制呈现）

大型 TypeScript monorepo（真实树 11,822 项）：

```
proto/           290 个 .proto / 35 service；sebuf/http/annotations.proto 统一 REST 映射
src/app/         应用编排：account-auth-handoff, agent-bus-applier, country-intel,
                 free-tier-gate, hydration-scheduler, refresh-scheduler, news-feed-rotation ...
src/bootstrap/   启动期可观测性：sentry-init/defer, lcp/cls/inp-report, debugbear-rum, globe-marker-probe
server/          后端服务（310+ 文件）
src/services/    240+ 业务服务
cli/ sdk/python/ sdk/ruby/ sdk/go/   程序化访问入口
.github/workflows/  CI：convex-deploy, deploy-worker, docker-publish, mcp-live-smoke ...
```

**技术栈**：Vanilla TypeScript + Vite；Tauri 2（Rust）+ Node sidecar 桌面端；Ollama/Groq/OpenRouter + 浏览器侧 Transformers.js；Vercel Edge Functions（60+）+ Railway relay + PWA；Redis（Upstash）三层缓存 + CDN + Service Worker。

**数据流**：65+ 外部源 → 500+ 策展 feed → AI 合成简报 → 双地图引擎可视化 + CII 国别不稳定指数（v8，31 个 Tier-1 国家）+ 金融雷达（29 交易所/大宗商品/加密/7 信号合成）。

---

## 四、应用场景与启发（重点章节）

- **OSINT / 舆情 / 风控演示**：把分散嘈杂的全球信息压成可读简报 + 态势图，"一眼看出用途"（第三方周榜点评），适合情报监测演示、战略情报初筛。
- **给 Agent 喂实时世界数据**：MCP + REST + SDK 四件套，是"把产品 Agent-native 化"的参考架构——任何做实时数据的产品都可照此暴露能力。
- **架构启发（可复用）**：
  1. **契约优先（proto 统一前后端）**：290 proto / 35 service 的纪律，让 CLI/SDK/Web 共享接口类型，避免接口漂移；`sebuf` 注解让一份定义同时出 gRPC 与 REST。
  2. **多垂直站点复用单代码库**：6 变体靠配置切换，比多仓库省一个量级维护成本。
  3. **启动路径极简 + 可观测性延迟挂载**：`src/bootstrap/` 把 Sentry/LCP/CLS/INP/DebugBear RUM 拆成独立小文件延迟加载。
  4. **把商业门控写进契约层**：proto 注释直接标 `PRO-gated`，让"哪些能力要订阅"在 API 定义处就明确。

---

## 五、源码深度解读（实读真实 proto 契约）

** AviationService（`proto/worldmonitor/aviation/v1/service.proto`）——契约设计的四个细节**

1) **sebuf HTTP 注解一 define 两用**：service 级 `option (sebuf.http.service_config) = {base_path: "/api/aviation/v1"}` + 每个 rpc 的 `option (sebuf.http.config) = {path, method: HTTP_METHOD_GET}`——同一份 proto 既是 gRPC 契约也是 REST 路由表：

```proto
service AviationService {
  option (sebuf.http.service_config) = {base_path: "/api/aviation/v1"};
  rpc ListAirportDelays(ListAirportDelaysRequest) returns (ListAirportDelaysResponse) {
    option (sebuf.http.config) = {path: "/list-airport-delays", method: HTTP_METHOD_GET};
  }
}
```

2) **领域信号的精细度写进注释**：`ListAircraftEmergencies` 独立追踪 7500/7600/7700 遇险码（不受军事分类影响）；`ListAirportDelays` 注明数据来自 "seeded FAA and AviationStack data plus NOTAM closures"，未上报的枢纽标 unknown——把数据源与不确定性语义固化在契约里。

3) **废弃与门控策略显式化**：`GetYoutubeLiveStreamInfo` 注释写明频道直播检测已退役，频道查询返回 `channel_live_detection_retired` 错误，`channel`/`is_live`/`hls_url` 字段已弃用；`SearchFlightPrices` 注释标 **PRO-gated / Requires an active Pro subscription**——API 层的商业边界可追溯。

4) **响应可投影**：注释提到 200 schema 描述未投影响应，配合 jmespath 可返回任意 JSON（数组/标量/null）——为 Agent 按需裁剪返回体留了口子。

**其他核心层（来自真实树结构）**：`src/app/agent-bus-applier.ts` 把后端 Agent 产出应用到前端状态；`free-tier-gate.ts`/`pro-activation-controller.ts` 实现免费/Pro 门控；`src/bootstrap/` 把 RUM 监控拆成独立延迟加载模块。

---

## 六、社区口碑画像（第三方来源 + 一手 Issue）

**第三方来源（均标注单一来源/口播口径，非官方数据）**
- 周榜点评（社媒口播，链接不可用）："Top1 koala73/worldmonitor，本周增星 +12,615，总星 75,092——把分散嘈杂的全球信息压成可读简报和态势图，适合舆情/风控/情报监测演示"——注意其星数为当时快照，当前已 92,163。
- 社媒推广文（链接不可用）：定位"普通人第一次拥有接近专业机构的公开情报组织工具"，自带科技/金融/大宗 4 版本、数据源全公开、AGPL 开源；明确点出两个坑：**要自己配模型 key、AGPL 有传染性**。
- MCP 工具盘点：worldmonitor 与 context7、Scrapling、gemini-cli、n8n 并列"MCP 服务器神器"，印证其 Agent 工具属性。

**一手 Issue（真实抓取，最高价值）**
- **#12311 隐私 bug（open）**：账户删除（erasure）后，用户的 Resend 邮件联系人仍处于订阅状态——数据删除不彻底，对"情报道具"的隐私承诺是硬伤。
- **#11492 数据完整性盲点**：per-feed cap（每源条数上限）可能在分类器之前就丢掉关键新闻，"critical stories lost before the classifier"——情报系统的核心风险是"漏掉重要信号"，这条直指架构软肋。
- **#12282 本地语言偏见**：非英文标题没有 LLM 标签，导致本地语言媒体永远排不进自己的版块（已 closed 修复）。
- **数据可用性工程**：大量 `fix(...): retry one transient OpenRouter 5xx`（#12307）、`retry stalled OFAC SDN downloads`（#12299）、`give radiationWatch three cron intervals before stale`（#12308）、`hold one retained source miss in health, warn on the second`（#12310）——反映"外部源不稳定"是这个项目的持续主战场，健康度/重试/告警机制是真实工程重心。

---

## 七、竞品对比 + 核心研判

| 维度 | worldmonitor | Grafana（监控） | 传统新闻聚合 | Palantir（商业情报） |
|---|---|---|---|---|
| 核心 | 全球情报态势感知 | 指标监控可视化 | 信息流聚合 | 企业级情报分析 |
| Agent 入口 | MCP+REST+CLI+SDK 四件套 | API/Alerting | 通常无 | 商业 API |
| 多源融合 | 65+ 源 / 500+ feed / AI 合成 | 数据源插件 | 依赖订阅源 | 专有数据接入 |
| 地图可视化 | 双引擎 50+ 图层 | 地图面板（弱） | 基本无 | 强（闭源） |
| 许可/成本 | AGPL / 免费自托管 | AGPL | 各异 | 商业授权昂贵 |

**核心研判**
- ✅ **价值**：把"情报产品"做成 Agent-native 的范本——6 变体单代码库、ProtoBuf 契约优先、启动期可观测性拆分都是可直接复用的工程实践。对 OSINT/风控/舆情演示场景，"个人可自托管的实时全球态势感知"填补了空白。
- ⚠️ **风险**：①AGPL-3.0 对闭源/SaaS 商用有传染性，需商业授权；②情报质量高度依赖 65+ 外部源稳定性（Issue 里大量重试/告警工程）；③per-feed cap 可能漏掉关键信号；④账户删除不彻底暴露隐私处理瑕疵；⑤需自配模型 key，本地 Ollama 是唯一脱云路径。
- 🔮 **趋势**：周榜高增长 + 每日密集提交（修复/新增情报源为主），在地缘不确定性上升背景下需求只会增不会减；其"Agent 优先 + 多语言 SDK + 契约优先"设计踩中"AI 编排实时数据"浪潮，值得持续跟踪，但商用前务必评估 AGPL 与数据合规边界。

---

## 八、关键文件路径速查

| 路径 | 作用 |
|---|---|
| `proto/worldmonitor/aviation/v1/service.proto` | gRPC/REST 契约（sebuf 注解 + PRO 门控 + 遇险信号） |
| `proto/sebuf/http/annotations.proto` | 一份 proto 同时生成 gRPC 与 HTTP 路由 |
| `proto/`（290 .proto / 35 service） | 全量 API 契约真理源 |
| `src/app/agent-bus-applier.ts` | Agent 产出 → 前端状态桥接 |
| `src/app/free-tier-gate.ts` / `pro-activation-controller.ts` | 免费/Pro 门控 |
| `src/app/hydration-scheduler.ts` / `refresh-scheduler.ts` | 水合与定频刷新调度 |
| `src/bootstrap/` | 启动期 RUM 监控（Sentry/LCP/CLS/INP/DebugBear） |
| `server/`（310+）/ `src/services/`（240+） | 后端服务与业务服务 |
| `cli/` `sdk/python/` `sdk/ruby/` `sdk/go/` | 程序化访问入口（Agent 四件套） |
| `SECURITY.md` | 安全公告（Tauri IPC 信任边界等） |
