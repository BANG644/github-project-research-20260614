# ChromeDevTools/chrome-devtools-mcp — 浏览器厂商把 DevTools 开给 Agent 的深度调研（v1.15.0 重写版）

> **调研时间**：2026-12-07 ｜ **编号**：#80 ｜ **Stars**：61,273⭐ ｜ **Forks**：5,072 ｜ **Open Issues**：78
> **许可证**：Apache-2.0 ｜ **主语言**：TypeScript ｜ **npm 版本**：1.15.0 ｜ **末次推送**：2026-12-03
> **仓库**：https://github.com/ChromeDevTools/chrome-devtools-mcp
> **本次为全文重写**：旧稿（2026-07-31，47,976⭐）只讲「26+ 工具 + formatters + 守护进程」；此后仓库新增 8 个 Agent Skills 目录、`set_logpoints` 运行时日志点、扩展/内存调试 flag，并积累一批高信息量一手 Issue（最小化窗口截图必挂、同意弹窗超时死锁、未配对 keyDown）。旧稿的口碑章节零外链、源码解读为概念复述，已不达标。

## 📌 一句话定位

Google Chrome DevTools 团队官方维护的 MCP 服务器：让编码 Agent 用标准协议控制**并深度检视**一个活的 Chrome——不只是点击截图，而是把 trace 性能分析、网络、堆快照、Lighthouse、CSS 计算样式变成 Agent 原生工具；同时提供独立 CLI 与 8 个技能包，覆盖「怎么用 DevTools 解决问题」的方法论。

## ⭐ 项目亮点（差异化）

1. **厂商亲自下场且 Agent-Agnostic**：不是社区包装 CDP，而是维护 DevTools 的团队输出能力；`docs/design-principles.md` 第一条就是「用 MCP 这类标准，不锁定任一 LLM」。官方承诺跟随 Extended Stable Chrome，只支持 Google Chrome 与 Chrome for Testing。
2. **调试深度无对手**：性能 trace + insight、Lighthouse、`set_logpoints`（不修改源码在脚本/源文件行号记录运行时值，支持 source map）、CSS 计算样式/匹配规则/cascade、堆快照——这些是 Playwright MCP 等自动化工具没有的原生 DevTools 能力。
3. **「技能包」先于「工具表」**：仓库 `skills/` 下有 8 个 SKILL.md（chrome-devtools / chrome-devtools-cli / a11y-debugging / cookie-debugging / debug-optimize-lcp / inspect-in-devtools / memory-leak-debugging / troubleshooting），把「导航→等待→快照→交互」「大输出走 filePath」「并行调用但要保序」写进技能；README 提供插件市场一键安装（Claude Code / Codex / Copilot / Gemini CLI）。
4. **Token 预算被当成架构约束**：`formatters/` 把原始 CDP 数据先摘要再进上下文；Reference over Value——截图/trace/video 只返回文件路径或 resource URI；`--slim` 模式回应「工具 schema 吃 token」批评，且技能明确声明不适用于 slim。
5. **文档里写设计原则而不是只写 API**：七条原则（Agent-Agnostic / Token-Optimized / Small Deterministic Blocks / Self-Healing Errors / Human-Agent Collaboration / Progressive Complexity / Reference over Value）是 Agent 工具设计的公开范本。

## 🏗️ 项目架构全景

```
src/
├── McpContext.ts / McpPage.ts / McpResponse.ts      # MCP 会话与页面抽象
├── ToolHandler.ts + tools/                          # 工具层（分类注册）
│   ├── performance.ts / lighthouse.ts / memory.ts   # DevTools 独占深度能力 ⭐
│   ├── network.ts / console.ts / screenshot.ts / input.ts / script.ts
│   ├── emulation.ts / screencast.ts / webmcp.ts
│   └── slim/tools.ts                                # 精简工具集
├── formatters/                                      # 原始数据 → 语义摘要 ⭐
│   ├── NetworkFormatter / ConsoleFormatter / HeapSnapshotFormatter / IssueFormatter
├── utils/WaitForHelper.ts                           # 动作后自动等待（可靠性核心）⭐
├── daemon/{daemon,client,chrome-devtools-cli,types,utils}.ts  # 长生命周期浏览器
├── devtools/DevToolsConnectionAdapter.ts            # 与 devtools-frontend 桥接
└── telemetry/                                       # 使用统计（默认开，可 opt-out）
skills/                                              # 8 个 Agent 技能，教模型正确用工具 ⭐
docs/{design-principles,tool-reference,cli,troubleshooting}.md
```

**双引擎**：自动化走 puppeteer（动作 + 自动等待），深度检视走 DevTools 前端桥接。单一 MCP server 里「可靠点击」与「能读 trace」共用同一页面状态，是它区别于纯 CDP 包装器的关键。

**运行形态**：默认首次工具调用才启动浏览器（连接 MCP 本身不会启动 Chrome）；`--autoConnect` 可连 Chrome 153+ 的远程调试开关；另有 `--browserUrl` 连已有调试实例；npm 包同时提供 `chrome-devtools` CLI，可脱离 MCP 写脚本。

## 💡 应用场景与启发（重点章节）

**可用场景**：
- **前端 bug 闭环**：Agent 看源码映射后的 console → 查 network → 截图验证 → 改代码 → 再验证，省掉「人肉在 DevTools 与 AI 之间搬运信息」。
- **CSS / 布局调优**：截图自查 → 调参 → 再截图；第三方实测有「7 轮人工描述 → 2 轮解决」的案例（见口碑，属个人体验）。
- **性能诊断**：对话内录 trace 并提取 insight；`debug-optimize-lcp` 技能专门处理 LCP；CrUX 真实用户数据默认可能随 trace URL 发给 Google，企业内建议 `--no-performance-crux`。
- **无障碍与 Cookie 排障**：`a11y-debugging` / `cookie-debugging` 技能把 DevTools 面板操作变成可复用的 Agent 工作流。
- **E2E 失败自诊断**：测试失败时让 Agent 读 console/network/memory 给出原因，而不是只报断言失败。

**给同类需求的启发**：
1. **给重型 API 做「语义摘要层」而不是直接暴露**：`formatters/` 独立成层，把「5 万行 JSON」压成「LCP 3.2s，瓶颈在 X」。任何把 CDP、浏览器、数据库、系统指标包装给 Agent 的项目都该复制这个分层。
2. **把工具的「用法知识」也作为可分发资产**：光有 MCP schema 不够，模型容易乱序调用或把大输出塞进上下文；本项目用 `skills/` 明确 `navigate → wait → snapshot → interact` 顺序、`includeSnapshot:false` 默认值、`filePath` 大输出策略。`--slim` 与技能配合，说明「工具数量」和「工具用法」是两件事。
3. **等待策略内建到动作里**：`WaitForHelper` 让 Agent 不必自己写 sleep，把「自动化不可靠」的常见根因收进基础设施。
4. **错误信息要可自我修复**：Self-Healing Errors 原则要求返回上下文和修复建议——扩展工具缺失时技能直接让 Agent 停手并提示改成 `--categoryExtensions`，而不是让模型猜工具名。
5. **企业落地的默认开关要单独审计**：遥测默认开启、性能 CrUX 默认可能外发、浏览器内容全量暴露给 MCP 客户端——`--no-usage-statistics` 与 `--no-performance-crux` 应写进内网部署基线。

## 🧠 核心源码解读（克制代码量）

### 1. docs/design-principles.md 的七条原则（全文仅 1KB，信息密度极高）

```text
- Agent-Agnostic API: Use standards like MCP. Don't lock in to one LLM.
- Token-Optimized: Return semantic summaries. "LCP was 3.2s" is better than 50k lines of JSON.
- Small, Deterministic Blocks: Give agents composable tools (Click, Screenshot), not magic buttons.
- Self-Healing Errors: Return actionable errors that include context and potential fixes.
- Reference over Value: for heavy assets ... return a file path or resource URI, never the raw data stream.
```

注意最后一条自带例外说明：部分 MCP 客户端能直接显示图片，所以「返回路径」不是死规则——这种「原则 + 例外边界」的写法比口号式规范更可用。

### 2. WaitForHelper.ts：稳定 DOM 判定与 loaderId 陷阱

```typescript
async waitForStableDom(): Promise<void> {
  // Bound the setup evaluation against the stable-DOM timeout ...
  this.#page.evaluateHandle(timeout => {
    let timeoutId: ReturnType<typeof setTimeout>;
    clearTimeout(timeoutId);
    timeoutId = setTimeout(() => { ... }, timeout);
    ...
  }, this.#stableDomTimeout);
  this.#abortController.signal.addEventListener('abort', async () => { ... });
}
```

代码用 `AbortController` 串起页面内 MutationObserver 与超时分支；`waitForEventsAfterAction()` 里还有一条很实在的注释：若在导航事件发生后重新取 loaderId，「可能记录新 loader 并一直等到超时」。这类注释说明可靠性来自对 CDP 事件时序的耐心处理，而不是简单 `sleep`。

### 3. skills/chrome-devtools/SKILL.md：把「正确使用」写进技能

```markdown
**Page targeting**: Page-scoped tools require a `pageId` parameter ...
**Efficient data retrieval**
- Use `filePath` parameter for large outputs (screenshots, snapshots, traces)
- Use pagination (`pageIdx`, `pageSize`) and filtering (`types`) to minimize data
- Set `includeSnapshot: false` on input actions unless you need updated page state
**Runtime values**: Use `set_logpoints` to log expressions at script or source-file
lines (source maps supported) instead of editing code.
```

技能还明确「本技能不适用于 `--slim` 模式」——避免模型把不存在的工具教给用户。这是 Agent 技能维护中极易忽略的一致性义务。

## 🌐 全网口碑画像

- **菜鸟 AI《Windows 安装排错与实测指南》**（https://www.cn486.com/news/4476233）：MCP 以独立子进程启动，继承的 PATH 与终端会话不一致，`npx` 找不到；默认 `startup_timeout_ms` 5 秒，首次启动要下载 Chrome Driver 常超时，建议 20–30 秒。作者还强调连接的是**新 Chrome 实例**而非当前窗口，须 `--remote-debugging-port=9222 --user-data-dir=...`；若不加 user-data-dir 会加载默认 profile，把 cookie/登录态暴露给 AI。
- **阿里西西《在 Windows 上折腾了两个晚上》**（https://www.alixixi.com/wz/448406.html）：9222 端口占用时**静默失败**，AI 自信宣称已看到页面，实际连了空浏览器；CSS 布局案例中 7 轮描述 → 2 轮解决，但也指出 trace 文件过大导致 AI 分析截断、1px 偏移截图看不出、整体节奏偏慢，明确「不是装了之后开发体验直接起飞」。
- **GitHub Issue #3598**（2026-11-24，open，9 评论，https://github.com/ChromeDevTools/chrome-devtools-mcp/issues/3598）：Chrome 窗口最小化时 `take_screenshot` 必挂——报告用原始 CDP 对照实验给出「in front 0/30、covered 0/30、minimized 30/30」，180 秒后 `Page.captureScreenshot timed out`，且后续工具排队等待。这是可复现的确定性缺陷。
- **GitHub Issue #2778**（2026-09-19）：`--autoConnect` 把 CDP 连接延迟到首次工具调用，Chrome 153/Windows 的远程调试同意弹窗要用户点，但宿主 60 秒工具超时先杀进程 → 同意丢失 → 下次重来；建议改在 MCP init 阶段连接（超时更长）。[#825](https://github.com/ChromeDevTools/chrome-devtools-mcp/issues/825)（23 评论）持续要求「记住本机授权」。
- **GitHub Issue #2309 / #2347**（输入可靠性）：用户报告 Windows 上出现系统级空格键卡住需重启；贡献者定位到 `src/tools/input.ts` 的 `press_key` 三步序列没有 `try/finally`，异常时修饰键 keyUp 丢失并提了 #2347，但**维护者诚实说明** CDP 注入输入不经 Windows 输入队列，无法解释「拔掉键盘仍重复、重启才好」，不把修复包装成完整解决。这种「承认未完全解释」的态度比营销式 closure 更可信。
- **其他一手痛点**：[#1921](https://github.com/ChromeDevTools/chrome-devtools-mcp/issues/1921)（18 评论）标签页过多时浏览器挂/崩；[#3070](https://github.com/ChromeDevTools/chrome-devtools-mcp/issues/3070)（14 评论）多 Chrome 会话/进程支持；[#2199](https://github.com/ChromeDevTools/chrome-devtools-mcp/issues/2199) 密码弹窗会拦截输入事件。
- **留声与视（Codex 进程泄漏排查）**（https://nenufm.com/posts/codex-app-mcp-process-leak）：Windows 任务管理器出现大量 node 进程，定位为 Codex App 为内部 thread 反复初始化 STDIO MCP 且回收不及时——问题在宿主而非本仓库，但提醒 STDIO MCP 的进程生命周期必须有宿主侧治理。

## ⚔️ 竞品对比 + 核心研判

| 维度 | chrome-devtools-mcp | Playwright MCP | Browserbase | agent-browser (Vercel) |
|------|--------------------|----------------|-------------|------------------------|
| 背书 | Google Chrome DevTools 团队 | 微软 | 商业公司 | Vercel |
| 深度调试（trace/堆/LCP/CSS 规则）| ✅ 独有 | ❌ | ⚠️ 有限 | ❌ |
| 跨浏览器 | ❌ 仅 Chrome/Chrome for Testing | ✅ Chromium+FF+WebKit | ✅ 云端 | ⚠️ |
| 真实登录态页面 | ✅ 连现有调试实例 | ⚠️ | ❌ | ⚠️ |
| 云端并发 | ❌ 本地 | ⚠️ | ✅ 托管 | ⚠️ |
| 附带 Agent 技能 | ✅ 8 个 SKILL.md | ⚠️ | ❌ | ⚠️ |
| 成本 | 免费开源 | 免费开源 | 付费 | 免费 |

**核心研判**：
- **护城河是「DevTools 能力 + 官方维护 + Agent 方法论」三件套**，不是单纯的 CDP 封装。竞品可以在自动化上追平，但要追平 trace insight / Lighthouse / 堆快照与对应技能包，成本很高。
- **短板同样是官方身份带来的**：只支持 Chrome；遥测/CrUX 默认行为需企业显式关闭；Chrome 版本与同意弹窗机制变化会直接打断连接路径（#2778 就是例证）。
- **稳定性风险集中在窗口/焦点/输入层**：最小化截图 30/30 挂、标签页多时崩溃、密码弹窗吞输入、未配对 keyDown——这些不是工具缺功能，而是「Agent 操控真实桌面浏览器」的固有难题，短期内不会消失。
- **适用结论**：前端深度调试与性能诊断首选；跨浏览器 E2E 仍需 Playwright MCP 兜底；大规模并发用云端方案。Windows 用户应预留半天的环境排错时间，并把 9222 端口检查、user-data-dir 隔离、超时调高写进团队文档。

## 📂 关键文件路径速查

| 路径 | 作用 |
|------|------|
| `docs/design-principles.md` | 七条 Agent 工具设计原则 ⭐⭐（全文仅 1KB） |
| `skills/chrome-devtools/SKILL.md` | 页面定位 / 大输出 / set_logpoints / 并行顺序 ⭐ |
| `skills/`（8 个目录） | CLI、a11y、cookie、LCP、内存泄漏、troubleshooting 等技能 |
| `src/utils/WaitForHelper.ts` | 稳定 DOM + 动作后事件等待，AbortController 与 loaderId 陷阱 ⭐ |
| `src/formatters/` | 原始数据 → 语义摘要（Token-Optimized 落地层） |
| `src/tools/input.ts` | press_key 三步序列（#2309/#2347 未配对 keyDown 争议点） |
| `src/daemon/` | client/daemon 分离、浏览器实例共享与清理 |
| `docs/tool-reference.md` / `docs/cli.md` / `docs/troubleshooting.md` | 工具表、独立 CLI、连接排障 |
