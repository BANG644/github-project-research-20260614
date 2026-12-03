# RustDesk 深度调研

> 调研日期：2026-12-04 ｜ Star：133,027（原报告 120,559，已过时）｜ 协议：AGPL-3.0 ｜ Rust 核心 + Flutter UI ｜ 默认分支：master ｜ Open Issues：231 ｜ 官网：rustdesk.com

## 一、项目定位（一句话）

用 Rust 从零重写的开源远程桌面，TeamViewer / AnyDesk 的自托管替代品——P2P 直连优先、中继可自建、端到端加密、全平台覆盖；但 2026 年多个 CVE 与"公共服务器强制登录"事件说明：**它是"给了你数据主权工具"而非"替你承担安全责任的产品"**。

## 二、项目亮点（差异化，开篇呈现）

1. **完全自托管 + 开箱即用**：官方免费 rendezvous(hbbs)/relay(hbbr) 可直接用，也能 Docker 一键自建；官方明确提示公共服务器仅供演示测试、生产应自建。
2. **真正全平台**：Windows / macOS / Linux / iOS / Android / Web 统一覆盖，Rust 核心 + Flutter UI；社区还在推 HarmonyOS 移植（Issue #16779）。
3. **全链路自研能力库**：编解码（VP8/VP9/AV1 软解 + H264/H265 硬解）、屏幕捕获、键鼠注入、剪贴板、文件传输全部在 `libs/` 自研，不依赖任何闭源组件。
4. **细粒度服务拆分**：audio/clipboard/input/video/display 各自独立 service 与连接，故障与权限边界清晰——高特权操作隔离的可复用范本。
5. **⚠️ 信任面是真实决策变量**：公共中继节点地理位置争议、团队身份不透明、被诈骗滥用曾主动下架 Android 版、2026 年多个 CVE——技术价值与信任包袱并存，不是"免费就好"的替代。

## 三、核心架构（克制代码量）

README 的 "File Structure" 是权威映射：

- **`libs/`（Rust 能力库）**：`hbb_common`（编解码/config/TCP·UDP wrapper/protobuf/文件传输，公共底座）、`scrap`（屏幕捕获）、`enigo`（平台键鼠）、`clipboard`（跨平台剪贴板）、`virtual_display`/`remote_printer`/`portable`。
- **`src/`（Rust 核心）**：`core_main.rs`（Flutter 共用启动入口）、`client.rs`（发起连接）、**`rendezvous_mediator.rs`（信令/打洞/中继协商）**、`server/`（audio/clipboard/input/video/display 服务）、`flutter.rs`/`flutter_ffi.rs`（FFI 桥）。
- **`flutter/`**：跨端 UI（Dart）。

**连接模型**：`rendezvous_mediator` 先连 hbbs 做信令与 TCP 打洞，优先 P2P 直连，失败回落 hbbr 中继；传输层端到端加密。关键设计是"把网络可达性收敛到单一模块"，上层服务只面对已建立的连接。

## 四、应用场景与启发（重点）

- **典型场景**：远程办公、IT 运维、工业设备维护、无公网 IP 设备访问；尤其适合"受控端数量大但登录频次低"的运维团队（AnyDesk 按受控端收费，RustDesk 不限制）。
- **启发 1：高特权能力拆独立可审计服务**。屏幕捕获、输入注入、剪贴板都是高敏感操作，各自持有独立连接与 service，便于权限边界与故障隔离——任何"需要操控本机"的 Agent/工具都值得借鉴。
- **启发 2：把"网络可达性"做成可替换决策点**。自建中继与公共中继可切换，hbbs/hbbr 地址与 Key 可硬编码进定制客户端（`rustdesk-host=...,key=...` 文件名），把运维策略从代码里解耦。
- **启发 3：开源的代价是安全运营责任转移**。自托管拿到数据主权，但同时承接 OS 补丁、服务端升级、CVE 跟踪、应急响应——没有专职安全运维的团队，这部分隐性成本半年内可能超过 SaaS 溢价。

## 五、源码深度解读（2 个核心模块）

**1. `src/rendezvous_mediator.rs` —— 被报告遗漏的"中继请求边界"安全设计**
```rust
// 对端在 punch 回复里报告的中继服务器：RequestRelay 会原样回显一次
// 源码注释明确：这只约束"请求能把本端送到哪里"，并不认证请求本身
static REPORTED_RELAYS: Mutex<VecDeque<(String, Instant)>> = Mutex::new(VecDeque::new());
const MAX_REPORTED_RELAYS: usize = 32;
const REPORTED_RELAY_TTL: Duration = Duration::from_secs(600);   // 10 分钟后失效
// WebRTC 洪水防护：answerer 上限 16、ICE 去重窗口 256、待处理 ICE 64
const MAX_WEBRTC_ANSWERERS: usize = 16;
const ICE_DEDUP_WINDOW: usize = 256;
```
要点：① 对端上报的中继地址有**容量上限 32 + TTL 600s**，配置里删掉的中继不再被接受；② 源码直说"does not authenticate the request"——这是**limits（限制滥用面）而非 authentication（身份认证）**，别把它误读成安全认证；③ WebRTC 路径对"伪造 TCP punch 每个消耗一次 connect"的攻击面设了 answerer 16 的硬顶，是 2026 类 CVE 防护的针对性设计。

**2. `src/core_main.rs` —— 跨 UI 后端复用的启动抽象**
```rust
#[cfg(not(any(target_os = "android", target_os = "ios")))]
pub fn core_main() -> Option<Vec<String>> {
    if !crate::common::global_init() { return None; }  // 初始化失败不启动 GUI
    crate::load_custom_client();                       // 加载定制客户端
    #[cfg(windows)]
    if !crate::platform::windows::bootstrap() { return None; }
    // ... flutter_args / is_elevate / is_run_as_system 解析
}
```
`Option` 返回表达"是否继续启动 GUI"，平台差异全用 `#[cfg(...)]` 条件编译隔离——这是 Rust 跨平台核心 + 多 UI 后端复用的关键抽象。

## 六、全网口碑（5 源，含真实外链）

- **CIOAge 企业选型对比**（[原文](https://www.cioage.com/article/856720.html)）：RustDesk 开源透明但合规需自担——缺乏国密/等保认证，2026 年披露多个 CVE（CVE-2026-73108 未认证并发 TCP 内存耗尽 DoS、CVE-2026-76840 Windows 剪贴板重定向堆溢出、CVE-2026-57850 服务端未强制会话授权范围），受监管行业需自行完成合规改造。
- **AnyDesk 站深度评测**（[原文](https://anydesk.st/2026%e5%b9%b4%e5%bc%80%e6%ba%90%e8%bf%9c%e7%a8%8b%e6%8e%a7%e5%88%b6%e8%83%bd%e5%ae%8c%e5%85%a8%e6%9b%bf%e4%bb%a3%e4%bb%98%e8%b4%b9%e7%89%88%e5%90%97%ef%bc%9fanydesk-vs-rustdesk-%e6%b7%b1%e5%ba%a6/)）：虽是竞品方文章但点出真实风险——2026 Q1 CVE-2026-30792（sync.rs 配置合并缺乏真实性校验，可 MitM 篡改 API 响应持久化恶意配置）、CVE-2026-30790（服务端越权绕过）；企业需具备追踪 CVE 并跟进升级 1.4.6+ 的能力。
- **TechWeb 安全成本盘点**（[原文](http://prnews.techweb.com.cn/qiyenews/archives/423299.html)）：第三方安全审计发现 RCE 与安全通道绕过集群、部分"live-proven"；明确结论"把 RustDesk 当免费安全方案是危险误读——它转移的是成本不是消除成本"，只建议给有 Linux/网络运维能力且数据不出自有基础设施是硬合规要求的团队。
- **今日头条自建实测**（[原文](https://m.toutiao.com/article/7706838334366319104)）：官方公共中继因持续扫描/僵尸网络滥用已要求登录，提示里写明"公共服务器仅供演示测试、勿用于生产"；自建后不强制登录、数据私有；Key 是必配项，连接密码+访问码双重验证。
- **腾讯云开发者社区**（[原文](https://developer.cloud.tencent.com/article/2791393)）：UU 远程收费后自建 RustDesk 的实操——hbbs 用 21115/21116(TCP+UDP)/21118，hbbr 用 21117/21119；公共链路速度看运气、注册信息存别人机器。
- **一手 Issue**：[#5609 "waiting for image" issues（88 评论，长期痛点）](https://github.com/rustdesk/rustdesk/issues/5609)、[#14709 Windows 1.4.6 破坏 iOS/Android 文本输入（38 评论）](https://github.com/rustdesk/rustdesk/issues/14709)、[#16470 内置 MCP server 让 AI Agent 控制远程会话](https://github.com/rustdesk/rustdesk/issues/16470)（社区正在把 RustDesk 变成 agent 可控的执行端）。

## 七、竞品对比 + 核心研判

| 维度 | RustDesk | TeamViewer | AnyDesk | RDP | moonlight/sunshine |
|---|---|---|---|---|---|
| 开源 | ✅ AGPL-3.0 | ❌ | ❌ | ⚠️ 微软生态 | ✅ |
| 自托管中继 | ✅ | ❌ | ❌ | ✅需网关 | ✅ |
| 全平台 | ✅ | ✅ | ✅ | ⚠️ Win 主导 | ⚠️ 游戏串流 |
| 端到端加密 | ✅ | ✅ | ✅ | ⚠️ 需 VPN | ✅ |
| 受控端计费 | 不限制 | 按端收费 | 按端收费 | 系统自带 | 不限 |
| 安全责任 | 用户自担 | 厂商 SLA | 厂商 SLA | 微软 | 用户自担 |

**核心研判**：①技术价值高、自托管可控性无可替代，是隐私诉求下的最佳开源 TeamViewer 替代；②**"默认配置"信任成本偏高**——公共中继与团队透明度争议 + 强制登录 + 诈骗滥用历史，生产环境自建 hbbs/hbbr 是必选项而非可选项；③自托管的隐性成本是安全运营能力转移，无专职运维团队应谨慎；④源码里 relay 请求"限制但不认证"的设计提醒：理解开源安全模型要读到实现层，README 的"端到端加密"不等于所有控制面消息都经过认证。

## 八、关键文件路径速查

| 路径 | 作用 |
|---|---|
| `src/core_main.rs` | Flutter/Sciter 共用启动入口，`Option` 控制是否启 GUI |
| `src/rendezvous_mediator.rs` | hbbs 信令、打洞、relay 上报边界（MAX 32/TTL 600s/WebRTC 防护） |
| `src/client.rs` | 发起对端连接 |
| `src/server/` | audio/clipboard/input/video/display 独立服务 |
| `libs/hbb_common` | 编解码 + protobuf + 传输 + 文件传输底座 |
| `libs/scrap` / `libs/enigo` / `libs/clipboard` | 屏幕捕获 / 键鼠 / 剪贴板 |
| `docs/SECURITY.md` | 漏洞上报入口（info@rustdesk.com，无 bug bounty） |
| `flutter/` | 跨端 UI（Dart） |
