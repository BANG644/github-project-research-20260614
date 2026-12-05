# 🔬 multica-ai/andrej-karpathy-skills — 全方位深度调研

> 调研日期：2026-12-06｜Stars：⭐ 238,735｜Forks：23,706｜Open Issues：139｜订阅：1,329
> 语言：纯 Markdown（无运行时代码）｜协议：**CLAUDE.md 无 LICENSE 声明；SKILL.md frontmatter 标 `license: MIT`**（口径不一）
> 创建：2026-01-27｜最后推送：2026-04-20｜默认分支：main

---

## 📌 一句话定位

把 Andrej Karpathy 对"LLM 写代码常见坑"的观察浓缩成一组**行为准则文本资产**——现已从"单个 CLAUDE.md"演进为跨 Claude Code / Cursor / Agent Skills 的多入口分发包（四条原则 + 三份需同步的载体），靠 Karpathy 个人号召力成为 2026 年星标增速最猛的"提示词即项目"现象级仓库（238K⭐）。

---

## ⭐ 项目亮点（差异化）

1. **极致的"少即是多"**：核心内容仍是约 70 行的四条原则，零依赖、零构建——却在半年内涨到 238K⭐，是"内容资产 > 软件资产"的极端案例。
2. **框架式约束而非禁令清单**：四条原则给的是"决策时的优先次序"，不是"不准做什么"的 enumeration——腾讯云/CSDN 分析认为这正是它比 200 行禁令式 CLAUDE.md 更有效的原因（"principle 的复用性远高于 blacklist"）。
3. **多入口分发（旧稿漏掉的关键演进）**：`CLAUDE.md`（Claude Code 项目指令）、`.cursor/rules/karpathy-guidelines.mdc`（Cursor `alwaysApply: true`）、`skills/karpathy-guidelines/SKILL.md`（Agent Skills / `~/.cursor/skills`）、`.claude-plugin/marketplace.json`（插件市场）——同一份内容四种加载方式。
4. **跨工具覆盖**：Claude Code、Cursor、Codex、Gemini 均有对应指令文件约定； Issue 区正在推进 Copilot、OpenClaw、Korean/Japanese/Hindi/zh-CN 翻译与 npx 安装。
5. **显式 Tradeoff 声明**：文件开头写明"bias toward caution over speed. For trivial tasks, use judgment"——诚实标注适用边界，是准则类资产应有的自觉。

---

## 🏗️ 项目架构全景

### 目录结构（2026-12 实测，非"单文件"）

```
multica-ai/andrej-karpathy-skills/
├── CLAUDE.md                          # Claude Code 项目指令（四条原则主体）
├── CURSOR.md                          # Cursor 使用说明 +  contributor 同步义务
├── EXAMPLES.md / README.md / README.zh.md
├── .cursor/rules/karpathy-guidelines.mdc   # Cursor 规则（alwaysApply: true）
├── .claude-plugin/
│   ├── plugin.json
│   └── marketplace.json               # 插件市场元数据（owner: forrestchang）
└── skills/karpathy-guidelines/SKILL.md     # Agent Skill（frontmatter: name/description/license）
```

### 设计哲学

"把资深工程师的直觉外化为可执行的指令集"。它不教领域知识，只约束行为纪律——这是它能跨项目、跨 harness 生效的原因。四条原则：**Think Before Coding**（先亮假设/权衡）、**Simplicity First**（最小代码、拒绝臆测性抽象）、**Surgical Changes**（只动必须动的、只清自己造的垃圾）、**Goal-Driven Execution**（把任务变成可验证目标，循环到通过）。

### 许可口径矛盾（需读者自行留意）

- 仓库根 `CLAUDE.md` 无 LICENSE 声明，GitHub API `license: null`；
- 但 `skills/karpathy-guidelines/SKILL.md` frontmatter 写 `license: MIT`；
- 腾讯云/CSDN 文章引用的是旧仓库地址 `forrestchang/andrej-karpathy-skills`（marketplace.json 的 owner 也仍是 forrestchang），而当前主仓在 `multica-ai/` 下——引用时须核对来源版本。

---

## 💡 应用场景与启发（重点章节）

### 典型使用场景

- **给任意 Agent 项目套"资深工程师纪律"**：把 `CLAUDE.md` 合并进项目指令，立刻获得"先想后写 / 最小改动 / 可验证"基线。
- **Cursor 用户**：直接复制 `.cursor/rules/karpathy-guidelines.mdc`（仓库内已 `alwaysApply: true`）；注意 Cursor 默认**不读** `CLAUDE.md` 和 `.claude-plugin/`。
- **Agent Skill 用户**：安装 `skills/karpathy-guidelines/SKILL.md` 到 `~/.cursor/skills` 或对应 skills 目录，由 harness 语义匹配后按需加载。

### 可借鉴的解决方案模式

1. **"准则类资产"要设计同步协议**：仓库要求改四条原则时**必须手动同步 `CLAUDE.md`、`.cursor/rules/`、SKILL.md 三份**——GitCode 实战文章记录的正是"只改一份导致 Claude 用户与 Cursor 用户看到两套准则、产出风格分叉"的坑。做多入口分发时，要么自动化生成、要么把同步写进 contributor 规约。
2. **description 写太宽 = 无条件常驻**：SKILL.md frontmatter 的 description 含"Use when writing, reviewing, or refactoring code"，几乎覆盖所有代码任务——技能被无条件注入上下文，与"按需加载"理念相悖，可能稀释注意力。这是写 Skill 时的反面教材。
3. **权威感反噬**：技能文件一旦加载，模型会当最高优先级指令执行，哪怕与用户当前意图冲突。需要显式加"用户要求与技能冲突时以用户要求为准"的兜底——**这份仓库的四条原则里没有这条**。
4. **行为框架 > 行为清单**：框架给判断依据（新情况也能选），禁令只覆盖见过的情形；把 CLAUDE.md 分成"通用行为框架（短）+ 项目特定约束（按需）"两部分。

### 同类需求的可参考思路

- 想做"团队编码规范即 Agent 上下文"：以四条原则为骨架叠加技术栈约定，比从零写高效；
- 想做"提示词即开源项目"：它证明了一件事——在 Agent 时代，一份好约定的传播价值可能超过完整软件；但也要准备好应对"没有护城河、易被复制"的现实。

---

## 🧠 核心源码解读（克制代码量）

> 仓库本质是文本资产，所谓"源码"就是指令本身。以下为 `CLAUDE.md` 与 `SKILL.md` 的真实骨架（非代码）。

### 1. 四条原则的可操作判据（`CLAUDE.md`）

```markdown
## 2. Simplicity First
- No features beyond what was asked.
- No abstractions for single-use code.
- If you write 200 lines and it could be 50, rewrite it.
Ask yourself: "Would a senior engineer say this is overcomplicated?"

## 3. Surgical Changes
- Don't "improve" adjacent code, comments, or formatting.
- Every changed line should trace directly to the user's request.
```

每条都带**可操作判据**（"200 行能 50 行写完就重写"），而非"保持简洁"空话——这是它真正能改变 Agent 行为的关键。

### 2. Skill 分发的 frontmatter（`skills/karpathy-guidelines/SKILL.md`）

```yaml
---
name: karpathy-guidelines
description: Behavioral guidelines to reduce common LLM coding mistakes.
  Use when writing, reviewing, or refactoring code to avoid overcomplication,
  make surgical changes, surface assumptions, and define verifiable success criteria.
license: MIT
---
```

`description` 即触发条件——这里的问题正是它过宽（见"启发"第 2 点）。

### 3. Cursor 的同步义务（`CURSOR.md` contributor 章节）

> "When you change the four principles, keep **CLAUDE.md** and **.cursor/rules/karpathy-guidelines.mdc** in sync. If the published skill/plugin text should match, update **skills/karpathy-guidelines/SKILL.md** as well."

三份文件手动同步——这是"无构建步骤的文本项目"最典型的工程债。

### 4. 一手 Issue：扩展提案与持续本地化（GitHub Issue）

- **#110**（open）："Add architecture and code-level discipline guidelines"——提议扩到六条原则，新增 Architecture & Boundaries（层规则、体积预算、边界契约、12 项自检）与 Code-Level Discipline（命名/注释/错误处理/日志/类型卫生/异步/依赖审批/数据库迁移）。**这是项目未来路线图的一手线索**。
- #125（closed）"expand support for wider AI agent ecosystem"、#97（closed）"add codex support"、#104/#25（skill description 可发现性）、#124/#142/#109/#175/#89（韩/日/多语言/印地/zh-CN 翻译）、#84（npx 安装）、#99（OpenClaw 适配）——贡献几乎全在"分发适配"而非"内容本身"。

---

## 🌐 全网口碑画像

来源（均为可点击真实链接）：

- **GitCode 博客《我把 Karpathy 技能包塞进团队仓库，一周后同事集体吐槽：复盘四个落地坑》**——一手落地经验：①Cursor 默认不读 CLAUDE.md，需单独复制 `.mdc`；②改规则只改一份导致两套行为准则、评审会互相指责；③SKILL.md description 过宽导致无条件常驻、上下文污染；④缺"用户要求优先"兜底、AI 拿准则抬杠。
  https://blog.gitcode.com/c5bd25bf77eee5cf03683b6529a143e5.html
- **腾讯云《15 万 star，四条规则让社区炸锅，准确率从 41% 升到 89%》**——深度分析框架 vs 禁令的本质差异、上下文稀释效应（引用 Jaroslawicz 2025 研究"指令数量翻倍，合规率减半"）、自审三问（是否超 80 行 / 是禁令还是决策 / 能否用 Hooks 强制）。
  https://cloud.tencent.com/developer/article/2676404
- **CSDN DevPress / MCP 技术社区**：同源深度报道 + 两周实测体验——"歧义确认频率提高、diff 干净很多、任务完成更可信"；指出"用架构语言说：禁令是 blacklist，框架是 principle"。
  https://devpress.csdn.net/awstech/6a46649e10ee7a33f286714e.html
  https://mcp.csdn.net/6a423121662f9a54cb859658.html
- **CSDN 博客 FAQ**：确认"规则内容适用于任何有 context 文件机制的工具"、"整体 copy 跑两周再微调"、"简单任务可在 prompt 加'直接执行不需确认'跳过 Think Before Coding 的往返"。
  https://blog.csdn.net/qq_14855971/article/details/161465290
- **一手 Issue（抓取自 GitHub）**：#124/#142/#109/#175/#89 多语言翻译需求拥挤，#110 六原则扩展提案 open——说明社区重心已从"要不要用"转向"如何分发到本地化生态"。

---

## ⚔️ 竞品对比 + 核心研判

| 项目 | 形态 | 定位 | Stars(约) |
|---|---|---|---|
| **andrej-karpathy-skills** | 4 入口文本（CLAUDE.md/.mdc/SKILL.md/marketplace） | 行为纪律准则（谨慎优先） | 239K |
| anthropics/skills | 18 技能 + marketplace | 官方技能目录 | 166K |
| mattpocock/skills | 多文件技能集 | 日常 workflow 开源 | 339K+ |
| obra/superpowers | 方法论 + 子 Agent | 软件开发方法论框架 | 333K |
| addyosmani/agent-skills | 24 技能 | 全生命周期工程技能集 | 77K |

**选择建议**：要"一份文件立刻让 Agent 变稳重"→ 这份；要"可复用工作流技能"→ mattpocock；要"整套 harness 方法论"→ superpowers；要"官方技能契约范本"→ anthropics/skills。四者互补。

**核心研判**

- ✅ **价值**：四条原则是"克制类"准则的高质量参考实现；框架式写法 + 可操作判据 + Tradeoff 前置，值得任何团队直接借用为基线。
- ⚠️ **工程债**：三份载体手动同步、description 过宽导致常驻、无冲突兜底规则、许可口径不一（无 LICENSE vs SKILL.md 的 MIT）——都是"文本项目"在规模化分发时的典型问题。
- ⚠️ **护城河近乎为零**：内容可被任意复制，Issue 贡献集中在翻译/适配，长期留存取决于 Karpathy 个人品牌与生态惯性。
- 💡 **趋势**：它标志着"提示词/约定即开源项目"成为新品类；后续同类会持续涌现，但真正的竞争点在"分发工程"（多 harness 同步、可发现性、上下文成本），而非原则文本本身。

---

## 📂 关键文件路径速查

| 路径 | 作用 |
|---|---|
| `CLAUDE.md` | 四条原则主体（Claude Code 项目指令） |
| `.cursor/rules/karpathy-guidelines.mdc` | Cursor 规则（`alwaysApply: true`） |
| `skills/karpathy-guidelines/SKILL.md` | Agent Skill（含触发 description、MIT 标注） |
| `.claude-plugin/marketplace.json` / `plugin.json` | 插件市场分发（owner: forrestchang） |
| `CURSOR.md` | 跨工具使用说明 + 三文件同步义务 |
| `EXAMPLES.md` / `README.zh.md` | 示例与本地化 |
| Issue #110 / #125 / #97 | 六原则扩展路线图 / 生态适配 / Codex 支持 |

---

*本报告基于 2026-12-06 实时抓取的仓库树（13 文件）、CLAUDE.md/SKILL.md/CURSOR.md/marketplace.json 全文、Issue 排序列表与 5 类第三方来源重写；核心修正是确认旧稿"整个仓库就是一个 CLAUDE.md 文件"已过时（现为四入口分发），并补齐旧稿全缺的真实口碑外链、一手 Issue 与工程债批评。全程未执行任何仓库代码。*
