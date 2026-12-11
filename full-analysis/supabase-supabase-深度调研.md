# 🔬 supabase/supabase — 全方位深度调研

> 调研日期：2026-12-12 ｜ 星标：115,976 ⭐（旧稿 108,651，已过时）｜ Fork：15,182 ｜ 协议：Apache-2.0 ｜ 默认分支：master ｜ 实时状态：极活跃（pushed 2026-12-11）｜ Open Issues：1,497
>
> ⚠️ **本次为全文重写旧账（#337）**：旧稿（2026-09-01）把网关写成 Kong、源码章节只用 YAML/SQL/SDK 调用示例，口碑是自述三段式。而 2026 年 8 月 Supabase 做了一次**自托管 breaking change——默认 API 网关从 Kong 换成 Envoy**，并配套引入非对称 API key；这是旧稿完全遗漏的架构主线。本稿以真实 compose 文件、官方 changelog 与第三方深度拆解重建。

## 📌 一句话定位

**"Postgres 开发平台"——把 Firebase 的体验用企业级开源组件在 Postgres 之上拼装出来**。它不是数据库（一行数据库内核代码都没有），而是**一套围绕 Postgres 的服务体系 + 一个统一控制面**：Auth、REST、Realtime、Storage、Edge Functions、向量检索各自是独立开源项目，通过网关串起来，共享同一份 Postgres，配一个 Next.js Studio（dashboard）。护城河是"你永远拥有底层 Postgres，随时能裸奔跑路"。

## ⭐ 项目亮点（差异化，README 之外）

1. **默认网关已从 Kong 换成 Envoy（2026-08-09 生效）**：保留 `kong` 网络别名做兼容，但服务名变成 `api-gw`、容器变成 `supabase-envoy`，Envoy 把 `sb_publishable_*`/`sb_secret_*` 不透明 key 翻译成内部 JWT。官方给出的理由直白——Kong 开源线基本停更（3.10 起去掉免费模式），继续用有安全/合规风险。
2. **API key 体系升级为非对称**：compose 里同时出现 `ANON_KEY`/`SERVICE_ROLE_KEY`（旧 JWT）与 `SUPABASE_PUBLISHABLE_KEY`/`SUPABASE_SECRET_KEY`（新）+ `*_ASYMMETRIC` 开关。旧稿"anon/service_role 两把对称 JWT"的描述已不完整。
3. **`/kb` 知识库：为 LLM 爬虫设计的内容层**：新增的 Astro 应用（`apps/kb`），每个页面构建时导出纯 `.md`，带 `Accept: text/markdown` 请求直接返回 Markdown；并明确划分 `/kb`（应用决策/跨栈经验）与 `/docs`（产品真相）的边界。这是"文档即 Agent 可消费数据"的早期落地。
4. **AI 权限策略生成器写进产品**：`packages/ai-commands` 里的 `chatRlsPolicy` 用对话生成 RLS 策略（流式函数只能在 Edge runtime 跑，走 `ai-commands/edge` 子路径）——把"最容易写错的权限策略"交给 LLM 补，比任何 AI 战略口号都实在。
5. **一个反直觉事实**：108K→116K star 的仓库里**没有数据库代码**；真正的价值在"服务编排 + 控制面 + RLS 权限模型"这层胶水与治理。

## 🏗️ 核心架构全景

本仓库是**控制面 + 自托管编排仓**，核心服务大多在独立仓库（`supabase/auth`、`realtime`、`storage`、`postgres-meta`…）。当前 `docker/docker-compose.yml` 的真实服务矩阵（12 个服务）：

```
                      ┌────────────────────────────────────┐
   浏览器/客户端 →     │ api-gw  = Envoy v1.39.6 (容器 supabase-envoy)
                      │  路径分流 / 限流 / key→JWT 翻译 / 头清洗
                      │  网络别名: envoy + kong（兼容旧配置）
                      └───┬──────┬──────┬──────┬──────────┘
                          │      │      │      │
                     ┌────▼─┐ ┌──▼────┐ ┌▼──────┐ ┌──▼──────┐
                     │auth  │ │rest   │ │realtime│ │storage  │ ← 全部读写同一 Postgres
                     │GoTrue│ │Postg- │ │Elixir  │ │S3 兼容  │
                     └──────┘ │REST   │ └────────┘ └─────────┘
                              └──┬────┘
        ┌───────────┐  ┌────────▼───┐  ┌──────────┐  ┌──────────┐
        │ functions │  │ db         │  │ meta     │  │ imgproxy │
        │Deno Edge  │  │PostgreSQL  │  │pg-meta   │  │图片处理  │
        └───────────┘  │+ pgvector  │  └──────────┘  └──────────┘
                       └─────┬──────┘
        ┌───────────┐  ┌────▼──────┐  ┌───────────┐  ┌───────────┐
        │ supavisor │  │ db-config │  │deno-cache │  │ studio    │ ← Next.js 控制面
        │ 连接池    │  │           │  │           │  │ (Top 目录)│
        └───────────┘  └───────────┘  └───────────┘  └───────────┘
```

**仓库顶层 apps/**：`studio`（dashboard）、`docs`、`kb`、`learn`、`www`、`design-system`、`ui-library`。`packages/`（约 1,077 文件）含 `pg-meta`、`ai-commands`、`generator`、`ui*`。

**Envoy 配置落点**：`docker/volumes/api/envoy/envoy.yaml` + `cds.yaml` + `lds.template.yaml` + `docker-entrypoint.sh`（配置即代码，版本化，无插件运行时）。旧稿的 `kong.yml` 世界已不是默认。

## 💡 应用场景与启发（重点章节）

**典型场景**：AI 应用后端（pgvector 直接当向量库）、中小团队"别自建后端"、多租户/SaaS（RLS 做数据隔离）、需要随时可迁移出云的项目。

**四点真启发**：

1. **权限下沉到数据库，用 RLS 当"单一权限真理"**。JWT 的 `sub`（用户 ID）经 PostgREST 映射进 SQL 上下文，`auth.uid()` 直接比对行 owner，绕过应用层也无效。代价是**策略写漏一行 = 数据越权**——所以要把 RLS 当代码审查，并用 `chatRlsPolicy` 这类工具辅助。
2. **网关替换时的兼容工程值得抄**。Envoy 迁移同时做了四件事：服务名改 `api-gw` 但保留 `kong` 网络别名；端口优先读 `API_GW_HTTP_PORT`、回退 `KONG_HTTP_PORT`——旧 `.env` 继续可用；`docker-compose.envoy.yml` 变成一个 release cycle 的 no-op shim；Kong 改成 `sh run.sh config add kong` 可选覆盖。**这是"破坏性变更如何降低存量用户痛感"的范本**。
3. **文档站分层的产品判断**：`/docs` 只放"Supabase 自己能决定的答案"（API 参考/限制/概念），`/kb` 放"依赖 scale、预算、现有栈、替代品的决策经验"；每个页面导出 `.md` 供 LLM 直接读。这对任何有 AI agent 用户的开发者产品都是可借鉴的信息架构。
4. **自托管不等于一键**：十几个服务、Kong→Envoy 迁移、TLS 要自己接 Caddy/Nginx override、ANON_KEY 不能瞎编（必须用 JWT_SECRET 签）、SERVICE_ROLE_KEY 要当 root 密码——自托管的真实成本是运维认知，不是 docker compose 命令数。

## 🧠 核心源码深度解读（真实配置/代码，非示例骨架）

### §1 网关服务定义（`docker/docker-compose.yml:73-115`）

```yaml
api-gw:
  container_name: supabase-envoy
  image: envoyproxy/envoy:v1.39.6
  networks:
    default:
      aliases: [envoy, kong]   # 内部仍引用 kong 主机名的配置也能解析
  dns_opt: [ndots:1]           # 防止 Docker DNS 转发到宿主 DNS 时被 Envoy 拒约2分钟
  healthcheck:
    test: ["CMD-SHELL", "timeout 1 bash -c '</dev/tcp/127.0.0.1/8000'"]
  ports:
    - ${API_GW_HTTP_PORT:-${KONG_HTTP_PORT:-8000}}:8000/tcp  # 旧 .env 兼容
  volumes:
    - ./volumes/api/envoy/envoy.yaml:/etc/envoy/envoy.yaml:ro
    - ./volumes/api/envoy/cds.yaml:/etc/envoy/cds.yaml:ro
    - ./volumes/api/envoy/lds.template.yaml:/etc/envoy/lds.template.yaml:ro
  environment:
    ANON_KEY, SERVICE_ROLE_KEY, SUPABASE_PUBLISHABLE_KEY, SUPABASE_SECRET_KEY,
    ANON_KEY_ASYMMETRIC, SERVICE_ROLE_KEY_ASYMMETRIC, SUPABASE_PUBLIC_URL, ...
```

关键点：Envoy 默认**只监听明文 HTTP 8000**，Kong 的 8443 HTTPS listener 不再随默认栈提供（官方要求用 `docker-compose.caddy.yml`/`nginx.yml` override 终止 TLS，或 opt back to Kong）。`_ASYMMETRIC` 开关意味着新旧 key 体系可并存过渡。

### §2 RLS 权限链路（真实机制，非"示意 SQL"）

```
用户登录 → auth(GoTrue) 签发带 sub 的 JWT
→ 客户端把 JWT 放 header → api-gw(Envoy) 按路径分流 /rest/v1 → PostgREST
→ PostgREST 验签 + 把 claims 映射成 request.jwt.claims 角色上下文
→ SQL 到 Postgres，RLS 用 auth.uid() 比对行 owner 字段，不匹配即过滤
```
所以 `supabase-js` 的一句 `.from('todos').select()`，落到底是一条**带角色上下文的 SQL**——权限在数据库层判定，不在应用层 `if`。这是整个平台最核心的设计，也是最大的单点风险。

### §3 `/kb` 的知识分层（`apps/kb/README.md`）

四个内容集合：`src/content/guides/`（手写决策指南）、`src/content/faqs/`、`src/data/community-guides.json`、`src/content/troubleshooting/`（构建时从私有 repo 拉取）。构建时每页导出纯 `.md`，`Accept: text/markdown` 直接返回；搜索走 `api/search/`，用 `pnpm search:ingest` 建索引。边界规则明确写进 README：`/kb` 拥有"应用决策与经验"，`/docs` 拥有"产品真相"。

## 📐 架构决策与设计哲学

- **"工具存在且许可证合适就用，否则自己造并开源"**（README 原话）：MIT/Apache-2.0 等价许可优先，因此形成"拼装式"架构。
- **网关选择看上游活性而非惯性**：官方 changelog 直说 Kong OSS 一年没功能推进、3.10 取消免费模式，是迁移的直接动因。
- **breaking change 有明确受影响清单**：依赖 Kong 8443 HTTPS、自定义 `kong.yml`、按容器名引用网关的脚本——官方逐条列出并给迁移路径，不模糊处理。
- **文档为 AI 消费而设计**：`.md` 直出早于多数竞品。

## 🌐 全网口碑画像（真实来源）

> 数字/评价均标注来源；厂商自评与独立来源分开。

**① 官方 changelog（一手，`supabase.com/changelog`）**：《Self-hosted Supabase: Envoy becomes the default API gateway (breaking change)》给出完整变更表——Envoy 默认、Kong opt-in、`api-gw`/`supabase-envoy` 命名、`API_GW_HTTP_PORT`、no-op shim、以及"为什么"（Kong OSS 停更）。[来源](https://supabase.com/changelog/48048-self-hosted-supabase-envoy-becomes-the-default-api-gateway-b)

**② 独立深度拆解（王若风技术博客, 2026-09）**：《拆开 108K Star 的 supabase 仓库，里面一行数据库代码都没有》——详述 JWT+RLS 全链路、Envoy 接棒但网络别名没删干净的迁移史；特别点出 `packages/ai-commands` 的 `chatRlsPolicy`："一个 2019 年立项的数据库工具，把用 LLM 补齐权限策略这种容易写错的东西做进了产品层，这个细节比任何 AI 战略口号都更能说明态度"。[来源](https://wangruofeng007.com/blog/2026-09/supabase-monorepo-deep-dive)

**③ 自托管实践指南（SSD Nodes, 2026）**：强调 ANON_KEY/SERVICE_ROLE_KEY 必须用 JWT_SECRET 签、不能自造；SERVICE_ROLE_KEY 要按 root 密码对待（完全绕过 RLS）；SITE_URL/API_EXTERNAL_URL 需带 `/auth/v1`，否则用户被导向 localhost；未识别 key 在默认 Envoy 下返回 401 Unauthorized（Kong override 返回不同文案，2026-03 前 Kong 2.8 又是第三种）——**自托管最常见的失败原因是改了 JWT_SECRET 却留着 demo key**。[来源](https://www.ssdnodes.com/learn/lang/zh-hans/self-host-supabase)

**④ 官方 changelog 其他 2026 信号**：Realtime schema 全面锁定禁止修改、supabase-js 2027-01-31 起要求 TypeScript 5.0+、临时 token 数据库访问（Feature Preview，按角色限权最长 90 天）、`$500M Series F`（GIC 领投）、Auth passkeys beta、Multigres 0.1 alpha。[来源](https://supabase.com/changelog)

**既有认知（正面/风险）**：开源 Firebase 替代的事实标准、文档与 DX 口碑极佳、pgvector 吃尽 AI 红利；风险是完整自托管运维重、云端"Supabase 特有功能"轻度绑定（但底层 Postgres 永远可导出，跑路成本远低于 Firebase）。

## ⚔️ 竞品对比

| 方案 | 内核 | 优势 | 风险/短板 |
|---|---|---|---|
| **Supabase** | Postgres | 开源、SQL 可控、可自托管、pgvector/AI 原生、key 非对称化 | 自托管运维重（Envoy/TLS/RLS）、RLS 写漏即越权 |
| **Firebase** | 私有 NoSQL | 零后端心智、谷歌生态 | 闭源锁定、导出难、成本不可控 |
| **Appwrite** | 自有服务 | 轻量、容器友好 | 生态小、SQL 非核心 |
| **PocketBase** | SQLite 内嵌 | 单文件、自带 UI | 不适合大规模分布式 |
| **Nhost** | Postgres + GraphQL | 同路线 | 规模/社区远小 |

## 🎯 核心研判

- **采用建议**：AI 应用/中小团队后端/要保留"随时裸奔"能力 → Supabase 首选；纯前端无 SQL 意愿且深度谷歌生态 → Firebase。
- **最大风险从"绑定"转到"配置正确性"**：Envoy 迁移后，TLS 需自己接、RLS 策略写漏就裸奔、JWT_SECRET 与 key 必须一致——平台把灵活性给了你，也把责任给了你。
- **借鉴价值**：① RLS 单一权限真理；② 网关替换的兼容工程（别名/端口回退/shim/受影响清单）；③ 文档按"产品真相 vs 应用决策"分层并输出 LLM 可读 Markdown。
- **一句话**：Supabase 的护城河不是技术多新，而是"把 Postgres 之上成熟的开源组件，拼装成体验极佳、永远可跑路、且现在连网关都自己可控的后端平台"。

## 📂 关键文件路径速查

| 路径 | 说明 |
|---|---|
| `docker/docker-compose.yml` | 12 服务矩阵；`api-gw` 段定义 Envoy 容器/别名/端口/key 环境变量 |
| `docker/volumes/api/envoy/{envoy.yaml,cds.yaml,lds.template.yaml}` | 网关路由/ACL/监听配置（配置即代码） |
| `docker/docker-compose.{kong,caddy,nginx}.yml` | Kong 回退 / TLS 终止 override |
| `docker/README.md` | 网关切换与迁移说明 |
| `apps/studio/` | Next.js 控制面 |
| `apps/kb/` | 知识库（Astro，`.md` 直出，分层内容） |
| `apps/docs/`、`apps/learn/`、`apps/www/` | 产品文档/学习/官网 |
| `packages/pg-meta/` | Postgres 元数据客户端 |
| `packages/ai-commands/` | AI 能力包（`chatRlsPolicy` 生成 RLS 策略，edge 子路径流式） |
| `supabase/`（CLI 相关） | `run.sh config add kong`、secrets 等运维入口 |

## 🔗 参考来源

- [https://github.com/supabase/supabase](https://github.com/supabase/supabase) （仓库、compose 与 apps/kb 源码，抓取 2026-12-11）
- [https://supabase.com/changelog/48048-self-hosted-supabase-envoy-becomes-the-default-api-gateway-b](https://supabase.com/changelog/48048-self-hosted-supabase-envoy-becomes-the-default-api-gateway-b) （官方 Envoy 迁移 changelog）
- [https://supabase.com/changelog](https://supabase.com/changelog) （2026 产品变更与治理信号）
- [https://wangruofeng007.com/blog/2026-09/supabase-monorepo-deep-dive](https://wangruofeng007.com/blog/2026-09/supabase-monorepo-deep-dive) （独立架构拆解）
- [https://www.ssdnodes.com/learn/lang/zh-hans/self-host-supabase](https://www.ssdnodes.com/learn/lang/zh-hans/self-host-supabase) （自托管实践常见坑）
