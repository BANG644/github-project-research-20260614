# 🔍 github/spec-kit — 全方位深度调研

> 调研日期：2026-12-10 | Stars：⭐ 154,762 | Forks：13,892 | Open Issues：267 | License：MIT | 语言：Python（`uv tool install specify-cli`）
> 官方 GitHub 仓库 · 最新版本 **v1.4.9（2026-12-08）**
>
> ⚠️ 本次为全文重写：旧稿（2026-07-14，120,478⭐，v0.12.13）把spec-kit描述为「CLI + 模板三层可定制 + bundle 打包」的轻量工具。5 个月后主线已演进为 **artifacts / bundles / authentication / workflows 四大子系统 + 完整安全加固层**，旧稿「口碑数据不可用、源码伪代码骨架」全部替换。

## 一、项目定位（一句话）

GitHub 官方出品的 **Spec-Driven Development（规范驱动开发）工具包**——用 `constitution → spec → plan → tasks → implement` 的可执行规范链把「先写清楚再写码」变成喂给 AI 编码 Agent 的结构化工作流；如今已不只是「模板生成器」，而是带工作流引擎、命令目录、认证栈与安全文件层的 SDD 平台。

## 二、项目亮点（差异化）

1. **从「脚手架」长成「平台」**：代码库现有 `src/specify_cli/` 下 artifacts（catalog/resolution/command_lookup）、bundles（catalog/adapters/versions）、authentication（GitHub/Azure DevOps/Bitbucket）、workflows（engine/composition/expressions/command_run/resume）四大体系，早已超出旧稿「一个 specify CLI + Markdown 模板」的范畴。
2. **官方背书 + 30+ Agent 适配**：原生支持 Claude Code / Copilot / Codex / Cursor / Gemini CLI 等，既生成 slash command（`/speckit.*`），也支持 skills 模式（`$speckit-*`），并有 `agent_request.yml` issue 模板驱动新集成。
3. **把「供应链安全」写进 CLI 骨子里**：`_download_security.py` 实现 50MB 下载上限、512 zip 条目上限、路径遍历/Windows 保留名（CON/PRN/COM¹…）校验、Zip64/central-directory 4MB 上限、符号链接拒绝——这是旧稿完全没看到的硬核工程细节。
4. **Bundle 角色化打包 + 栈式优先级**：`bundle.yml` 钉版本，一条命令给「PM/安全研究员/开发者」完整配置；install 幂等、可离线、回滚不破坏他人组件（#5470/#5614 一手 Issue 印证其边界处理）。
5. **Workflow 引擎成型**：`workflows/` 下有 engine、composition、expressions、command_run/resume/status，支持工作流步骤的 `additional_context`（#5616）与隔离子进程调用（#5487）。

## 三、核心架构

整体是 **`specify` CLI（Python，经 uv 安装）+ Agent 侧命令/skill 文件 + 运行时 `.specify/` 项目目录** 三部分。CLI 负责 bootstrap、生命周期管理与产物解析，真正的「思考」在 Agent 里按模板引导产出结构化 artifact。

源码骨架（`src/specify_cli/`，v1.4.9）：
```
src/specify_cli/
├── artifacts/      # catalog / resolution / command_lookup / mcp / operation_list
├── bundles/        # catalog / adapters / versions / command_add|build|remove
├── authentication/ # github / github_http / azure_devops / bitbucket / config
├── workflows/      # engine / composition / expressions / command_run|resume|status
├── _download_security.py   # 下载解压安全边界
├── _file_policy.py         # 项目文件策略 + FileHelper handoff
├── _invocation_style.py    # slash vs skill 调用风格
└── agents.py / bundler.py / _agent_config.py
```

模板解析优先级栈（运行时自上而下，第一个匹配生效）：
```
1. Project-Local Overrides   .specify/templates/overrides/
2. Presets                   .specify/presets/templates/
3. Extensions                .specify/extensions/templates/
4. Spec Kit Core             .specify/templates/
```
`specify init` 后生成 `.specify/{memory/constitution.md, scripts/, templates/}` + `specs/001-xxx/{spec,plan,tasks,research,data-model}.md` + `contracts/`，以及各 Agent 的 `CLAUDE.md`/`.claude/commands/` 等。

## 四、应用场景与启发（重点章节）

- **给自建 Agent harness 的借鉴**：spec-kit 证明「约束 Agent 先写规范再写码」能降返工。可直接复用其 `constitution → specify → plan → tasks → implement → converge` 七段骨架，尤其是 `converge`（对照 spec 审计代码、把剩余工作追加为新 task）这个多数自建 harness 都缺的「实现后回灌校验」收口命令。
- **模板优先级栈是通用模式**：「内置默认 + 多层用户覆盖 + 第一个匹配生效」比硬编码 if-else 开关清晰得多，且 Preset 可改格式、Extension 可加阶段、Override 做一次性微调——三级扩展机制值得任何配置系统设计参考。
- **CLI 分发即供应链**：`_download_security.py` 展示了一个「从 GitHub Releases 下载 bundle/extension/preset 并解压到用户项目」的 CLI 该有的全部防御（体积/条目/路径/编码/符号链接）。自建工具只要下载并解压第三方包，这套常量与校验就是现成清单。
- **安全边界的「显式策略文件」**：`_file_policy.py` 要求项目根有合法的 `init-options.json`（`allow_symlinks` 必须是 JSON boolean，非法数值常量直接拒绝），所有文件操作经不可变 `FileHelper` 持有者——把「允许什么」从代码里抽成可审计配置。

## 五、源码解读（关键模块）

**1. 下载/解压安全边界（`src/specify_cli/_download_security.py`）**
```python
MAX_DOWNLOAD_BYTES = 50 * 1024 * 1024
MAX_ZIP_ENTRIES = 512
MAX_ZIP_MEMBER_BYTES = 10 * 1024 * 1024
MAX_ZIP_CENTRAL_DIRECTORY_BYTES = 4 * 1024 * 1024  # ZipFile 整块读入内存
MAX_JSON_METADATA_BYTES = 1 * 1024 * 1024          # OAuth token/release 元数据
MAX_JSON_CATALOG_BYTES = 8 * 1024 * 1024           # 最大 catalog ~130KiB，60× headroom
_WINDOWS_INVALID_FILENAME_CHARS = frozenset('<>:"|?*')
_WINDOWS_RESERVED_FILENAME = re.compile(r"^(?:con|prn|aux|nul|com[1-9]|lpt[1-9])$", re.I)
```
注意注释里的取舍：JSON 单独设更紧的上限，是为了让「too large」错误在真实大小附近就触发（而不是等到几十 MB 才报），缩小内存 DoS 面；Zip64 与 central-directory 都单独处理。这是把「解压炸弹 / 路径穿越 / 保留文件名」三类攻击面都显式封死的范本。

**2. 项目文件策略与符号链接治理（`_file_policy.py`）**
```python
def read_project_options(project_root: Path) -> dict[str, Any]:
    files = FileHelper(project_root)          # 不跟随配置链接建立项目根
    text = files.read_text(INIT_OPTIONS_FILE) # 缺文件才默认 {}
    options = json.loads(text, parse_constant=_reject_json_constant)  # 拒绝 NaN/Infinity
    return _validate_options(options)         # allow_symlinks 必须是 bool
```
`parse_constant=_reject_json_constant` 这一手挡住 `NaN`/`Infinity` 这类非标准 JSON 数值——细节见真章。一手 Issue #5480「加固持久化 workflow run 产物防符号链接」、#5677「回滚快照在所有 Python 版本都保持 owner-only」印证这条主线仍在加固。

**3. Workflow 引擎与命令解析**
`workflows/engine.py` + `composition.py` + `expressions/` 构成执行核心，`command_run.py` / `command_resume.py` / `_command_run_ownership.py` / `_command_resume_state.py` 提供「可运行、可恢复、有所有权」的命令生命周期；catalog 侧 `command_add|remove|enable|disable|update|search|list` 形成完整 CRUD。对比旧稿「CLI 只做 bootstrap」——现在 CLI 本身就是有状态执行器。

## 六、全网口碑

- [TrueSight《Spec Kit 深度拆解：救赎还是枷锁？》](https://tsight.io/articles/16375667)：认可「规格文件即文档、团队协作同步、复杂逻辑重构防缺失」；冷冰冰的事实是「很多开发者抱怨写规格比写代码还累」「塞进现有 CI/CD 集成摩擦大」「AI 会幻觉出规格未定义的逻辑必须审查」。
- [CSDN AI 编程《别再被 Spec-Kit 绑架了》](https://aicoding.csdn.net/6a23e4a910ee7a33f278a78e.html)：尖锐批评——「上下文一长，spec-kit 里那么多 MUST 到底还有多少真正在生效？」；否定约束（「不要 A」）在长上下文会失真反噬；「脚本允许生成重复前缀后一整套流程报错，模型还会硬着头皮继续跑」——重流程工具的污染风险。结论：SDD 思想对，错的是「过度工具化、过度文书化」的实现。
- [GitCode《规范驱动三件套 vs 工作流技能包》](https://blog.gitcode.com/a71f0d4a219c647f0ec643c3376cd8ba.html)：把 Spec-Kit / OpenSpec / Superpowers 合称「规范驱动三件套」，Star 合计惊人；定位差异——Spec-Kit 规范可执行生成码、OpenSpec 轻量灵活、Superpowers 技能自动触发强制质量。
- [大数跨境《为何 Superpowers 星标碾压 Spec-Kit》](https://www.10100.com/article/130025452)：把 Spec-Kit 比作「静态说明书/员工手册」（被动脚手架，依赖 AI 自觉读 Markdown），Superpowers 是「主动外骨骼」，解释了官方项目 Star 反而低于个人项目的反直觉现象。
- [腾讯云《规范驱动三件套 vs 工作流技能包》](https://cloud.tencent.com/developer/article/2649106)：企业大型项目选 Spec-Kit、快速迭代选 OpenSpec、质量优先选 Superpowers 的场景化选型表（第三方观点，非官方）。
- 一手 Issue 生态信号：#5117「codex 集成加 --no-model-invocation」（39 评论）、#4798「kiro-cli headless 与连字符 prompt 安装修复」（38 评论）、#4709「presets 脚本组合链在生命周期物化」、#5113「presets 优先级变更后命令文件对账」——集成与 preset/workflow 是当前贡献热点；修复类 Issue 频繁涉及 rollback/symlink/owner-only，印证安全 hardening 是活跃主线。

## 七、竞品对比 + 核心研判

| 维度 | spec-kit（GitHub） | obra/superpowers | OpenSpec | 手写 PRD / vibe coding |
|------|-------------------|------------------|----------|------------------------|
| 出身 | 官方、工程化平台 | 社区方法论 | 社区轻量规范 | — |
| 核心形态 | CLI + 产物目录 + workflow 引擎 + 认证栈 | 子 Agent 心智 + git-worktree | 轻量规范文件 | 文档/即兴 |
| 跨 Agent | 30+ 原生 | 需适配 | 需适配 | 无 |
| 合规/门禁 | Preset 强制 + Bundle 钉版本 + 安全文件层 | 弱 | 弱 | 无 |
| 学习曲线 | 高（概念与安全机制多） | 低 | 中低 | — |
| 争议 | 「重工具化/文书化」批评 | Star 更高但缺官方背书 | 功能较轻 | 无规范易返工 |

**核心研判**：
- **优势**：官方背书 + 高频迭代（12 月一周内三个 release）+ 跨 Agent + 可覆盖模板，现已是「企业/团队落地 SDD 最完整的开源选项」；新加的认证栈（GitHub/Azure DevOps/Bitbucket）与安全文件层让它具备进入企业私有仓库的资格。
- **风险**：SDD 对 trivial 任务 overhead 明显；「重型工具化」批评Real——长上下文里 MUST 失效、脚本坏掉污染后续阶段；Extension/Preset 社区质量参差（README 自己提示自行 review 源码）。
- **趋势**：规范驱动开发已成 2026 主流范式之一，GitHub 亲自下场意味着它会成为事实标准的参照物；但社区用 Superpowers 的 Star 反超说明「轻量方法论注入」同样是强需求——未来更可能是「spec-kit 做企业重流程、superpowers 做个人轻流程」的分层格局。

## 八、关键文件路径速查
- `src/specify_cli/_download_security.py` — 下载/解压/JSON 安全边界（50MB/512 条目/路径校验）
- `src/specify_cli/_file_policy.py`、`file_helper/` — 项目文件策略 + 符号链接治理
- `src/specify_cli/workflows/{engine,composition,command_run,command_resume}.py` — 工作流引擎与命令生命周期
- `src/specify_cli/artifacts/{catalog,resolution,command_lookup}.py` — 产物目录与解析
- `src/specify_cli/bundles/` — Bundle 打包/目录/适配器/版本
- `src/specify_cli/authentication/` — GitHub / Azure DevOps / Bitbucket 认证栈
- `spec-driven.md` — SDD 方法论 7 阶段详解
- `templates/commands/` — `/speckit.*` slash command 模板
- `.github/ISSUE_TEMPLATE/` — bundle/extension/preset/workflow_step 提交模板（社区治理结构）
