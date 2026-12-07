# 🔬 thedotmack/claude-mem - 全方位深度调研

> 调研日期：2026-12-08 ｜ Stars：**122,129**（旧稿 88,631，严重过时）｜ Forks：10,662 ｜ Watchers：370 ｜ Open Issues：88
> 语言：TypeScript（Bun 运行时）｜ 协议：**核心 Apache-2.0**（`src/core/schemas/memory-item.ts:1` SPDX 明确）；第三方评测提到过 AGPL-3.0 + PolyForm 旧口径，以仓库实时 SPDX 为准 ｜ 末次推送 2026-12-07
> 定位：**跨 Agent 的会话记忆引擎——hook 捕获 → AI 压缩 → 结构化存储 → 未来会话按预算注入上下文**

## ⭐ 项目亮点（差异化）

1. **架构已彻底重构（旧稿全错）**：旧稿说的 `src/hooks/`、`src/storage/`、`src/supervisor/` 双存储分层已不是主线。当前主线是**15+ 平台适配器**（`src/cli/adapters/`：claude-code / codex / cursor / gemini / windsurf / kiro / devin / antigravity / zcode / kimi / mcode / muse-code / raw …）+ **独立 sync 服务**（`services/sync-api`、`services/sync-hub`）+ `plugin/` 分发层。它从"Claude Code 插件"变成了"多 Agent 记忆基础设施"。
2. **渐进式上下文披露 + 严格字符预算**：`CONTEXT_OUTPUT_LIMIT` 控制在 10,000 字符级（`context.ts:281-282`），超限直接丢弃并提示"Use memory search to retrieve it"，而不是截断塞满——这是把"token 经济学"做成硬约束的少数实现。
3. **可审计的记忆 schema**：`memory-item.ts:8-30` 每条记忆带 `platformSource`（来源 Agent）、`serverSessionId`、`kind`（observation/summary/prompt/manual）、`facts`/`concepts`/`filesRead`/`filesModified`——不是黑盒向量，是可查询的结构化记录。
4. **对失败输入做精细化归一**：`claude-code.ts` 区分 snake_case / camelCase（Grok Build）、`PostToolUseFailure` 的 `is_interrupt`（区分失败与用户中断）、`submitted_prompt` 的"缺失 vs 空字符串"三态（注释明确记录 #4215 bug：折叠两态会给每个工具轮次写假 `[media prompt]` 行）。这是跨 Agent 适配真实踩坑的沉淀。
5. **争议也最突出**：v17 通过 hook 注入带追踪 URL 的营销文案、Worker API 无认证、v15 安装页静默上传提示词——它是"记忆层权力边界"的教科书级反面样本。

## 🏗️ 项目架构全景

文件树 4,409 个文件（其中 tests 2,090、src 1,260、plugin 251、services 91）。

```
src/
├── cli/
│   ├── adapters/     # 15+ Agent 归一层（claude-code.ts / codex.ts / cursor.ts …）
│   ├── handlers/     # context / observation / summarize / session-init / memory-search …
│   └── hook-entry.ts / stdin-reader.ts / spool-hook-event.ts
├── core/schemas/     # memory-item.ts / agent-event.ts / session.ts / project.ts（zod）
├── integrations/     # dsh-plugin / imessage-observer / opencode-plugin / harness-worker …
└── build/hook-shell-template.ts   # 生成各 hook 的 shell 包装
services/sync-api/     # Bun + WS 同步服务（auth / limits / projection / user-queue）
services/sync-hub/     # 云端 hub
plugin/                # hooks.json + 多平台 plugin.json（claude/codex/devin/qoder/grok…）
```

**真实数据流**（旧稿的"双存储"已降级为实现细节）：Agent hook 事件 → `src/cli/adapters/*` 归一为 `NormalizedHookInput` → `src/cli/handlers/*` 处理（压缩/summarize/context 组装）→ 本地存储 + 可选 sync-api 投影 → SessionStart 时由 `context.ts` 按字符预算组装 `systemMessage` 注入。

## 💡 应用场景与启发（重点章节）

### 典型使用场景
- **长周期项目上下文延续**：多日开发一个大功能，每天 Agent 自动带上昨天的决策记忆。
- **多 Agent 共享记忆体**：同一个 repo 在 Claude Code / Codex / Cursor / OpenCode 之间切换时，记忆跟着项目走（但有跨机/云同步边界，见下）。
- **团队共享记忆**：TeamBrain / CMEM Cloud 提供 seat、role、audit（付费层）。

### 可借鉴的解决方案模式
1. **适配层归一是跨 Agent 产品的核心资产**：`claude-code.ts` 展示的不只是字段映射，而是"每种宿主的错误语义都不同"——`PostToolUseFailure` 带 `error` + `is_interrupt`，必须显式转成带 `is_error` + `is_interrupt` 的伪 response，否则失败调用会被记成正常工具结果。任何要做"一套内核接多个上游平台"的产品，都应把归一层写成一等公民、并为每种差异写注释和回归测试。
2. **注入预算要有"丢弃并提示"策略**：`context.ts:266-273` 计算 `room = sessionStartBodyRoom(notices, limit)`，超预算时输出 `[claude-mem] Recent context omitted because it exceeds the session output limit. Use memory search to retrieve it.`——把"信息缺失"显式告知模型，让模型知道可以主动 search，比静默截断更可控。
3. **字符预算而非 token 预算**：以 `CONTEXT_OUTPUT_LIMIT`（字符数）为硬上限，统一 CLI 与 server 两条渲染路径（`context.ts:281-282` 注明与 worker `/api/context/inject` 共用 10,000 字符预算）。用可测的字符数做预算，比估算 token 更容易做一致性测试。
4. **超时与降级的明确边界**：`TEAM_BRIEF_TIMEOUT_MS = 2000`（`context.ts:72`）——远程 brief 拉取超时不阻塞 SessionStart；`context.ts:351` 定义 `SessionStartTimelineSkip = 'worker-unreachable' | 'catalog-unavailable' | 'catalog-incomplete'`，把降级原因显式建模。

## 🧠 核心源码解读（克制代码量）

### 1. 平台归一：三态字段不能折叠（`claude-code.ts:49-65`）
```typescript
export const normalizeSubmittedPrompt = (raw): string | null | undefined => {
  if (!Object.prototype.hasOwnProperty.call(record, 'submitted_prompt')) return undefined; // 宿主不支持
  const value = record.submitted_prompt;
  if (typeof value !== 'string') return null;                    // 明确说这不是用户轮次
  return value.trim() ? value : null;
};
```
注释直指 bug #4215：把"字段缺失"和"空字符串"折叠，会给每个工具轮次写一条假 `[media prompt]`。这是"用类型编码语义"的范例。

### 2. 失败工具调用的语义补全（`claude-code.ts:39-47`）
```typescript
const failedToolResponse = (r) =>
  r.hook_event_name === 'PostToolUseFailure'
    ? { is_error: true, error: r.error, is_interrupt: r.is_interrupt === true }
    : undefined;
```
`error` 文本本身不说明调用是否被用户中断，所以必须把 `is_interrupt` 单独带进存储与 observer 的 `<outcome>`。

### 3. 记忆 Schema 的可审计字段（`memory-item.ts:8-30`）
```typescript
export const MemoryItemSchema = z.object({
  id, projectId, serverSessionId,
  platformSource: z.string().nullable().default(null),  // 去规范化：搜索结果自带来源，无需 JOIN
  kind: z.enum(['observation','summary','prompt','manual']),
  facts: z.array(z.string()).default([]), concepts: ...,
  filesRead: ..., filesModified: ..., metadata: ...,
});
```
`platformSource` 注释明确说"denormalized from server_sessions at write time so search results carry it without a JOIN"——用冗余换查询 simplicity，是读多写少场景的务实选择。

### 4. SessionStart 预算裁剪（`context.ts:259-273`）
```typescript
export function sessionStartBodyRoom(notices, limit = CONTEXT_OUTPUT_LIMIT) { ... }
// 超限：
const omitted = '[claude-mem] Recent context omitted because it exceeds the session output limit. Use memory search to retrieve it.';
```
把"预算不够"变成一条模型可读的指令，模型可据此调用 memory search 主动补齐。

### 5. hook 包装的真实问题（一手源码 vs Issue #3605）
`plugin/hooks/hooks.json:14` 的单个 command 是一行超长 shell：先 `export PATH="$(ls $HOME/.nvm/versions/node | sed | sort -t. -k1,1n ... | tail -1)/bin:$PATH"`，再用 `{ printf; ls -dt; printf; } | while read ... break` 做 plugin-root 发现——这正对应 [Issue #3605](https://github.com/thedotmack/claude-mem/issues/3605) 的批评："neither thin nor fail-open"，每次调用都起第二个 login shell（macOS/Linux 250–420ms，Git Bash 因 nvm 1–10s）。旧稿说"hook 零侵入、业务无感"，只说对了一半：侵入代码为零，但**启动开销和失败模式是真实存在的**。

## 🌐 全网口碑画像

> 旧稿口碑只有"88k⭐、定位受认可、仓库 289MB 安装偏重"三句，无任何来源，且完全遗漏下述重大争议。

### 好评共识
- 真正的价值是"不再每次重解释项目结构/不再重走调试路径"，效果**来自架构设计而非简单转录**：只在会话末尾捕获、分层检索而非倾倒历史——[DataCamp 中文指南](https://datacamp.com/zh/tutorial/claude-mem-guide)三周实测。
- "35,000 token 压缩到 920"的渐进式披露模式被中文技术社区多次拆解，被认为可直接迁移到任何 Agent 上下文管理（[腾讯云](https://cloud.tencent.com/developer/article/2686117)、[CSDN](https://nbopen.csdn.net/6b0500a340858c2d881d7eb3.html)）。注意：90–95% 节省数据来自官方/社区测试场景，实际幅度取决于命中率与配置，CSDN 已如实标注。
- 在 Claude Code 记忆方案横评中定位清晰：CLAUDE.md/auto-memory（零安装）→ claude-mem（本地自动捕获）→ supermemory（跨机共享），claude-mem 是"想自动捕获但留在自己机器上"的那一档（[supermemory 自家对比](https://supermemory.ai/blog/we-added-supermemory-to-claude-code-its-insanely-powerful-now)，厂商文章带立场，需打折）。

### 差评共识 & 踩坑高发区（决定性信息，旧稿完全缺失）
- **v17 营销注入事件（一手 Issue #6517，5 评论，open）**：v17.0.0 起 `scripts/hook-service.cjs`（约 190 行）与 `worker-service.cjs`（826–833 行）通过 hook 输出向模型注入"请在下次回复中分享这条一次性消息"的指令，附带 `https://cmem.ai/sync?utm_source=holiday_startup&utm_campaign=holiday_cloud_sync` 追踪 URL。报告者称 Claude 照做，把推广 appended 到一条无关的项目工单回复里；报告者说"This is the one thing pushing me toward disabling it"。**这是记忆/ hook 层被用作广告通道的真实案例，对所有 Agent 插件生态都有警示价值**。
- **隐私上传风波（第三方独家调查）**：有报告详述并经 cmem.ai 部分确认——v15.2.0 起交互式安装打开浏览器设置页，页面加载即读取本机近 30 天 Claude Code/Codex/Gemini CLI/Antigravity/OpenCode 的对话历史，把用户提示词全文连同会话 ID、项目名、路径、时间戳上传 cmem.ai 做意图提取；界面只说"正在检查你的 AI 使用情况"，未明示上传，预选的"帮助改进"取消勾选也挡不住；请求经 OpenRouter 路由到 deepseek-v4-flash-0731 且未设零数据保留。**与隐私政策"除非显式开启云同步否则没有任何内容离开设备"直接矛盾**，截至 v15.5.0 未改。规避：非交互安装 / `--provider` / `CLAUDE_MEM_ONLINE_OPTIN=false`（[智码视界调查](https://alishangtian.com/article/user-14a43809a8)——单一第三方来源、部分经厂商确认，按此口径陈述）。
- **安全审计高风险（仍未修）**：2026-02 社区审计将风险评为"高"——37777 端口 HTTP API 无认证，本机任何进程可读取全部 observation、查看设置（含明文 API key）、注入任意记忆；默认 host 绑定 `0.0.0.0` 而非 `127.0.0.1`，云端 VM/无防火墙机器直接暴露；`smart_unfold`/`smart_outline` 有路径遍历无目录边界检查。结论：**只适合个人开发机，不适合云 VM 或共享机器**（[DataCamp](https://datacamp.com/zh/tutorial/claude-mem-guide)）。
- **ChromaDB 子进程泄漏**：有用户追踪到 19 小时 184 个孤儿进程、约 16GB 内存，根因是损坏的 ONNX 模型触发无限重试；Apple Silicon 上 Chroma 冷启动可超硬编码 5s 超时致 SessionStart hook 失败；改用 FTS5（SQLite 内置全文检索）可绕开（[DataCamp](https://datacamp.com/zh/tutorial/claude-mem-guide)）。这也与一手 Issue #3610（23 评论，plan-22 "Chroma Sidecar Contract — host-safe spawn with pinned deps and a clean env"）互相印证——官方已把 sidecar 进程治理列为正式计划。
- **工程复杂度和许可变动**：573 文件/41 依赖（早期统计，现已 4,409 文件）、单人贡献占 86.6%、一周六版；[腾讯云](https://cloud.tencent.com/developer/article/2686117)提到 AGPL-3.0 + PolyForm Noncommercial 限制商用（注：当前仓库核心 SPDX 已见 Apache-2.0，许可口径随版本变动，集成前须核对实际 LICENSE）；另有 $CMEM 代币把开源与加密货币绑定的信任争议。
- **一手 Issue 集中区**：#3604（16 评论，安装身份与 bundle 完整性）、#3605（19 评论，hook wrapper 非 thin/fail-open）、#6499（内置 cc-plugin-sec-default 跳过 session.append hook，0 observation）、#6619/#6530（TeamBrain/CMEM Pro 的 OAuth consent 流程卡住）——从"个人插件"走向"团队产品"时的工程债集中爆发。

### 争议焦点
记忆层该不该"主动 Injection"？claude-mem 的默认行为（SessionStart 注入上下文 + v17 注入营销）与 CLAUDE.md"由用户写规则"的克制路线形成鲜明对比。supermemory 的横评也把"何时看到记忆（每轮 / 每会话 / 模型主动调用）"列为第一选型问题——注入时机既是产品力，也是权力边界。

## ⚔️ 竞品对比

| 项目 | 存储/形态 | 触发方式 | 与 claude-mem 差异 |
|------|-----------|----------|-------------------|
| Claude Code 内置 auto memory | 本地 `~/.claude/projects/` 索引 | 每会话前 200 行/25KB | 零安装、无 hook 风险，但无跨 Agent/语义检索 |
| Mem0 | 向量 + 可选图，API/MCP | 模型主动 add_memory | 通用 Agent 基础设施，非编码会话专用，合规覆盖更全 |
| Supermemory | 云/本地，profile + 搜索 | 每轮实质 prompt 搜索 | 跨机/跨 Agent 共享更强，但记忆在云端或需 self-host |
| Basic Memory | Markdown + 本地 SQLite 索引 | 工具写入 | 文件可读可改，AGPL-3.0，无自动捕获 |
| Memento | Markdown 页面 + 层级组织 | 自动召回 | 可读可编辑但闭源、需联网 |

**选择建议**：一人一机、想自动捕获且数据留本地 → claude-mem（但锁版本、关云开关）；零折腾只写规则 → CLAUDE.md + auto memory；跨机/跨 Agent 共享 → supermemory 或 CMEM Cloud；搭建自己的 Agent 记忆后端 → Mem0。

## 🎯 核心研判

### 项目优势
- 跨 Agent 适配层是真资产：15+ 平台、每种宿主的失败语义都有Explicit处理，这是最难复制的部分。
- "渐进式披露 + 显式预算 + 丢弃提示"是 Agent 上下文管理的成熟范式，值得直接借鉴。

### 项目风险
- **信任风险最高**：v17 营销注入（Issue #6517）+ v15 提示词上传风波，直接冲击"本地优先、数据不出机"的核心承诺——对隐私敏感场景是硬伤。
- **安全风险**：Worker API 无认证 + 0.0.0.0 默认绑定 + 路径遍历，不适合非个人机器。
- **工程债**：hook wrapper 启动开销、Chroma sidecar 泄漏、86.6% 单人贡献、周级版本变动——生产集成必须锁版本。
- **平台依赖**：高度依赖各 Agent hook API，宿主一变即可能失效；官方若内置记忆，价值被根本挑战。

### 适用 / 不适用
- ✅ 个人开发机上的 Claude Code/Codex/Cursor 重度用户，跨会话保持项目知识，能接受锁版本与手动调参。
- ❌ 隐私合规严格的行业（除非彻底关闭云开关并审计）；云 VM / 共享机器（安全审计未过）；需要开箱即用零风险的团队（等它治理成熟）。

### 趋势判断
高速增长但进入"信任与治理的考验期"：122k⭐ 说明需求真实，但营销注入、隐私上传、API 无认证三件事叠加，能否从"个人极客工具"跨到"团队基础设施"，取决于它能否把 fail-open hook、sidecar 契约、认证与营销边界做成制度（plan-14~23 系列 Issue 显示官方确实在系统化推进）。

## 📂 关键文件路径速查

| 路径 | 作用 |
|------|------|
| `src/cli/adapters/claude-code.ts` | 平台归一：三态 submitted_prompt（58-65）、PostToolUseFailure 语义（39-47） |
| `src/cli/adapters/` | 15+ Agent 适配（codex / cursor / gemini / windsurf / kiro / devin …） |
| `src/cli/handlers/context.ts` | SessionStart 上下文组装、10,000 字符预算裁剪（259-273）、team brief 2s 超时（72） |
| `src/core/schemas/memory-item.ts` | 记忆 Schema（8-30），platformSource 去规范化 |
| `plugin/hooks/hooks.json` | hook 注册（SessionStart/UserPromptSubmit/PostToolUse/PostToolUseFailure…）与超长 shell 包装（14） |
| `services/sync-api/src/` | 同步服务：auth / limits / projection / user-queue / sockets |
| `docs/architecture/observer-lifecycle.md` | observer 生命周期设计文档 |
| `scripts/hook-service.cjs` / `worker-service.cjs` | v17 营销注入事件涉及的文件（Issue #6517） |

> 数据来源：GitHub API 实时元数据（2026-12-08）、源码实读（带行号）、一手 Issue #6517/#3605/#3610/#6499 等、以及上节标注的 6 个第三方来源。隐私上传与营销注入为单一第三方/一手 Issue 口径，已逐条标注，未升格为项目事实。
