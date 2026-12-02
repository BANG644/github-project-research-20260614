# 🔬 OtterMind/Chat2DB — 本地优先的 AI 数据库工作区：把密钥治理做成产品的样板

> **调研日期**：2026-12-03 ｜ **星标**：28,386 ⭐（ forks 3,045 ｜ open issues 171 ｜ 语言 Java+TypeScript ｜ License `NOASSERTION`＝修改版 Apache-2.0 / Source-Available ｜ 主分支 main 最后 push 2026-11-11 ）
> **调研性质**：旧账重写（#284）。旧稿只有"启动命令+README 功能罗列"，口碑零外链；本版基于真实源码 + 一手 Issue + 5 个独立信源重建。

## 一、项目定位（一句话）

一款本地优先、自带模型（BYO）的跨平台数据库客户端：把 40+ 数据库的 SQL 工作区、数据管理与"接你自己的大模型做 text2sql/解释/优化"合进一个桌面/Web/Docker/CLI 应用；社区版是单机工具，团队协作与托管 AI 属于 Pro/Enterprise。

## 二、项目亮点（差异化，开篇呈现）

1. **加密不是口号，是可审计的实现**：数据源密码与 AI API Key 用同一把 per-installation AES-256-GCM 密钥加密，但通过**两个不同 AAD**隔离，密文不能跨用途解密；密钥解析"首个配置即权威"，非法值直接 fail-closed 而不是静默回退。
2. **CLI 与 Desktop 两种运行时用 HTTP Filter 做能力边界**：`CliRuntimeHttpFilter` 把 CLI 进程锁死在 `/api/cli/v1` + Bearer token；`DesktopMcpHttpFilter` 把 MCP 进程锁死在 `/mcp`——同一后端按运行形态"只暴露该暴露的口"。
3. **AI 不止 text2sql**：字段级 Column Comment 注入 prompt 做 schema grounding，支持基于执行计划的优化建议、错误诊断、CRUD 代码生成；更新的版本还可选启用 **Pi Agent 本地运行时**（skills / 外部 MCP Server / 文件与终端工具），首次选择需确认并下载运行时。
4. **插件化数据库覆盖**：40+ 数据库，新 JDBC 数据库"改配置不改代码"即可接入；独立开源 CLI（Chat2DB-CLI）带 MCP 支持。
5. **部署形态完整**：桌面、Web、Docker（密钥走 `/run/secrets` 只读挂载）、CLI 四种，社区版开箱即用。

## 三、核心架构（克制，只讲骨架）

```
Chat2DB/
├── chat2db-community-client/       # React/TypeScript 前端（AI 面板/BI 图表/SQLEditor）
├── chat2db-community-server/       # Spring Boot 后端（Java 17）
│   ├── chat2db-community-tools/    # 🔑 security/AesGcmUtil.java + CommunityEncryptionKeyStore.java
│   ├── chat2db-community-web/      # 🔑 cli/security + mcp/security 两个运行时 HTTP Filter
│   ├── chat2db-community-plugins/  # 每数据库一个 plugin（mysql/oracle/h2/...）
│   └── chat2db-community-domain/   # 领域模型 / SQL 补全证据链枚举
├── script/security/                # 密钥初始化脚本（openssl，44 字符 Base64）
└── AGENTS.md                       # agent 协作说明
```

运行形态由 JVM 参数决定：`chat2db.runtime.mode=community` + `chat2db.mode=WEB|DESKTOP`；Web/headless 缺密钥**直接启动失败**，只有 Desktop 会自动补建密钥。

## 四、应用场景与启发（重点章节）

- **私有化"对话式数据库"底座**：BYO 模型意味着可接内网大模型、数据不出域——金融/医疗场景可用；但要清楚 Community 是**单用户、无账号体系**，README 明确要求 HTTP 绑 127.0.0.1，切勿暴露到不可信网络。
- **本地优先应用的凭据治理范本**（最有借鉴价值）：如果你要做任何"本地存第三方密钥"的工具，Chat2DB 的三件事值得抄——①同一密钥 + 不同 AAD 区分用途；②"首个配置即权威 + 非法即失败"避免配置回退造成的安全降级；③自动建密钥时用文件锁 + 原子 move + POSIX 0600，且 `finally` 里 `Arrays.fill(keyBytes,0)` 抹掉内存中的密钥字节。
- **多运行时共后端的边界控制范本**：CLI/MCP/Desktop 三种进程形态共用一套后端，用 `@CliRuntimeOnly`/`@NotCliRuntime` 注解 + 高优先级 Filter 做"路径白名单 + token 校验"，比给每种形态单独部署服务干净得多。
- **谨慎用于团队**：Community 无多人权限治理；TechMoon、CSDN 的评测都点明"把它当团队共享客户端"是版本错位，要么自建访问控制层、要么评估 Pro/Enterprise。

## 五、源码深度解读（3 个核心模块）

### 1. `AesGcmUtil.java` — 一份密钥、两个用途、互不串味

```java
private static final String TRANSFORMATION = "AES/GCM/NoPadding";
private static final int KEY_LENGTH_BYTES = 32, NONCE_LENGTH_BYTES = 12, TAG_LENGTH_BYTES = 16;
private static final byte[] DATASOURCE_PASSWORD_AAD = "chat2db-community-datasource-password".getBytes(UTF_8);
private static final byte[] AI_MODEL_API_KEY_AAD  = "chat2db-community-ai-model-api-key".getBytes(UTF_8);
public String encryptAiModelApiKey(String data) { return encrypt(data, AI_MODEL_API_KEY_AAD); }
```

关键点：GCM 每次加密都 `SECURE_RANDOM.nextBytes(nonce)`，把 12 字节 nonce 拼在密文前、Base64 输出；`parseKey` 强制 Base64 解码恰 32 字节，并在 `finally` 中把 `keyBytes` 清零。单例 `configured()` 用双重检查锁，密钥进程生命周期内缓存——改配置必须重启（README 明说）。**这是"用算法正确性换实现简单"的反面：AAD 隔离和 nonce 随机化都到位，但密钥轮换/多密钥支持没做。**

### 2. `CommunityEncryptionKeyStore.java` — 自动建密钥的并发安全细节

```java
Path lockFile = keyDirectory.resolve("." + keyFile.getFileName() + ".lock");
try (FileChannel lockChannel = FileChannel.open(lockFile, CREATE, WRITE);
     FileLock ignored = lockChannel.lock()) {
    if (Files.exists(keyFile, NOFOLLOW_LINKS)) return readKeyFile(keyFile);
    SECURE_RANDOM.nextBytes(keyBytes);
    temporaryFile = createSecureTemporaryFile(keyDirectory);   // 0600 临时文件
    Files.writeString(temporaryFile, encodedKey + lineSeparator(), UTF_8);
    moveKeyFile(temporaryFile, keyFile);                        // 原子 move
    ...
} finally { Arrays.fill(keyBytes, (byte) 0); }
```

独家细节：`NOFOLLOW_LINKS` 全程拒绝符号链接（防密钥文件被指向攻击者控制的位置）；`FileAlreadyExistsException` 时回读已有密钥而不是覆盖（两个 Desktop 并发启动不会互相撕密钥）；目录首次创建时设 0700、文件设 0600；解析顺序是 JVM prop → env → key-file prop → key-file env → `~/.config/chat2db-community/encryption.key`。

### 3. `CliRuntimeHttpFilter.java` + `DesktopMcpHttpFilter.java` — 按运行形态收口 HTTP 面

```java
@CliRuntimeOnly @Order(Ordered.HIGHEST_PRECEDENCE + 1)
public class CliRuntimeHttpFilter extends OncePerRequestFilter {
    // CLI 运行时：非 /api/cli/v1 路径 → 404 + error code cli_runtime_http_locked
    // token 缺失 → 503 cli_runtime_token_missing；Bearer 不匹配 → 401 cli_runtime_unauthorized
}
@NotCliRuntime @Order(Ordered.HIGHEST_PRECEDENCE)
public class DesktopMcpHttpFilter extends OncePerRequestFilter {
    // 仅 Desktop GUI 且 MCP enabled 时放行 /mcp 与 /mcp/*，其余路径 404 desktop.mcp.http.locked
}
```

两个 Filter 用 Spring 的 `@Order(HIGHEST_PRECEDENCE)` 抢占最前，把"该运行时不该出现的端点"在过滤器层就 404 掉，而不是靠前端不显示——这是纵深防御里很实用的一层。MCP token header 常量是 `X-Chat2DB-MCP-Token`（`McpSecurityConstants.java`）。

## 六、全网口碑（5 个独立信源 + 一手 Issue）

- **TechMoon（[techmoon.xyz/?p=27362](https://techmoon.xyz/?p=27362)）**：把适用/不适用场景切得很清楚——Community 适合"桌面装完即用、不注册不订阅"；要跨设备同步/团队权限/对外托管，分别走 Pro 或商业授权；长尾数据库（Informix/CockroachDB）先看 plugin 活跃度。**明确结论：v5.3.0 起不是 OSI 开源，是 source-available。**
- **CSDN 独立评测（[design1985，2025-07](https://blog.csdn.net/design1985/article/details/163194722)）**：认同 AI 上下文准确性（Schema Grounding）优于 DBeaver，但反驳 README 的"团队价值"暗示——Community 几乎零团队治理能力，属版本错位；建议桌面版试用 2 周再迁移，Docker 部署务必把 `encryption.key` 纳入备份并绑 127.0.0.1。
- **53AI 实测（[2025032660125.html](https://53ai.com/news/zhinenghuagaizao/2025032660125.html)）**：配通义千问跑"建 student 表"，AI **重复生成 49 次**（提示词明确要求只生成一次无效）；且没识别到 PostgreSQL 方言，生成的是 MySQL 写法——一线可用性瑕疵。
- **POMOAI [hubs 页](https://www.pomoai.com/hubs/OtterMind/Chat2DB)**：指出字段级 Column Comment 进 prompt 是"AI 深度"的关键（"status 1=已支付 2=待处理"这类业务规则必须注入才能生成正确 WHERE）；同时标注 license 从 v5.3.0 变更需确认商用条款。
- **DEV.co [数据库目录](https://dev.co/databases/open-source/chat2db)**：客观字段（25.8k stars、Apache-2.0 标注）**与实际 license 矛盾**，其页面仍写"OSI-approved Apache-2.0"、且把 AI 生成列为 Pro-only——收录时以 README/一手源码为准，第三方元数据可能过期。
- **一手 Issue #2240（2026-07-27，仍 open）**：用户请求"按数据源强制只读"——连生产库排查时凭据本身有写权限，误触 DML/DDL/导入就会改生产数据，Community 无此开关。这是本地优先工具走向生产环境的结构性缺口。另有 #2978 达梦存储过程空白、#1929 统信 UOS deb 装不上、#2790 光标样式等本土化/细节痛点。

## 七、竞品对比 + 核心研判

| 维度 | Chat2DB Community | DBeaver Community | DataGrip / Navicat | AI2SQL / ByteBrain |
|---|---|---|---|---|
| 授权 | Source-Available（v5.3.0+） | ✅ 真 Apache/EPL 开源 | ❌ 商业 | 各异 |
| 数据库覆盖 | 40+（插件化，国产库强） | 80+（最成熟） | 多 | 少 |
| 内置 AI | ✅ BYO 模型，闭环上下文 | ❌ 需外挂 | 部分（DataGrip AI） | ✅ 纯 AI |
| 本地/隐私 | ✅ 本地优先 + AES-GCM 双 AAD | 本地，凭据管理较弱 | 本地/云混合 | 数据上云 |
| 团队协作 | ❌（Pro 才有） | 部分（团队版） | ✅ | 看厂商 |

**核心研判**：
- ✅ **值得学的**：把"凭据安全"做成可审计代码而非 README 承诺——AAD 隔离、fail-closed、文件锁 + 原子写、运行时 HTTP 白名单，这套组合对任何本地优先 + 存密钥的桌面工具都是可直接复用的设计。
- ⚠️ **必须提示的两条红线**：①许可不是 Apache-2.0 了，对外提供服务/替第三方托管需商业授权（CSDN/TechMoon/POMOAI 三家一致）；②单用户无账号体系、且 #2240 无强制只读，别直接连生产库读写。
- 🎯 **选型建议**：个人开发者/中小团队"偶尔用自然语言查库"，桌面版试用两周看常用库的 SQL 补全准确率；重度 DBA 或需要多租户/审计，DBeaver/DataGrip 更成熟。

## 八、关键文件路径速查

- `chat2db-community-server/chat2db-community-tools/src/main/java/ai/chat2db/community/tools/security/AesGcmUtil.java` — AES-GCM 加解密、双 AAD、密钥校验
- `chat2db-community-server/chat2db-community-tools/src/main/java/ai/chat2db/community/tools/security/CommunityEncryptionKeyStore.java` — 密钥解析顺序与并发安全建文件
- `chat2db-community-server/chat2db-community-web/src/main/java/ai/chat2db/community/web/api/config/cli/security/CliRuntimeHttpFilter.java` — CLI 运行时 HTTP 锁
- `chat2db-community-server/chat2db-community-web/src/main/java/ai/chat2db/community/web/api/config/mcp/security/DesktopMcpHttpFilter.java` + `McpSecurityConstants.java` — MCP 运行时 HTTP 锁与 token header
- `script/security/init-community-encryption-key.sh` — 密钥初始化（44 字符 Base64）
- `SECURITY.md` / `README.md` §Encryption Key / §Security Notes — 信任边界与启动参数
- 一手 Issue：[#2240 强制只读](https://github.com/OtterMind/Chat2DB/issues/2240)
- GitHub：https://github.com/OtterMind/Chat2DB
