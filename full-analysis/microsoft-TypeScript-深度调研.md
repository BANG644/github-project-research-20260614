# 🔬 microsoft/TypeScript - 全方位深度调研

> 调研日期：2026-12-10 | Stars：⭐ 112,047 | Forks：14,528 | Open Issues：5,323 | 语言：Go（原生编译器 `tsc/`）+ TypeScript（工具链/协议层） | 协议：Apache-2.0 | 分支：main
> 版本轨迹：v6.0.3（2026-04）→ **v7.0.2（2026-08-20 GA）** → v7.1-beta（2026-10-20）→ **v7.1-rc（2026-12-04）**
>
> ⚠️ 本次为全文重写：旧稿（2026-08-23）的最大硬伤是把「Compiler API 在 7.0 缺失、要等数月后的 7.1」当作当前状态。4 个月后 7.1 已进 RC，**Compiler API 已以拆分入口（typescript/sync、async、fs、ast）+ content mappers 的形式恢复**，Vue/Svelte/Astro 生态正在迁移。旧稿口碑 0 外链，本版补齐可核验来源与一手 Issue。

## 📌 一句话定位

JavaScript 的静态类型超集语言与其编译器；2026 年最重要的变化是 **7.0 把编译器与语言服务从 TypeScript/JS 逐文件移植到 Go（内部代号 Corsa，`tsgo`），在类型语义完全不变的前提下获得 8-12× 提速**，而 7.1 正在补回被 7.0 牺牲的编程式 API（Compiler API）并用 content mappers 让 Vue/Svelte 等非标准文件成为一等公民——这是一次「换引擎不换语义」的教科书级迁移。

## ⭐ 项目亮点（差异化）

1. **10× 提速且语义零变化**：官方基准 VS Code（150 万行）类型检查 125.7s→10.6s（11.9×），内存降约 18%；big file 打开从 17.5s→<1.3s——不是新类型系统，是同规则换 Go 引擎（[Daine Mawer 迁移指南](https://www.dainemawer.com/typescript-7-native-compiler-migration)复述官方数字，非营销夸张）。
2. **Go 而非 Rust 是 workload 驱动的选择**：类型检查天然可并行，Go 的 goroutine 共享单地址空间读符号表，避免 Rust 所有权模型下 `Arc<>` 包裹的复杂度——「工程化选语言」而非语言信仰。
3. **7.1 用「拆分入口」而非「复活旧巨石模块」恢复 API**：`typescript/sync`、`typescript/async`、`typescript/fs`、`typescript/ast`（[InfoQ 2026-11](http://infoq.global/news/2026/11/typescript-7-1-beta)），且 surface 承诺整个 7.x 向后兼容；配套的 `snapshot.update` 让编辑器增量编辑不重建世界。
4. **content mappers 是框架生态的解法**：以独立进程提供 `.vue`/`.svelte` 的虚拟视图并映射回原文件定位；Vue Language Tools v4 alpha 已基于它、弃用独立 `vue-tsc`（改 `@vue/content-mapper` 跑在 tsc 内）。
5. **watch 模式换内核**：移植 Parcel 的文件监听器（Go 版）替代 polling；语言服务失败命令降 80%+、崩溃降 60%+（[Diego Betto 深度解析](https://diegobetto.com/en/typescript-7-deep-dive)）。

## 🏗️ 项目架构全景

### 目录结构 + 设计哲学
```
microsoft/TypeScript/
├── tsc/                      # Go 原生编译器（Corsa / tsgo）
│   ├── cmd/                  # 主入口、LSP、API 层
│   ├── internal/             # AST、类型检查、API（encoder/proto/session）
│   ├── testdata/             # 测试基线
│   ├── CHANGES.md            # Strada(JS) ↔ Corsa(Go) 刻意差异清单
│   └── go.mod / go.sum
├── packages/                 # TS/JS 工具链（协议、旧 API 兼容包等）
├── .github/skills/           # 仓库自带 Agent skills（api-client、compiler-and-fourslash-tests 等）
└── .github/agents/           # replay-minimizer 等 agent 定义
```
设计哲学：**「移植而非重写」(port, not reimplementation)**——逐文件把 Strada(JS) 的结构搬到 Corsa(Go)，刻意不改类型系统；`tsc/CHANGES.md` 把「我们故意改了什么」显式记录，是 port 项目的诚实变更日志范本。

### 技术栈 & 版本双轨
- `tsc/`：纯 Go，`internal/api` 用 msgpack + proto 做进程间/编辑器通信，生成式编解码器（`encoder_generated.go`）。
- 7.0 起的双轨过渡：`@typescript/typescript6`（命令 `tsc6`）保留稳定 API，7.x 原生二进制做快速检查；社区用 npm alias 并存：`"typescript": "npm:@typescript/typescript6@^6.0.2"` + `"@typescript/native": "npm:typescript@^7.0.2"`。
- 7.1 RC（v7.1.1-rc on npm）已提供拆分 API 入口，承诺 7.x 稳定。

## 💡 应用场景与启发（重点章节）

### 典型使用场景
- **CI 类型检查从分钟级降到秒级**：`tsgo --noEmit --checkers 4`（checkers 参数可调并行度），大仓每日数百次检查省下的 runner 费用可观。
- **编辑器流畅度质变**：大型项目 IntelliSense / 跳转「即时」，7.1 内容映射器让 Vue/Svelte 组件也享受同样速度。
- **渐进式迁移**：7.0 阶段「tsgo 跑检查 + tsc6 跑 emit/工具链」，7.1 后逐步收敛到单一 7.x。

### 可借鉴的解决方案模式
1. **「同语义换引擎」是最低风险的重写路径**：不借重写顺手改上层语义，把 scope 锁死在性能——任何「下层重写但上层不能动」的项目（编译器/解析器/规则引擎）都该学。
2. **拆分 API 入口而非兼容旧巨石**：7.1 不做 `require('typescript')` 的 drop-in 兼容，而是给 `sync/async/fs/ast` 四个意图明确的入口 + 明确的状态追踪器（API status tracker）——「让破坏可见且可逐项补齐」比「假兼容真坑人」更负责。
3. **内容映射器（content mapper）作为一等扩展点**：把 `.vue/.svelte` 的「虚拟文件视图」做成独立进程插件，默认不加载（opt-in，像构建插件一样对待），错误位置映射回原文件——非标准文件类型接入强类型检查的通用范式。
4. **CHANGES.md 式差异清单**：把「新旧实现刻意不同点」写成单独文档，比埋在 commit message 里强得多。

### 同类需求的可参考思路
- 你的老牌 JS/TS 工具遇到性能墙：优先「Go 移植热点 + 保留 JS 外壳」，而不是整体重写或换语言信仰。
- 你要给编辑器/多前端共享一个分析核心：看 `tsc/internal/api` 的 msgpack + 生成式编解码器如何把协议规范化。
- 你的框架需要类型检查但语法非标准：抄 content mapper 的「虚拟视图 + 映射回原始位置 + 独立进程 opt-in」三件套。

## 🧠 核心源码解读（克制代码量）

### 1. 原生编译器入口（`tsc/cmd/`）
`cmd/` 下一个二进制同时服务 CLI、语言服务与程序化 API；`internal/api/` 的 `encoder`/`decoder`/`proto`/`session`/`server` 构成多前端共享核心的通信基建，`encoder_generated.go` 由代码生成、`stringtable.go` 做字符串去重压缩协议体积。

### 2. 新旧差异清单（`tsc/CHANGES.md`）
明确列出 Corsa(Go) 相比 Strada(JS) 砍掉的东西（Closure header、部分 JS-only 特性）及原因——port 项目的诚实变更日志范本。

### 3. 7.1 的 API 分层（源码结构层面）
仓库新增 `.github/skills/api-client/SKILL.md`、`compiler-and-fourslash-tests/SKILL.md` 与 `.github/agents/replay-minimizer.md`，把「如何测 API 客户端/编译器回归」编码成 agent 可执行的技能；7.1 的 `typescript/sync`、`typescript/async`、`typescript/fs`、`typescript/ast` 拆分入口配合 `snapshot.update` 的增量模型，替代旧的单体 `require('typescript')`。

> 注：源码骨架以上级目录与入口文件的真实结构为准，不贴大段实现代码。

## 📐 架构决策与设计哲学

- **API 是 7.0 的刻意牺牲品、7.1 的首要修复目标**：7.0 为了赶语义一致把编程式 API 留空，导致 eslint/ts-jest/ts-morph 生态三个月 stranded（困在旧版）；7.1 不恢复旧模块而是重设计入口——短期阵痛换长期清晰的边界。
- **多前端共享一个核心**：msgpack + proto + 生成式编解码器把「编辑器 / CI / CLI」统一到同一编译器核心，避免三套实现漂移。
- **版本迁移窗口被明确设计**：6.0（2026-03）作为桥、7.0 GA（07-08）、7.1 beta（10-20）→ RC（12-04），长尾框架工具最后一个迁。

## 🌐 全网口碑画像

- **[InfoQ《TypeScript 7.1 Beta》](http://infoq.global/news/2026/11/typescript-7-1-beta)**：恢复 Compiler API（拆分入口）+ content mappers；Directus 实测 581 Vue 组件/882 TS 文件类型检查从 14.19s→3.10s（4.6× vs vue-tsc 3，单一实测已标注）；MUI 文档站 22.2s→11.9s、内存约减半；VS Code 这类超仓只有 1.2×；独立 NestJS 测试 35.3 万行 2.76s（7.1 beta）vs 4.95s（7.0）vs 12.42s（旧），并指出 7.0 有内存回退而 7.1 逆转。Akira Higuchi 报告保存 mapper 监视配置后类型可能 stale 直到重启语言服务（Issue 仍 open）。
- **[Daine Mawer《Migrating to TypeScript 7》](https://www.dainemawer.com/typescript-7-native-compiler-migration)**：「8-12× 是真的，但真正决定迁移顺不顺的是编程式 API」；给出双轨 package.json alias 方案与「grep 全库 `import * as ts from 'typescript'` 再决定是不是版本升级」的审计建议。
- **[Diego Betto《TypeScript 7.0/7.1 deep dive》](https://diegobetto.com/en/typescript-7-deep-dive)**：完整里程碑表（2025-03 Corsa 公布 → 2026-07-08 7.0 stable → 2026-10 7.1 beta → 11-24 7.1 stable 计划）；`tsc file.ts` 在有 tsconfig 的目录下现在会失败，需 `--ignoreConfig`；watch 模式换 Parcel 监听器；语言服务失败命令降 80%+。
- **[Dev Encyclopedia《Why Your TS7 Upgrade Broke ESLint/ts-jest/ts-morph》](http://devencyclopedia.com/blog/typescript-7-broke-eslint-ts-jest-ts-morph)**：typescript-eslint peer range 只到 <6.1.0，npm 直接 ERESOLVE；强装后 typescript-estree 抛 `Cannot read properties of undefined (reading 'Cjs')`；ts-jest 调内部方法失败；ts-morph 可能静默返回错误结果。
- **[Gyaansetu《Expect 10x Faster Checks but Watch CI Fail》](https://gyaansetu.com/webdev/upgrade-to-typescript-7-expect-up-to-10x-faster-checks-but-watch-your-ci-fail)**：列出 monorepo 场景 tsgo 丢泛型参数导致「只在大仓出现的类型错误」，建议 7.1 前的主版本钉 6.x + `@typescript/native-preview` 跑快速检查。
- **一手 Issue（高信号）**：#64911「`snapshot.update` 同时 removePrograms+createPrograms 触发 nil dereference 崩溃」（7.1 新 API 的边界 bug）；#63960「TS7.0.2 augmentation 按显式 include 列表/目录 glob 顺序不同导致结果不同」；#63778「tsgo 报 TS2322 但 tsc 不报」；#63807「提案：把 AST 扁平化以加速 tsgo」；#63790「请求发布独立 Windows tsgo.exe（免 npm）」——社区已从「能不能用」转向「边界 bug + 构建体验」。

## ⚔️ 竞品对比

| 维度 | TypeScript 7 tsgo | TypeScript 6 Strada | Babel / SWC / esbuild | Flow / Deno check |
|------|------------------|--------------------|------------------------|-------------------|
| 类型检查 | ✅ Go 8-12× | JS 单线程 | ❌ 纯转译无类型 | 独立类型系统 |
| 编程式 API | 7.1 拆分入口恢复 | ✅ 完整稳定 | 不适用 | 各自 API |
| 输出语义 | 与 6 一致 | 基线 | 仅转译 | 不同语义 |
| 生态兼容 | 7.1 后框架逐步跟上 | ✅ 全部 | 无类型故无关 | 需迁移 |
| 定位 | 类型系统 + 检查 + emit | 同左（慢） | 纯转译最快 | 替代语言/检查器 |

**选择建议**：类型检查/语言服务 → tsgo 7.1（配 6.x bridge 到框架跟进）；纯转译要最快 → SWC/esbuild；Vue/Svelte/Astro → 等 7.1 content mapper 版工具链稳定再迁。

## 🎯 核心研判

### 优势
- 十年来最重大的 TS 发布：性能代差级提升 + 类型语义零风险，7.0 已稳、7.1 补齐生态。
- 7.1 的 API 重设计（拆分入口 + snapshot 增量 + content mappers）让「非 JS 语法文件一等公民」有了官方路径。

### 风险
- **7.0 生态空窗期真实存在**：eslint/ts-jest/ts-morph/Vue/Svelte/Astro 在 7.1 工具链落地前需双版本并存，配置复杂。
- 超大型仓库（VS Code 级）加速只有约 1.2×，8-12× 不是普适承诺（[InfoQ 实测](http://infoq.global/news/2026/11/typescript-7-1-beta)）。
- 7.1 新 API 已有边界 bug（#64911 nil dereference），早期采用要留回滚路径。

### 适用 / 不适用
- ✅ 纯 TS 项目、大型 mono-repo、CI 类型检查瓶颈、编辑器卡顿、Vue/Svelte（7.1 起）。
- ❌ 重度依赖自定义 transformer / 未迁移的框架工具链 → 留在 6.x 等 7.1 stable 生态版。

### 趋势
上升期。7.1 stable 计划 2026-11-24（实际 12-04 已 RC），之后 Vue/Svelte/Astro/Angular 工具链陆续跟进，长尾在 2027 年收敛；tsgo 已成为其他类型检查器对标的新基准。

## 📂 关键文件路径速查
- `tsc/cmd/` — 原生编译器入口（CLI/LSP/API）
- `tsc/internal/api/encoder/` — msgpack 编解码（含 generated 与 stringtable）
- `tsc/internal/ast/` — Go 版 AST
- `tsc/CHANGES.md` — Strada↔Corsa 刻意差异清单（port 项目范本）
- `tsc/go.mod`、`tsc/go.sum` — Go 模块依赖
- `.github/skills/api-client/SKILL.md`、`.github/skills/compiler-and-fourslash-tests/SKILL.md` — 仓库自带测试/API 技能
- `.github/agents/replay-minimizer.md` — 回归最小化 agent
- `packages/` — TS/JS 工具链与兼容层（`typescript6` 桥接包来源）
- 7.1 新入口：`typescript/sync`、`typescript/async`、`typescript/fs`、`typescript/ast`（npm 包导出）
