# obra/superpowers — 用 15 个 Markdown 技能给 AI 立规矩的"完整 SDLC 方法论"，以及它的 token 税

> **调研日期**：2026-12-05（全文重写旧稿）｜**Stars**：332,741⭐（旧稿 306,248）｜**Forks**：29,819｜**Open Issues**：389
> **协议**：MIT｜**主语言**：Shell｜**创建**：2025-10-09｜**最近推送**：2026-11-28｜**版本**：v7.0.1
> **作者**：Jesse Vincent（obra，RT/Perl 生态著名黑客，Prime Radiant）｜**仓库**：https://github.com/obra/superpowers

> 本报告基于 main 分支 308 文件源码树与 `subagent-driven-development/SKILL.md`（19.7KB）、`writing-skills/SKILL.md`（16.7KB）原文实读重写，并纳入 2026 年新出现的"卸载潮"口碑与 v7 强制提问翻车的一手 Issue。旧稿口碑章节仅"官方自评"，缺独立第三方批评。全程未执行任何仓库代码。

---

## 项目亮点（差异化）

- **Fresh subagent per task + 两阶段审查 + 整支终审**：每任务派全新上下文的实现子 Agent，随后做"规格合规 + 代码质量"两阶段 task review，最后用最强模型做整分支审查——长任务可自主跑数小时不偏离计划。这是目前最成熟的长任务自主执行模式之一。
- **Ledger 目录隔离协议**：每个计划有专属工作目录（ledger/briefs/reports/review packages），"另一个计划的目录永不读写"——用文件系统边界替代上下文边界，防止多计划串味。
- **Implementer 不得派生 reviewer**：源码明确"the implementer never dispatches subagents — not helpers, and never a reviewer"，因为实测中 worker 自己派的 reviewer 与 controller 派的任务审查完全重复，"a full extra review seat per task"——这是从真实 session 里抠出来的成本优化。
- **技能本身也 TDD**：`writing-skills` 要求新/改技能先写失败测试再 ship，把 TDD 应用到文档；eval 套件独立在 `prime-radiant-inc/superpowers-evals`。
- **最广 harness 覆盖**：Claude Code / Codex / Cursor / Copilot / OpenCode / Kimi / Factory Droid / Antigravity / Pi / Kiro / Devin / Hermes / Muse 等 16+ 宿主，各宿主独立安装、互不共享。

## 项目全景

Superpowers 是"建立在可组合技能上的完整软件开发方法论"，由 obra（Jesse Vincent）与 Prime Radiant 团队打造。它赌注在**自主性与前置推理**：会话启动即退回问你"到底想做什么"，榨出 spec 分块给你读，批准后产出"热情但品位差、无判断力、无上下文、讨厌测试的初级工程师也能跟"的实现计划，强调真 RED/GREEN TDD、YAGNI、DRY；说"go"后启动 subagent 驱动开发，Agent 常自主跑几小时不偏离。

它不是 runtime，而是纯 Markdown 技能 + 初始指令（session-start hook 注入 `using-superpowers`）。15 个 SKILL.md 合计约 143KB（约 3.6 万 token 规范文档）。核心工作流强制单线：brainstorming → writing-plans → subagent-driven-development/executing-plans → TDD → requesting-code-review → finishing-a-development-branch。商业上提供企业支持（sales@primeradiant.com）。

## 核心架构

```
superpowers/
├── skills/                         # 15 技能（Shell/Markdown 为主）
│   ├── brainstorming/              # Socratic 设计细化, 写 dated spec（15.2KB）
│   ├── writing-plans/              # 2-5 分钟/任务的细计划（10.3KB）
│   ├── subagent-driven-development/# 旗舰：fresh subagent + 两阶段审查（19.7KB）
│   ├── executing-plans/            # 批量执行 + 人工检查点（18.4KB）
│   ├── test-driven-development/    # RED-GREEN-REFACTOR（9.6KB）
│   ├── systematic-debugging/       # 4 阶段根因 + condition-based-waiting
│   ├── verification-before-completion/ / requesting-code-review/ receiving-code-review/
│   ├── using-git-worktrees/ dispatching-parallel-agents/ finishing-a-development-branch/
│   └── writing-skills/ using-superpowers/ diagnosing-superpowers/  # 元技能
├── .claude-plugin/ .codex-plugin/ .cursor-plugin/ .antigravity-plugin/
│   .devin-plugin/ .kimi-plugin/ .muse-plugin/ .opencode/ .pi/ .hermes-plugin/  # 16+ 宿主
├── hooks/ scripts/ tests/ docs/ (specs/ plans/ windows/ porting-to-a-new-harness)
└── index.js RELEASE-NOTES.md AGENTS.md CLAUDE.md GEMINI.md
```

## 源码深度解读

### 1. `subagent-driven-development/SKILL.md` 的审查协议

源码把核心原则写得很直白："Fresh subagent per task + task review (spec + quality) + broad final review = high quality, fast iteration"。几个关键机制：

- **BASE commit 记录**：派发 implementer 前先 `git rev-parse HEAD` 记下 BASE，用于生成 review package 的 diff 边界。
- **目录隔离**：`every artifact for THIS plan: ledger, briefs, reports, review packages. Another plan's directory is never yours to read or write.`——用目录所有权防串味。
- **模型选型分层**：最终整支审查"dispatch it on the most capable model"，因为"a subtle concurrency change"需要最强判断；同时给 reviewer 和 implementer 设模型下限。
- **不轮询不空等**：`never poll a wait interface with short timeouts, and never sit in one silent, open-ended wait either. While you have local work — ledger updates, packaging the next review...`——把等待时间填满本地工作。
- **审查席位去重**：implementer 不得派 reviewer（见亮点），避免每个任务多一个完整审查席位。

### 2. 决策树与成本对照：何时用 subagent vs inline

源码用 dot 图画出完整状态机：Setup(worktree/ledger/plan/pre-flight) → Dispatch implementer → 问答/实现/自审/提交 → Generate review package → task reviewer → Spec✅ & Quality approved? → 更多任务？→ Final review → 清理 plan workspace → finishing-a-development-branch。并明确对比：fresh subagent 模式"costs a fresh context per task and per review"，inline 模式"one context plus one final reviewer"；两者都"never pause between tasks"——这是它与 agent-skills"每相位人工卡点"最根本的分歧。

### 3. `writing-skills` 把 TDD 应用到文档 + v7 的 3150→977 行瘦身

`writing-skills/SKILL.md`（16.7KB）要求技能先写失败测试再 ship。但 2026 年口碑揭示了一个反讽：维护者自己把 14 个 skill 从 3150 行砍到 977 行（砍 69%），因为"绝对化提示词 + 每任务强制插入完整流程"的成本太高——这正印证了 CSDN 长文"砍完核心问题还在"的批评。eval 套件独立到 `prime-radiant-inc/superpowers-evals`，官方设了"成本形态"评测维度，说明团队清楚 token 问题。

## 应用场景与启发

- **大块、模糊、可放手长跑的探索性工作**：交一大块任务、早上看审查结果——fresh subagent + worktree 隔离 + 两阶段审查是目前最成熟的模式。
- **团队工程纪律落地**：强制 brainstorming→plan→TDD→review 的完整链路，适合生产代码、新功能、不熟悉的语言/框架。
- **🔧 给同类需求的启发**：
  - **用目录所有权隔离多任务上下文**（"另一个计划的目录永不读写"）——比单纯依赖 prompt 约束更硬。
  - **审查席位要去重**：子 Agent 自己派的 reviewer 若与 controller 派的重复，就是白烧一份 token；把"谁有权派 reviewer"写进协议。
  - **等待时间填满本地工作**（更新 ledger、打包下一个 review），而非轮询或空等——Agent 编排的通用效率技巧。
  - **反面教材**：技能的"绝对化提示词"会随模型版本漂移，v7 强制提问翻车（见口碑）说明"依赖模型听话的体系永远跟着模型版本走"——设计 skill 要留弹性。

## 社区口碑

- **CSDN AI 编程社区《曾经人手一个的 Superpowers，为什么现在都在卸》**（[aicoding.csdn.net/6a590b91662f9a54cb9016f0.html](https://aicoding.csdn.net/6a590b91662f9a54cb9016f0.html)，2026，卸载潮长文）：这是旧稿完全没有的关键反面口碑。核心数据——①用户实测装后 Claude Code 启动即吃 22,000 token（占 11% 上下文窗口，Issue #190）；②"after 5 minutes i went from 0% to 100% quota reached"；③Hacker News 用户："I personally don't like superpowers very much. My boss does. I think Claude makes more mistakes when using superpowers than when not"；④维护者把 14 skill 从 3150 行砍到 977 行（-69%），但每任务强制完整流程的核心问题仍在；⑤开发者 DizzyMii 做 fable-skills（6 个轻量 skill、不搞强制流程），用 Opus 4.8 多轮压测证明"轻量引导完全够用"。结论："Agent 不需要套那么多规矩，需要的是在关键节点被轻轻推一下。"
- **稀土掘金实测排雷**（[juejin.cn/post/7712980904231321635](https://juejin.cn/post/7712980904231321635)，32.8 万⭐，当日 Trending +922）：拉全部 15 个 SKILL.md（143,103 字节 ≈ 3.6 万 token）逐行拆，结论"确实能治 AI 一上来盲写 500 行改崩老代码的毛病，但全天常驻日常改 Bug 纯属花钱买慢"；点名 subagent-driven-development（19.7KB）、executing-plans（18.4KB）、brainstorming（15.2KB）等重型文件体量。
- **智码视界横向对比**（[alishangtian.com/article/user-cd112e9f85](https://alishangtian.com/article/user-cd112e9f85)，30.7 万⭐）：与 anthropics/skills（184k，"不管流程"）、spec-kit（143k，"重产物轻执行"）、BMAD（54k，"仪式重"）对比；明确风险："token 成本是显性税""绝对化提示词天然脆弱，v7.0.1 因提问公式化翻车回调就是活例""官方评测 Quorum 标准私有、不公开通过率，独立第三方 benchmark 缺位"。
- **陈广亮横评**（[chenguangliang.com/posts/claude-code-workflow-plugins-comparison](https://chenguangliang.com/posts/claude-code-workflow-plugins-comparison)，实测体感）：博客项目跑 3 个完整功能，"节奏变慢但稳：5 分钟的小改动现在 15 分钟，返工降到 0；Token 每个完整 SDLC 约 50–80k，比直接写多 2–3x"；建议团队/生产/新功能用，typo/临时脚本别用。
- **CocoLoop 社区实测**（[cocoloop.cn/t/topic/1821/4](https://www.cocoloop.cn/t/topic/1821/4)）：代码 review 通过率 30%→85%、覆盖率 80%+，但"中等功能 30 分钟→2-3 小时、token 翻倍、小任务杀鸡用牛刀"。
- **一手 Issue**：**[#2530](https://github.com/obra/superpowers/issues/2530)（50 评论）"v7's brainstorm questions are rather annoying"**——v7 强制 brainstorming 阶段提问导致怪异交互（"/brainstorming Implement part B" 却追问"part A 体验如何、有何教训"），可用性好评 reversals；[#743](https://github.com/obra/superpowers/issues/743)（27 评论）"用后响应变慢"；[#1152](https://github.com/obra/superpowers/issues/1152)（15 评论）"简单计划在 subagent 模式单次烧光 5 小时 token 预算（PLUS 套餐）"；[#429](https://github.com/obra/superpowers/issues/429)（24 评论）"支持 Claude Code Agent Teams（TeammateTool/SendMessage/TaskList）"——恰是社区最大呼声；[#2342](https://github.com/obra/superpowers/issues/2342)（13 评论）"task-done ledger 把最后一行日志当测试结果，node --test 记成 # duration_ms 而非 pass/fail"。

## 竞品对比

| 项目 | 哲学 | 核心体量 | 强项 | 弱项 |
|------|------|---------|------|------|
| obra/superpowers | 模型会偷懒，堵死退路+ hook 强制 | 15 技能 143KB，writing-skills 689 行 | 执行纪律、16+ 宿主、评测驱动调参 | 流程刚性、token 开销高、v7 提问翻车 |
| mattpocock/skills | 模型大概率做对，给最小锚点 | grilling 12 行 | 需求对齐锋利、轻量可组合 | 要记 ~12 命令、人工拍板重 |
| github/spec-kit | 规格驱动 | 工具链 | 规格→计划→任务文档完整 | 重产物轻执行、跨宿主弱 |
| BMAD-METHOD | 多角色编排 | 重 | 角色分工完整 | 仪式重、上手成本高 |
| anthropics/skills | 官方原子能力 | 能力库 | 文档/办公、官方维护 | 不管流程编排 |
| fable-skills（社区对照） | 6 个轻量 skill，关键节点轻引导 | 极轻 | Opus 4.8 压测够用 | 无完整 SDLC |

**选型一句话**：要"Agent 按我的工程流程干活、长任务放手"选 superpowers；要"轻量日常 + 强需求对齐"选 mattpocock；要"规格写扎实"选 spec-kit；四者不互斥——superpowers 的 brainstorming 产物可喂给 spec-kit 风格流程。

## 核心研判

**优势**
- "fresh subagent + 两阶段审查 + worktree 隔离"是长任务自主执行最成熟的模式之一，护栏强、偏离低。
- 方法论自洽（连技能都 TDD），harness 覆盖最广、churn 最活跃，跨工具一致体验好。
- 源码里的成本优化（审查席位去重、ledger 目录隔离、等待期填本地工作）体现出真实 session 打磨的痕迹。

**局限 / 风险**
- **token 税是显性成本**：启动 22k token、完整 SDLC 50–80k、简单任务 5 分钟烧光配额（Issue #743/#1152 + CSDN 实锤）；个人小项目可能得不偿失。
- **v7 强制提问翻车**（Issue #2530，50 评论）：绝对化提示词随模型版本漂移，v7.0.1 因"提问公式化"回调；"依赖模型听话的体系永远跟着模型版本走"。
- **有效性缺独立基准**：官方 Quorum 标准私有、不公开通过率；HN 单一样本称"装了比裸跑更容易犯错"，社区出现"卸载潮"与轻量替代（fable-skills）。
- 单人维护 + 巨量 issue（389 open）+ 多 Agent 团队执行直到 2026 年仍在 in-progress（Issue #429）——社区最大呼声未满足。

**定位**：大块、模糊、可放手长跑的探索性/演进性工作的首选方法；小改动、日常改 Bug 或团队统一标准则 mattpocock/skills 或 spec-kit 更合适。把它当"按需启用的重型流程"，而非"全天常驻的默认外挂"。

## 关键文件路径速查

| 路径 | 功能 |
|------|------|
| `skills/subagent-driven-development/SKILL.md` | 旗舰：fresh subagent/任务 + 两阶段审查 + 整支终审（19.7KB） |
| `skills/brainstorming/SKILL.md` | Socratic 设计细化，写 dated spec（v7 强制提问，Issue #2530） |
| `skills/writing-plans/SKILL.md` | 2-5 分钟/任务的细计划（路径+代码+验证） |
| `skills/using-git-worktrees/SKILL.md` | 并行开发分支隔离 |
| `skills/test-driven-development/SKILL.md` | RED-GREEN-REFACTOR（9.6KB） |
| `skills/writing-skills/SKILL.md` | 元：用 TDD 写技能本身（689 行，成本优化重点） |
| `skills/systematic-debugging/` | 4 阶段根因 + find-polluter.sh + condition-based-waiting |
| `.claude-plugin/` `.codex-plugin/` 等 16+ | 多宿主插件清单 |
| `docs/porting-to-a-new-harness.md` | 移植到新 harness 指南 |
| `prime-radiant-inc/superpowers-evals`（外部仓） | 行为评测（含成本形态维度，Quorum 标准私有） |
