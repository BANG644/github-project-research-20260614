# nextlevelbuilder/ui-ux-pro-max-skill — 把"设计审美"编译成确定性检索规则的 AI 设计智能技能库

> **调研日期**：2026-12-05（全文重写旧稿）｜**Stars**：158,697⭐（旧稿 110,365）｜**Forks**：16,710｜**Open Issues**：88
> **协议**：MIT｜**主语言**：Python｜**创建**：2025-11-30｜**最近推送**：2026-12-04｜**当前版本**：v2.15.0
> **主页**：https://uupm.cc/ ｜**仓库**：https://github.com/nextlevelbuilder/ui-ux-pro-max-skill

> 本报告基于 main 分支 919 个文件的源码树与 `reasoning_contract.py` / `SKILL.md` / `plugin.json` 原文实读重写。旧稿停留在"单一 search.py + 84 风格"的单技能认知（2026-07 口径），已严重过时——现仓库已扩展为**多技能体系**（ui-ux-pro-max / ui-styling / design / design-system / brand / banner-design / slides 等），规则库升级到 194 条 reasoning rules + 80 风格。全程未执行任何仓库代码。

---

## 项目亮点（差异化）

- **把"设计决策"和"代码生成"彻底解耦**：规则检索在 Python 侧完成（确定性、可调试、可审计），代码生成交给 LLM（概率性）。"设计跑偏"从玄学变成可定位的工程问题——是规则没命中，还是模型没理解规则。这是本仓库最核心的架构思想。
- **194 条"封闭语法"的推理规则**：`reasoning_contract.py` 实现了一套非可执行的条件→动作语法（condition→constraint/style/pattern/mode），白名单校验 + 确定性激活 + 审计轨迹。数据驱动而非模型自由发挥，规则更新不碰代码。
- **Master + Overrides 设计系统持久化**：`--persist` 把生成结果写成分层文件（`MASTER.md` 全局真相源 + `pages/*.md` 页面级覆盖），跨会话可检索。且 `MASTER.md` 已存在时默认跳过，除非显式授权 `--force`——把"不静默丢弃人工决策"写进工具契约。
- **多技能矩阵 + 19→20+ 平台注入**：从单一技能扩展到 design-system/brand/slides/ui-styling 等多个子技能，一套 `skill.json`/`plugin.json` 注入 Claude Code、Cursor、Codex、Gemini、Windsurf 等主流 Agent；自带 `--rtl` 阅读方向分级支持（full/partial/caveats）。
- **"查询契约"作为提示词工程范本**：SKILL.md 明确要求"一次一个主导意图、2–5 个关键词、先语义结果后技术栈、空结果重试一次、不得持久化未验证输出"——把 Agent 的检索行为本身约束成一套可执行纪律。

## 项目全景

UI UX Pro Max 是给 AI 编码助手用的"设计智能外挂"：不改造模型，只改造模型的"工作环境"。它把人类设计师积累的 design system 知识（配色/字体/风格/UX 准则/图表/落地页模式）结构化成本地可检索数据库，让 Agent 在生成界面前先"查设计规范"再写代码，专治 AI 生成 UI"能跑但丑、配色混乱、缺乏一致性"的通病。

分发走双通道：`npx ui-ux-pro-max-cli init --ai <platform>` 或 Claude Code 插件市场 `/plugin marketplace add` + `/plugin install`。核心是 Python 3 标准库脚本（零外部依赖），搜索脚本按需调用。当前数据规模（README 自报，各来源口径略有出入）：约 80 种可搜索 UI 风格、194 套配色、74 组字体搭配、119–141 条 UX 准则、25 种图表、34 种落地页模式、23 个技术栈、194 条行业推理规则。

值得注意的是仓库已从"单点技能"演化为产品线：README 顶部同时推广姊妹项目 3dviz-pro-max，并诚实标注其演示素材是"作者在项目诞生前录制的历史影像、含越南语、非英文 demo 也非运行时测试"——这种对演示素材的来源标注在技能类项目中相当罕见。

## 核心架构

```
ui-ux-pro-max-skill/
├── .claude-plugin/plugin.json          # v2.15.0 插件清单，skills 指向 ./.claude/skills/
├── .claude/skills/                      # 多技能矩阵（每个 SKILL.md + scripts/ + data/）
│   ├── ui-ux-pro-max/                   # 旗舰：设计智能
│   │   ├── SKILL.md                     # 工作流 + 查询契约（10 项规则优先级表）
│   │   └── scripts/
│   │       ├── reasoning_contract.py    # 194 规则的封闭语法校验器
│   │       ├── core.py                  # 检索内核（~50KB，BM25 + 条件过滤）
│   │       ├── design_system.py         # 设计系统生成 + Master/Overrides 持久化
│   │       └── preview.py               # 静态预览渲染
│   ├── ui-styling/                      # shadcn/tailwind 配置生成
│   ├── design/                          # CIP / icon / logo 生成（含 core.py/generate.py）
│   ├── design-system/                   # 背景/幻灯片生成 + token 校验器
│   ├── brand/ banner-design/ slides/    # 品牌、横幅、幻灯片子技能
│   └── */scripts/tests/                 # 每技能自带单元测试（UTF-8 IO / token 校验）
├── skill.json / skill.template.json     # 跨平台安装元数据
├── cli/                                 # npx ui-ux-pro-max-cli 注入逻辑
└── README.*.md                          # 12 种语言文档
```

**三层结构**：策展知识库（知识层，静态数据）→ 检索内核（查询层，`core.py` + `reasoning_contract.py`，确定性）→ 技能注入层（`plugin.json`/`skill.json` + `npx init`，把规则写进 Agent 配置目录）。

## 源码深度解读

### 1. `reasoning_contract.py`：设计规则的"封闭语法"编译器

这是全仓库最具借鉴价值的一段。它把设计规则表达成一张受限语法的条件→动作表，并且**只校验和激活，绝不执行数据**：

```python
CONDITION_SIGNALS = {
    "if_checkout": ("checkout", "payment", "purchase"),
    "if_dashboard": ("dashboard", "operations", "monitoring"),
    "if_luxury": ("luxury", "premium", "high-end"),  # ... 共 34 个条件
}
ALLOWED_CONDITIONS = {"must_have", *CONDITION_SIGNALS}
ACTION_PREFIXES = {"constraint", "style", "pattern", "mode"}
TOKEN_RE = re.compile(r"^[a-z0-9]+(?:-[a-z0-9]+)*$")

def apply_decision_rules(rules, query):
    normalized = str(query or "").casefold()
    result = {"activated": [], "style_ids": [], "constraints": [], "pattern": None, "mode": None}
    for condition, actions in rules.items():
        active = condition == "must_have" or any(
            pattern.search(normalized) for pattern in CONDITION_PATTERNS[condition])
        if not active: continue
        result["activated"].append({"condition": condition, "actions": list(actions)})
        for action in actions:  # constraint/style/pattern/mode 四类动作确定性入列
            ...
    return result
```

`parse_decision_rules` 用 `object_pairs_hook=_object_without_duplicates` 拒绝重复键、校验动作前缀白名单、token 值必须匹配 `[a-z0-9-]`、`mode` 只能是 dark/light。这套设计的精髓是**让规则数据可自由更新而永不获得代码执行能力**——规则文件即使被污染，最坏只是产出无意义的设计建议，不会执行任意逻辑。这对任何"数据驱动 + LLM"的系统都是值得抄的安全边界。

### 2. `core.py` 检索内核：BM25 + JSON 条件过滤，而非向量库

百度百科与 gitread 的技术拆解印证源码：v2.0 起采用 **BM25 排序 + JSON 条件过滤**，规则库内置 WCAG AA 可访问性标准、响应式断点；五大检索维度（product/style/color/landing/typography）并行搜索后聚合。它没有用 embedding/向量库，靠人工策展的结构化数据 + 关键词检索，换来"可控、可调试、省 token"——对"设计这种需要精确规范"的场景反而更合适。这也是它被称为"RAG 的极简本地版"的原因。

### 3. `SKILL.md` 的查询契约与 Master/Overrides 持久化

`SKILL.md` 把 Agent 行为写成硬约束：10 类规则按优先级 1→10（可访问性 CRITICAL > 触控 CRITICAL > 性能 HIGH > …），"完整规则正文按需读 `quick-reference.md`，不要每次全量加载"；查询"一次一个主导意图 + 2–5 关键词 + 空结果重试一次 + **Do not persist unverified output**"。持久化用 Master + Overrides：`MASTER.md` 是全局真相源，`pages/dashboard.md` 是页面覆盖；已有 Master 时 `--persist` 默认跳过，`--force` 必须用户显式授权并先读旧文件。这把"人机协作中的版本尊重"落到了工具语义里。

### 4. `--rtl` 阅读方向分级：一个被低估的国际化细节

`SKILL.md` 对阿拉伯语/希伯来语/波斯语等 RTL 界面定义了 `rtl_level` 三态：full（无需改动）/ partial（镜像但需逐组件检查图标、轮播、动效路径、图表）/ caveats（该风格编码了阅读方向，须先声明再推荐镜像替代）。这种把"设计规范的localization边界"显式分级的做法，在同类技能库里几乎独一份。

## 应用场景与启发

- **AI 生成 UI 的"审美兜底"**：让 Cursor/Claude 生成界面前先查设计规范，避免配色灾难；实测用户反馈一致性与配色专业度显著优于裸 Agent。
- **设计系统一致性 / 团队 design tokens**：基于本技能 fork 出自己的品牌 token 库；brand 子技能统一品牌语气与视觉识别。
- **🔧 给同类需求的启发**：
  - **"策展知识库 + 按需检索" > "让 LLM 凭记忆生成专业规范"**，适用于任何需要领域精确性的技能（法律/医疗/合规/财务同理）。
  - **数据驱动规则要用封闭语法 + 白名单校验**，让规则可更新但永不获得执行能力——这是 LLM 时代"提示词即代码"的安全范式。
  - **把工具的人机协作语义写进契约**（已有文件默认不覆盖、`--force` 需授权、未验证结果不持久化），比只写功能更能避免生产事故。
  - **技能要做成多技能矩阵 + 统一注入层**，一套知识服务 20+ 平台，边际成本极低。

## 社区口碑

- **gitread 深度技术拆解**（[gitread.org/repo/nextlevelbuilder/ui-ux-pro-max-skill](https://gitread.org/repo/nextlevelbuilder/ui-ux-pro-max-skill)）：称其核心是"规则知识库 + Skill 挂载机制 + 数据流"三块，最"巧"的地方是"不改造模型，只改造模型的工作环境"；把设计决策与代码生成解耦后，"设计跑偏变成可定位的问题"。同时指出工程隐患：双栈（Python+npm）CI 摩擦、**规则冲突需优先级仲裁**、输出是提示天然不可测需加"生成后校验"、版本漂移应锁定 CLI 与知识库版本。
- **promptbase.shop 诚实评测**（[promptbase.shop/daily/tools/ui-ux-pro-max-skill-better-ai-websites](https://promptbase.shop/daily/tools/ui-ux-pro-max-skill-better-ai-websites)，2026-10-18 约 137k⭐）："It guides the design, it does not replace your taste. Review the result and keep what fits your brand."——明确它只是引导而非替代审美。
- **aiproducthub 中文实测**（[aiproducthub.cn/s/16086.html](https://aiproducthub.cn/s/16086.html)）：称 v2.0 的 Design System Generator "输入产品需求几秒输出完整设计系统，连 anti-patterns 和 accessibility checklist 都列好"，是"必装设计神装"（营销色彩较浓，数字口径以 API 为准）。
- **百度百科**（[baike.baidu.com/item/UI UX Pro Max/68154806](https://baike.baidu.com/item/UI%20UX%20Pro%20Max/68154806)）：收录为独立词条，记载 v2.0（2026-03）搭载推理引擎、5 条并行搜索、UI 风格增至 67、技术栈扩至 13；架构为"推理引擎 + 规则库 + 输出模板"，用 BM25 + JSON 条件过滤。
- **一手负面 Issue [#446](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/issues/446)（6 评论，open）**：用户实测"用了 UI/UX 改进技能后，网站设计反而比原始版更差"——失去视觉打磨、布局结构和整体质量，附 before/after 截图。作者质问"The skill should improve UI/UX, not regress it"。这是"技能可能反向劣化"的一手证据，也印证 promptbase 的"需人工复核"提醒。
- **一手 Issue [#215](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/issues/215) [BUG]（21 评论）**：安装报 `error: unknown option '--global'`；另有 [#528](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/issues/528) "Invalid AI type: zcode"、[#573](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/issues/573) GUI 离线样本崩塌/a11y 问题——安装兼容性与 GUI 质量是高频痛点。

## 竞品对比

| 项目 | 定位 | 与本品差异 |
|------|------|-----------|
| `VoltAgent/awesome-design-md` | 设计文档/规范生成 | 偏文档，非可检索 design tokens 技能 |
| `JimLiu/baoyu-design` | 设计原则知识 | 原则性知识，非数据库检索 + 跨平台注入 |
| `antvis/mcp-server-chart` | 图表 MCP | 只覆盖图表，是本品 `chart` domain 子集 |
| `nexu-io/open-design` | 设计资源聚合 | 资源聚合，非 Agent 设计智能技能 |
| Tailwind UI / shadcn（gitread 对比） | 组件 + 样式基线 | 确定性组件系统；本品是"外挂规则"，团队已有 Design Token 体系时会打架 |
| 纯 Prompt 模板 | 手写提示词 | 零依赖但难调优、无策展数据 |

**护城河**：策展数据规模 × 确定性检索内核 × 跨平台注入，三位一体；竞品多只做单一维度。弱点：输出是"建议"非"代码"，缺乏可测试性；规则质量依赖作者设计功底且不易外部量化验证。

## 核心研判

**优势**
- 架构思想领先：把 LLM 的概率性生成与确定性的设计决策分离，是"AI 技能工程化"的范式样本，对其他专业领域有强复制价值。
- 封闭语法 + 白名单的数据驱动规则，兼顾"可更新"与"不执行数据"的安全性。
- 生态与工程完整：多技能矩阵、19+ 平台注入、逐技能单元测试、12 语言文档、Master/Overrides 版本契约。

**局限 / 风险**
- **技能可能反向劣化**（一手 Issue #446 实锤）——它给的是建议，最终 UI 质量仍取决于模型理解与人工复核，"必装"营销话术需打折。
- 规则冲突需仲裁、输出不可单测、双栈部署摩擦、规则库版本漂移——生产落地需自建"生成后校验 + 版本锁定"层。
- 数据口径混乱：README/百度百科/promptbase 各来源的风格数（67/79/80/84）、UX 准则数（98/119/141）不一致，引用时以 API/源码为准。

**定位**：AI 编码助手的"设计知识外挂 + 决策预处理器"，不是设计系统本身。适合个人开发者/小团队快速提升 AI 生成界面的观感一致性；不适合已有严格 Design Token 体系、需要确定性可测试组件的团队。

## 关键文件路径速查

| 路径 | 功能 |
|------|------|
| `.claude/skills/ui-ux-pro-max/scripts/reasoning_contract.py` | 194 推理规则的封闭语法校验 + 确定性激活（不执行数据） |
| `.claude/skills/ui-ux-pro-max/scripts/core.py` | 检索内核（~50KB，BM25 + 条件过滤） |
| `.claude/skills/ui-ux-pro-max/scripts/design_system.py` | 设计系统生成 + Master/Overrides 持久化 |
| `.claude/skills/ui-ux-pro-max/SKILL.md` | 10 类规则优先级 + 查询契约 + RTL 分级 |
| `.claude-plugin/plugin.json` | v2.15.0 插件清单（skills 指向 ./.claude/skills/） |
| `.claude/skills/{ui-styling,design,design-system,brand,banner-design,slides}/` | 多技能矩阵 |
| `cli/` + `scripts/` | `npx ui-ux-pro-max-cli init` 注入逻辑 |
| `references/quick-reference.md` / `pro-rules.md` | 按需加载的完整规则正文 / 交付前检查清单 |
