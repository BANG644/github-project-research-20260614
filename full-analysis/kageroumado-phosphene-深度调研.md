# 🔬 kageroumado/phosphene — 全方位深度调研

> 调研日期：2026-11-30 ｜ 类型：旧账重写（原报告 2026-06-19 为纯元数据推断，无源码、无口碑）
> 数据口径：GitHub API 实时抓取（2026-11-30）+ 源码实读 + 全网第三方检索

## 📌 一句话定位

**把用户自己的 MP4/MOV 视频，塞进 macOS 系统设置 → 墙纸的原生选择器里，和苹果官方 Aerials 并列；靠的是逆向苹果私有 `WallpaperExtensionKit`。**

> 核心研判：这不是"又一个盖在桌面上的视频播放器"，而是一个**寄生在系统 WallpaperAgent 进程里的壁纸扩展**——退出 App 后播放照常，锁屏/休眠/多显示器全走苹果原生生命周期。价值在"原生级集成"，风险也在"地基是私有 API，苹果一个大版本就能让它失效"。

## ✨ 项目亮点（3-5 条差异化）

1. **逆向接入系统壁纸管道，而非自建播放器**：视频出现在 System Settings → Wallpaper 自己的 collection 里，由 macOS 负责实际指派，播放跑在独立的 `WallpaperAgent` 进程里——退出 Phosphene 照样播放（[memedata/Show HN](http://www.memedata.com/post/119902)）。
2. **帧精准无隙循环**：不用 `AVPlayerLayer`（在远程 `CAContext` 里会静默失败），而是手动驱动 `AVSampleBufferDisplayLayer`，跨循环递增 PTS 偏移保持时间线单调，做到无 flush、无卡顿。
3. **`PlaybackPolicy` 状态收敛器**：把温控、电池、是否插电、Game Mode、窗口遮挡、用户暂停等多路输入，收敛成 `full/reduced/minimal/paused` 四档；"1080p@30 变体"只是建议，最终永远选当前策略允许的最高档。
4. **Wallpaper Engine 壁纸转视频**：Steam Workshop 订阅的 WE 动态壁纸（经 Sevoflurane/CrossOver/Whisky 跑 Windows Steam），可一键转成循环视频——这是把 Windows 生态几十万动态壁纸搬进 macOS 的桥。
5. **隐私计数 opt-in + 可自证**：菜单只问一次是否计入统计，每天一次匿名 check-in（版本/芯片/内存/近7天使用天数/显示器数，绝不含看了哪些视频），关闭时请求删除已上传数据，字段全部公开在 Digoxin reference。

## 🏗️ 项目全景 / 核心架构

| 维度 | 数据（2026-11-30 抓取） |
|---|---|
| Stars / Forks | **957 ⭐** / 37 forks |
| 语言 / 许可 | Swift / MIT |
| 创建 / 最近推送 | 2026-05-20 / 2026-11-28 |
| Open issues | 3 |
| 版本 | v1.11.6（近 5 连发 v1.11.x） |
| 系统要求 | macOS 26+（Tahoe）、Apple Silicon 或 Intel；构建需 Xcode 17+/Swift 6 |
| 源码规模 | tree 199 条目 / 132 个 .swift 文件 |

**双进程架构**（来自 `REFERENCE.md` 实读）：

```
Phosphene.app (菜单栏, 非沙盒)          PhospheneExtension.appex (宿主: WallpaperAgent, 沙盒)
• 视频库管理 / 元数据                     • XPC handler (acquire/update/invalidate/snapshot)
• HEVC 低清变体转码                       • AVSampleBufferDisplayLayer 渲染
• 偏好设置                                • 电源/温控监控 + Snapshot 生成
         │  Darwin notification           │
         └────────────▶ 共享沙盒容器 ◀────┘
              ~/Library/Containers/glass.kagerou.phosphene.extension/Data/Documents/
              (视频库 + variants + WallpaperPrefs.plist + BMP snapshot 缓存)
```

**存储模型的反直觉设计**：菜单栏 App 是**非沙盒**的，扩展是**沙盒**的；App 直接把视频库写进扩展的沙盒容器（不是 App Group container），再用 Darwin notification 通知变化。这是一个刻意记录的契约——App 唯一职责就是填充扩展读取的目录。

## 💡 应用场景与启发

- **给同类需求的思路**：任何"想让第三方内容出现在操作系统原生 UI 里"的需求（输入法皮肤、系统小组件、快捷指令动作），Phosphene 展示了"逆向私有 extension point + 反射解析 XPC 类型"这条高风险高回报路线，以及它必须配套的降级/自愈设计。
- **远程 CAContext 渲染的坑**：`AVPlayerLayer` 在远程 CAContext 中静默失败——这个教训对做 macOS 屏保、登录窗口、投屏叠加层的开发者直接可复用：改用手动 `AVSampleBufferDisplayLayer` + PTS 偏移。
- **不可信元数据的路径安全**：`PathSafety.swift` 给了一个教科书级模板（见源码段），任何"按外部 ID 建目录"的工具都能直接抄。
- **适用**：macOS Tahoe 用户、想研究逆向/私有 API 的开发者、Wallpaper Engine 壁纸收藏者。
- **不适用**：需要长期稳定（系统升级即可能失效）、企业批量部署、看重电池续航且不愿折腾 private API 的场景。

## 🔍 源码深度解读（3 个核心模块）

**① `PhospheneExtension.swift` / `REFERENCE.md`：私有框架运行时加载 + XPC 反射**
关键不是代码量，而是三个"不得不"的 hack（REFERENCE.md:36-51 实读）：
- `dlopen` 运行时加载 `WallpaperExtensionKit.framework`，向系统注册为壁纸 provider；
- 苹果的 `WallpaperCreationRequestXPC` 等请求类型不在任何公开 SDK 头里 → 用 Swift `Mirror` 反射读字段，苹果改字段名就会精准断裂；
- `WallpaperSnapshotXPC` swizzle：系统快照编码器检查 `type(of: coder) == NSXPCCoder.self`，但真实 coder 是子类；不做运行时 swizzle，快照静默编码为空，锁屏切换时变灰屏。

**② `Phosphene/VideoRenderer`（REFERENCE.md:40）+ `PathSafety.swift:5-32`**
渲染：一个 `AVAssetReader` 读当前循环、一个预加载下一个，PTS 偏移跨循环递增——无 flush 的无缝循环。路径安全则是三层白名单：
```swift
static func isValidEntryID(_ id: String) -> Bool { UUID(uuidString: id) != nil }  // 只接受 UUID，天然挡 ../ 和绝对路径
static func isSafeComponent(_ name: String) -> Bool { /* 拒 / \ . .. 控制字符, 且 lastPathComponent == name */ }
static func contained(_ child: URL, in base: URL) -> Bool {  // 解析符号链接后再比前缀
    let b = base.standardizedFileURL.resolvingSymlinksInPath().path
    let c = child.standardizedFileURL.resolvingSymlinksInPath().path
    return c == b || c.hasPrefix(b + "/")
}
```
最后一道 `contained` 在"任何由不可信元数据派生出的文件系统操作"前把关——典型的 fail-closed 设计。

**③ `Phosphene/OcclusionMonitor.swift` + `PhospheneManager.swift`：遮挡检测与服务编排**
`OcclusionMonitor` 检测所有显示器是否被窗口完全遮盖，全遮则暂停渲染；`PhospheneManager`（@MainActor @Observable 单例）编排 `launchAtLogin`（ServiceManagement）、`autoUpdate`（SilentUpdates）、`WallpaperPrefsService`、`WorkshopLibrary`，并对 launch-at-login 失败做事务回滚（`launchAtLogin = !desired`）。REFERENCE.md:88-92 还记录了一个自愈机制：系统 `WallpaperAgent` 因快速切换视频会 state desync（苹果侧 bug），Phosphene 检测到就自动重启 agent，菜单也提供手动 "Restart Wallpaper Agent"。

## 🌐 社区口碑画像（真实外链 + 一手 Issue）

| 来源 | 关键观点 |
|---|---|
| [IC Now 中文深度分析](https://ic.work/article/phosphene-open-source-apple-wallpaperextensionkit-video-wall) | "视频壁纸不稀奇，苹果的门禁才是重点"；能力很原生、地基很不原生，适合高级用户折腾，不是可放心长期依赖的稳定消费品 |
| [Show HN / memedata 全文](http://www.memedata.com/post/119902) | 逐条复述 gapless looping / power-aware policy / mirror-based XPC；明确警告 private framework 随 OS 大版本可能失效 |
| [TechPlanet 深度报道](https://techplanet.today/votes/show/post/2477088) | 独家背景：作者原本做**商业产品**，因竞品已足够成熟、追赶不划算而转开源；项目由 Claude Opus 4.6/4.7 协同开发，AI 自主摸索逆向方案数小时 |
| [小羿软件站](https://xiaoyi.vc/phosphene.html) | 中文功能盘点，强调"与系统原生壁纸体系深度融合" |
| [beige.party Mastodon 讨论](https://beige.party/tags/wallpaperextensionkit) | 开发者社区评价：`dlopen` 挂私有框架在系统级应用里非常罕见，电源感知策略实用 |

**一手 Issue 信号**（按评论数排序，实时抓取）：#44/#42 Light/Dark 壁纸对与 HDR 转换（已实现并 closed）、#31 从 Aerial 切换后预览失效、#27 System Settings 选不中壁纸、#2 休眠恢复后灰/黑屏、#1 双显示器互相串壁纸、#38 镜像断开后卡在 AirPlay 分辨率、#46 Lock Screen 缓停（open）。这些几乎全是**私有 API 与系统集成的边界问题**，印证研判——功能完成度高，但脆弱点集中在苹果侧状态机。

## ⚔️ 竞品对比

| 方案 | 系统集成 | 私有 API 风险 | 电源治理 | 锁屏支持 | 来源 |
|---|---|---|---|---|---|
| **phosphene** | 原生系统壁纸选择器 | 高（dlopen+Mirror） | PlaybackPolicy 四档 | ✅ 含淡入淡出 | 本项目 |
| Wallpaper Engine（Windows） | 独立 App 浮层 | 无（官方生态） | 有 | 另说 | 生态成熟 |
| macOS 自带 Aerials | 原生 | 无（苹果自家） | 有 | ✅ | 苹果 |
| 自建 AVPlayer 浮层脚本 | 盖在桌面上 | 低 | 要自己写 | ❌ | 通用做法 |

## 🎯 核心研判

**优势**：原生级集成是真正护城河（不是播放器而是系统壁纸 provider）；无隙循环、电源策略、遮挡暂停、Light/Dark 壁纸对、HDR 转 SDR 工程完成度高；MIT + 计数 opt-in .score 可信度加分。

**风险（按严重度）**：① 私有 API 依赖——`dlopen` + Mirror 反射 + snapshot swizzle，macOS 大版本更新即可能失效（项目自己只敢标 macOS 26+）；② 系统侧 `WallpaperAgent` state desync 导致灰屏/串壁纸，只能重启 agent 规避；③ 商业前景——作者因竞品成熟放弃收费转开源，bus factor 集中于单人；④ 957 星仍属小众，长期维护不确定。

**结论**：把它当"逆向 + 系统集成的学习样本 + 愿意折腾的高级用户工具"，不要当"稳定消费品"。对做同类系统级集成的团队，它的方法论价值（反射解析 + fail-closed 路径安全 + 状态收敛 + 自愈重启）远高于它作为壁纸工具本身。

## 📂 关键文件路径速查

| 文件 | 用途 |
|---|---|
| `REFERENCE.md` | 架构/存储契约/私有 API quirks/故障排查（本报告最主要一手来源） |
| `Phosphene/VideoDeploymentService.swift` (34KB) | 视频部署/变体生成 |
| `Phosphene/PhospheneManager.swift` | @MainActor 单例，服务编排与偏好回滚 |
| `Phosphene/OcclusionMonitor.swift` | 遮挡检测与暂停 |
| `Phosphene/PathSafety.swift` | 不可信路径三层白名单 |
| `Phosphene/SetWallpaperIntent.swift` | 系统壁纸指派意图 |
| `Phosphene/SidecarDisplay.swift` | 副屏处理 |
| `WALLPAPER-ENGINE.md` | WE 壁纸转换保留/丢弃清单 |
| `README.zh-CN.md` | 中文文档 |

## 🔗 参考来源

- GitHub: https://github.com/kageroumado/phosphene ｜ 官网下载: https://kagerou.glass/get/phosphene
- IC Now: https://ic.work/article/phosphene-open-source-apple-wallpaperextensionkit-video-wall
- Show HN 全文: http://www.memedata.com/post/119902
- TechPlanet: https://techplanet.today/votes/show/post/2477088
- 小羿: https://xiaoyi.vc/phosphene.html ｜ Mastodon: https://beige.party/tags/wallpaperextensionkit
