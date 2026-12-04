# mattpocock/skills — "给真实工程师"的轻量技能合集：用 12 行拷问原语对抗氛围编程

> **调研日期**：2026-12-05（全文重写旧稿）｜**Stars**：339,345⭐（旧稿 164,409）｜**Forks**：28,650｜**Open Issues**：251
> **协议**：MIT｜**主语言**：Shell｜**创建**：2026-02-03｜**最近推送**：2026-12-04｜**版本**：v1.3.2
> **作者**：Matt Pocock（Total TypeScript 作者，AI Hero， newsletter 约 6 万订阅）｜**仓库**：https://github.com/mattpocock/skills

> 本报告基于 main 分支 318 文件源码树与 `grilling/SKILL.md`、`codebase-design/SKILL.md`、`plugin.json` 原文实读重写。旧稿写于 2026-07（164k⭐、~21 技能），现仓库已扩到 27 个正式技能 + 8 个 in-progress，新增 software-factory/chief-of-staff/pr/retro/wait-what 等，并移除了旧的 CONTEXT.md 改用 GLOSSARY.md。全程未执行任何仓库代码。

---

## 项目亮点（差异化）

- **12 行的 grilling 原语 vs superpowers 的 689 行**：整个仓库被两个上层 skill 反复委托的"拷问原语"，frontmatter 带正文只有 12 行——它是"设计树 + frontier 轮次 + 每问附推荐答案"的完整工程哲学压缩。腾讯云评价："这 12 行不是敷衍，是一套完整工程哲学的压缩结果。"
- **明确反对"接管流程"的重型框架**：README 点名反对 GSD、BMAD、GitHub spec-kit 这类 owning the process 的框架——"接管流程的同时也拿走了控制权，流程自己出 bug 时反而难修"。立场是 small / easy to adapt / composable / work with any model。
- **user-invoked 与 model-invoked 二分法**：用户唤起的技能负责编排，模型可自唤的技能持有可复用纪律，且用 `disable-model-invocation` 把不该自动触发的技能藏起来——把 Agent 上下文当稀缺预算管理。
- **深模块词汇表操作化**：`codebase-design` 把 Ousterhout《A Philosophy of Software Design》的"深模块"变成精确术语表（Module/Interface/Implementation/Depth/Seam/Adapter/Leverage/Locality），并明确禁用 component/service/API 等替代词——"一致的语言就是全部意义所在"。
- **四条失败模式驱动**：所有技能都对应 README 明列的四类翻车——Agent 没做对（/grill-me 对齐）、太啰嗦（GLOSSARY.md 共享术语）、代码不工作（feedback loop）、建成泥球（深模块设计）。不是能力清单，是痛点清单。

## 项目全景

Matt Pocock 把自己每天在 Claude Code 里真正用的技能开源，定位"Skills for Real Engineers, not vibe coding"。它不是"方法论"也不是"全周期框架"，而是一位极好工程师的日常工具箱——MIT、27 个正式技能分 engineering/productivity 两组，另有 in-progress（chief-of-staff、software-factory、perfect-docs、loop-me 等 8 个）与 deprecated 目录，把"技能自身的生命周期"也建模出来。

分发按 Agent 分路：Claude Code 走 `claude plugin install mattpocock-skills@claude-plugins-official`（插件自更新），Codex/Copilot/Gemini CLI 各有方式，其他走 `npx skills add mattpocock/skills`；每个仓库跑一次 `/setup-matt-pocock-skills` 配置 issue tracker、triage 标签、文档落点。

## 核心架构

```
skills/
├── engineering/                        # 20 个正式技能
│   ├── 对齐/规格: ask-matt, grill-with-docs, to-spec, to-tickets, implement, implement-spec
│   ├── 质量: tdd, code-review, improve-codebase-architecture, codebase-design, diagnosing-bugs
│   ├── 领域: domain-modeling, research, prototype, pr, retro, wizard
│   └── 配置: setup-matt-pocock-skills, triage, wayfinder
├── productivity/                       # 7 个技能
│   ├── grill-me, grilling, handoff, teach, to-questionnaire, wait-what, writing-for-agents
├── in-progress/                        # 8 个演进中：chief-of-staff, software-factory,
│   │                                   # perfect-docs, loop-me, claude-handoff, writing-shape 等
├── misc/ deprecated/                   # git-guardrails, scaffold-exercises / 废弃技能
├── .claude-plugin/plugin.json          # v1.3.2，显式列出 27 个技能路径
└── scripts/                            # link-skills.sh / list-skills.sh
```

**技能调用二分法**：User-invoked（你打字才触达，负责编排）vs Model-invoked（你或 Agent 按任务自动触达，持有可复用纪律）。一个 user-invoked 可调用 model-invoked，但绝不调用另一个 user-invoked——保持编排层级干净。

## 源码深度解读

### 1. `grilling/SKILL.md` 的 design tree + frontier 算法

这是全仓库的灵魂，原文逐条值得拆：把计划/决策/想法建模成**设计树**（每个决策是节点，分支挂在其上的决定），按**轮次**推进。Frontier 定义为"前提已定的所有决策"——即现在就能问、不必猜测未听到答案的问题。一轮问完整个 frontier：每个问题编号、附推荐答案、措辞让"yes"等于接受推荐。用户答完重塑树，已定决策把 frontier 向外推，解锁依赖它的后续问题。

最具启发的两条纪律：
- **"Finding facts is your job, never the user's"**——frontier 问题若需要环境事实（文件、工具），派一个 fresh context 的 sub-agent 去找，不问用户；且不阻塞——运行中的探索是"未定前提"，只让下游问题等待，其余 frontier 现在就问。
- **"The session is done when the frontier is empty"**——所有分支访问完、没有静默假设；在用户确认达成共识前不行动。

### 2. `codebase-design/SKILL.md` 的深模块词汇表

```markdown
**Depth**: leverage at the interface. A module is deep when a large amount
of behaviour sits behind a small interface, shallow when the interface is
nearly as complex as the implementation.
**Seam** (Michael Feathers): a place where you can alter behaviour without
editing in that place — the location at which a module's interface lives.
**Adapter**: a concrete thing satisfying an interface at a seam. Describes
role, not substance.
```
文档明确"Use these terms exactly: don't substitute component/service/API/boundary"——把术语一致性当作设计能力的载体。`improve-codebase-architecture` 则把这套词汇变成行动：扫描代码库找"加深"机会，输出可视化 HTML 报告，再对选定项做 grilling。

### 3. `tdd/SKILL.md` 的异端取舍与 diagnosing-bugs 的 feedback loop

TDD 技能明确"重构不属于循环，它属于 code-review"——与 Addy 的 RED-GREEN-REFACTOR 同框但口径不同，体现"一个真实工程师怎么 ship"而非委员会框架。GitCode 长评特别赞赏 `diagnosing-bugs` 的 Phase 1："Build the right feedback loop, and the bug is 90% fixed"，并给出硬标准——反馈回路必须能变红、确定性、秒级、Agent 可无人值守；达不到禁止进入下一阶段，"jumping straight to a hypothesis is the exact failure this skill prevents"。

### 4. 演进中的 in-progress 技能暴露真实边界

`software-factory`（6KB）与 `chief-of-staff` 仍在 in-progress，说明"多会话编排/软件工厂"这条线尚未定型。`wayfinder` 把超单会话容量的工作规划成 issue tracker 上的"调查工单共享地图"——这是它在"跨会话记忆"共同前沿上的探索，与 superpowers/agent-skills 面临同一未解难题。

## 应用场景与启发

- **需求对齐环节的参考实现**：把 grilling 单独摘出来用（`/grill-me` + `/grill-with-docs`），在每个改动前逼 Agent 把模糊处逐个问出来——这是三方 skills 里需求澄清的公认标杆。
- **给 AI 装"工程词汇表"**：把团队的设计术语/领域行话做成 GLOSSARY.md + 深模块词汇，让 Agent 用项目自己的语言交流，20 个词能讲清的别写 200 个。
- **🔧 给同类需求的启发**：
  - **轻习惯 > 重流程**：skill 应在关键处给最小锚点（frontier 门控、feedback loop 硬标准），让模型自己跑；"接管流程"的框架在自身出 bug 时反而更难修。
  - **把提问做成可计算的树搜索**：frontier（前提已定）+ pivots（树重塑优先）+ 每问附推荐答案——这是把"苏格拉底式追问"工程化的通用套路，任何需要"AI 协助决策"的场景都能复用。
  - **找事实是 Agent 的活，拍板才是人的活**——用 fresh sub-agent 查环境事实、不阻塞其余问题，是对"人机分工边界"的清晰示范。

## 社区口碑

- **ByteNote（[bytenote.net/article/mattpocock-skills-314k-vs-spec-kit-philosophy](https://www.bytenote.net/article/mattpocock-skills-314k-vs-spec-kit-philosophy)，314k⭐ 报道，路线之争）**：把 Pocock 与 spec-kit（14.7 万星）摆成同一问题的两端——"spec-kit 把需求写成规格再交给 agent，Pocock 靠开工前的对齐拷问加共享术语"；结论是"agent 不听话仍是普遍的痛，比换更强模型更便宜的解法往往是在流程里加十分钟对齐"。
- **daily.dev 诚实评测**（[daily.dev/posts/an-honest-review-of-matt-pocock-s-skills-framework-cryrudcfn](https://daily.dev/posts/an-honest-review-of-matt-pocock-s-skills-framework-cryrudcfn)）：开发者用该框架从零重建一个卡丁车追踪 PWA， verdict 是 mixed——grilling/spec/ticketing/implementation 确实"refreshingly simple, composable"，但反复暴露三类问题：**规格写成冗长 user story 而非简洁数据模型、测试验证 mock 多于真实逻辑、setup wizard 知识陈旧且步骤失败时无法自适应**。核心批评一针见血："it sometimes simulates the rituals of engineering without the judgement that makes them valuable, reinforcing that human oversight remains essential."
- **腾讯云"12 行 vs 689 行"源码解读**（[cloud.tencent.com/developer/article/2706290](https://cloud.tencent.com/developer/article/2706290)）：与 superpowers 对比——superpowers 假设模型会偷懒、堵死每条退路、hook 强制触发，代价是 token 大；Pocock 假设模型大概率做对、只在关键处给锚点、用 router 兜底记不住命令。同时点出 `to-tickets` 对 wide refactor 用 expand-contract 而非 tracer bullet、"方法论是工具不是信仰，TDD 不是所有场景的答案"。
- **GitCode 长评**（[blog.gitcode.com/75264a42b33fa996f1d976beceab01d1.html](https://blog.gitcode.com/75264a42b33fa996f1d976beceab01d1.html)）：从"反氛围编程"角度解读四大失败模式，称 diagnosing-bugs 的 feedback loop 章节"几乎可以裱起来"；数据：2026-10 已 28.5 万星、2.4 万 fork，活跃推送。
- **一手 Issue**：[#341](https://github.com/mattpocock/skills/issues/341)（18 评论）"grill-with-docs: resolved answers are not traceable through PRD/issues/implementation"；[#130](https://github.com/mattpocock/skills/issues/130)（12 评论）"GLOSSARY.md（原 CONTEXT.md）被当计划用、轮次中churn"；**[#895](https://github.com/mattpocock/skills/issues/895)（8 评论）用户提交 frontier gate + pivot ordering 修复提案**——抱怨"依赖问题被放在同一批问、最糟一次五个，答了 Q1 后其余四个全作废"，并建议把 grilling 自己还没做好的 frontier 机制补成显式门控；[#799](https://github.com/mattpocock/skills/issues/799)（7 评论）"ADR 编号在并行分支竞态（四个 0002）"；[#479](https://github.com/mattpocock/skills/issues/479)（7 评论）"/implement 静默跳过 /tdd 和 /code-review"。这些一手证据说明"轻量脚手架"在真实协作里仍有不少糙边。

## 竞品对比

| 维度 | mattpocock/skills | obra/superpowers | github/spec-kit | anthropics/skills |
|------|------------------|------------------|-----------------|-------------------|
| 哲学 | 模型大概率做对，给最小锚点 | 模型会偷懒，堵死退路+强制 | 规格驱动，文档链完整 | 官方原子能力，不管流程 |
| 核心体量 | grilling 12 行 | writing-skills 689 行 | 工具链 | 能力库 |
| 擅长 | 需求对齐、深模块设计 | 长任务自主执行纪律 | 规格→计划→任务 | 文档/办公单点能力 |
| 代价 | 要记 ~12 个斜杠命令、人工拍板 | token 开销大、流程刚性 | 重产物轻执行 | 无编排 |
| 共同前沿 | 跨会话记忆均未解决 | 同左 | — | — |

**共识（三方）**：不要同时把两个框架当 active router（抢 `/tdd` 命令名、路由冲突）；可 a la carte 摘单个技能（如摘 Pocock 的 `grill-me` + superpowers 的 worktree 隔离）。腾讯云观察："社区目前没看到对这套仓库本身的负面评价，要么推荐要么拿它做对照基准"——但 daily.dev 的诚实评测与一手 Issue 表明这一观察过于乐观。

## 核心研判

**优势**
- grilling 的 frontier 算法是"需求对齐"这一最常被忽略环节的标杆实现，单这一条就值得装。
- 技能小、可改、可组合、跨模型——不会被框架"接管流程"反噬，契合"agent 应保留控制权"的立场。
- 公开 `in-progress/deprecated`，把技能自身的演进纪律也示范出来，学习价值高。

**局限 / 风险**
- 单人 solo 维护、self-merge（历史记录），规模化团队治理弱；Issue #1164 反映"Claude Code 插件不更新、卡在 1.2.3"——分发链路的可靠性是真实痛点。
- **"仪式 vs 判断力"的落差**（daily.dev 实锤）：规格写成 user story、测试验证 mock、wizard 不会自适应——技能教的是纪律，不是判断力，仍需人工监督。
- grilling 机制自身仍在演进（Issue #895 的 frontier/pivot 提案、#789 题号不一致），轻量脚手架的糙边在真实协作中会暴露。

**定位**：个人/小队追求"轻量、锋利、Claude Code 优先"的日常循环首选；需求澄清环节几乎是必装。团队级统一标准或长任务自主执行，则分别补 spec-kit / superpowers。

## 关键文件路径速查

| 路径 | 功能 |
|------|------|
| `skills/productivity/grilling/SKILL.md` | 12 行灵魂：design tree + frontier 轮次 + fresh sub-agent 找事实 |
| `skills/engineering/grill-with-docs/SKILL.md` | 质询 + 构建 GLOSSARY.md/ADR 共享语言 |
| `skills/engineering/codebase-design/SKILL.md` | 深模块词汇表（Depth/Seam/Adapter/Leverage/Locality） |
| `skills/engineering/tdd/SKILL.md` | 红绿循环（重构归 code-review） |
| `skills/engineering/diagnosing-bugs/SKILL.md` | feedback loop 硬标准（能变红/确定性/秒级/无人值守） |
| `skills/engineering/improve-codebase-architecture/SKILL.md` | 扫描并可视化"加深模块"机会 |
| `skills/engineering/wayfinder/SKILL.md` | in-progress：多会话调查地图编排 |
| `skills/in-progress/software-factory/SKILL.md` | in-progress：软件工厂（尚未定型） |
| `.claude-plugin/plugin.json` | v1.3.2，显式列出 27 个技能路径 |
