# 🔬 anthropics/skills 全方位深度调研（全文重写升级）

> 调研日期：2026-12-09（重写升级，原报告 2026-08-03）｜ 实时星标：**205,845 ⭐**（旧稿 165,791，4 个月 +24%）｜ Fork 24,118 ｜ Open Issue 1,620 ｜ 许可：仓库根级 **无 LICENSE**（`license=null`），各 skill 单独 Apache-2.0 ｜ 最后推送 2026-12-04
> 数据来源：gh API（仓库树 / skills 目录 / marketplace.json / claude-api SKILL.md / Issue 1487 及 20 条近期 Issue）+ 行业第三方 6 源
> ⚠️ 旧稿过时点：①技能数 18→19（新增 academy-guide / discernment-nudge / web-artifacts-builder）；②新增 `spec/`（agent-skills-spec.md）+ `template/` 目录；③claude-api 的 description 已重构为"TRIGGER/SKIP 双向门控 + 强制 grep 探测 provider"，旧稿完全没有；④Issue #1487 从"4 评论"升至"5 评论"仍 open。本次按 2026-12 现状重写。

---

## 📌 一句话定位

Anthropic 官方维护的 **Agent Skills 公共目录（marketplace）**——把"如何用 Claude 完成某类任务"沉淀成一组自带 `SKILL.md` 的可分发技能包；仓库本身**没有运行时代码**，加载逻辑全在宿主（Claude Code / 桌面端 / API）里。

---

## ⭐ 项目亮点（差异化）

1. **官方"技能范式"源头**：`SKILL.md` 的 frontmatter 契约（name/description/license）+ `marketplace.json` 的 plugin 分组，是社区所有 skill 体系的参照系；新增 `spec/agent-skills-spec.md` 把规范本身写进仓库。
2. **19 个生产技能 + 3 个 plugin 组**：文档（docx/pdf/pptx/xlsx）、设计（canvas-design/frontend-design/theme-factory/algorithmic-art/brand-guidelines）、工程（mcp-builder/skill-creator/webapp-testing）、协作（internal-comms/slack-gif-creator/doc-coauthoring）、新增 academy-guide/discernment-nudge/web-artifacts-builder + claude-api。
3. **claude-api 技能的"触发门控"工程**（本次挖出的核心独家）：description 从单纯"何时触发"升级为 **TRIGGER 白名单 + SKIP 覆盖规则 + 强制 grep 探测 provider**，是防误触发/防幻觉回答的教科书设计——且它自己就是"156k token 上下文炸弹"（Issue #1487）的当事人。
4. **自曝缺陷的坦诚度**：官方仓库公开保留 #1487（eagerly injects ~156k tokens）、#1461（docx 声明 Python 3.10+/defusedxml 却没写）、#1120（xlsx recalc.py 在 Windows 因 AF_UNIX 崩溃）等Issue，是"官方技能 ≠ 开箱即用"的一手证据。
5. **元技能自举**：`skill-creator` 本身就是"教你写技能"的技能，形成"用技能定义技能"的闭环。

---

## 🏗️ 项目架构全景

### 目录结构（实测 2026-12-08）

```
anthropics/skills/
├── skills/                       # 19 个技能目录
│   ├── <skill>/SKILL.md          # 必选：frontmatter + 工作流
│   │   LICENSE.txt               # 每 skill 单独 Apache-2.0
│   │   scripts/ templates/ references/
│   ├── claude-api/               # 触发门控最复杂 + 上下文炸弹源
│   ├── skill-creator/            # 元技能
│   └── academy-guide/ discernment-nudge/ web-artifacts-builder/  # 新增
├── .claude-plugin/
│   └── marketplace.json          # 3 组 plugin：document-skills / example-skills / claude-api
├── spec/agent-skills-spec.md     # ⭐ 新增：技能规范文档
├── template/                     # ⭐ 新增：技能模板
├── README.md / THIRD_PARTY_NOTICES.md
```

### 设计哲学：内容/运行时分离 + 渐进式加载

- **仓库 = 内容，宿主 = 引擎**：本仓库只定义"技能是什么"，何时把 `SKILL.md` 正文注入上下文由宿主决定——宿主会话开始只扫描 `description`（几十~几百 token），命中才注入正文。
- **plugin 粒度分发**：marketplace.json 用 `strict: false` + `source: "./"` 把 19 个技能编成 3 组，用户按组安装而非逐个挑选。
- **规范自描述**：`spec/agent-skills-spec.md` 让"技能该怎么写"有单一事实源，`template/` 降低贡献门槛。

---

## 💡 应用场景与启发（重点章节）

### 典型使用场景

- **团队沉淀 Claude 使用经验**：把"如何生成合规 docx""如何调 API"写成 `SKILL.md`，比散落的 prompt 文件可维护得多——`description` 字段精确描述"何时触发"是关键。
- **构建内部技能市场**：直接照搬 `marketplace.json` 的 plugin 分组 + 版本化模式，把 `document-skills` 换成团队的 `backend-skills`。
- **写"防误触发"的技能**：claude-api 的 TRIGGER/SKIP 门控是范本（见源码解读）。

### 可借鉴的解决方案模式

1. **正负双向触发契约**：不要只写"什么时候用"（正向），还要写"什么时候**不要**用、被别的 provider 占用时如何覆盖"（负向 SKIP）。claude-api 的 SKIP 规则甚至要求"先 grep 项目依赖判断 provider，再决定是否加载"——把"检测前置到加载决策"的思路可直接迁到任何多 provider/多框架的技能设计。
2. **技能体积 = 成本，不是资产**：结合 Issue #1487（156k token 炸弹）与 NVIDIA 2026-11 论文《You don't need long context》（Opus 4.5 在 SWE-bench Verified 上用 7~9k 中位上下文达 70.2%，与全历史 70.0% 相当，256K 上下文推理成本最高 7×）——"正文越全越好"是反模式；应把大参考拆成 `references/` 按需加载（本仓库其他技能正是这么做的，claude-api 是反例）。
3. **元技能自举**：写一套"团队技能生成器"技能，让贡献者按模板产出符合规范的新技能——`skill-creator` + `spec/` + `template/` 三件套就是这个模式的完整形态。
4. **反面教材：无根级 LICENSE 的授权误读**：仓库 `license=null`，首次接触者容易误以为"Apache-2.0 覆盖全仓"，实际是每个 skill 单独授权——自建技能市场应在根目录放清晰的总 LICENSE 说明。

---

## 🧠 核心源码解读（克制代码量）

### 1. `skills/claude-api/SKILL.md` frontmatter（触发门控，本次独家）

旧稿只引用了一句简化 description；实际 2026-12 版本是复杂的双向门控，节选关键骨架：

```yaml
description: |-
  Reference for the Claude API / Anthropic SDK — model ids, pricing, params,
  streaming, tool use, MCP, agents, caching, token counting, model migration.
  TRIGGER — read BEFORE opening the target file; don't skip because it "looks
  like a one-liner" — whenever: the prompt names Claude/Anthropic in any form
  (Claude, Anthropic, Fable, Opus, Sonnet, Haiku, `anthropic`, `@anthropic-ai`, ...);
  ... OR the task is LLM-shaped with provider unstated (agent/MCP/RAG/LLM-judge ...).
  SKIP only when another provider is being worked on (overrides all triggers):
  OpenAI/GPT/Gemini/Llama/Mistral/Cohere/Ollama named in the query;
  OR `grep -rE 'openai|langchain_openai|google.generativeai|...'` over the
  project hits (run this grep FIRST if no provider named — don't Read the file).
```

**为什么值得看**：三个工程细节——①用"read BEFORE opening target file"阻止模型凭直觉跳过；②用枚举别名（Fable/Opus/`us.anthropic.*`）覆盖品牌变体；③要求先跑 grep 再决定加载，把"环境探测"嵌入 frontmatter。这是把 prompt 当"可执行门控程序"写的高阶范式。

### 2. `.claude-plugin/marketplace.json`（plugin 分组分发）

```json
{
  "name": "anthropic-agent-skills",
  "owner": { "name": "Keith Lazuka", "email": "klazuka@anthropic.com" },
  "metadata": { "description": "Anthropic example skills", "version": "1.0.0" },
  "plugins": [
    { "name": "document-skills", "source": "./", "strict": false,
      "skills": ["./skills/xlsx","./skills/docx","./skills/pptx","./skills/pdf"] },
    { "name": "example-skills", "skills": ["... 13 个 ...","./skills/web-artifacts-builder"] }
  ]
}
```
**为什么值得看**：`strict: false` 让 plugin 组不强制所有 skill 同时启用，配合 `source: "./"` 复用同一仓库路径——这是"逻辑分组 vs 物理目录"解耦的极简实现，企业内部分发可直接照抄。

### 3. Issue #1487：上下文炸弹（官方自曝，仍 open）

> `claude-api` skill eagerly injects ~156k tokens, exhausting the context window in a single tool call ｜ 状态 open ｜ 5 评论 ｜ 环境 Claude Code 2.1.220

claude-api 把整份 API 参考塞进正文，单次加载注入 ~156k token，一个 tool call 几乎耗尽上下文。社区绕过方案：`disableBundledSkills` 关预捆绑、改按需手动加载。**这是"技能正文越大越全 = 越好"反模式的活教材**——注意它与亮点 3 的精密门控并存：门控再准，一旦命中就把 156k token 砸进上下文，问题从"误触发"转移到"触发即爆炸"。

---

## 📐 架构决策与设计哲学

- **内容仓库 vs 运行时彻底分离**：加载逻辑不在本仓库——这意味着"星星数"度量的是内容范式影响力，不是代码库采纳量。
- **规范先行**：`spec/agent-skills-spec.md` + `template/` 是 2026 下半年新增，标志项目从"示例集合"走向"标准 + 参考实现"。
- **许可的灰色地带**：根无 LICENSE（gh API 返回 `license=null`），Issue #990 曾补 claude-api 的 Apache 版权声明——贡献者与使用者需注意按 skill 逐个确认授权。

---

## 🌐 全网口碑画像

### 好评共识

- 被大量第三方技能市场（ComposioHQ/awesome-claude-skills、mattpocock/skills）引用与对比，是"技能该怎么写"的权威参考（GitHub 社区共识，非独立评测）。
- `skill-creator` 元技能形成自举，被中文社区作为 Claude 技能范式的权威参考广泛转载。

### 差评共识 & 踩坑高发区

- **上下文炸弹（#1487）**：官方技能也会"开局满上下文"；NVIDIA《You don't need long context》(arXiv:2611.05306, 2026-11, 预印本) 用数据佐证"短上下文 + 压缩摘要"在 13 个 benchmark 上不输全历史，256K 上下文推理成本可达 16K 的 7×（aiaffer / edgeX / hustleprompt 三家转述，均标注为论文自报结果、非独立复现）。
- **Windows 兼容性坑**：#1120 xlsx 的 `recalc.py` 无保护访问 `socket.AF_UNIX` 在 Windows 崩溃；#1938 docx 的 `validate.py` 因 cp1252 编码（fontTable.xml 解码 + 控制台打印）在 Windows 失败；#1461 docx 需要 Python 3.10+/defusedxml 但 SKILL.md 未声明。
- **功能 bug**：#2332 pdf 对 radio/checkbox 错误设置 NeedAppearances；#2342 mcp-builder 未回答 turn 里每个 tool_use block；#1808 frontend-design 约一半生成页出现"药丸形按钮"（审美一致性问题）。
- **中文社区深度不足**：多为"有哪些技能"的罗列，少有对加载机制/上下文代价的讨论——这是本仓库口碑的结构性空白。

### 维护者响应风格

Issue 量大（1,620 open）但分类清晰（bug/feature/docs 标签齐全），近期 PR 与 Issue 互动频繁（#2361 pre-push review skill、#2363 声明 office Python 依赖）；官方对自身缺陷 Issue 长期保留而非删除，坦诚度较高。

---

## ⚔️ 竞品对比

| 维度 | anthropics/skills（官方） | mattpocock/skills | addyosmani/agent-skills | ComposioHQ/awesome-claude-skills |
|---|---|---|---|---|
| 定位 | 官方范式 + marketplace | 个人工程 workflow | 软件工程全生命周期 | 社区策展清单 |
| 数量 | 19 | 27+（2026-12 口径） | 24 | 1000+ |
| 分发 | marketplace.json（3 组） | 单仓库 | 单仓库 | 清单索引 |
| 权威度 | ⭐⭐⭐⭐⭐（源头） | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ |
| 触发门控 | ⭐ claude-api 双向门控 | 有设计 tree/grilling | 较克制 | 取决于具体技能 |
| 上下文管控 | ⚠️ #1487 炸弹案例 | 克制 | 克制 | 不定 |
| 规范文档 | ✅ spec/ + template/ | 部分 | 部分 | ❌ |

**选择建议**：学"怎么写技能/怎么分发"→ 官方仓库；找可直接用的工程 workflow 技能 → mattpocock / addyosmani；找海量现成 skill → ComposioHQ 清单。生产使用官方 claude-api 技能前务必评估 #1487 上下文代价。

---

## 🎯 核心研判

- ✅ **不可替代价值**：Agent Skills 范式的事实标准源头，SKILL.md 契约 + marketplace.json + spec/template 三件套是所有自建技能体系的参照；claude-api 的 TRIGGER/SKIP 门控是当前最完整的"防误触发"工程样本。
- ⚠️ **核心风险**：①#1487 上下文炸弹未解决（命中即注入 156k token）；②根级无 LICENSE 易致授权误读；③Windows 兼容性问题集中（#1120/#1938）；④技能随模型快速迭代，旧版本可能失效；⑤1,620 open issue 反映维护压力大。
- 🔮 **趋势判断**：稳定上升期——星数 4 个月 +24%，spec/template 的加入标志从"示例"转"标准"；Skills 正成为 AI 编码工具的"可移植能力单元"，官方 marketplace 模式有向 npm 式生态层演进的迹象。
- 💡 **启发迁移**：写技能时，正触发 + 负 SKIP + 环境探测三件套缺一不可；正文坚持"精简 + references 懒加载"，绝不把整份参考塞进 SKILL.md；企业内部市场照搬 plugin 分组，但务必补根目录总 LICENSE 说明。

---

## 📂 关键文件路径速查

| 路径 | 作用 |
|---|---|
| `skills/*/SKILL.md` | 各技能核心（frontmatter 定义触发条件 + 工作流） |
| `skills/claude-api/SKILL.md` | TRIGGER/SKIP 双向门控范本 + #1487 上下文炸弹源 |
| `skills/skill-creator/SKILL.md` | 元技能：教你怎么写技能 |
| `.claude-plugin/marketplace.json` | 3 组 plugin 分发清单（document/example/claude-api） |
| `spec/agent-skills-spec.md` | ⭐ 新增：技能规范单一事实源 |
| `template/` | ⭐ 新增：技能模板 |
| `skills/*/LICENSE.txt` | 每 skill 单独 Apache-2.0（仓库根无 LICENSE） |
| `THIRD_PARTY_NOTICES.md` | 第三方依赖/资源声明 |

---

## 数据来源

- **一手（gh API，2026-12-08 抓取）**：仓库元数据（205,845⭐ / 24,118 fork / 1,620 open issue / license=null）、skills 目录 19 项、`.claude-plugin/marketplace.json`、`skills/claude-api/SKILL.md` frontmatter 原文、Issue #1487（open/5 评论）及 20 条近期 Issue。
- **行业第三方（均标注来源）**：[byteiota — Transformers/Skills 生态交叉观察](https://byteiota.com/?p=25574)、[aiaffer — NVIDIA 上下文压缩论文解读](https://aiaffer.com/2026/11/cut-coding-agent-context-summary-handoff)、[edgeX — NVIDIA 研究报道](https://pro.edgex.exchange/en-US/news/article/ai-agents-may-not-need-long-context-nvidia-study)、[hustleprompt](https://hustleprompt.com/?p=10393)、[52CE — Claude Code 上下文管理详解](https://52ce.com/news/71211.html)、[CSDN — Token 超限解决指南](https://blog.csdn.net/m0_37988015/article/details/161726204)。
- **口径说明**：NVIDIA 论文数字均为预印本自报、非独立复现，已标注；星数/Issue 为 2026-12-08 实时值。
