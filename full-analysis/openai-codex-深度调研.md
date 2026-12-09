# 🔬 openai/codex - 全方位深度调研

> 调研日期：2026-12-10 | Stars：⭐ 137,766 | Forks：21,808 | Open Issues：29,982 | 语言：Rust（133 crate 核心）+ TypeScript/Python（安装/脚本） | 协议：Apache-2.0 | 默认分支：main | 最新版本：rust-v0.175.0（2026-12-09）
>
> ⚠️ 本次为全文重写：旧稿（2026-08-23，112,897⭐）的核心论断「~90 crate / 三形态统一 / 无源码可解读（示意骨架）」已严重过时。当前主线扩张到 133 crate，新增 Guardian 上下文预算系统、多智能体消息板、Computer Use、桌面 App 与 IDE 深度集成，且旧稿源码全部是「示意结构」——本报告换成实读源码 + 一手 Issue + 第三方长评。

## 📌 一句话定位

OpenAI 开源的编码 Agent 家族——以单个 Rust 二进制为内核（`codex` CLI），叠加桌面 App（`codex app`）、IDE 扩展（VS Code/Cursor/Windsurf）、云端 Codex Web 四种形态，用「OS 级沙箱 + 四档审批 + 详尽策略规则」把「让 LLM 在本机自主执行 shell/改代码」做成一个安全边界清晰、可无人值守的工程系统；2026 年已从「终端里的编码代理」演进为「通用 computer-use 智能体平台」。

## ⭐ 项目亮点（差异化）

1. **从 Agent Harness 长成 Agent 平台**：代码库从旧稿的 ~90 crate 暴涨到 **133 个 crate**（本次实点 Cargo.toml workspace members），新增 `agent-message-board-{host,client}`、`agent-graph-store`、`agent-roles`、`agent-identity`、`collaboration-mode-templates`、`connectors`、`plugin-host`、`exec-server{,-protocol,-cli}`、`computer-use` 一整簇——这是「多智能体协作 + 插件化」的基建，README 里几乎只字未提。
2. **Guardian 上下文预算系统是最被低估的创新**：`codex-rs/guardian-context/` 用「弹性 section + 分桶 token 计量 + 授权版本」管理超长上下文，`authorization.rs` 里 `GuardianAuthorizationVersion` 把「根对话 UUID + 用户消息修订号 + 保留上下文完整性」打包成一个版本号，用 `user_message_revision` 防历史注入——这是给「子 Agent 读根对话」设计的授权边界，是同类 harness 里罕见的一手工程。
2. **执行决策的四态模型（不是三态）**：`execpolicy-rules/src/decision.rs` 的 `Decision` 有 `Allow / Prompt / PromptUser / Forbidden` 四态，`Prompt`（交给配置的 reviewer）与 `PromptUser`（强制人类亲自决策）刻意分离，`approval_policy="never"` 时 `Prompt` 直接拒绝；这是「审批策略」与「沙箱模式」两个正交维度的代码级证据。
4. **一手痛点极其集中且尖锐**：29,982 open issue，最热的是 `#41220`（119 评论，用量/配额耗尽交叉追踪）、`#58530`（111 评论，2026-12 配额争议）、大量 Windows Computer Use 崩溃（`#51601` 127 评论沙箱 sharing violation、`#20214` 114 评论 App 冻结）——「产品力 vs 配额与平台稳定性」是当前最大矛盾。
5. **口碑呈两极**：Terminal-Bench 2.1 独立榜第一（83.4%，与 Claude Code 误差重叠），但 bestaiq 给出 5.5/10 综合分、Cymulate Windows RCE 报告被 OpenAI 以 "Not Reproducible" 关闭引发争议；「快、开源、沙箱安全」与「模型绑定、配额摩擦、Windows 体验」是两条同时成立的叙事线。

## 🏗️ 项目架构全景

### 目录结构（本次实读 tree，非旧稿示意）

根：`codex-cli`（CLI 壳）/ `codex-rs`（Rust 核心 monorepo）/ `sdk` / `docs`，Bazel 与 Cargo 双构建（`.bazelrc` / `BUILD.bazel` / `.cargo/config.toml`）。`codex-rs` 的 133 个 crate 按职责可分六群：

```
codex-rs/  (133 crate, Cargo workspace)
├── Agent 核心         core/ core-api/ codex-api/ client/ codex-client/
│                      agent-graph-store/ agent-roles/ agent-identity/
├── 执行与安全         exec/ execpolicy/ execpolicy-rules/ exec-server*/
│                      sandboxing(bwrap)/ linux-sandbox/ windows-sandbox-rs/
│                      guardian-context/ attestation/ file-system/ file-watcher/
├── 多智能体/协作      agent-message-board-{host,client}/ collaboration-mode-templates/
│                      codex-delegate/ context-fragments/ hooks/ skills/
├── 形态/前端          cli/ tui/ app-server{,-daemon,-client,-transport}/
│                      code-mode*/ connectors/ plugin-host/
├── 云与后端           cloud-client/ cloud-config/ chatgpt/ backend-client/
│                      codex-backend-openapi-models/ http-client/ aws-auth/
└── 上下文工程         compact*/ history/ conversation/ context-fragments/
                      guardian-context/（预算/截断/授权都在此）
```

**设计哲学**：沙箱与审批是「前置关卡」而非事后确认，且 2026 年把这套边界从「单 Agent 执行」扩展到「多 Agent 之间读什么、谁能批准」——`guardian-context` 就是给子 Agent 视图做授权裁剪的。相比 Claude Code 的「审批提示 + allow/deny 规则」为主，Codex 把安全边界更多下沉到 OS 与结构化策略。

### 技术栈与依赖
- 内核 Rust（Cargo workspace + Bazel）；Linux 走 bwrap 沙箱（仓库里有独立 `bwrap/` crate），Windows 走 `windows-sandbox-rs`。
- 分发：单一 Rust 二进制，安装脚本 `chatgpt.com/codex/install.sh` 默认从 `releases.openai.com` 拉取、失败回退 GitHub Releases；也支持 npm `@openai/codex` 与 Homebrew。
- 模型：绑定 OpenAI/兼容端点；README 明确 IDE/桌面/Cloud 三种入口分别指向 `developers.openai.com/codex/ide`、`codex app`、`chatgpt.com/codex`。

## 💡 应用场景与启发（重点章节）

### 典型使用场景
- **无人值守长任务**：`codex exec` 默认值站在保守一侧，配一组「把本机状态关在门外」的 flag，适合无人盯着时跑（第三方长评明确因此推荐 Codex 而非 Claude Code 的 fail-open 默认）。
- **团队共用同一 ChatGPT 订阅的算力池**：本地消息与云端聊天共享套餐额度——这既是「免费」的来源，也是 10 人团队「下午重构跑不动」的根因（同事早上聊了三小时），选型时临界。
- **受监管环境的本地/本地化部署**：bestaiq 记录 Dell 合作的 on-prem 路径，是主流 agentic coding 工具里少见的合规通道。

### 可借鉴的解决方案模式
1. **把「审批策略」与「沙箱模式」做成两个正交维度**：`sandbox_mode`（能不能碰文件系统/网络）× `approval_policy`（要不要问人）自由组合，`execpolicy-rules` 的 `Decision` 四态给出精细粒度。任何自建 Agent 执行层都该这样拆，而不是揉成一个 `dangerously_skip_permissions` 布尔。
2. **子 Agent 的「授权版本」设计**：`GuardianAuthorizationVersion{root_runtime_id, user_message_revision, retained_context_complete}` 把「用户是否真的改过主意」编码成可比较的版本号，避免把历史对话里的旧指令当作新授权——多 Agent/长对话系统的权限设计范本。
3. **上下文预算的可观测化**：`budget.rs` 定义 `REQUEST_TOKENS_BOUNDARIES`（1k→2M 共 10 档 Prometheus 风格边界）与 20k 步长的 `request_token_bucket()`，把「一次请求多大」变成可打点、可分桶的指标。做 LLM 应用的团队可直接抄这套埋点法。
4. **兜底不越权**：`authorization.rs` 里 `IncompleteVerifiedAnswers` / `IncompleteRootInstructions` 这类 host notice——「信息不完整时宁可报告不完整，也不猜一个授权」，是 fail-closed 的具体落地。

### 同类需求的可参考思路
- 要让 LLM 安全跑 shell：抄 `execpolicy-rules` 的 `Allow/Prompt/PromptUser/Forbidden` 四态机 + `linux-sandbox`（bwrap）+ `guardian-context` 的证据预算，而不是靠 system prompt 叮嘱。
- 要做多 Agent 协作：看 `agent-message-board-host/client`、`agent-roles`、`agent-graph-store` 三个 crate 如何把「消息板 + 角色 + 图存储」分层——这是 2026 年新加的主线，旧稿完全没有。

## 🧠 核心源码解读（克制代码量）

> 以下均为 2026-12 main 分支实读，非示意骨架。

### 1. 审批决策的四态机（`codex-rs/execpolicy-rules/src/decision.rs`）
```rust
#[serde(rename_all = "camelCase")]
pub enum Decision {
    Allow,        // 直接放行
    Prompt,       // 走配置的 reviewer；approval_policy="never" 时拒绝
    #[serde(rename = "prompt-user")]
    PromptUser,   // 必须由真人重新决策，与 reviewer 配置无关
    Forbidden,    // 无条件阻断
}
```
关键点：`Prompt` 与 `PromptUser` 被刻意分成两个变体——前者可由自动 reviewer 批准，后者必须落到真人。这是「自动审批可以省事，但不能覆盖需要人工 carpentry 的操作」的类型级保证。`parse()` 目前只认 `allow/prompt/forbidden` 三个字符串，`prompt-user` 走 serde 重命名，说明该态由结构化规则注入而非手输。

### 2. Guardian 上下文预算与逐行角色标注（`codex-rs/guardian-context/src/`）
`enforcement.rs` 定义驱逐优先级枚举 `BudgetPriority{ToolDescription, Commentary, Tool, SelectedExecResult, AudioTranscript, Image}`——工具描述与评论先走，必选证据永不截断，每次缩减都预留一条 omission notice 并保持源顺序。`authorization.rs` 的 `GuardianRootMessage::render()` 给每一行标上原始角色：
```rust
/// Labels every nonempty line with its original role so content
/// cannot impersonate another role.
pub fn render(self) -> String {
    let (role, text) = match self {
        Self::User(text) => ("user", text),
        Self::Assistant(text) => ("assistant", text),
        Self::UnorderedAssistant(text) => { /* 附加「无法比较位置」的 host notice */ }
        ...
```
这是针对**提示注入**的结构性防御：根对话内容以「证据行」而非「指令」身份进入 worker 的 reviewer 上下文，且无法冒充角色。`retained_context_complete: bool` 为假时直接拒绝授权判断，是 fail-closed 而非 fail-open。

### 3. 请求 token 分桶埋点（`guardian-context/src/budget.rs`）
```rust
pub const REQUEST_TOKENS_BOUNDARIES: &[f64] = &[
    1_000.0, 4_000.0, 16_000.0, ... 2_000_000.0,
];
pub fn request_token_bucket(tokens: usize) -> &'static str {
    const BOUNDARIES: [usize; 13] = [20_000, 40_000, ..., 256_000];
    LABELS[BOUNDARIES.partition_point(|bound| tokens > *bound)]
}
```
图片 token 单独预留、base64 不算作文本 token——这个细节直接决定「一张截图会不会把上下文预算算爆」。

## 📐 架构决策与设计哲学

- **架构重心从「执行」转向「上下文治理 + 多智能体」**：133 crate 中新增的 `agent-graph-store`、`agent-identity`、`agent-message-board-*`、`agent-roles`、`context-fragments`、`guardian-context`、`collaboration-mode-templates`、`connectors`、`plugin-host`、`exec-server*` 等，说明 Codex 已从单体 CLI 进化为「有状态、多角色、可插拔」的 agent runtime。
- **桌面/IDE 是一等公民**：README 首屏把 CLI、IDE、桌面 App、Codex Web 四个入口并列；`app-server*`（6 个 crate）承担桌面与各端的通信层。旧稿「三形态统一」的表述低估了桌面端的复杂度。
- **版本节奏极快**：最新 release `rust-v0.175.0`（2026-12-09），几乎日更；第三方注意到 Codex 品牌模型「每 1-3 个月退役一次」，命令行使用率与文档追赶压力并存。

## 🌐 全网口碑画像

> 全部为真实来源，标注单一来源/测试条件；不与项目事实混同。

- **[bestaiq.com《Codex Review 2026》](https://bestaiq.com/codex-review)**（第三方实测）：独立 Terminal-Bench 2.1 榜首 83.4%，与 Claude Code 在误差范围内相当；最低付费档 $8/月 Go 计划；500 万周活、Cisco/Nvidia/Ramp 企业客户；同时点名「比平均水平更密集的 2026 安全事件史」与 Cymulate 报告的 Windows RCE 链（OpenAI 以 Not Reproducible 关闭，厂商有争议）。
- **[aitoolsatlas.ai Pros & Cons](https://aitoolsatlas.ai/tools/codex-cli/pros-cons)**（2026-03 更新）：综合仅 5.5/10——真实 Apache-2.0、macOS/Linux 沙箱全自、MCP 双传输是加分；「锁死 OpenAI 模型族」「Windows 无 WSL 则无 full-auto 沙箱」「文档跟不上发布节奏」是主要扣分项。
- **[CSDN DevPress《Codex CLI 完全指南》](https://devpress.csdn.net/v1/article/detail/161613409)**（中文长评）：OS 级沙箱（macOS Seatbelt / Linux Landlock+seccomp+bubblewrap）是「独此一家」；MCP 并行调用把 58 秒任务压到 31 秒；批评 Windows 必须 WSL2、模型选择窄、完整功能需订阅。
- **[Cheng's Tech & Life（2026-09-04）](https://mark22013333.github.io/2026/09/04/Codex-CLI-%E9%82%84%E6%98%AF-Claude-Code-%E9%80%99%E9%A1%8C%E5%85%88%E7%9C%8B%E4%BD%A0%E5%B7%B2%E7%B6%93%E5%9C%A8%E4%BB%98%E8%AA%B0%E7%9A%84%E9%8C%A2)**：「本地消息与云端聊天共享套餐额度」在 10 人团队会变成难沟通的资源竞争；用 API key 登录看似省钱实则「买到半个产品」（失去 Cloud 整块）；核心建议「无人值守用 Codex、有人陪着用你已在付费的那个」。
- **一手 Issue（高信号）**：#41220（119 评论）「异常用量/配额扣减跨报告 tracker」、#58530（111 评论）「2026-12 usage limits 争议」、#51601（127 评论）「Windows 应用沙箱 setup sharing violation」、#20214（114 评论）「Windows 11 Pro 频繁冻结卡顿」、#59630「自动审批额度失败被当成 prior rejection 且无法申诉」——2026 年 12 月最集中的痛点从「能力」转向 **Windows 稳定性 + 配额/审批可用性**。
- **注意**：旧稿引用的「Express 重构 $15 vs $155」「Terminal-Bench 2.0 82.7%」等数字已过时（现为 2.1 83.4%），且旧稿口碑来源（TechLogHub/Agensi 等）无一条可点击链接——本版全部替换为可核验来源。

## ⚔️ 竞品对比

| 维度 | openai/codex | anthropics/claude-code | google/gemini-cli | opencode |
|------|-------------|------------------------|-------------------|----------|
| 开源 | ✅ Apache-2.0 | ❌ 无 SPDX（闭源分发） | ✅ | ✅ |
| 沙箱 | OS 级（Seatbelt/Landlock/bwrap） | 审批提示 + allow/deny，fail-open 争议 | 可选容器 | 无 OS 沙箱 |
| 审批模型 | 四态 Decision + PromptUser 人工闸 | approval-gated loop + subagents | 对话式 ReAct | 依赖配置 |
| 模型 | 锁 OpenAI/兼容端点 | 锁 Anthropic | 锁 Google | 任意（OpenRouter/DeepSeek/本地） |
| 新战场 | Computer Use + 多智能体消息板 | 桌面/插件生态 | 1M 上下文 | 全模型自由 |
| Windows | 需 WSL2；CUA 崩溃 Issue 高发 | 原生支持但 fail-open | 支持 | 原生支持 |
| 计费 | ChatGPT 订阅共享 / $8 起 / API | $20 起 / API | 免费层慷慨 | 免费 + 自带 key |

**选择建议**：要无人值守/OS 级隔离/Computer Use → Codex；要多文件重构质量与成熟 subagent → Claude Code；要超大 mono-repo 整库上下文 → Gemini CLI；要任意模型（含国产/本地）→ opencode。

## 🎯 核心研判

### 优势（不可替代）
- 唯一把「OS 沙箱 + 四态审批 + 上下文预算可观测 + 多智能体消息板」做成同一开源系统的主流 agentic coding 平台。
- 4 种形态（CLI/IDE/桌面/云端）共享内核，综合实力与部署灵活性（含 on-prem）第一梯队。

### 风险
- **模型锁定**：能力高度绑 OpenAI 模型族，模型 1-3 月一退役带来持续迁移成本。
- **Windows 与配额是 2026-12 最大失分点**：CUA 崩溃、沙箱 sharing violation、审批额度失败无申诉、用量扣减争议——多项 Issue 评论破百。
- **安全事件密度偏高**：Cymulate Windows RCE 报告虽被 OpenAI 以不可复现关闭，但厂商双方说法不一，需自行评估。

### 适用 / 不适用
- ✅ OpenAI 技术栈、无人值守长任务、需要 OS 级隔离跑不可信操作、受监管 on-prem。
- ❌ 纯 Windows 无 WSL、需要任意/国产模型、对配额稳定性极敏感的小团队 → 谨慎。

### 趋势
上升期但进入「平台化阵痛」：从编码工具扩为通用 computer-use 平台，能力边界持续外扩；短期瓶颈不在能力而在工程稳定性与计费信任。

## 📂 关键文件路径速查
- `codex-rs/execpolicy-rules/src/decision.rs` — 四态审批决策机
- `codex-rs/guardian-context/src/{enforcement,budget,authorization}.rs` — 上下文预算/角色标注/授权版本
- `codex-rs/agent-message-board-host/src/lib.rs`、`agent-roles/`、`agent-graph-store/` — 多智能体协作主线（2026 新增）
- `codex-rs/core/src/agent_communication.rs`、`core/src/agents/` — Agent 通信与子代理
- `codex-rs/collaboration-mode-templates/`、`connectors/`、`plugin-host/` — 协作模式/连接器/插件宿主
- `codex-rs/app-server*/`（6 crate）— 桌面/多端通信层
- `codex-rs/linux-sandbox/`、`bwrap/` — OS 级沙箱
- `codex-rs/codex-api/src/endpoint/`、`backend-client/`、`cloud-client/` — 模型与云端后端
- `codex-rs/code-mode*/`、`exec-server*/`、`hooks/` — 代码模式/执行服务/钩子
- 根目录 `.github/ISSUE_TEMPLATE/`（6 类：App/Extension/CLI/Bug/Feature/Docs）— 项目已按产品面分流 issue
