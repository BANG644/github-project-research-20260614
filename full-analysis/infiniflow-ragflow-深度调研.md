# RAGFlow 深度调研

> 调研日期：2026-12-04 ｜ Star：95,111（原报告 87,476，已过时）｜ 协议：Apache-2.0 ｜ Go 重写版（v1.0.0-rc3，2026-10-30）｜ 出品：InfiniFlow（上海，2023-08 成立）｜ Open Issues：1,370

## 一、项目定位（一句话）

开源 RAG（检索增强生成）引擎，以「深度文档理解（DeepDoc）」为护城河，把复杂 PDF/扫描件/表格变成可追溯引用的高质量上下文；**2026 年已用 Go 整体重写（v1.0），原报告描述的 Python `agent/canvas.py` + `deepdoc/` 架构在 main 分支已不存在**——这是一次带不可逆数据库迁移的重构。

## 二、项目亮点（差异化，开篇呈现）

1. **DeepDoc 文档理解是真护城河**：DLA 版面分析 + OCR + TSR 表格结构识别，在 Go 服务内进程跑 ONNX Runtime（模型位于 `internal/rag/res/deepdoc`），10 类版面（Text/Title/Figure/Table/Header/Footer/Reference/Equation…），自训 det.onnx + rec.onnx（CTC 解码）；**v1.0 明确 CPU-only，不需 GPU**。
2. **⚠️ v1.0 Go 重写 + 不可逆迁移**：最后一个 Python 版 v0.27.2（2026-09-10），v1.0.0-rc1 起整体迁 Go；官方升级链极长（v0.22.1→v0.25.6→v0.26.4→v0.27.2→v1.0.0-rc1），**Tag 类数据集不自动迁移**，升级是硬成本。
3. **8 个可插拔代码执行沙箱 provider**：self_managed / ssh / aliyun_codeinterpreter / e2b / tenki / ucloud_agent_sandbox / kosa8 / local；其中 4 家是一次性 microVM 云端沙箱，`local` 明确写在源码注释里"**no sandboxing**"——运维必须自己选对隔离级别。
4. **接地引用 + 混合检索工程化**：答案默认带原文引用可回跳；混合检索、RAPTOR、重排内置即用，不像 LangChain/LlamaIndex 需自行拼装。
5. **部署是重量级**：API Server + Task Executor + MySQL + MinIO + Redis + ES/Infinity，4 核 16GB 起步——换来的是能上生产的完整链路，付出的是机器与运维成本。

## 三、核心架构（克制代码量）

main 分支目录（源码树实证）：`internal/` 4,020 文件、`web/` 2,218 文件，**Python `agent/`/`rag/`/`deepdoc/` 目录 0 文件**。核心包：

- `internal/deepdoc`：版面分析/OCR/表格识别（Go + ONNX Runtime，CPU-only）。
- `internal/rag`：chunk / embedding / retrieval / rerank。
- `internal/agent`：**Go 版 Agent 与沙箱**（`sandbox/` 下有 provider.go / catalog.go / kosa8.go / manager.go / e2b.go / aliyun.go / self_managed.go 等）。
- `internal/ingestion` / `internal/parser` / `internal/retrievalaccount`：数据入库与检索后端。
- `internal/agentic_rag` / `internal/harness` / `internal/mcp`：Agentic RAG、执行框架、MCP 接入。
- `web`：React 前端。

切换检索后端仍通过 `docker/service_conf.yaml.template` 的 `DOC_ENGINE`（ES ↔ 自研 Infinity），但旧版的 `agent/canvas.py` DSL 图执行引擎已被 Go 版 harness 取代——引用旧教程会扑空。

## 四、应用场景与启发（重点）

- **甜蜜点**：存量复杂文档密集行业知识库（金融研报/财报/合同、法律判决/合同、制造手册、医疗病历扫描件）——文档越"难读"，DeepDoc 相对优势越大；强合规、答案需可溯源场景（审计/风控/法务/政务）。
- **启发 1：RAG 质量瓶颈在文档解析而非检索**。把解析/分块做成可视、可干预的一等公民，是工程胜负手——"garbage in garbage out"在 RAG 上是字面意义。
- **启发 2：代码执行沙箱要"可插拔 + 明确标注隔离等级"**。RAGFlow 用统一 `SandboxClient` 抽象 8 种 provider，但在元数据里直接标 `local` 为 "host / minimal"、云端标 "microvm / isolated"——把安全等级显式化，而非让用户误以为所有 provider 都隔离。
- **启发 3：上下文引擎是独立价值层**。不绑定单一应用，可被任意上层消费，这是把 RAGFlow 与向量库 Infinity 拆成两层产品的原因。
- **反面启发：重写 + 快速迭代的代价**。版本节奏 1-2 月一个特性版，跨版本数据迁移（ES 索引结构变更）需纳入运维评估；官方 92% 准确率与社区实测有差距，选型必须自有文档 PoC。

## 五、源码深度解读（2 个核心模块）

**1. `internal/agent/sandbox/catalog.go` —— 8 provider 注册表 + fail-closed 配置校验**
```go
var providerOrder = []string{
    "self_managed", "ssh", "aliyun_codeinterpreter", "e2b",
    "tenki", "ucloud_agent_sandbox", "kosa8", "local",
}
// providerMetadata 里 local 标注 tags: ["local","host","minimal"]
// self_managed 标注 ["self-hosted","low-latency","secure"]
// ValidateConfig: timeout 必须 1..600 秒；max_artifacts >= 0；
//                 数值字段超 max 直接 ValidationError
```
配置校验不是"填了就用"：`timeout` 越界、artifact 数量/字节数非法都会在配置期拒绝，而非运行到一半才炸——这是 agent 系统"可预期性"的关键。

**2. `internal/agent/sandbox/kosa8.go` —— 一次性 microVM 的超时兜底设计**
```go
const (
    kosa8DefaultBaseURL     = "https://api.kosa8.com"
    kosa8DefaultTimeout     = 30       // 秒
    kosa8DefaultMaxLifetime = 3600     // 沙箱最长存活 1 小时
    kosa8StartTimeout       = 5 * time.Minute
)
// 主机拒绝 streamed exec 的 timeout_s 参数时，退化为 sh -c 'timeout "$t" "$@"'
// 若沙箱里连 timeout 命令都没有 → exit 127 + stderr 打 "ragflow-kosa8: no timeout command"
var kosa8Timed = []string{"sh", "-c", `t=$1; shift; if ! command -v timeout ...; fi`, "ragflow"}
```
独家细节：①非本地部署强制 https（`u.Scheme != "https" && !local` 直接报错）；②"没有 timeout 命令就不执行"而非"无超时裸跑"——把"无法保证超时"当成错误（exit 127），是 fail-closed 的教科书做法；③长超时用 NDJSON 流式 exec，短超时用缓冲，区分实现。对照 `provider.go` 注释：`ProviderE2B` 的 Go SDK 注释里还留着一段自相矛盾的 ErrE2BProviderNotImplemented 说明（先说未实现后说已实现），是快速迭代留下的文档债。

## 六、全网口碑（5 源，含真实外链）

- **稀土掘金五大 RAG 横评**（[原文](https://juejin.cn/post/7702407629847347227)）：核实到 v1.0.0-rc3（2026-10-30）与极长不可逆升级链；DeepDoc 在 Go 服务进程内跑 ONNX、CPU-only、10 类版面、YOLOv10 变体、v0.18+ 可选 VLM pipeline；"代价是整个团队重写了一遍"。
- **CSDN 深度解析**（[原文](https://blog.csdn.net/wangzhiguo9261/article/details/166337359)）：护城河=DeepDoc 复杂版式 + 引用溯源 + 混合检索/RAPTOR/重排/GraphRAG 四件套内置；局限=多容器栈 4 核 16GB 起步、DeepDoc 视觉推理吃 CPU/GPU、编排能力弱于 Dify、官方 92% 与社区实测有差距。
- **今日头条实测**（[原文](https://m.toutiao.com/article/7688535926955442722)）：v0.27+ 新增知识编译路线（Compilation Operator → Wiki/图谱/树/索引/脑图/时间线）；槽点具体包括 UI 里 GraphRAG 与 RAPTOR 入口被下掉（被知识编译取代）、ARM 无官方 Docker 镜像、开源版与企业版落差（BYOC/本地部署划企业版）；建议先拿 20 页表格多的合同跑通再放量。
- **今日头条 2026 企业级选型**（[原文](https://www.toutiao.com/a/7709701961280422450)）：三款定位差异——RAGFlow 强解析（74,500⭐@2026-10）、Dify 胜编排（90,000⭐）、FastGPT 快落地（27,300⭐，2核2G 可跑、索引 210 docs/min）；部署门槛 RAGFlow 4核8G 起最重。
- **一手 Issue**：[#22181 fix(dataset): 空数据集换 embedding 模型时准备 chunk store（46 评论）](https://github.com/infiniflow/ragflow/issues/22181)、[#22187 fix(ingestion): Infinity 启动时留任务重投](https://github.com/infiniflow/ragflow/issues/22187)、[#21813 fix(cli): 检测引号包裹的 rm 操作数隐藏其展开](https://github.com/infiniflow/ragflow/issues/21813)——最后一条是 Go CLI 侧的命令注入防护，印证重写后安全边界在重新加固。

## 七、竞品对比 + 核心研判

| 维度 | RAGFlow v1.0(Go) | Dify | FastGPT | LangChain/LlamaIndex |
|---|---|---|---|---|
| 定位 | 文档理解+RAG 引擎 | 通用 Agent/工作流平台 | 轻量知识库问答 | 开发框架/库 |
| 文档解析 | DeepDoc 自研，工业级 | 通用级别 | 基础+商业增强 | 依赖上游 |
| 编排能力 | 偏弱（Agentic Chat 基础） | 最成熟 | 基础 | 无（自己写） |
| 部署门槛 | 4核16G 起，最重 | 2核4G 中 | 2核2G 最轻 | 轻（pip 装库） |
| 升级成本 | 高（不可逆迁移） | 中 | 中 | 低 |
| 许可证 | Apache-2.0 | Dify Open Source License | Apache-2.0 | MIT |

**核心研判**：①护城河清晰且不可替代（DeepDoc 复杂文档解析 + 接地引用），"重文档重精度"场景无出其右；②**v1.0 Go 重写是双刃剑**——性能/一致性提升的同时，旧教程与 Python 插件生态失效、升级链不可逆，存量用户升级需专项评估；③与 Dify 是互补而非替代（RAGFlow 做知识层、Dify 做编排层）；④选型必须先做自有文档 PoC，别信官方 92% 数字；⑤若只需轻量检索，LlamaIndex/FastGPT 更合适。

## 八、关键文件路径速查

| 路径 | 作用 |
|---|---|
| `internal/deepdoc/` | DeepDoc 版面/OCR/表格识别（Go + ONNX，CPU-only） |
| `internal/rag/` | chunk / embedding / retrieval / rerank |
| `internal/agent/sandbox/provider.go` | 8 种 provider 类型定义与契约 |
| `internal/agent/sandbox/catalog.go` | provider 注册表 + 配置校验（timeout 1..600s） |
| `internal/agent/sandbox/kosa8.go` | microVM 沙箱（30s/3600s 默认值 + timeout fail-closed） |
| `internal/agent/sandbox/local.go` | 主机直接执行（源码明示 no sandboxing） |
| `internal/agentic_rag/` / `internal/harness/` | Agentic RAG 与 Go 执行框架 |
| `docker/service_conf.yaml.template` | `DOC_ENGINE` 切换 ES ↔ Infinity |
