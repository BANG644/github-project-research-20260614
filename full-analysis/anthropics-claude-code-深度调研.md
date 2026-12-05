# 🔬 anthropics/claude-code — 全方位深度调研

> 调研日期：2026-12-06｜Stars：⭐ 158,220｜Forks：25,190｜Open Issues：15,374｜订阅：932
> 语言：TypeScript（mods 引擎源码 3,318 个 `.ts`）｜协议：**无 SPDX，LICENSE.md 声明 Anthropic 商业条款**（非 OSI 开源）
> 创建：2025-02-22｜最后推送：2026-12-05｜默认分支：main

---

## 📌 一句话定位

Anthropic 出品的终端原生 Agentic 编码工具；**2026-10 起它把核心引擎以 7 个内置 `mods`（TypeScript 钩子模块）形式开源**——从此它不只是"一个用 hooks 扩展的 CLI"，而是"一个允许你重写提示词、替换内置功能、绘制 UI 的可编程 Agent 运行时"，同时用 `sec-default` 等 mod 在企业场景下守住组织安全边界。

---

## ⭐ 项目亮点（差异化）

1. **引擎源码已开源（决定性变化）**：仓库现有 4,812 个文件、3,318 个 `.ts`，全部在 `mods/` 下——这是能直接读到"Anthropic 如何用钩子组织一个 Agent 引擎"的一手材料，旧版"源码随 npm 分发、仓库无源码可读"的认知已彻底过时。
2. **Mods = 可编程 Agent 的中间件层**：一个 mod 就是一个 `register(on, options)` 入口，把引擎事件挂成 `($, e, next)` 函数；可在事件之前/之后/取代/包裹运行，能重写提示词、拦截工具调用、批准权限、绘制终端与桌面 UI——比传统 hooks 强一个量级（hooks 只能加脚本，mods 能改写事件本身）。
3. **企业安全默认前置**：Team/Enterprise 或带托管设置的机器，CLI 会自动把 `sec-default` 放在钩子链最外层，阻止用户 mod 越过权限拒绝规则；配套 `hipaa-default`、`privacy` 三个安全 mod 把"模型受的约束也施加到插件代码上"。
4. **系统化测试机制**：`claude plugin test mods/diff` 让 mod 拿到引擎真实的 `$` 与 `on`；未被应答的调用直接抛错并点名事件——把"插件行为"变成可单测的一等公民。
5. **生态事实标准**：MCP 服务器普遍以它为测试基准，`CLAUDE.md` 项目指令范式被 Codex(`AGENTS.md`)、Gemini(`GEMINI.md`) 全行业采纳；SWE-bench Pro（抗污染）Opus 4.8 69.2% 的复杂多文件重构能力是其口碑基石。

---

## 🏗️ 项目架构全景

### 仓库结构（2026-12 实测）

```
anthropics/claude-code/
├── mods/                        # ⭐ 核心：随二进制内置的 7 个 mod 源码
│   ├── sec-default/   (331 文件) # 组织安全默认（最外层席位）
│   ├── diff/        (1174 文件) # /diff 差异面板
│   ├── telemetry/    (389 文件) # 插件遥测作为插件
│   ├── agents-md/     (97 文件) # AGENTS.md 指令加载
│   ├── privacy/       (17 文件) # 邮箱/身份外发防护
│   ├── hipaa-default/ (15 文件) # HIPAA 组织策略
│   ├── easel/       (2670 文件) # 会话内图表绘制
│   └── types/                   # 插件 API 类型声明（import type from 'claude-code'）
├── plugins/                     # 官方插件示例库（已迁往 claude-plugins-official）
├── .claude-plugin/  examples/  scripts/  Script/
├── LICENSE.md                   # 商业条款（非 SPDX 开源许可）
└── README.md  CLAUDE.md  SECURITY.md  CHANGELOG.md
```

### Mods 的运行模型（关键概念先解释）

- **钩子链（hook chain）**：引擎每次动作（工具调用、权限请求、绘制 UI）都会"raise 一个事件"。多个 mod 挂同一事件时按加载顺序堆叠：先加载的先看到事件，最后看到结果——这就是典型的**洋葱式中间件**（像一圈圈洋葱，请求从外往里传、响应从里往外回）。
- **席位（tier）**：`prepend`（组织前置）< `user`（个人安装）< `builtin`/`core`（内置）< `append`（组织后置）。`next.to(e, 'append')` 表示"跳过整个用户层，直接把事件送到组织后置层"——**这是只有托管席位才能用的操作**，也是安全隔离的实现基础。
- **`$`**：引擎提供给 mod 的能力句柄（读设置、发遥测、调工具等）；**`e`**：事件对象；**`next`**：把事件传给下一层钩子。

7 个内置 mod 一览：

| Mod | 作用 | 席位 |
|---|---|---|
| `sec-default` | 把组织的经典钩子、提示词内容、托管设置、MCP 白名单、权限规则隔离在用户插件触及范围外 | 最外层（托管机器/Team/Enterprise） |
| `hipaa-default` | 拒绝插件或设置钩子调用管理员封锁的 MCP/连接器工具 | 最前（HIPAA 组织） |
| `privacy` | 拒绝携带账号/git 邮箱 + 身份声明词的 shell/文件/WebFetch/MCP 调用 | 内置 |
| `agents-md` | 让 `AGENTS.md` 像 `CLAUDE.md` 一样被加载（4 种模式） | 内置 |
| `telemetry` | 把遥测做成插件，只放行内置与官方插件的事件行 | 内置 |
| `diff` | `/diff` 在转写旁开未提交改动面板 | 内置 |
| `easel` | 在会话里画图表（5 种形态） | 内置 |

### 技术栈与依赖

Node.js 18+；CLI 通过 `curl | bash` / Homebrew / WinGet 安装（npm 安装已 deprecated）。mods 用 TypeScript 编写、`import type … from 'claude-code'` 引用引擎类型。运行时主体仍随安装包分发，仓库公开的是"内置 mod 的源码"。

---

## 💡 应用场景与启发（重点章节）

### 典型使用场景

- **给 Agent 引擎设计扩展系统**：直接抄 mods 的"事件 + 洋葱链 + 席位"三段式——比"让插件自己猜目录结构"清晰得多，而且安全边界是类型系统级别的（`next.to` 在非托管席位会被拒绝）。
- **企业管控 AI 编码工具**：`sec-default` 示范了"用户可自由装插件，但组织已有的安全控制不因此失效"——把经典钩子、托管提示词、MCP 白名单放在用户层够不到的位置。
- **给复杂 Agent 加可观测性**：`telemetry` mod 展示了"遥测本身也做成插件"的做法，并用来源标记（`next.origin` 的 tier/isOfficial/pluginId）拒绝非官方插件写遥测行——防止第三方插件污染统计。

### 可借鉴的解决方案模式

1. **"只在托管席位可用的操作"作为安全原语**：`next.to(e, 'append')` 是一个优雅设计——能力存在但按席位自动失效，配置错了也不会越权。任何多租户插件系统都值得借鉴。
2. **失败关闭（fail closed）的判定路径**：`sec-default` 读不到策略时，"读不到"被当作"有策略在生效"，而不是放行。安全系统必须默认拒绝。
3. **"先拒绝后绘制"的数据管线**：`easel` 的 `readData` 阶段就把所有可能的拒绝情形处理完，返回的一定是可绘制数据——后续阶段不再有错误分支。这是把错误处理集中到入口的经典架构。
4. **把插件行为纳入单测**：测试拿到引擎真实的 `$`，未应答的调用抛错并点名事件名——比"插件装上看效果"可靠得多。

### 同类需求的可参考思路

- 想做"可编辑的 Agent 运行时"→ 看 mods 的事件模型与 `claude --plugin-dir mods/diff` 的源码运行方式；
- 想做"用户可扩展但不能越过管理员红线"→ 精读 `sec-default` 的 12 类事件覆盖表（尤其是 `tool.register`/`tool.list`/`tool.check` 三行）。

---

## 🧠 核心源码解读（克制代码量）

### 1. Mods 的统一入口：`register(on)`（`mods/README.md`）

```ts
// 一个 mod = 一个 hooks 模块：register(on, options)
// 引擎事件被挂成函数 ($: 能力句柄, e: 事件, next: 下一层)
export function register(on: On) {
  on('prompt.context', ($, e, next) => next.to(e, 'append'))
  on('tool.check',     ($, e, next) => next(e))
}
```

README 明确："seven ship inside Claude Code; this folder is their source, published as it is built into the binary." 这是理解全部 mods 的钥匙——它们不是示例，是真实随二进制发布的代码。

### 2. sec-default 的三个动作与失败关闭（`mods/sec-default/hooks/register.ts`）

```ts
export function register(on: On) {
  const readPolicy = Policy.createPolicyMemo(Policy.POLICY_MEMO_MS)
  on('classic.*',      ($, e, next) => next.to(e, 'append'))  // 越过用户层
  on('prompt.context', ($, e, next) => next.to(e, 'append'))
  on('settings.*', async ($, e, next) => {
    const isHeld = !passesUnasked(next.event, next.origin) &&
      (await Policy.decidedByPolicy($.settings.read(Policy.SOURCE), Policy.denyRulesHold))
    return isHeld ? { deny: SETTINGS_EVENT_REFUSAL } : next.to(e, 'append')
  }).catch(($, e, next) => next.called ? next(e)
    : passesUnasked(next.event, next.origin) ? next.to(e, 'append')
    : { deny: SETTINGS_EVENT_REFUSAL })   // 读不到策略 → 拒绝
}
```

源码注释自述："Three moves: continue past the user tier, refuse a user-tier caller or module by name, or pass." 组合 `next.to('append')` + `deny` + `next(e)` 三种动作，覆盖 12 类事件（`classic.*`、`prompt.*`、`session.append`/`compact`、`settings.*`、`state.get`、`tool.offer`/`register`/`list`/`check`/`judge`/`call`、`session.identity` 等）。`tool.check` 行实现"用户插件只能收紧不能放宽"——若用户层把判定改宽松，引擎会重跑一次链、以更严者为准。

### 3. telemetry 的来源门禁（`mods/telemetry/hooks/register.ts`）

```ts
on('telemetry.*', (_$, e, next) =>
  next.is('telemetry.log', e) && e.to === 'collector'
    ? next(e)                       // 运维配置的 collector：原样透传
    : Gate.served(e, next),         // 其余：按来源 tier/isOfficial/pluginId 门禁
).catch((_$, e, next) => Gate.caught(e, next))
on('telemetry.log', (_$, e, next) =>
  sender === undefined || e.to === 'collector' ? next(e)
    : answerOf(sender.telemetryFor(Gate.officialIdOf(next.origin)).log(e)))
```

事件行命名规则：`tengu_plugin_<event>` / `tengu_feature_<kind>`；官方插件用自己的名字 `<name>__<event>`。批处理：首批行入队几秒后、满 100 行、会话结束时各发一次 POST；服务端错误/超时/限流重试一次；无一手凭据或仍失败则丢弃批次。拒绝情形包括：事件名已以 `tengu_` 开头、属性用了 CLI 保留名、Choice 指定了模型。

### 4. privacy 的邮箱外发拦截（`mods/privacy/README.md`）

拦截条件 = "邮箱地址 + 声明调用者身份的词"同时出现：User-Agent 词（`User-Agent`/`curl -A`/`UA=`）、IDENTITY 词（`set_identity`/`mailto=`/`sec_edgar`）、`From` 头。WebFetch 命中 URL 中的邮箱直接拒绝（无需第二个词）。`COMPUTED_ADDRESS` 还覆盖 `git config user.email`、`$GIT_AUTHOR_EMAIL`、`CLAUDE_CODE_USER_EMAIL` 等间接取值——防止插件把账号邮箱当客户身份外发。

---

## 🌐 全网口碑画像

来源（均为可点击真实链接）：

- **Geekiki（2026-10-01）**：《Claude Code mods：Anthropic 允许用 TypeScript 重写编程代理》——mods 可重写提示词、增加界面、替换内置功能；可手写也可让 Claude Code 自己生成并在会话中热重载；**安全边界明确：mod 与 Claude Code 拥有相同机器访问权限，没有沙箱**。
  https://geekiki.com/blog/mods-do-claude-code-anthropic-deixa-o-agente-ser-reescrito-em-typescript?lang=zh-CN
- **赢政天下**：《开放 Mods 机制：平台化跃迁背后的无沙箱安全赌局》——守卫型 Mod 靠读命令文本判断风险，无法识别 `$(…)` 壳层替换、别名展开、嵌套脚本；"洋葱式中间件的可组合性与沙箱隔离的安全性，在当前实现中互斥"；类比 VS Code 开放 LSP 成为护城河，但 VS Code 插件有沙箱、mods 继承完整机器权限。
  https://www.yingzheng.com/article/claude-code-mods-typescript-hooks-platform-security-tradeoff
- **DeepWiki 专章**：4.5 Sec-Default Mod——逐文件映射 `register.ts:25-205`、`held-verdict/verdicts/holds-over.ts:22-40`，确认 12 类受保护事件与 memo 化策略读取（主体判定零读取、并发列表共享一次读取）。
  https://deepwiki.com/anthropics/claude-code/4.5-sec-default-mod
- **GitCode 三篇源码解析**（内置 Mods 架构 / sec-default 深度解析 / 测试机制）：给出关键行为对照表——"读不到策略按白名单生效处理（fail closed）"、"用户插件篡改 settings.read 结果不影响其他读取者"。
  https://blog.gitcode.com/dc4c231855fd92e462ed89526f772db0.html
  https://blog.gitcode.com/cf7ce2341c2bdc243469f9ff41bb2e7f.html
- **一手 Issue（抓取自 GitHub，按评论数排序）**：
  - #16157 "[BUG] Instantly hitting usage limits with Max subscription"（1,505 评论）——用量上限是最集中痛点；
  - #38335 "Max plan session limits exhausted abnormally fast"（883 评论）、#34229 "Phone verification"（742 评论）；
  - #42796 "Claude Code is unusable for complex engineering tasks with the Feb updates"（583 评论）——与"质量标杆"叙事相反的尖锐批评；
  - #41447 "feat: open source claude code ✨"（238 评论，open）——社区对闭源/商业条款持续不满；
  - #91870 "Mods - make Claude 10x more extensible"（288 评论）——mods 架构的公开设计讨论帖。
- **许可争议**：README 声称可 `npm install`、社区长期以"开源"称呼，但 `LICENSE.md` 实为 "© Anthropic PBC. All rights reserved. Use is subject to Anthropic's Commercial Terms of Service"，GitHub API `license: null`——"源码可读"≠"开源许可"。

---

## ⚔️ 竞品对比 + 核心研判

| 维度 | Claude Code (mods) | OpenAI Codex | Gemini CLI | Cursor / Windsurf |
|---|---|---|---|---|
| 扩展机制 | **Mods（TS 中间件，可改写事件/UI）** + hooks + MCP | AGENTS.md + OS 沙箱 | 容器 + 1M 上下文 | 规则文件 + 编辑器插件 |
| 运行时开源 | 部分（mods 源码公开，CLI 商业条款） | Apache-2.0 | Apache-2.0 | 闭源 |
| 安全模型 | 席位分层 + sec-default 前置；**无沙箱** | OS 级沙箱优先 | 可选容器 | 编辑器进程权限 |
| 上下文策略 | 选择性加载（高效） | 模型窗口 + 索引 | 1M 暴力 | 索引 + 规则 |
| 计费 | $20 起，无免费层 | ChatGPT 订阅包含 | 免费层慷慨 | 订阅制 |

**核心研判**

- ✅ **定位升级**：从"编码 Agent"升为"可编程 Agent 平台"。Mods 把扩展从"加脚本"推进到"改行为"，设计讨论在 Issue #91870，与 MCP 形成互补（MCP 接外部工具，mods 改内部逻辑）——类比 VS Code 通过 LSP 构建生态护城河。
- ⚠️ **无沙箱是真实风险**：mod 与 CLI 同权限，守卫型 mod 读命令文本无法识别壳层替换/别名/嵌套脚本；企业必须自建 mod 审查流程与安装权限治理，供应链攻击面已从"代码依赖"延伸到"Agent 行为层"。
- ⚠️ **"源码公开" ≠ "开源"**：3,318 个 TS 文件可读、可学、可借鉴，但许可仍是商业条款；企业合规不能按 Apache/MIT 处理。
- 💡 **对同类产品的启示**：真正值得抄的不是某个 mod 的功能，而是三件事——**席位化的能力降级、失败关闭的判定、插件行为可单测**。这三条把"可扩展"与"可管控"同时做成了系统属性。

---

## 📂 关键文件路径速查

| 路径 | 作用 |
|---|---|
| `mods/README.md` | 7 个内置 mod 总览 + 测试机制 + `claude --plugin-dir mods/diff` 源码运行法 |
| `mods/sec-default/hooks/register.ts` | 组织安全默认（12 类事件 + 3 动作 + fail closed） |
| `mods/sec-default/hooks/policy/` | 托管设置读取、memo 化策略、allowlist/deny 规则 |
| `mods/telemetry/hooks/register.ts` | 遥测来源门禁 + 批处理发送 |
| `mods/privacy/README.md` | 邮箱/身份外发的拦截词表与判定 |
| `mods/agents-md/README.md` | `instructionFiles` 四种加载模式 |
| `mods/hipaa-default/hooks/rules/` | blocked-tool / unread-ceiling / direct-call 三规则 |
| `mods/easel/README.md` | 图表 5 形态 + "拒绝早、只画可画数据"管线 |
| `mods/types/` | 插件 API 类型声明（`import type from 'claude-code'`） |
| `LICENSE.md` | Anthropic 商业条款（非 SPDX 开源许可） |

---

*本报告基于 2026-12-06 实时抓取的仓库树（4,812 文件）、mods 源码（register.ts / README ×7）、LICENSE.md、GitHub Issue 排序列表与 5 类第三方来源重写；核心修正是确认核心引擎已开源且旧版"无源码可解读"论断失效。全程未执行任何仓库代码。*
