# 🔬 hugohe3/ppt-master — 全方位深度调研

> 调研日期：2026-11-30 ｜ 类型：旧账重写（原报告 2026-06-19 停留 29.1k⭐、纯 README 泛读、无源码无口碑）
> 数据口径：GitHub API 实时抓取 + 源码实读（SKILL.md / apply_template.py / attribution_guard.py）+ 全网第三方实测

## 📌 一句话定位

**一个跑在 Claude Code / Codex / Cursor 等 AI IDE 里的 Skill：把文档或一句话主题，做成真正原生可编辑的 `.pptx`（文字/形状/图表/动画/备注都是 PowerPoint 对象，不是整页图片）。**

> 核心研判：pp-master 的护城河不是"AI 会做 PPT"，而是 **"SVG 页面 → DrawingML 原生对象"的编译链 + `spec_lock` 跨页设计规范注入**——解决的是"第 15 页和第 1 页视觉不飘"和"交付后同事能接着改"这两个真痛点。代价是它是 harness 不是成品 App：`harness + model = agent`，质量/成本由你选的模型和素材决定。

## ✨ 项目亮点（3-5 条差异化）

1. **原生可编辑是硬指标**：SVG 元素编译成 PowerPoint DrawingML 对象，标题仍是文字、色块仍是形状、图表/表格带数据可改——和"整页导出成图片"的 AI PPT 工具划清界限（[郭震实测](https://h.sjds.net/a/545179.html)、[TokenFly 用户评论](https://tokenfly.club/zh/products/ppt-master)）。
2. **原生动画而非 GIF/视频**：动画是原生 OOXML，PowerPoint 和 Keynote 直接播放，转场/入场都真实（TokenFly 用户"骑士680_1"原话）。
3. **`spec_lock` 视觉一致性机制**：长生成时每页前重新注入设计规范，用户"常鹏霖"评价"第十五页和第一页视觉一致，不会跑着跑着就飘了"——这是本次调研挖出的、README 未强调的独家机制。
4. **不绑平台的多模型后端**：Claude/GPT/Gemini/Kimi/MiniMax 随便换（用户"JudyBell369"），图片后端支持 OpenAI/fal/replicate/硅基流动/Qwen/Gemini 等十余家（`image_backends/` 目录实读）。
5. **来源署名防篡改门控**：`attribution_guard.py` 用 SHA256 校验 LICENSE + AST 检查执行链，防止分发时移除署名——这在开源 Skill 里罕见（源码实读）。

## 🏗️ 项目全景 / 核心架构

| 维度 | 数据（2026-11-30 抓取） |
|---|---|
| Stars / Forks | **81,180 ⭐** / 6,315 forks（旧报告 29.1k → 現 81k，2.8 倍） |
| 语言 / 许可 | Python / MIT |
| 创建 / 最近推送 | 2025-12-10 / 2026-11-28 |
| Open issues | 1（维护极干净） |
| 版本 | v6.10.0（v4.1.0 于 2026-07 → v6.10.0，迭代极快） |
| 源码规模 | tree 13,358 条目 / 388 个 .py（含大量模板/示例资产，仓库 141MB） |
| 形态 | **不是独立 App**，是 `skills/ppt-master/SKILL.md` 驱动的 Agent 工作流 |

**五阶段工作流**（来自 SKILL.md Phase Frame 实读）：

```
Plan(步骤1–5) → Do·Check·Act(步骤6–7) → 导出
  · 输入统一走 source_to_md.py（PDF/DOCX/PPTX/网页/纯文本 → Markdown）
  · AI 分析材料与叙事 → 生成 SVG 页面 → 编译成原生 DrawingML → .pptx
  · 模板四型：brand / style / layout / deck（apply_template.py KINDS 实读，
    其中 layout/deck 为 structural kinds）
  · 术语严格定义：Layout = PowerPoint 母版下的版式（不是页面构图草图）；
    atom = 编译成单个 DrawingML 形状的对象
```

## 💡 应用场景与启发

- **给同类需求的思路**：`spec_lock`（每页重注入设计规范）是解决"AI 长输出前后不一致"的通用范式——任何多页/多步生成（长文写作、批量海报、代码库生成）都可以借鉴"在每一步前重放约束"而非"开头说一次"。
- **编译而非生成的路线**：SVG → DrawingML 的"先生成中间表示，再编译到目标格式"，让产物可编辑、可校验、可回退（项目有 `authoring_roundtrip.py`、`batch_validate.py`、`check_annotations.py` 等校验脚本）。这对"AI 产出结构化文档"的需求是普适架构。
- **Skill 包作为交付形态**：把工作流、脚本、模板、术语表、校验器打进一个 `SKILL.md` 目录，`npx skills add` / git clone 即用——这是"AI Agent 能力分发"的新形态，值得做 Agent 工具的团队研究。
- **适用**：方案/报告转 PPT、技术分享、学术汇报（LaTeX 公式四层回退）、需要复用企业模板且要同事接着改的场景。
- **不适用**：3 分钟快速出简单 deck（官方 skill 测评推荐 claude-office-skills L2）、纯小白不想配 Python/API、要求图表绑定 Excel 数据自动更新的场景（"图表是视觉形状不是数据对象"——用户"JadeTorres"/"Natalae210"）。

## 🔍 源码深度解读（3 个核心模块）

**① `skills/ppt-master/SKILL.md`（10.3KB，实读）—— 术语治理与阶段框架**
最有价值的不是功能清单，而是**术语表**：明确区分 Layout（PowerPoint 版式 vs 页面构图草图）、contour/preset/atom（187 种 Office `prst` 轮廓由 `preset_shape_svg.py` 绘制）、以及 5 种 mode（communication/reading/generation/pptx_structure/replication）。一个 AI Skill 先把术语钉死，才能让模型在长链路里不误解指令——这是 prompt engineering 的教科书做法。

**② `apply_template.py`（27KB，实读）—— 模板发现的双形态契约**
```python
KINDS = ("brand", "style", "layout", "deck")
STRUCTURAL_KINDS = ("layout", "deck")
# _discover_specs(): templates/ 下既有裸 design_spec.md（单一 library shape）
#   也有 design_spec.<kind>.<id>.md（每 kind 一个），按 frontmatter 身份校验
# InstallPlan.installed_specs -> "design_spec.{kind}.{template_id}.md" + template_install.json 收据
```
模板按 kind 分型、用 frontmatter 校验身份、安装产出 receipt、并挂 `svg_quality_checker.py` 做质量门禁——这是"模板即代码"的严谨实现。

**③ `attribution_guard.py`（7.6KB，实读）—— Fail-closed 署名完整性**
```python
_LICENSE_DIGEST = hashlib.sha256(_normalized_bytes(_SKILL_DIR/"LICENSE")).hexdigest()
def _metadata_is_valid(): ...      # 要求固定身份值 + 每个结构化学术字段
def _execution_gate_is_valid(path): # AST 解析，要求零参数 guard 调用存在
def require_skill_integrity(): ...  # 任一不变量失败即抛错
```
用 AST（不是字符串匹配）检查所有支持的执行路径都保留了 `attribution_guard.require_skill_integrity()` 调用，配合 LICENSE 的 SHA256 摘要——篡改任何署名文件或移除调用都会 fail closed。这个模式可直接搬到任何需要"防剥离署名/防篡改"的 Skill 分发场景。

## 🌐 社区口碑画像（真实外链 + 一手 Issue）

| 来源 | 关键观点 |
|---|---|
| [AgentSkillsHub 2026 实测](https://agentskillshub.top/best/ppt-presentation/zh) | 262 个 PPT skill 中实测第一：**可编辑性 L3**（原生 .pptx、小修即可交付）、30 道内容检查全对、用时 11 分钟；对比 claude-office-skills 3 分钟 L2、Anthropic 官方 pptx skill 2.4 分钟 L2 |
| [郭震 AI 测评](https://h.sjds.net/a/545179.html) | 2026-07 时 40,765⭐/v4.1.0；实测 SVG→DrawingML 转换，旧 Python 报错换 3.12 后成功；"先分析叙事→生成 SVG→转 pptx"路线 |
| [TokenFly 中文社区](https://tokenfly.club/zh/products/ppt-master) | 用户原话汇总：多模型随便换、原生 OOXML 动画、live preview 可点元素改、spec_lock 一致性；槽点：图表不能绑数据、串行 20 页慢、token 消耗大（一份约 10 万）、单维护者风险 |
| [今日头条教师实测](https://m.toutiao.com/article/7679833492619887140) | 18 页课件走 Claude Sonnet 账单约 0.9 元；踩坑：注音错误（"髻"注成 jí）、30 页风格飘、古诗配图要主动指定水墨风、备注过长要砍半、建议 venv 隔离 |
| [AI星球](https://www.aixq.cc/43524.html) | 首次运行吃 50k–100k token；template-fill（v2.10）需模板结构规整；Windows PATH/执行策略是主要门槛 |

**一手 Issue 信号**（实时抓取）：#111 建议用 uv + venv（16 评论）、#3 Windows 下 SVG 显示异常（16）、#97 生成速度能否提高（13）、#15 求更多高信息量模板、#7 讲稿工具、#331 动画时序 bug、#225 置顶教程合集（open）——痛点集中在**环境配置、Windows 兼容、速度与模板供给**。

## ⚔️ 竞品对比

| 方案 | 交付物 | 可编辑性 | 速度 | 平台绑定 |
|---|---|---|---|---|
| **ppt-master** | 原生 .pptx | **L3**（实测最高档之一） | ~11 分钟 | 多模型不绑 |
| guizang-ppt-skill | HTML 幻灯片 | L5（浏览器态） | 中 | — |
| frontend-slides | HTML/图 | 中 | 最快（~3 分钟档） | — |
| claude-office-skills | .pptx | L2 | 3 分钟 | Claude 系 |
| Anthropic 官方 pptx skill | .pptx | L2 | 2.4 分钟 | Claude |
| Gamma / Tome / Copilot | 平台文档 | 平台内编辑 | 快 | 强绑定 |

## 🎯 核心研判

**优势**：原生可编辑 + 原生动画是差异化护城河；spec_lock 解决长生成一致性；不绑模型/多图片后端；v6.10.0 迭代极快、81k⭐、1 个 open issue 维护极干净；MIT + 署名防篡改（attribution_guard）显示作者对长期分发的认真。

**风险（按严重度）**：① **不是开箱 App**——需 Python 3.10+/venv + AI IDE + API Key，Windows 环境是头号门槛（Issue #3/#111）；② 成本与延迟——一份约 10 万 token、20 页串行等待、单价不低；③ 单维护者 bus factor（社区自评风险点）；④ 图表是视觉形状不能绑数据，公式/模板回退链依赖规范输入；⑤ 内容质量仍受模型 + 素材上限约束（注音错误、风格飘移需人工复核）。

**结论**：ppt-master 是"**AI 生成办公文档从'能看'走向'能改'**"这一趋势的代表实现。适合有 AI IDE 环境、需要交付可继续编辑 .pptx 的知识工作者；不适合"3 分钟出一份简单 deck"或纯小白。它的架构启发（SVG→DrawingML 编译 + spec_lock + Skill 包分发 + AST 署名门控）比工具本身更值得研究。

## 📂 关键文件路径速查

| 文件 | 用途 |
|---|---|
| `skills/ppt-master/SKILL.md`（10.3KB） | 工作流总入口：Phase Frame、术语治理、脚本/模板索引 |
| `skills/ppt-master/scripts/apply_template.py`（27KB） | 模板发现与安装：brand/style/layout/deck 四型 + receipt |
| `skills/ppt-master/scripts/attribution_guard.py`（7.6KB） | LICENSE SHA256 + AST 署名完整性门控 |
| `skills/ppt-master/scripts/image_backends/` | 十余家图片后端（openai/fal/replicate/qwen/modelscope/…） |
| `skills/ppt-master/scripts/authoring_roundtrip.py` / `batch_validate.py` / `check_annotations.py` | 编译回环与质量校验器 |
| `skills/ppt-master/scripts/preset_shape_svg.py` | 187 种 Office prst 轮廓 |
| `workflows/create-template.md` / `workflows/stages/apply-template-workspace.md` | 模板创建与应用阶段文档 |
| `source_to_md.py` | PDF/DOCX/PPTX/网页 → Markdown 统一入口 |

## 🔗 参考来源

- GitHub: https://github.com/hugohe3/ppt-master ｜ 官网: https://hugohe3.github.io/ppt-master/
- AgentSkillsHub 实测: https://agentskillshub.top/best/ppt-presentation/zh
- 郭震测评: https://h.sjds.net/a/545179.html ｜ TokenFly: https://tokenfly.club/zh/products/ppt-master
- 今日头条: https://m.toutiao.com/article/7679833492619887140 ｜ AI星球: https://www.aixq.cc/43524.html
