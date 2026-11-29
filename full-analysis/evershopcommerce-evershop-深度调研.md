# 🔬 evershopcommerce/evershop — 全方位深度调研

> 调研日期：2026-11-30 ｜ 类型：旧账重写（原报告 2026-06-19 仅 README 泛读、零源码引用、无口碑）
> 数据口径：GitHub API 实时抓取 + 源码实读（`dev` 分支）+ 全网第三方横评

## 📌 一句话定位

**TypeScript-first、React + GraphQL 的自托管电商框架**——把商品/分类/购物车/订单/后台/扩展/主题做成模块化平台，给想摆脱 Shopify/Magento 锁定的开发者一个"完全拥有代码"的中型电商底座。

> 核心研判：EverShop 是"**给开发者的电商框架**"，不是"给商家的开箱 SaaS"。它的健康度很高（近 90 天 329 次提交、v2.4.0 于 2026-11 发布），但 GPL-3.0 + 单渠道 + 薄弱扩展生态 +  cloudy 商业化未落地，决定了它适合"有工程团队的自托管 DTC/中小 B2B"，不适合非技术商家。

## ✨ 项目亮点（3-5 条差异化）

1. **真正 TypeScript-first 的全栈一体**：storefront、admin、GraphQL API 三件套一起交付（Medusa 需自行组合 storefront），PostgreSQL 后端，React 前台——对小 JS 团队是" coherence 最高"的电商栈之一（[RFP.wiki](http://www.rfp.wiki/retail-ecommerce/digital-commerce-platforms/medusa/evershop)）。
2. **扩展不是补丁而是平台核心路径**：sample extension 覆盖 api / bootstrap / crons / graphql resolvers / pages(admin+frontstore) / subscribers 六类挂载点，脚手架 `create-evershop-app` 直接生成可运行扩展骨架。
3. **活跃度在开源电商里属第一梯队**：[repoly.dev](https://repoly.dev/tools/evershop) 健康分 96/100、E-commerce 类目 #2，近 90 天 329 提交、v2.4.0（2026-11）刚发布，Docker 支持开箱即用。
4. **无 GMV 抽成 + 自托管免费**：软件本身 GPL-3.0 免费自托管，付费只在可选 Cloud/扩展/主题——成本结构对成本敏感团队友好（[RFP.wiki Saleor 对比](http://www.rfp.wiki/retail-ecommerce/digital-commerce-platforms/evershop/saleor)）。
5. **App marketplace 与数字商品支持**：相比 Medusa 的"扩展市场未公开"，EverShop 明确有 App marketplace 与 digital products（[geekchamp](https://geekchamp.com/compare/evershop-vs-medusa)）。

## 🏗️ 项目全景 / 核心架构

| 维度 | 数据（2026-11-30 抓取） |
|---|---|
| Stars / Forks | **10,570 ⭐** / 2,448 forks |
| 语言 / 许可 | TypeScript / **GPL-3.0** |
| 创建 / 最近推送 | 2021-05-06 / 2026-11-28 |
| Open issues | 118 |
| 版本 | v2.4.0（2026-11） |
| 默认分支 | `dev`（注意 README 里的 docker-compose 链接指向 `main`，分支有分叉） |
| 源码规模 | tree 5,805 条目 / 3,339 个 .ts/.tsx/.js（含 dist 产物） |

**架构链路**（来自 `create-evershop-app` 与 sample extension 实读）：

```
createEverShopApp（交互式脚手架, commander + validate-npm-package-name）
  -> 生成应用骨架 + @evershop/evershop 依赖 + setup 脚本
  -> packages/ 平台核心：GraphQL schema/resolvers + React storefront/admin
  -> extensions/：api · bootstrap · crons · graphql/types/* · pages/{admin,frontStore} · subscribers
  -> themes/：页面级覆盖（sample theme 的 pages/all、pages/homepage）
  -> PostgreSQL 持久化
```

## 💡 应用场景与启发

- **给同类需求的思路**：EverShop 的"扩展 = 六类挂载点按目录约定自动发现"是值得抄的插件架构——把 extension 的 API、定时、事件订阅、GraphQL 类型、前后台页面统一成目录结构，框架按约定扫描注册，比"显式配置文件"更利于第三方扩展作者。
- **脚手架工程细节**：`createEverShopApp.js` 用 `validate-npm-package-name` + `semver` 校验、`cross-spawn` 跑安装、`checkNpmVersion` 前置检查（create-react-app 血统）——这是成熟 CLI 脚手架的标准配方，可直接复用。
- **适用**：有 JS/TS 团队、要自托管并深度定制 DTC 商城或垂直 B2B、看重无 GMV 抽成、能接受 GPL 的场景。
- **不适用**：非技术商家想开箱卖货（RFP.wiki 明确"poor DIY fit for non-technical merchants"）、需要多vendor/marketplace/细粒度 RBAC 的复杂商户（被反复点名为 deal-breaker）、对 GPL 分发敏感的闭源 SaaS。

## 🔍 源码深度解读（3 个核心模块）

**① `packages/create-evershop-app/createEverShopApp.js`（19.6KB，实读）**
CLI 脚手架入口。关键工程细节：
- 依赖 `commander`（参数解析）+ `validate-npm-package-name`（项目名合法性）+ `semver`（Node 版本门槛）+ `cross-spawn`（跨平台包管理器调用）+ `fs-extra`；
- `isUsingYarn()` 判断包管理器，`checkNpmVersion()` 前置校验，`install()`/`installDevDependencies()` 分流依赖，`run()` 最终装 `@evershop/evershop` 并 setup；
- 生成 `setup: 'evershop install'` 脚本，把数据库初始化交给包本身——"脚手架只搭骨架，安装逻辑内聚在核心包"的分工。

**② `sample/extensions/sample/src/` 六类挂载点（实读目录树）**
```
src/api/createFoo/[bodyParser]createFoo.ts   // 自定义 REST endpoint（文件名 [bodyParser] 是中间件约定）
src/bootstrap.ts                              // 启动钩子
src/crons/everyMinute.ts                      // 定时任务
src/graphql/types/Foo/Foo.resolvers.js        // GraphQL resolver 注入
src/pages/admin/all/Hello.tsx                 // 后台页面
src/pages/frontStore/homepage/FooList.tsx     // 前台页面
src/subscribers/product_created/consoleLog.js // 领域事件订阅
```
每个挂载点都有 `dist/` 编译产物与 `src/` 源码并存——说明扩展是"约定式编译 + 运行时扫描 dist"。

**③ `sample/themes/sample/src/pages/`（实读）**
主题以页面为覆盖粒度：`pages/all/EveryWhere.tsx`（全局）、`pages/homepage/OnlyHomePage.tsx`（首页专属）。**主题与扩展的分工**：扩展注入业务逻辑/API/数据，主题只管视觉层页面覆盖——这个边界对二次开发很关键。

## 🌐 社区口碑画像（真实外链 + 一手 Issue）

| 来源 | 关键观点 |
|---|---|
| [repoly.dev](https://repoly.dev/tools/evershop) | 健康分 96/100，E-commerce #2；329 提交/90 天、v2.4.0（13 天前）、Docker 支持；短板仅 star 数（16.1/20） |
| [selfhostindex 对比](https://selfhostindex.com/compare/evershop-vs-medusa) | EverShop 10,505⭐ vs Medusa 36,736⭐；都 MIT/TS？——实际 EverShop 是 GPL-3.0（该站标注），Medusa MIT；两者都"under-an-hour setup"、健康分 94/99 |
| [geekchamp 2026 对比](https://geekchamp.com/compare/evershop-vs-medusa) | EverShop 5.9 分、$10/月起、自托管、免费版；短板"single-channel selling"+"维护方身份未公开" |
| [RFP.wiki vs Medusa](http://www.rfp.wiki/retail-ecommerce/digital-commerce-platforms/medusa/evershop) | 正面：连贯的 TS/React/PostgreSQL 栈、模块化扩展、无平台抽成；负面：B2B/多vendor/角色权限缺口是 deal-breaker、扩展市场薄、GPL 风险、独立评测稀缺 |
| [RFP.wiki vs Saleor](http://www.rfp.wiki/retail-ecommerce/digital-commerce-platforms/evershop/saleor) | Cloud 标 $19/月但长期"Coming Soon"未真正可购买；付费扩展约 $99 一次性、主题 $149 |

**一手 Issue 信号**（实时抓取，按评论数）：#198 属性按 name 过滤失效（20 评论）、#630 商品注册不列全子类（19）、#500 API 使用讨论（19）、#295 CSS async plugin 报错（16）、#713 middleware finish 500（15）、#667 PhonePe 支付网关集成（open）、#385 分类图片上传失败（11）、#659 Resend 扩展失效（10）——痛点集中在**过滤/分类/支付扩展/构建管线**，符合"框架型平台的复杂度代价"。

## ⚔️ 竞品对比

| 维度 | EverShop | Medusa | Saleor | Shopify | Magento |
|---|---|---|---|---|---|
| Stars | 10.6k | 36.7k | 24k | 闭源 | 开源分支 |
| 许可 | **GPL-3.0** | MIT | BSD-3 | SaaS | OSL/商业 |
| 架构 | TS+React+GraphQL 一体 | Headless 需自组前台 | GraphQL-first composable | 托管 | 重型 PHP |
| 销售渠道 | 单渠道 | 全渠道 | 全渠道 | 多 | 多 |
| 扩展生态 | 薄 | 中 | 中 | 极强 | 极强 |
| 适合 | 小 JS 团队自托管 | 定制 commerce 系统 | 中大型企业 | 非技术商家 | 大型企业 |

## 🎯 核心研判

**优势**：全栈一体交付降低组合成本；脚手架/扩展/主题的工程规范成熟；近 90 天 329 提交的活跃度在开源电商里少见；无 GMV 抽成。

**风险（按严重度）**：① **GPL-3.0**——闭源二次开发与 SaaS 分发必须做合规评估（对比 Medusa MIT）；② 单渠道 + 无 marketplace/B2B/RBAC 深度，复杂商户会撞墙；③ 扩展市场薄、独立第三方评测稀缺（RFP.wiki 多处标注"review counts unavailable"），买方验证困难；④ 118 open issues 且支付/分类/过滤类 bug 靠前，生产化依赖团队自修能力；⑤ EverShop Cloud 长期 Coming Soon，商业化路径未验证。

**结论**：把它定位为"**中型自托管电商的开发者框架**"——适合有 TS 团队的 DTC/垂直商城，且必须自己做支付/税务/物流集成与合规评估。不要把它当"Shopify 的免费替代品"卖给非技术用户。

## 📂 关键文件路径速查

| 文件 | 用途 |
|---|---|
| `packages/create-evershop-app/createEverShopApp.js` | CLI 脚手架主逻辑（19.6KB，本报告实读） |
| `packages/create-evershop-app/sample/extensions/sample/src/` | 扩展六类挂载点样例（api/bootstrap/crons/graphql/pages/subscribers） |
| `packages/create-evershop-app/sample/themes/sample/src/pages/` | 主题页面级覆盖样例 |
| `docker-compose.yml`（README 指向 main 分支） | 快速启动入口 |
| `packages/` | 平台核心（约 1,780 条目） |
| `CONTRIBUTING.md` / `CODE_OF_CONDUCT.md` | 贡献规约 |
| `translations/` / `seed/` | 本地化与初始化数据 |

## 🔗 参考来源

- GitHub: https://github.com/evershopcommerce/evershop ｜ 文档: https://evershop.io/docs/development/getting-started/introduction
- repoly.dev: https://repoly.dev/tools/evershop
- selfhostindex: https://selfhostindex.com/compare/evershop-vs-medusa
- geekchamp: https://geekchamp.com/compare/evershop-vs-medusa
- RFP.wiki vs Medusa: http://www.rfp.wiki/retail-ecommerce/digital-commerce-platforms/medusa/evershop
- RFP.wiki vs Saleor: http://www.rfp.wiki/retail-ecommerce/digital-commerce-platforms/evershop/saleor
