# 🔬 excalidraw/excalidraw-mcp — 全方位深度调研

> 调研日期：2026-12-01（全文重写自 2026-09-21 的 3.3KB 旧稿）｜Stars：5,715（旧稿记 5,337）｜Forks：552｜Open Issues：75｜语言：TypeScript｜默认分支：main｜最近推送：2026-03-24｜协议：README 声明 MIT，但仓库**没有 LICENSE 文件**（Issue #98 至今 OPEN）
>
> 数据来源：`gh api` 抓取的 `CLAUDE.md`（9.6KB 设计文档）、`src/server.ts`（39.8KB）、`src/mcp-app.tsx`（44.8KB）、`src/checkpoint-store.ts`、`src/main.ts`、仓库 Issue #116/#111/#99/#79/#98，以及 Claude 官方连接器页 / mcpapp.net / Agent Switchboard / mcpapp-store / 竞品 mcp_excalidraw 等外部来源。**未执行仓库任何代码。**

## 📌 一句话定位

Excalidraw 官方出品的 **MCP App 服务器**：把「手绘风图表」以逐元素流式动画直接画进聊天窗口，用户可在全屏编辑器里手改，改动通过 checkpoint 回写给模型继续迭代——它本质不是「画图工具」，而是**把画布变成模型的可见、可写、可回读的上下文通道**。

## ⭐ 项目亮点（差异化）

1. **5 个工具，不是 1 个**：Claude 官方连接器页与源码双重确认工具集为 `read_me`（格式速查，纯文本）、`create_view`（流式绘图 UI）、`export_to_excalidraw`（生成分享链接）、`save_checkpoint` / `read_checkpoint`（私有，仅 widget 可见）。旧报告只写了 `create_view`，漏掉整条「回读用户手工编辑」的链路。
2. **SVG-only 渲染 + morphdom 差量更新，刻意不用 Excalidraw React 画布**：`CLAUDE.md` 明确写了理由——避免「SVG 预览→画布组件」切换时的闪烁、字体从头内联、morphdom 可以直接 diff SVG DOM。流式阶段用随机 seed 让手绘动画自然，最终渲染换回原始 seed 保证稳定外观。
3. **Checkpoint 是产品核心，不是附属功能**：每次 `create_view` 都落盘一个 checkpoint（18 位 UUID），返回 ID 并教模型下一步用 `{"type":"restoreCheckpoint","id":"..."}` 接着改；用户在全屏里的手工编辑会经 `save_checkpoint` 回写，模型再读时看到的是**用户改过的最新状态**。这是「AI 画图」和「AI 与 humans 共编一张图」的分界线。
4. **把截图塞回模型上下文**：最终渲染后截取最长边 512px 的 PNG，经 `app.updateModelContext()` 回传，让模型能自己发现标签截断、箭头走向错误并迭代，而不是盲画。
5. **分享链接的加密边界做对了**：`export_to_excalidraw` 在本地用 AES-GCM 128 加密，解密密钥只放在 `https://excalidraw.com/#json=<id>,<jwk.k>` 的 **URL fragment**，服务器看不到密钥（源码 `server.ts:545-591`，与竞品文档描述一致）。

## 🏗️ 核心架构

```
模型侧 ── read_me(格式速查) ──> create_view(elements JSON 字符串)
                                     │
                     MCP App resource: ui://excalidraw/mcp-app.html
                                     ▼
widget 侧 ── ontoolinputpartial: 容错解析半截 JSON → 丢掉最后一个不完整元素
         ── exportToSvg → morphdom diff（只让新元素触发 CSS 动画）
         ── ontoolinput: 用原始 seed 重绘 + PNG 回写模型上下文
         ── 全屏编辑 → save_checkpoint（debounce）→ 服务端 CheckpointStore
                                     ▲
服务端 ── CheckpointStore 三实现：File(本地) / Memory(Vercel 冷启动会丢) / Redis(Upstash,30 天 TTL)
```

**数据流的关键决策**：模型只负责产出标准 Excalidraw 元素 JSON，不负责排版细节；服务端只负责存 checkpoint 和转交 export，不参与渲染；渲染与用户交互全在 iframe widget 里。这让服务端保持无状态（除 checkpoint 外），同时把「手绘感」留在客户端的字体与动画能力里。

`package.json` 依赖 `@modelcontextprotocol/ext-apps/server`，构建链是 `tsc --noEmit → vite build（单文件 HTML）→ tsc -p tsconfig.server.json → bun build`，所以发布物是一个 HTML 资源 + 一个 server bundle，适合 `.mcpb` 双击安装。

## 💡 应用场景与启发（重点）

- **典型场景①｜架构图/流程图随问随画**：官方文档给的提示词是「Show how a neural network forward pass works」「Map out the React component lifecycle」「Draw a Git branching strategy」——它的目标不是产出可交付的设计稿，而是**对话中的即时视觉解释**。
- **典型场景②｜人机共编**：模型先画骨架，用户在全屏里拖动改色，再说「把缓存改成双节点」，模型通过 checkpoint 读到用户改后的版本增量修改，不用重画。这套「人改→机器读回→机器增量改」的协议，可直接迁移到任何**画布/文档/表格类 Agent 工具**。
- **可借鉴模式 A｜schema 作为常驻 prompt**：`read_me` 返回的 cheat sheet 只有一份，且开头就写「Do NOT call it again in this conversation — you will not see anything new」。把领域 DSL 的形状、颜色、坐标规则一次性注入，比每轮让模型猜格式省 token 得多。
- **可借鉴模式 B｜给工具装「眼睛」**：截图回写模型上下文是低成本的自我校验闭环。任何「模型生成可视化产物」的场景（图表、UI、幻灯片）都该问一句：模型能不能看到自己画的结果？
- **可借鉴模式 C｜面向增量编辑设计 ID 协议**：`restoreCheckpoint` + `delete: {"ids":"<id1>,<id2>"}` 让后续调用变成 patch 而不是 full rewrite；`containerId` 过滤保证绑定文字随容器一起删除。这是「Agent 编辑有状态文档」的通用范式。
- **不适合**：需要像素级精确还原、离线纯本地、或者宿主不支持 MCP Apps UI 资源（Issue #88：Cherry Studio / Atomic Chat 等客户端「什么都没显示」）的场景。

## 🧠 源码深度解读（克制代码量）

### 1. 工具注册：两个「公开」工具 + 三个「私有/代理」工具（`src/server.ts:400-450, 515-640`）

```ts
server.registerTool("read_me", { annotations: { readOnlyHint: true } }, ...);
registerAppTool(server, "create_view", {
  _meta: { ui: { resourceUri } },
  inputSchema: z.object({ elements: z.string() }),
  annotations: { readOnlyHint: true },   // ← 与落盘行为矛盾，见 Issue #111
}, async ({ elements }) => { ... });
```

**为什么这样分层**：`read_me` 是纯文本，任何 MCP 客户端都能用；`create_view` 带 `_meta.ui.resourceUri`，只有支持 MCP Apps 的宿主才会渲染 widget。`export_to_excalidraw` / `save_checkpoint` / `read_checkpoint` 标了 `_meta.ui.visibility: ["app"]`，是 widget 自己通过 `app.callServerTool()` 调的，模型看不到——**把「用户编辑回写」藏进 app 通道，避免污染模型的工具列表**，这是很干净的权限/关注点分离。

### 2. 导出协议：自己实现 Excalidraw v2 二进制（deflate + AES-GCM）

```ts
const concatBuffers = (...bufs) => {           // [version=1][len][data]...
  dv.setUint32(0, 1); let off = 4;
  for (const b of bufs) { dv.setUint32(off, b.length); off += 4; out.set(b, off); off += b.length; }
};
const innerPayload = concatBuffers(te.encode("{}"), te.encode(json));
const compressed = deflateSync(Buffer.from(innerPayload));
const encrypted = await crypto.subtle.encrypt({ name:"AES-GCM", iv }, key, compressed);
const url = `https://excalidraw.com/#json=${id},${jwk.k}`;
```

**这里纠正旧稿一个硬错误**：deflate 不是「传输压缩」，而是 Excalidraw 分享链接 v2 格式的必需编码步骤。服务端代替浏览器做这件事是为了绕开 CORS，同时密钥只经 URL fragment 传给浏览器——**服务端是加密者但不是解密者**，链接泄露范围可控。代价是这个 `fetch("https://json.excalidraw.com/api/v2/post/")` **没有超时**（Issue #99：30 次调用中 4 次挂死，直接 POST 同一端点 24/24 成功，问题出在 Vercel 函数出口）。

### 3. CheckpointStore：一个接口三种后端 + 路径穿越防护（`src/checkpoint-store.ts`）

```ts
function validateCheckpointId(id: string): void {
  if (!/^[a-zA-Z0-9_-]+$/.test(id)) throw new Error("Invalid checkpoint id");
  if (id.length > 64) throw new Error("exceeds 64 character limit");
}
// FileCheckpointStore: 5MB 上限 + 100 个文件滑动裁剪（按 mtime）
// MemoryCheckpointStore: Map + 同样 100 条淘汰；Vercel 冷启动即丢
// RedisCheckpointStore: Upstash KV，EX = 30*24*60*60 秒
export function createVercelStore() {
  if (process.env.KV_REST_API_URL || process.env.UPSTASH_REDIS_REST_URL)
    return new RedisCheckpointStore();
  return new MemoryCheckpointStore();
}
```

**值得借鉴的两点**：① 文件名来自外部 ID，先做字符白名单再做 `path.resolve(...).startsWith(dir + sep)` 双重校验，防止路径穿越；② 明确承认 Memory 实现「冷启动丢状态」并在部署层用 Redis 兜底——**把降级路径写进代码而不是文档里**，是自托管项目该有的坦诚。

### 4. 流式渲染的容错解析（`src/mcp-app.tsx:23-35, 475-558`）

`parsePartialElements` 先试 `JSON.parse`，失败就在最后一个 `}` 后补 `]`；`excludeIncompleteLastItem` 丢掉可能不完整的最后一个元素；**只在元素数量变化时重绘**（不是每个 partial token 都画）；流式阶段 `seed: Math.floor(Math.random()*1e9)` 让每次重绘的笔触自然跳动，最终版用原始 seed 定稿。这是「LLM 流式输出 → 可视化 UI」里非常实用的一套节流+容错骨架。

## 📐 架构决策与设计哲学

- **拒绝 Excalidraw 的 skeleton API**：`CLAUDE.md` 记录了踩坑史——`convertToExcalidrawElements` 需要 `canvas.measureText` 字体度量、格式非标准、收益有限；改用标准元素 JSON 后，任何 `.excalidraw` 文件的 elements 数组都能直接当输入，代价是标签要自己算居中坐标 `x = shape.x + (shape.width - text.width)/2`。
- **绘制顺序是协议的一部分**：cheat sheet 明确教育模型「先画一个完整节点（形状→标签→箭头）再画下一个」，而不是「所有矩形→所有文字→所有箭头」，否则流式过程中会先看到一堆空框。
- **版本与元数据的裂缝**：`create_view` 声明 `readOnlyHint: true` 却实际写 checkpoint（Issue #111，2026-11-04 仍 OPEN）；`CLAUDE.md` 描述的入口与实际构建产物不一致（Issue #108）；顶层无 LICENSE（Issue #98）。**文档成熟度落后于代码成熟度**，是这个项目当前最真实的画像。

## 🌐 全网口碑画像（每条均有真实链接）

**正面 / 事实确认**

1. [Claude 官方连接器页](https://claude.com/connectors/excalidraw-app-demo?m=1)：标注 "Anthropic verified MCP"、"Made by Excalidraw"、Added February 2026，明确列出 5 个工具；同时提示 "Only use connectors from developers you trust" —— 连官方页面都提醒不要盲信工具声明，正好呼应 Issue #111。
2. [mcpapp.net 中文条目](https://mcpapp.net/zh-hans/app/excalidraw-app-demo)：记录传输方式为 HTTP、**认证方式为「无」**，安装命令 `claude mcp add --transport http excalidraw-app-demo https://mcp.excalidraw.com/mcp`；这条「无认证」的描述与 Issue #116 的攻击面直接对上。
3. [Agent Switchboard](https://agentswitchboard.dev/agents/excalidraw-mcp)：2026-11-28 _endpoint check Live_，归纳出 4 类能力（Draw Diagram / Edit Fullscreen / Export / Checkpoint-Restore），把 checkpoint 当作一等能力列出，说明外部生态已认可这一设计。
4. [MCP App Store](https://mcpapp-store.com/apps/excalidraw-mcp-app)：列出支持的宿主为 Claude Desktop/Web、ChatGPT、VS Code Copilot、Goose，发布时间 2026-04-03；注意该页把发布者写成 vtmade，与官方仓库归属存在**来源混淆**，引用时需以 GitHub org 为准。
5. [阮一峰科技爱好者周刊 #8973](https://github.com/ruanyf/weekly/issues/8973)：2026-02-09 收录第三方 `Scofieldfree/excalidraw-mcp`，主打「Mermaid 转可编辑 Excalidraw」「自然语言画图」——说明官方方案出现前，中文社区的需求入口是第三方实现。

**负面 / 风险信号（全部来自一手 Issue）**

6. [Issue #116（2026-11-24，OPEN）](https://github.com/excalidraw/excalidraw-mcp/issues/116)：本地 HTTP transport 绑定 `0.0.0.0`、`app.use(cors())` 无参数、`Access-Control-Allow-Origin: *`、无认证；报告者用 `Origin: https://evil.example` 成功调用 `read_checkpoint` 读到内容、`save_checkpoint` 覆写成功。**任何网页都能读写共享 checkpoint 存储**，这是部署前必须自己堵的洞。
7. [Issue #111（2026-11-04，OPEN）](https://github.com/excalidraw/excalidraw-mcp/issues/111)：`create_view` 的 `readOnlyHint: true` 与持久化 checkpoint 的行为矛盾，援引 MCP ToolAnnotations 规范与 OpenAI ChatGPT 插件指南，指出应标为写操作。
8. [Issue #99（2026-09-30，OPEN）](https://github.com/excalidraw/excalidraw-mcp/issues/99)：托管端点 `export_to_excalidraw` 30 次调用中 4 次无限挂起（并发时 10 次中 4 次），直接 POST 上游 24/24 成功，根因是 server.ts 的 fetch 没有 timeout。
9. [Issue #79](https://github.com/excalidraw/excalidraw-mcp/issues/79)：Cursor 宿主下 export 报 "Failed to fetch"，全屏编辑在无 fallback 时不可用——MCP Apps 的客户端支持度仍是硬约束。
10. [Issue #98](https://github.com/excalidraw/excalidraw-mcp/issues/98)：缺 LICENSE 文件，与 README 的 MIT 声明冲突。

## ⚔️ 竞品对比 + 核心研判

| 维度 | excalidraw-mcp（官方） | [IndelibleVivi/mcp_excalidraw](https://github.com/IndelibleVivi/mcp_excalidraw/) | Scofieldfree/excalidraw-mcp | Mermaid / drawio MCP |
|---|---|---|---|---|
| 定位 | 聊天内**画给孩子看**的可交互 widget | 给 coding agent 用的**持久化工作台**（CLI/MCP/REST 三形态） | Mermaid→手绘风格转换 | 文本/静态图 |
| 元素级 CRUD | ❌ 只有整份 elements 数组 + checkpoint | ✅ create/read/update/delete + 稳定元素 ID | 部分 | ❌ |
| 模型能否看到结果 | ✅ 512px PNG 回写上下文 | ✅ screenshot + describe 结构化摘要 | ❌ | ❌ |
| 人改后机器回读 | ✅ checkpoint（但 #116 有越权读风险） | ✅ 快照 + revision + 选区引用 | ❌ | ❌ |
| 持久化 | 本地文件/内存/Redis（Vercel 内存冷启动丢） | 可选 `EXCALIDRAW_DATA_DIR`，默认内存 | 无 | 文件 |
| 客户端要求 | 必须支持 MCP Apps UI | CLI 无需 MCP，任意能跑 shell 的 Agent 可用 | 普通 MCP | 普通 MCP |

**核心研判**

- ✅ **不可替代的价值**：它是「**对话内可视化**」的官方参考实现——SVG-only + morphdom + 截图回写 + checkpoint 这四件套，是一份可以直接抄的 Agent-UI 设计样本。研究价值 > 稳定消费品价值。
- ⚠️ **风险排序**：① #116 无认证 + CORS 全开（自托管必须改 host/origin/认证）；② 客户端覆盖窄（不支持 MCP Apps 的宿主只能看文本）；③ #99 export 挂死与 #111 注解失真说明元数据和运维细节还没跟上；④ README 说 MIT 却无 LICENSE，商用前要确认授权链。
- 🔮 **趋势判断**：上升期但工程质量滞后。2026-02 进 Claude 连接器、2026-04 上架 MCP App Store、2026-11 仍被 Agent Switchboard 标 Live；同期 Issue 密集暴露安全与文档债。**把它当协议教材读，别不加修改就直接暴露到公网。**

## 📂 关键文件路径速查

| 路径 | 作用 |
|---|---|
| `CLAUDE.md` | 作者的架构设计文档：五工具、SVG-only 决策、checkpoint、流式管线、调试与 gotchas（**本轮纠正旧稿的主要依据**） |
| `src/server.ts` | 工具注册（`read_me` 405 / `create_view` 421 / `export_to_excalidraw` 521 / `save_checkpoint` 606 / `read_checkpoint` 632）、RECALL cheat sheet、deflate+AES-GCM |
| `src/mcp-app.tsx` | `parsePartialElements`、`excludeIncompleteLastItem`、`exportToSvg`+`morphdom`、PNG 回写、fullscreen |
| `src/checkpoint-store.ts` | File/Memory/Redis 三后端、ID 白名单、路径穿越防护、5MB/100 条/30 天 TTL |
| `src/main.ts` | HTTP transport：`createMcpExpressApp({host:"0.0.0.0"})` + `cors()` + 无 session（Issue #116 的落点） |
| `api/mcp.ts` / `vercel.json` | Vercel 无状态 handler 与部署配置 |
| `manifest.json` / `src/mcp-app.html` | MCP App 资源清单与 widget 入口 |
| `src/dev-mock.ts` / `src/dev.tsx` | 无 MCP server 的本地 mock，调试流式事件首选 |

## ⭐ 三条关键发现

1. **旧报告三处硬错误已纠正**：不是「返回可交互 HTML 由 Excalidraw canvas 渲染」，而是 **SVG + morphdom 差量 diff**；不是「deflate 压缩传输」，而是 **Excalidraw v2 分享格式的 deflate + AES-GCM**；不是只有 `create_view`，而是 **5 个工具**、其中 2 个是 widget 私有的回写通道。
2. **真正的护城河是 checkpoint 协议**：`restoreCheckpoint` + 手工编辑回写 + 截图回上下文，让「AI 画图」升级为「人机会话式共编」。这套协议可迁移到任意有状态可视化 Agent。
3. **最大的坑不在代码而在部署**：官方页面明示「无认证 + HTTP」，Issue #116 用跨站请求实证可读写共享 checkpoint。自托管第一件事是把 `0.0.0.0` 改成回环地址、给 CORS 加白名单。

## 🧪 研究方法与数据来源

- GitHub API：仓库元数据、`git/trees` 文件清单、`contents` 读取 `CLAUDE.md` / `src/server.ts` / `src/mcp-app.tsx` / `src/checkpoint-store.ts` / `src/main.ts`；`issues` 读取 #116/#111/#99/#79/#98。
- 外部来源：Claude 连接器页、mcpapp.net、Agent Switchboard、MCP App Store、阮一峰周刊 #8973、竞品 mcp_excalidraw README（均附真实链接）。
- 全程未下载执行仓库二进制或脚本；所有代码引用均标注真实文件与行号。
