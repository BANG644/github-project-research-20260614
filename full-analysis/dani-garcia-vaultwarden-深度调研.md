# 🔬 dani-garcia/vaultwarden — 全方位深度调研

> 调研日期：2026-12-01（全文重写自 2026-08-25 旧稿）｜Stars：71,880（旧稿记 66k）｜Forks：3,593｜Open Issues：64｜语言：Rust｜协议：AGPL-3.0｜默认分支：main｜最近推送：2026-11-30｜创建：2018-02-17
>
> 数据来源：`gh api` 读取 `src/main.rs`（29KB）、`src/config.rs`（98KB）、`src/db/mod.rs`（33KB）、`src/crypto.rs`、`src/api/core/ciphers.rs`（112KB）与 Issue #7966/#8009/#7954/#7977；外部口碑取自 iTechGuides、SelfHost Atlas、InstaPods、The Software Scout、OSS Alternatives。**未执行仓库任何代码。**

## 📌 一句话定位

用 Rust 从零重写 Bitwarden **服务端 API** 的自托管实现——不是 Bitwarden 的分支，而是「协议兼容的第二实现」：客户端继续用官方 App，服务器换成一个单二进制、几百 MB 内存就能跑的轻量服务。它卖的是**对托管密码库的完全控制权**，代价是你自己当运维。

## ⭐ 项目亮点（差异化）

1. **协议兼容而非代码复用**：客户端加密、官方 App 不改一行就能连；服务端只存密文。这让它同时拿到「官方客户端体验」和「自托管数据主权」，是它压倒同类自托管密码库的根本原因。
2. **资源占用是数量级差异**：SelfHost Atlas 2026-11-09 实测首启空闲内存约 **7MB**，最低 256MB RAM；官方 Bitwarden 自托管最低 2GB、推荐 4GB + SQL Server。Rust 单二进制 vs C#/.NET 多容器栈的差距直接反映在部署门槛上（难度 1/5 vs 3/5）。
3. **三数据库后端可切换**：SQLite / MySQL / PostgreSQL 通过 feature 编译，迁移在建池前跑完；SQLite 默认注入 `PRAGMA busy_timeout=5000; PRAGMA synchronous=NORMAL;`，可用 `DATABASE_CONN_INIT` 覆盖。
4. **异步取消不会污染连接池**：`DbConn::drop` 会在 `spawn_blocking` 里对未关闭事务显式 `ROLLBACK` 再归还连接——这是高并发下极容易写错、而常规报告几乎不会提到的一处硬核工程细节。
5. **把 Argon2id 调参做成 CLI 子命令**：`vaultwarden hash` 支持 OWASP 与 Bitwarden 两套预设，并打印实际耗时；`vaultwarden backup` 一条命令走 `db::backup_sqlite()`。运维能力被编译进主程序，不依赖外部脚本。

## 🏗️ 核心架构

```
官方 Bitwarden 客户端（Web / iOS / Android / Desktop / CLI / 浏览器扩展）
        │  Bitwarden Client API（端到端加密发生在客户端）
        ▼
Rocket 0.5 HTTP 层   src/api/{identity,admin,notifications,icons,web}.rs
        │                      src/api/core/{ciphers,organizations,sends,two_factor/*}.rs
        ▼
业务模型层           src/db/models/*（cipher / user / organization / device / event …）
        ▼
DB 抽象层            src/db/mod.rs：自定义 r2d2 Manager + Semaphore + spawn_blocking + 事务回滚
        ▼
SQLite / MySQL / PostgreSQL（编译期 feature 开关；启动前自动 migration）
```

**设计哲学**：把「协议兼容」当硬约束，把「部署轻」当第一优先级，于是所有复杂度都压进 `src/db` 和 `src/api/core`；不引入消息队列、不拆分微服务，通知走 `notifications.rs` 的长连接/push。代价是**上游 Bitwarden 客户端 API 一变就要追**（Issue #7945「Upstream sync to 1.37.5 needs manual resolution」就是这个成本的具体形态）。

`launch_rocket` 里还有一个显眼的防御：只有 `unsafe_test_mode` 编译的二进制才会挂载 `/test/seeder`，并在启动时打印长警告「This build has `unsafe_test_mode`: its test seeder at /test/seeder creates accounts without any checks」（`src/main.rs:572-576`）——**把危险构建态变成运行时可见的告示**，值得所有带测试后门的服务借鉴。

## 💡 应用场景与启发（重点）

- **场景①｜个人/家庭自托管**：把全家密码从云托管搬回自家小主机或树莓派，继续用官方 App，不付 Premium 的组织功能费用。这是社区最主流的用法。
- **场景②｜小团队共享库**：组织/集合/分组/策略/事件日志都在，但没有 SAML SSO / SCIM（官方自托管才有）。SelfHost Atlas 的判据很直接：**需要厂商支持、SAML 或 SCIM 就别选它**。
- **可借鉴模式 A｜"第二实现"的兼容策略**：Vaultwarden 证明，只要协议边界足够清晰（客户端加密 + 明确 API），用另一种语言重写服务端是可行的；做兼容实现时，把**一致性测试挂在真实官方客户端上**比自造规范更重要——Issue #8009（Chrome 扩展 2026.11.0 显示空库）、#7937（桌面端首次登录失败）说明这条链路永远在动。
- **可借鉴模式 B｜异步请求取消时的资源归还**：`DbConn::drop` 的模式（记录 `transaction_open` → `spawn_blocking` 重入 runtime 拿锁 → `ROLLBACK` → 再 drop permit）可以直接搬到任何「async 表层 + 同步连接池」的 Rust/Go 服务里。核心教训：**被取消的 request 不能把开着事务的连接还给池子**。
- **可借鉴模式 C｜危险开关必须自报家门**：测试专用构建启动时打警告，比在文档里写「别用于生产」有效得多。
- **不适合**：不愿维护 HTTPS/备份/补丁的人；需要合规审计证书或厂商 SLA 的组织；依赖 passkey 登录的团队（iTechGuides 在 "Where it doesn't" 明确写 "Passkey login support unavailable"，虽然同页事实栏写 "Yes"，**该来源自身矛盾，落地前须实测**）。

## 🧠 源码深度解读（克制代码量）

### 1. 连接归还：取消的请求不能带着事务回池（`src/db/mod.rs:148-181`）

```rust
impl Drop for DbConn {
  fn drop(&mut self) {
    let conn = Arc::clone(&self.conn);
    let permit = self.permit.take();
    let transaction_open = self.transaction_open.load(Ordering::Acquire);
    tokio::task::spawn_blocking(move || {
      let mut conn = tokio::runtime::Handle::current().block_on(conn.lock_owned());
      if let Some(mut conn) = conn.take() {
        if transaction_open {                       // 显式回滚，否则污染池
          if let Err(e) = conn.batch_execute("ROLLBACK") { error!("Failed to roll back ..."); }
        }
        drop(conn);
      }
      drop(permit);                                  // 连接先还，permit 后放
    });
  }
}
```

**为什么必须在 `spawn_blocking`**：`PooledConnection` 是同步阻塞资源，不能留在 async fn 的栈上跨 await；于是先移到 blocking 线程，再『重入』Tokio runtime 用 `block_on` 取 owned mutex。这种线程边界是 Rocket async + Diesel sync 混搭的必然产物，也是这个项目最值得抄的一段。

### 2. Argon2id 双预设（`src/main.rs:140-175`）

```rust
if preset.as_deref() == Some("owasp") {
    argon2_params.m_cost(19456); t_cost(2); p_cost(1);   // OWASP 最小建议
} else {
    argon2_params.m_cost(65540); t_cost(3); p_cost(4);   // Bitwarden 默认（更重）
}
let salt = crypto::get_random_bytes::<32>();
let hash = argon2.hash_password_with_salt(password.as_bytes(), &salt);
println!("ADMIN_TOKEN='{hash}' … took {:?}", argon2_timer.elapsed());
```

**解读**：默认沿用 Bitwarden 的 64MB×3×4，明显比 OWASP 底线保守；CLI 还把生成耗时打出来，让用户自己判断机器扛不扛得住。**Issue #7966（2026-11-15，OPEN）指出反向调整有坑**：已存在用户的 KDF 迭代只会升不会降（`kdf_upgrade only increases`），所以 `PASSWORD_ITERATIONS` 调低后老用户不生效——调参前必须理解这个单向性。

### 3. 标识符合法性与熵预算（`src/crypto.rs`）

```rust
pub fn generate_send_file_id() -> String { generate_id::<32>() }   // 256 bit，全局可见
pub fn generate_attachment_id() -> AttachmentId { AttachmentId(generate_id::<10>()) } // 80 bit，cipher 内
pub fn generate_api_key() -> String { get_random_string_alphanum(30) } // ~178 bit，对齐 upstream
pub fn ct_eq<T,U>(a:T,b:U)->bool { a.as_ref().ct_eq(b.as_ref()).into() } // 常量时间比较
```

**设计意图**：按 ID 的暴露范围分配熵，而不是一律 256 bit；注释里直接写「Upstream uses 30 chars, which is ~178 bits」——这是兼容实现少见的**明确对齐上游安全参数**的证据。同时 `hmac_sign` 仍用 `HMAC_SHA1_FOR_LEGACY_USE_ONLY`，说明为了兼容旧客户端保留了历史算法，技术债被显式命名而非隐藏。

### 4. URL 猜库类型：防止拼错悄悄建空库（`src/db/mod.rs:290-308`）

无 scheme 的裸路径只在**文件已存在**时才认作 SQLite，否则直接报错并要求显式 `sqlite://`。这条注释写得很直白：防止配置笔误或引号问题静默创建一个空数据库——对密码库来说，「空库但能启动」比「启动失败」危险得多。

## 📐 架构决策与设计哲学

- **AGPL-3.0 是选择不是意外**：单二进制、可自托管、防止他人拿去改闭源售卖，和 GNU 系自托管软件一脉相承；代价是企业二次分发受限（OSS Alternatives 也把这点列为落地风险）。
- **官方不提供客户端**：Vaultwarden 只做服务端 + 打包 web-vault 静态资源，所有客户端仍是 Bitwarden 官方的；这既是兼容红利也是单点依赖。
- **安全责任全部下沉给运维**：Discourse / Matrix / Discussions 是主要支持渠道，没有工单系统。多个评测反复强调「你是这个最敏感服务的系统管理员」。

## 🌐 全网口碑画像（每条均有真实链接）

1. [SelfHost Atlas — Bitwarden vs Vaultwarden](https://selfhostatlas.com/compare/vaultwarden-vs-bitwarden)（2026-11-09 核对）：判定 "Pick Vaultwarden"，实测空闲内存 ~7MB，最低 256MB vs 2GB，难度 1/5 vs 3/5；但明确「若需厂商支持、SAML SSO 或 SCIM，选官方」。
2. [iTechGuides Vaultwarden Review 2026](https://www.itechguides.com/vps-hosting/vaultwarden)（facts checked 2026-09-20）：编辑评分 **7.4/10**，排名密码管理第 18/90；"Where it wins" 列组织/集合/附件/MFA，"Where it doesn't" 列 passkey 登录不可用、运维自负、非官方实现。同页 passkey 事实栏与结论矛盾，引用时须注意。
3. [InstaPods — 5 Best Self-Hosted Password Managers 2026](https://instapods.com/blog/best-self-hosted-password-managers)：指出格局变化——Bitwarden **lite** 于 2025-12 出 beta，单镜像 200MB、支持 SQLite/PostgreSQL/MySQL，但官方明说 "intended for personal use and home-labs, not for use in business contexts"；对 homelab 而言，Vaultwarden 剩下的差异主要是许可证与组织功能。
4. [The Software Scout — Best Self-Hosted Password Manager 2026](https://thesoftwarescout.com/best-self-hosted-password-manager-2026-top-picks-and-how-to-run-one)：给 Vaultwarden "Best for Most Self-Hosters"，但用整段讲风险原话：「If your server goes down and you have no backup, you can lose access to every password at once」，并直言不接受维护 HTTPS/备份/补丁的人应选择托管服务。
5. [OSS Alternatives — Vaultwarden Review](https://www.ossalternatives.org/vaultwarden)：诚实标注 "This section reflects the README and wiki; we did not deploy Vaultwarden"；指出完整备份需要**数据库 + 附件 + config.json + RSA keys 四块**，其中 keys/config 本身含密钥必须加密保存；也点出 1.32.1 起内置 backup 命令。
6. [Issue #7966（OPEN，2026-11-15）](https://github.com/dani-garcia/vaultwarden/issues/7966)：`PASSWORD_ITERATIONS` 降低对已有用户无效，KDF 升级是单向的——调参前必读。
7. [Issue #8009（CLOSED）](https://github.com/dani-garcia/vaultwarden/issues/8009)：Bitwarden Chrome 扩展 2026.11.0 出现空库、自动填充失效——「协议兼容」需要持续追赶上游客户端。
8. [Issue #7954（CLOSED）](https://github.com/dani-garcia/vaultwarden/issues/7954)：Microsoft 365 全局故障期间，新设备邮件被阻断导致用户被锁在库外——自托管的认证链路仍依赖外部邮件服务。
9. [Issue #7977（CLOSED）](https://github.com/dani-garcia/vaultwarden/issues/7977)：用户询问 Bitwarden 自托管 nginx 补丁（CVE-2026-123007 / CVE-2026-123633）是否影响 Vaultwarden——上游 CVE 的传导路径是社区高频疑问。

## ⚔️ 竞品对比 + 核心研判

| 维度 | Vaultwarden | Bitwarden 官方自托管 | Bitwarden lite | Passbolt | KeePassXC + 同步 |
|---|---|---|---|---|---|
| 服务端 | Rust 单二进制 | C#/.NET + SQL Server 多容器 | 单镜像（200MB） | PHP + MariaDB | 无服务端 |
| 客户端 | 官方 Bitwarden 全家桶 | 同左 | 同左 | 自有扩展为主 | 桌面为主 |
| 内存门槛 | 256MB（实测空闲 ~7MB） | 2GB 起、推荐 4GB | 200MB | 中等 | 极低 |
| 组织/SAML/SCIM | 组织有，SAML/SCIM 无 | 全有 | 官方限定个人/homelab | 团队共享强 | 无 |
| 合规/厂商 SLA | ❌ | ✅ | ❌ | Pro 版部分 | ❌ |
| 运维责任 | 全部自负 | 官方安装包辅助 | 自负 | 自负 | 只管一个文件 |

**核心研判**

- ✅ **不可替代的价值**：在「想要 Bitwarden 客户端 + 不想跑 SQL Server」这个象限里几乎没有对手。协议兼容 + 极低资源占用 + 组织功能免费，构成它 71.9k⭐ 的护城河。
- ⚠️ **真实风险**：① 运维责任不可外包——HTTPS、备份（四件套）、补丁、邮件可达性任何一环断了都可能锁死自己；② 上游客户端迭代带来的兼容性抖动（#8009/#7937/#7945）；③ KDF 参数单向升级（#7966）；④ Bitwarden lite 正在吃掉它在 homelab 的资源优势，差异化逐渐收敛到许可证与组织功能。
- 🔮 **趋势判断**：成熟期、仍在活跃维护（2026-11-30 有 push，1.37.5 于 11-01 发布）。不会衰退，但「轻量」这个卖点会被官方 lite 稀释；长期价值更多来自**生态位（AGPL + 组织功能免费）**而非性能。

## 📂 关键文件路径速查

| 路径 | 作用 |
|---|---|
| `src/main.rs` | 启动流程、Argon2id 双预设 hash 子命令、backup 子命令、Rocket 配置、`unsafe_test_mode` 警告（572-576） |
| `src/db/mod.rs` | 自定义 r2d2 Manager、`DbConn::drop` 事务回滚（148-181）、迁移与建池（193-232）、SQLite PRAGMA（313-330）、URL 类型判定（290-308） |
| `src/config.rs` | 全量配置定义与校验（98KB，环境变量/config.json 双入口） |
| `src/crypto.rs` | PBKDF2-SHA256、HMAC-SHA1 兼容、常量时间比较、ID 熵预算 |
| `src/api/core/ciphers.rs` | 密码条目 CRUD 主战场（112KB，协议兼容最复杂的部分） |
| `src/api/core/two_factor/` | 2FA 实现矩阵：authenticator / email / duo / duo_oidc / webauthn / yubikey |
| `src/api/admin.rs` / `src/api/notifications.rs` | 管理后台与实时通知 |
| `src/db/schema.rs` / `migrations/` | 表结构与三数据库迁移脚本 |

## ⭐ 三条关键发现

1. **它真正的工程亮点在 `DbConn::drop`**：async 请求被取消时强制 `ROLLBACK` 再还连接，避免「半截事务」污染池子。这段在 README 里完全没有，却是高并发下正确性的关键。
2. **密码学参数的选择是「兼容 + 保守」而非「最新」**：Argon2id 默认用 Bitwarden 的 64MB×3×4（比 OWASP 底线更重），但 HMAC 仍保留 SHA-1 legacy，API key 长度明确对齐上游 30 字符≈178bit——兼容实现的取舍被写进代码注释。
3. **最大风险不是软件缺陷而是运维模型**：完整备份是 DB+附件+config.json+RSA keys 四件套，且 keys/config 本身是秘密；多个第三方评测一致要求「先做恢复演练再存全家密码」，这比选哪个密码管理器更关键。

## 🧪 研究方法与数据来源

- GitHub API：仓库元数据、`git/trees`、读取 `src/main.rs` / `src/config.rs` / `src/db/mod.rs` / `src/crypto.rs` / `src/api/core/ciphers.rs`，Issue #7966/#8009/#7954/#7977。
- 外部：iTechGuides、SelfHost Atlas、InstaPods、The Software Scout、OSS Alternatives（均附真实链接，矛盾之处如实标注）。
- 全程未执行仓库代码；所有引用均给出真实文件路径与行号。
