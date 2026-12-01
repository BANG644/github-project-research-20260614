# 🔬 RanFeng/clipsketch-ai — 全方位深度调研

> 调研日期：2026-12-02（全文重写自 2026-10-03 旧稿）｜Stars：1,886｜Forks：242｜Open Issues：11｜语言：TypeScript（React 19）｜协议：**GitHub API=NOASSERTION，README 自称 MIT（矛盾，见研判）**｜创建：2025-11-27｜最近推送：2026-01-14｜默认分支：main
>
> 数据来源：GitHub API 实读 `services/parsers.ts`（338 行）、`services/gemini.ts`（595 行）、`services/llm.ts`（469 行）、`services/strategies.ts`（184 行）、`functions/edge-proxy.ts`（126 行）与 Issue #7/#9/#10/#18/#21/#22；外部口碑取自 nownexts 深度评测（3.4/5）、优软科技、freeyong、LobeHub。**未执行仓库任何代码。**

## 📌 一句话定位

把 **B 站 / 小红书视频链接 → 帧级打点 → Gemini 手绘故事板 → 社交文案 + 封面**串成一条前端闭环的"视频二创工作台"。它不是视频剪辑器，而是"把已经挑对的几个精彩瞬间讲成一张图"的内容再创作工具——**产出是分镜图与文案，不是手绘动画**。

## ⭐ 项目亮点（差异化）

1. **平台策略模式（Strategy Pattern）做"社交平台适配"**：`services/strategies.ts` 把小红书 / Instagram / 通用平台各自封成一个 `SocialPlatformStrategy`，各自决定默认绘图 prompt、文案 prompt、封面 prompt——`XiaohongshuStrategy` 硬编码"中文、Emoji、#手绘 #教程 话题、情感/干货/种草三风格"，换平台只需加一个策略类，不改流水线。
2. **三平台三条截然不同的解析路径，且都不靠爬页面硬解析**：B 站走第三方 API `api.mir6.com/api/bzjiexi`；小红书抓页面 `window.__INITIAL_STATE__` 并做 `:undefined → :null` 脏 JSON 修复；Instagram 直接交给开源 **Cobalt API**（`api.cobalt.tools`），注释明说 iiilab 要动态生成 g-footer 签名、客户端难维护才放弃。
3. **双 Provider 抽象层（README 只字未提）**：`services/llm.ts` 定义 `LLMProvider` 接口 + `GoogleProvider` / `OpenAIProvider` 两实现，`type ProviderType = 'google' | 'openai'`，`createLLMProvider()` 工厂切换。README 全程只宣传 Gemini，但底层早已预留 GPT / DALL·E / OpenAI 兼容网关路线。
4. **Batch API 真省成本，不是摆设**：`refinePanelsBatch()` 把多格精修打包成 JSONL（`custom_id: req-{index}` 保序）→ 上传 Files API → `batches.create` → 轮询到 ACTIVE（30 次上限）→ 下载 `/v1beta/{file}?alt=media`。这是把"批量生图"做成异步任务的硬核实现，README 仅一句"可配置 Batch API 节省成本"。
5. **本地优先 + 零后端可选**：IndexedDB 存项目状态、运行时直填 Key、`referrerPolicy="no-referrer"` 跨域播放；另附 `functions/edge-proxy.ts` 一份可部署到 EdgeOne 的代理示例，把 Key 收进服务端环境变量并用白名单挡 SSRF。

> ⚠️ **致命时效风险（README 与旧稿都没说）**：源码 `getModelName()` 硬编码的 `gemini-3-pro-preview` / `gemini-3-pro-image-preview` 两个模型已被 Google 关停（列入 "Previous models"），**当前 main 分支所有生成步骤会 model-not-found 而失败**。Issue #22 给出完整修复（模型名改为可配置项 + 默认值更新为 gemini-3.6-flash / gemini-3-pro-image），但截至本次调研该 PR 仍是 open 状态。**照 README 部署 = 装完就是坏的。**

## 🏗️ 核心架构

```
浏览器前端（React 19 + Vite + Tailwind）
├─ App.tsx / components/          UI 与分步工作流（Step1Input→Step6Cover）
├─ services/parsers.ts            视频链接解析：XiaohongshuParser / InstagramParser /
│                                 BilibiliParser / GenericParser（责任链，Generic 兜底且最后）
│     └─ PROXY_BASE             → functions/edge-proxy.ts /api/proxy?url=（白名单 mir6 + bilibili）
├─ services/strategies.ts         平台策略：小红书 / Instagram / 通用 → prompt 生成
├─ services/llm.ts                Provider 抽象：GoogleProvider ｜ OpenAIProvider
│                                 generateContent / generateContentBatch / getBatchStatus
├─ services/gemini.ts             6 步编排：分析→底图→精修→批量精修→文案→封面
├─ functions/edge-proxy.ts        EdgeOne 示例：/api/gemini（服务端 Key）+ /api/proxy（白名单转发）
└─ services/storage.ts            IndexedDB 本地持久化
```

关键数据流：`parseVideoUrl()` 先从混杂文案里正则抠出 URL → 按 `canHandle()` 选解析器 → 解析器经代理拿元数据 → `generateStorageKey(url)` 生成规范化键 → 帧打点后交给策略生成 prompt → Provider 调模型 → 结果存本地。

## 🧠 应用场景与启发

- **"平台即策略"是可迁移的架构范式**：任何要面向多社交平台（小红书/抖音/X）生成不同文案风格的工具，都可以照搬 `SocialPlatformStrategy`——把"风格知识"收敛到策略类而不是散落在 prompt 字符串里。
- **解析器的责任链 + 兜底设计值得抄**：`parsers` 数组顺序即优先级，`GenericParser` 必须最后；某个专业解析器失败时 `continue` 到下一个，只有 Generic 失败才 `throw`——避免一处解析失败拖垮全链路。
- **"API 内置但 UI 未暴露"的反面教训**：底层已支持 OpenAI provider，却有 #7/#19/#21/#22 四个 issue 在求"自定义模型 API"——**能力没被用户够到，等于不存在**。做任何可配置工具，"设置面板暴露参数"和"底层实现参数"同等重要。
- **给内容创作者的现实提醒**：解析他人视频做二创涉及平台 ToS 与版权；nownexts 评测明确把它定位为"片段→分镜整理"而非"视频转手绘动画"，对齐预期再决定是否用。

## 🔍 源码深度解读（真实引用）

### 1. `services/parsers.ts:209-230` — B 站走第三方 API，白名单却写 bilibili（自相矛盾）

```ts
class BilibiliParser implements VideoParser {
  canHandle(url: string): boolean {
    return url.includes('bilibili.com') || url.includes('b23.tv');
  }
  async parse(url: string): Promise<VideoMetadata> {
    const apiUrl = `https://api.mir6.com/api/bzjiexi?url=${encodeURIComponent(url)}&type=json`;
    const response = await fetch(`${PROXY_BASE}${encodeURIComponent(apiUrl)}`);
    const json = await response.json();
    if (json.code === 200 && json.data && json.data.length > 0) {
      let videoUrl = json.data[0].video_url;
      if (videoUrl.startsWith('http:')) videoUrl = videoUrl.replace('http:', 'https:');
```

真正请求的域名是 `api.mir6.com`，而 `edge-proxy.ts` 的 `ALLOWED_HOSTS = ['api.mir6.com', 'www.bilibili.com']` 同时列了两者——说明代理白名单是跟着解析器迭代手动追加的，属于"活着但没清理"的工程痕迹。小红书分支还有一处 defensive 处理：`jsonStr.replace(/:\s*undefined/g, ':null')`，因为 XHS 的 `__INITIAL_STATE__` 常含非法 JSON 的 `undefined`。

### 2. `services/llm.ts:167-215` — Batch API 的完整生命周期

```ts
const requests = await Promise.all(batchMessages.map(async (msgs, index) => {
  const requestBody = { custom_id: `req-${index}`, method: 'generateContent',
    request: { contents, systemInstruction: {...}, generationConfig: this.mapConfig(config) } };
  return JSON.stringify(requestBody);
}));
const uploadResult = await this.ai.files.upload({ file: new Blob([requests.join('\n')]) });
let file = await this.ai.files.get({ name: uploadResult.name });
let attempts = 0;
while (file.state === 'PROCESSING') {
  if (attempts > 30) throw new Error("File processing timed out waiting for ACTIVE state.");
  await new Promise(r => setTimeout(r, 1000)); file = await this.ai.files.get(...); attempts++;
}
const batchResponse = await this.ai.batches.create({ model, src: file.name });
```

`custom_id: req-{index}` 是保序关键——批量结果乱序返回时靠它映射回原分镜；30 秒的轮询上限 vs Google 批处理动辄数分钟，意味着**大批量任务很可能在这里超时抛错**，这是省成本设计的现实代价。

### 3. `functions/edge-proxy.ts` — 服务端 Key + 白名单 SSRF 防护（示例而非强制）

```ts
const ALLOWED_HOSTS = ['api.mir6.com', 'www.bilibili.com'];
function isAllowed(targetUrl: string) {
  const u = new URL(targetUrl);
  return ALLOWED_HOSTS.includes(u.hostname);
}
// /api/gemini 走 process.env.GEMINI_API_KEY；/api/proxy 白名单 GET
headers.set('Access-Control-Allow-Origin', '*');
headers.delete('Content-Security-Policy');
```

白名单挡住了任意 URL 转发（SSRF 基本盘），但 `Access-Control-Allow-Origin: *` + 主动删 CSP 意味着这个示例代理若直接暴露公网、且 Key 逻辑改错，任何站点都能借它打 API。文件顶部注释明确写"部署到 EdgeOne 时把 Key 配到环境变量（不要把密钥放仓库或前端）"——但主流程 README 仍教 `.env.local` 前端直连，两条路线并存，用户需自己选。

### 4. `services/gemini.ts:35-39` — 致命的硬编码模型名

```ts
if (type === 'openai') { ... }
return task === 'image' ? 'gemini-3-pro-image-preview' : 'gemini-3-pro-preview';
```

这两个模型名现已停用（Issue #22 实锤），是"能 clone 但跑不通"的根因。这个 4 行方法比任何 README 段落都更能说明项目当前状态。

## 🌐 全网口碑画像

- **[nownexts 深度评测（繁中，2026）](https://nownexts.com/zh-TW/article/clipsketch-ai-deep-review-video)**：综合 **3.4/5**，"最擅长把你已经选对的几个视频瞬间讲成一张图；若输入素材、金钥和权利都没准备好，它不会替你跨过这些门槛"——精准点出它是"素材精选器"而非"全自动魔法"。
- **[优软科技评测](https://www.yoousoft.com/industry/4446.html) / [freeyong 评测](https://www.freeyong.com/3084.html)**：定位"Video-to-Image + Image-to-Text 缝合"工作流闭环，赞"从看视频到把视频结构化、视觉化、内容化"；同时反复提醒 403 模型权限、跨域代理、版权 ToS。
- **[LobeHub Skills](https://lobehub.com/zh-TW/skills/aradotso-devtools-skills-clipsketch-ai-video-storyboard?activeTab=resources)**：被第三方收录为 `clipsketch-ai-video-storyboard` skill，说明"视频→分镜"这一形态已被 Agent 生态关注。
- **一手 Issue 痛点矩阵**：#22（模型停服，致命）/ #18（点"下一步 AI 绘制"报错）/ #8（浏览器报错）/ #12（Gemini Key 链接失效，已由 #17 修）/ #7+#19+#21（自定义 API 与代理，社区还开了 #9 "魔改：支持 EdgeOne + 添加 siliconflow"）。**11 个 open issue 里大多数围绕"可用性/可配置性"，核心功能本身少有人夸**——典型的"方向对、工程状态弱"信号。
- 数据不可用：无权威 CPU/内存 benchmark；无第三方 reproducible 成本对比。

## ⚔️ 竞品对比

| 维度 | clipsketch-ai | OpusClip / 视频剪辑 AI | 手工截图 + 通用生图 |
|---|---|---|---|
| 输入 | B站/小红书链接（平台特化） | 本地视频/YouTube 等 | 任意截图 |
| 核心产出 | 手绘故事板 + 中文社交文案 + 封面 | 短视频切片 + 字幕 | 单张图，无文案 |
| 帧精确打点 | ✅ T 键毫秒级 + TXT/ZIP 导出 | 多为自动高光检测 | ❌ |
| 多平台 prompt 策略 | ✅ 策略模式（小红书/IG/通用） | 通用英文为主 | ❌ |
| 本地/自托管 | ✅ npm/Docker，IndexedDB 本地 | 多为 SaaS 订阅 | ✅ |
| 当前可用性 | ⚠️ 默认模型停服，需手动改配置 | 商业产品持续维护 | ✅ 稳定 |

**研判**：选题精准（中文社媒二创的"瞬间→图文"闭环是真实刚需），架构也有可圈可点处（策略模式、双 provider、Batch API），但**截至 2026-12-02 处于"clone 下来默认跑不通"的状态**——模型停服 + UI 未暴露配置项 + 修复 PR 未合并。适合当作"工作流设计参考"和"等修复后跟进"，不适合当下直接依赖它做事。

## 🎯 核心研判

1. **最大价值不是代码，是"内容工作流的产品定义"**：把"视频→精选瞬间→手绘分镜→平台化文案→封面"拆成 6 个可独立重做的步骤，这套 step 划分本身就是可复用的产品设计。
2. **最大的坑是时效**：AI 应用层项目把模型名硬编码进源码，模型一停服全盘皆输。正确做法（Issue #22 已给出）是"模型名走配置 + 默认值可远程更新"。
3. **成本机制是隐藏亮点**：Batch API 的完整异步生命周期在同类小工具里罕见，值得单独借鉴到任何"批量调生图/生文"的场景。
4. **工程与文档脱节**：README 是漂亮的功能清单，源码里的双 provider、代理白名单、Batch 轮询、模型停服都没进 README——**读 README 会高估"开箱即用"，读源码才发现要动手修**。协议字段亦矛盾：README 尾部写 MIT，但 GitHub API `license=NOASSERTION`，二次分发前须人工核 LICENSE 文件。

## 📂 关键文件路径速查

- `services/parsers.ts` — 三平台解析责任链 + `parseVideoUrl()` 入口（B站 mir6 API / XHS INITIAL_STATE / IG Cobalt）
- `services/llm.ts` — `LLMProvider` 接口、`GoogleProvider`/`OpenAIProvider`、`generateContentBatch()`/`getBatchStatus()`
- `services/gemini.ts` — 6 步生成编排与致命硬编码 `getModelName()`
- `services/strategies.ts` — 平台 prompt 策略（小红书/Instagram/通用）
- `functions/edge-proxy.ts` — EdgeOne 代理示例（`/api/gemini` + `/api/proxy`，白名单 SSRF 防护）
- `services/storage.ts` — IndexedDB 持久化
- `App.tsx` + `components/art/steps/Step1~6*.tsx` — 前端分步工作流
- `.github/workflows/publish.yml` + `Dockerfile` — Docker 镜像发布（`earisty/clipsketch-ai`）
