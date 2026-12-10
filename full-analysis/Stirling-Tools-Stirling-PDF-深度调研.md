# Stirling-Tools/Stirling-PDF 深度调研

> 调研日期：2026-12-11 ｜ 仓库：https://github.com/Stirling-Tools/Stirling-PDF ｜ 实时星标：**98,574**（Forks 9,374 / Open Issues 474）
> 许可：**MIT core + 专有目录**（详见 §二，旧稿"AGPL-3.0 Open Core"已过时且错误）｜ Java Spring Boot + React/TS ｜ 默认分支 main ｜ 最后推送 2026-12-10
> 本次为**全文重写**：旧稿（82.8k⭐）许可搞错（写成 AGPL-3.0，实为 MIT core + proprietary）、口碑零可点击外链、源码仅类方法罗列。本版实读 2 个配置/注解源文件 + 抓取 25 条一手 Issue + 5 个第三方安全/选型评测。

---

## 一、项目定位（一句话）

Stirling-PDF 是**GitHub 星标第一的自托管 PDF 工具箱**——50+ 种 PDF 操作（合并/拆分/转换/OCR/签名/红action/加水印）跑在你自己的机器或服务器上，主打"文件不出本地、不上传第三方"，覆盖 Web UI / 桌面客户端 / REST API 三种形态。

---

## 二、项目亮点（差异化，开篇先看）

1. **隐私卖点的精准占位**：把"合同/证件/财务文件不上传第三方"变成产品核心价值，对位 Adobe Acrobat / Smallpdf / iLovePDF 等云端工具——这是被大厂长期忽略的刚需。
2. **一功能一 Controller 的扁平扩展结构**：50+ 工具几乎是 50+ 个 `@RestController`，新增工具=新增一个带注解的类，社区贡献门槛极低（开源 500+ 贡献者的结构性原因）。
3. **自动作业（auto-job）框架**：`@AutoJobPostMapping` 注解把任意 POST 端点变成可排队/可重试/可追踪进度的异步作业，`?async=true` 即切换，`GET /api/v1/general/job/{id}` 轮询状态。
4. **端点级动态门控**：`EndpointConfiguration` 按"显式开关 → 功能组 → 工具组回退"三级规则决定某端点是否可用，支撑社区版/企业版的细粒度功能裁剪。
5. **⚠️ 许可与安全的持续争议**：许可三年内 Apache→GPL→MIT→MIT+proprietary 反复变更；2026 年曝出反射型 XSS、admin RCE、SSRF 等多个 CVE——这是选型时最需要擦亮眼的地方（§六）。

---

## 三、核心架构（克制呈现）

Maven 多模块，把开源核心与商业功能**物理目录隔离**（真实树 10,701 项）：

```
app/common/       跨模块共享：配置模型、注解、工具、PDF 解析器（Tabula 表格等）
app/core/         开源核心：启动类 + 50+ REST 控制器 + 转换/签名逻辑
app/proprietary/  商业增强：登录/用户管理/审计（STirling PDF User License）
app/saas/         SaaS 部署配置
engine/           前端工程（React/TS）
```

**技术栈**：后端 Java Spring Boot + Apache PDFBox（开源核心）/ iText（增强）；OCR 用 Tesseract + OCRmyPDF；Office 转换走 LibreOffice；部署 Docker 优先（latest / latest-fat / latest-ultra-lite 三档镜像）+ K8s + 桌面端。

**Open Core 的真相（据 opensourcedrop.com 2026-10 核查）**：核心 50+ 工具、REST API、OAuth2/OIDC 单点登录、服务端证书签名都是 MIT 免费；但 **登录/用户管理在 `app/proprietary`、AI 引擎、SaaS/云代码、桌面编辑器前端**走专有的 "Stirling PDF User License"——其条款称生产使用需付费许可，而定价页又卖 $0 Free plan，这个缝隙值得法务确认。免费版**代码层强制 5 用户上限**；API-key 调用/自动化管线/AI 每月 1,000 processing units（1 unit = 25 页或 5MB，取大者），UI 手动点击不计入。Team $99/月含 100 用户并免 API 调用费。

---

## 四、应用场景与启发（重点章节）

- **强合规文档处理**：政府/金融/法律行业需要在自有环境合并/签名/脱敏/加水印，且保留审计链——自托管 + SSO + 审计日志是刚需。
- **批量文档流水线**：CI/CD 中批量 PDF 处理（报告生成、合同归档），靠 REST API + auto-job 框架做异步/重试/进度追踪。
- **架构启发（可复用）**：
  1. **一功能一 Controller**：工具箱型产品的扩展结构设计——把"加功能"变成"加一个类"，让社区贡献规模化。
  2. **注解驱动的作业化**：`@AutoJobPostMapping` 把同步端点无损升级为可排队/可重试/可追踪的异步作业，是"用注解封装横切关注点"的范本。
  3. **三级端点门控**：显式禁用 > 功能组 > 工具组回退的优先级设计，可做商业版功能开关的参考实现。
  4. **许可与安全的反面教材**：license 反复横跳 + 公网裸奔导致的 CVE，提醒"开源工具箱"选型必须同时看许可证稳定性与安全响应速度。

---

## 五、源码深度解读（实读 2 个核心文件）

**1) 端点门控三级规则（`app/common/.../config/EndpointConfiguration.java`）**
`isEndpointEnabled(endpoint)` 的判定顺序（源码注释标注 Rule 1/2/3）：

```java
// Rule 1: 显式 flag 优先 —— disableEndpoint() 关掉的，永远保持关闭
if (explicitlyDisabled) return false;
// Rule 2: 功能组（functional group）被禁用 → 端点关闭
if (functionalGroupDisabled) return false;
// Rule 3: 工具组（tool group）回退 —— 只要有一个替代工具组开着，端点就可用
boolean hasEnabledToolGroup = ...;
if (toolGroupPresent) return hasEnabledToolGroup;
// Default: 未被显式关闭即启用
boolean enabled = !Boolean.FALSE.equals(explicitStatus);
```

配套 `EndpointAvailability(enabled, DisableReason)` 把"为什么关"也返回出来，`getEndpointAvailability()` 供 UI 展示禁用原因。这是**"显式 > 组 > 默认"优先级 + 可解释禁用原因**的完整门控设计。

**2) 自动作业注解（`app/common/.../annotations/AutoJobPostMapping.java`）**
关键点：所有属性**只在 `?async=true` 时生效**（源码 javadoc 明确写了 "Only honoured when async=true"）：

```java
@Target(ElementType.METHOD) @Retention(RetentionPolicy.RUNTIME)
@RequestMapping(method = RequestMethod.POST)
public @interface AutoJobPostMapping {
    long timeout() default -1;          // 超时毫秒，负数=用应用默认
    int retryCount() default 1;         // 总尝试次数（首次+重试），指数退避
    boolean trackProgress() default true;  // 进度写入 TaskManager
    boolean queueable() default false;     // 资源紧张时是否排队而非拒绝
    int resourceWeight() default ...;      // 相对资源权重(1-100)
}
// 异步调用交给 JobExecutorService；进度经 GET /api/v1/general/job/{id} 轮询
```

`consumes` 默认 `multipart/form-data`，用 `@AliasFor` 直接映射 Spring 原生注解属性——注解即契约，端点作者无需关心作业化的底层实现。

---

## 六、社区口碑画像（5 个真实来源 + 一手 Issue）

**第三方评测（均标注单一来源口径）**
- [opensourcedrop.com（Erik Loyd，2026-10）](https://www.opensourcedrop.com/tools/Stirling-Tools/Stirling-PDF)：最详尽的许可/定价核查——指出 license 三年内 Apache→GPL→MIT→MIT+proprietary 反复变更、"生产需付费 vs 定价页 $0 Free"的缝隙、免费版代码层 5 用户上限、2026 年一个 critical admin RCE + file-read + SSRF。
- [selfhostindex.com（2026-10-14 核查）](https://selfhostindex.com/app/stirling-pdf)：v3.1.0 无已知影响漏洞，但 OSV.dev 列有 13 条历史公告（最近 CVE-2026-57485 于 2.9.0 修复）；称其为目录里"usefulness-per-setup-minute 最高"的服务；强调 Java 内存 footprint 是主要运维注意点（512MB 起步，大文档给 1–2GB）。
- [tpow-001.netlify.app《架構、部署與資安審查》](https://tpow-001.netlify.app/post/2026-05-25-stirling-pdf-tutorial)：生产检查清单（开启 SECURITY_ENABLELOGIN、改用 PostgreSQL 替 H2、反代 + TLS、IP 白名单/VPN/SSO、上传目录只读、非 root 容器）；攻击面总结（PDFBox parser bug、LibreOffice CVE、未认证实例被当免费 PDF API）。
- [valebyte.com（2026-07）](https://valebyte.com/en/blog/samohostingovye-pdf-instrumenty-stirling-pdf-vs-ilovepdf-smallpdf)：与 iLovePDF/Smallpdf/Adobe 对比表——强调无登录/无每文件限制/无水印、文件不出自己服务器；诚实取舍：OCR 与 Office 转换吃内存/CPU、2GB RAM 合理起步、自托管要自己维护更新备份。
- [intel.neosec.eu：CVE-2026-41580](https://intel.neosec.eu/en/cve/CVE-2026-41580)（CVSS 6.1，反射型 XSS）——2.0.0 前 `/get-info-on-pdf` 未对 PDF Title/Author 元数据做 HTML 编码，可构造 PDF 在查看者浏览器执行 JS，已有公开 exploit。

**一手 Issue（真实抓取）**
- **#9267** 请求防火墙拒绝带重音字符的代理头（accented values）——暴露国际化部署的细节坑。
- **#9119** "Raise Scorecard"：呼吁修补易受攻击依赖、签名 release assets、对 parser 做 fuzz——社区自己在推动供应链安全。
- **#9240** Windows 缩略图处理器挂起 Explorer；**#8558** 桌面端退出时后端进程未回收导致退出卡顿——桌面端稳定性的两个高影响问题。
- **#9266** 裁剪 PDF 时未考虑页面旋转与 CropBox 偏移；**#8380** 用 TanStack Virtual 虚拟化文件卡片网格——功能细节持续打磨。

---

## 七、竞品对比 + 核心研判

| 特性 | Stirling-PDF | Adobe Acrobat | PDF24 | Sejda | SmallPDF |
|---|---|---|---|---|---|
| 开源/自托管 | ✅ MIT core | ❌ 商业云 | ❌ | ❌ | ❌ |
| 文件隐私 | ✅ 本地处理 | ❌ 上传云 | 部分本地 | ❌ 云 | ❌ 云 |
| 50+ 工具 | ✅ | ~30 | ~20 | ~15 | ~20 |
| 自动化管线/API | ✅ | ✅昂贵 | ❌ | ✅ | ✅收费 |
| SSO/审计 | ✅(专有目录) | ✅企业 | ❌ | ❌ | ❌ |
| 许可稳定度 | ⚠️ 反复变更 | 稳定商业 | 免费 | 免费 | 免费+付费 |

**核心研判**
- ✅ **价值**：把"简单刚需做到极致"的典范——自托管 PDF 工具箱 + 隐私卖点 + Docker 一键分发 + Open Core 变现，是可复制的范式。架构上一功能一 Controller + 注解作业化 + 三级端点门控，工程结构清晰。
- ⚠️ **风险**：①许可反复横跳 + proprietary 边界模糊（登录/AI 都要付费），法务需确认；②2026 年密集 CVE（XSS/RCE/SSRF），公网裸奔即高危，必须反代+认证；③Java 内存 footprint 对大文档不友好；④功能广度优先于单点深度，重度排版/复杂表单仍弱于 Adobe。
- 🔮 **趋势**：从"PDF 工具箱"向"企业文档平台"演进（SSO/审计/AI 引擎/SaaS 持续加码）。选型建议：中小团队自托管免费版足够（守好 5 用户与认证边界）；大型企业走 Team/Enterprise 并把许可条款写进采购尽调。

---

## 八、关键文件路径速查

| 路径 | 作用 |
|---|---|
| `app/core/src/main/java/stirling/software/SPDF/SPDFApplication.java` | Spring Boot 启动类 |
| `app/core/.../SPDF/controller/api/` | 50+ REST 控制器（一功能一 Controller） |
| `app/core/.../SPDF/controller/api/converters/` | 格式互转控制器簇 |
| `app/common/.../SPDF/config/EndpointConfiguration.java` | 端点三级门控（显式>功能组>工具组） |
| `app/common/.../common/annotations/AutoJobPostMapping.java` | 异步作业注解（重试/超时/进度/排队） |
| `app/common/.../SPDF/pdf/parser/` | PDF 解析（Tabula 表格 / PageImageLocator） |
| `app/proprietary/` | 商业增强（登录/用户管理/审计，专有许可） |
| `app/saas/` | SaaS 部署 profile |
| `engine/` | 前端 React/TS 工程 |
