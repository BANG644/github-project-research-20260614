# 🔬 SenhorH/tab-labeler — 全方位深度调研

> 调研日期：2026-12-02（全文重写自 2026-10-03 旧稿）｜Stars：151｜Forks：10｜Open Issues：1｜语言：TypeScript（Manifest V3）｜许可：MIT｜创建：2026-06-02｜最近推送：2026-06-02｜默认分支：main
>
> 数据来源：GitHub API 实读 `src/lib/labelStorage.ts`（157 行）、`src/content/index.ts`（200 行）、`src/background/index.ts`（32 行）、`src/lib/messages.ts`、`public/manifest.json`；外部口碑取自 maxrave.dev 深度长评、芝士博客中文评测、Git 技术博客，竞品 Tab Renamer / Tablabel（Chrome 商店）。**未执行仓库任何代码。**
>
> ⚠️ 星标口径说明：本次 GitHub API 实时读数为 **151⭐**，部分第三方博客写 514/549⭐（抓取时间不同或计数口径差异），以 API 实时值为准。这是一个刚诞生一天就完成所有核心提交的"小而完整"项目。

## 📌 一句话定位

一个 **Manifest V3 浏览器扩展**：在本地给混乱的标签页重命名、加 emoji 前缀、随时重置——无后端、无账号、无遥测、无跨设备同步，标签名只存在你自己机器的 `browser.storage.local` 里。它解决的是一个被大厂"标签分组/垂直标签"忽略的具体痛点：**五个标签都叫 "Settings"，我想按自己的任务模型给它们起名**。

## ⭐ 项目亮点（差异化）

1. **真正的"产品范围克制"**：只做一件事——给当前标签改名。没有工作区、没有云同步、没有 AI 总结、没有第二层浏览器 UI。maxrave.dev 长评专门盛赞这种"picks one very real pain point, handles the messy edge cases, and avoids loading the solution with infrastructure it does not need"。
2. **SPA 标题重应用（体验信任的关键）**：现代 Web App（Slack/Linear/后台系统） constantly 改写 `document.title`，天真的改名工具标签名一刷新就丢；它用**双层 MutationObserver** 监听 title 元素及其被替换的情况，页面改标题后自动把本地标签重新盖回去。
3. **运行时类型守卫防御脏数据**：从 storage 读回的标签要过 `isTabLabel()`（`tabId` 必须是整数、`label` 必须是字符串…），再 `normalizeStoredLabels()` 用 `Object.entries().filter()` 清洗——这是本地存储被污染/旧版本数据残留时的稳健做法，多数小扩展不会做。
4. **消息协议有类型收口**：`src/lib/messages.ts` 定义 `isExtensionMessage()` 类型守卫 + `MESSAGE_TYPES` 常量，popup / content / background 三方通信都先校验再处理，避免"任意 postMessage 都能触发动作"。
5. **完整工程规范**：`labelStorage.test.ts` 单元测试、`eslint.config.js`、`docs/manual-testing.md` 手动 QA 清单、GitHub Actions CI、三条 Issue 模板——151⭐ 的小项目却把"可维护"做满了。

## 🏗️ 核心架构

```
Manifest V3 扩展（Chromium：Chrome / Edge / Brave）
├─ public/manifest.json         MV3 元数据；权限仅 storage + tabs；content_scripts 匹配 http(s)
├─ src/popup/main.ts            弹窗 UI：改名/重置/emoji 预设/已命名列表/一键清空
├─ src/content/index.ts         注入页面：改写 document.title + 双层 MutationObserver 防 SPA 覆盖
├─ src/background/index.ts      service worker：CONTENT_READY 时回传标签；tabs.onRemoved 清理
├─ src/lib/labelStorage.ts      存储层：类型守卫 + 规范化 + CRUD（webextension-polyfill）
├─ src/lib/messages.ts          消息协议：MESSAGE_TYPES + isExtensionMessage() 守卫
└─ docs/manual-testing.md       人工 QA 清单
```

通信链路：content script 启动 → 发 `CONTENT_READY` → background 用 `sender.tab.id` 查 storage 回传 `label` → content 应用 `document.title`；popup 改名经 `APPLY_LABEL` 消息下发 → content 更新标题并挂观察者。

## 🧠 应用场景与启发

- **多标签重度用户**：一个窗口开十几个 Notion / 后台页 / 报表，默认标题千篇一律，改完名"扫一眼就定位"。芝士博客给出副业/多客户、查资料临时书签等具体场景。
- **"语言问题先于存储问题"的产品洞察**：maxrave.dev 指出，标签过载往往是"语义缺失"而非"保存不够"——用户缺的不是又一个工作区抽象，而是"按自己任务模型命名"的能力。这是小而美工具成立的底层逻辑。
- **可迁移的工程范式**：① 运行时类型守卫清洗 localStorage（任何本地存储都适用）；② 双层 MutationObserver 应对"宿主会自己改 DOM"的扩展/脚本场景；③ 消息协议收口（类型守卫 + 常量）防误触发。
- **local-first 是这类工具的正确默认**：标签语义是情境化、临时的，天然属于"当前机器 + 当前会话"，不必制造第二份"浏览历史真相源"。

## 🔍 源码深度解读（真实引用）

### 1. `src/content/index.ts:104-142` — 双层 MutationObserver 对抗 SPA

```ts
const ensureTitleElement = (): HTMLTitleElement => {
  const existingTitle = document.querySelector("title");
  if (existingTitle) return existingTitle;
  const titleElement = document.createElement("title");   // SPA 可能整个移除 <title>
  titleElement.textContent = document.title;
  document.head.append(titleElement);
  return titleElement;
};
const observeTitleChanges = () => {
  const titleElement = ensureTitleElement();
  if (observedTitleElement === titleElement) return;
  titleObserver?.disconnect();
  observedTitleElement = titleElement;
  titleObserver = new MutationObserver(handleTitleMutation);
  titleObserver.observe(titleElement, { childList: true, characterData: true, subtree: true });
};
const observeTitleElementReplacement = () => {
  const headObserver = new MutationObserver(() => { observeTitleChanges(); handleTitleMutation(); });
  headObserver.observe(document.head, { childList: true });
};
```

第一层观察 `<title>` 自身的文本/子节点变化；第二层观察 `<head>` 以应对 SPA 把整个 `<title>` 删掉重建（此时第一层观察者失效，靠 head 变化重新绑定）——这是"能长期留住标签名"的核心，也是 README 一句"handles SPA title changes"背后真正的工程量。

### 2. `src/content/index.ts:82-99` — `isApplyingTitle` 防回环 + 微任务让位

```ts
if (isApplyingTitle) return;              // 自己写 title 触发的 mutation 不再处理，防无限回环
if (!activeLabel) { naturalTitle = document.title; return; }
const desiredTitle = formatTitle(activeLabel);
if (document.title !== desiredTitle) {
  naturalTitle = document.title;          // 记住页面"自然标题"，重置时用
  window.setTimeout(() => {
    if (activeLabel) writeTitle(desiredTitle);
  }, 0);                                  // 让位一个事件循环，避免和 SPA 自身写 title 打架
}
```

`setTimeout(..., 0)` 不是多余：SPA 常在同步代码里连写几次 title，若立刻覆盖会被后续写入冲掉；延后一个 tick 再盖，稳定性高得多。

### 3. `src/lib/labelStorage.ts:56-79` — 类型守卫清洗存储数据

```ts
const isTabLabel = (value: unknown): value is TabLabel =>
  typeof value === "object" && value !== null &&
  typeof (value as TabLabel).tabId === "number" &&
  Number.isInteger((value as TabLabel).tabId) && /* ...label/prefix 校验 */;
const normalizeStoredLabels = (value: unknown): TabLabelMap =>
  Object.fromEntries(
    Object.entries(value as object).filter(([, label]) => isTabLabel(label))
  ) as TabLabelMap;
```

配合 `getDefaultStorage()` 在 `browser.storage.local` 不可用时直接抛错（而非静默降级），错误暴露得早。`normalizeLabelText()` 用 `trim().replace(/\s+/g, " ")` 归一空白，`formatTabTitle()` 再拼 emoji 前缀——输入清洗集中在 lib 层。

### 4. `src/background/index.ts` — service worker 的两件事

```ts
browser.runtime.onMessage.addListener(async (message, sender) => {
  if (!isExtensionMessage(message)) return undefined;
  if (message.type !== MESSAGE_TYPES.CONTENT_READY) return undefined;
  const tabId = sender.tab?.id;
  if (typeof tabId !== "number") return { label: null };
  const label = await getLabel(tabId);
  return { label: label ?? null };
});
browser.tabs.onRemoved.addListener((tabId) => { void removeLabel(tabId); });
```

用 `sender.tab.id`（而非消息体里的 id）作为标签主键——防止伪造消息查别人的标签；关闭标签即清理存储，避免标签名无限累积。`onInstalled` 里留了空监听"Keeps the service worker active as the project grows"，是 MV3 service worker 存活策略的占位。

## 🌐 全网口碑画像

- **[maxrave.dev 深度长评（英文）](https://www.maxrave.dev/articles/tab-labeler-turns-chaotic-browser-tabs-into-a-tiny-local-workflow-layer)**：核心评价是"product scope discipline"——它把标签过载看作"语言问题"而非"存储问题"；特别点名 SPA handling 是"把可用 demo 和能长期装着的工具区分开"的细节；local-first 被评价为"既保护隐私，又保持心智模型干净（不构建第二份浏览历史真相源）"。
- **[芝士博客（中文）](https://www.zsj888.com/blog/1049.html)**：定位"多标签党效率翻倍的神器"，给出多客户并行、查资料临时书签等场景；明确"不上传任何数据、完全免费开源"。
- **[Git 技术博客](https://www.git.edu.kg/posts/2026-06-04-senhorh-tab-labeler)**：记录 2026-06-02 一天的提交序列（PNG 图标修复、CI、权限与隐私文档、存储单测、动态标题处理），并称"514⭐、创建以来快速增长"。
- **竞品参照**：Chrome 商店 `Tab Renamer` 支持跨重启持久 + 右键菜单但无分组视图；`Tablabel` 走"域名级标签 + 自动建颜色分组 + 导出导入"，但免费版限 7 个标签、Pro 收费——反衬 tab-labeler 的"无账号、无额度、全免费"。
- 数据不可用：无权威性能 benchmark；无第三方可复现的用户留存数据。

## ⚔️ 竞品对比

| 维度 | tab-labeler | Tab Renamer（商店） | Tablabel（商店 Pro） | Toby / Workona |
|---|---|---|---|---|
| 核心 | 本地改名 + emoji 预设 | 改名 + 右键 + 快捷键 | 域名级标签 + 颜色分组 | 标签工作区/收藏 |
| 持久化 | 会话内（标签开着） | 跨浏览器重启 | 跨设备（导出导入） | 云端同步 |
| SPA 标题重应用 | ✅ 双层 Observer | ✅ 宣称 sticks | ✅ 宣称 | 不适用 |
| 账号/额度 | ❌ 无 | ❌ 无 | ⚠️ 免费限 7 个 | ✅ 需账号 |
| 代码可见性 | ✅ MIT 全源码 | ✅ 开源声明 | ❌ | 部分闭源 |
| 体量/成熟度 | 151⭐，单日完成核心 | 商店插件 | 123 用户 | 成熟产品 |

**研判**：在"改名"这一窄功能上，tab-labeler 的差异化不是功能多，而是**工程质量与克制**：类型守卫、双层 Observer、消息收口、单测 QA 全齐。vs 商店竞品，它赢在"无额度、源码透明、SPA 处理扎实"；输在"无跨重启持久、无跨设备、无颜色分组"。

## 🎯 核心研判

1. **教科书级"范围克制"样本**：151⭐、一天写完，但每个边缘情况（SPA 改标题、脏存储、消息伪造、标签关闭清理）都有代码兜底——"小"不等于"糙"，这是它值得被调研的唯一理由，也是最有价值的启发。
2. **SPA 处理是真正的技术护城河**：双层 MutationObserver + `isApplyingTitle` 防回环 + `setTimeout(0)` 让位，这三行组合同类"改名插件"里极少见，是长期可用的基础。
3. **当前局限要如实看**：star 数很低（API 151）、创建时间短、无跨重启持久（标签关了就没了）、无 Firefox 适配——适合当"参考实现/自己装机小工具"，不适合作为团队级标签方案。
4. **一句话定位它**：一个把"改名"这件小事做到工程完整的 Manifest V3 范本，读它的成本（约 400 行核心代码）远低于从它学到的扩展开发范式价值。

## 📂 关键文件路径速查

- `public/manifest.json` — MV3 元数据、最小权限（storage + tabs）、content_scripts 匹配规则、Alt+Shift+L 快捷键
- `src/content/index.ts` — 标题改写核心：双层 MutationObserver / `isApplyingTitle` / `setTimeout(0)` / 穿透与重置
- `src/lib/labelStorage.ts` — 存储层：类型守卫 `isTabLabel` / `normalizeStoredLabels` / CRUD / IndexedDB 无关
- `src/lib/messages.ts` — 消息协议：`MESSAGE_TYPES` + `isExtensionMessage()` 守卫
- `src/background/index.ts` — service worker：`CONTENT_READY` 回传标签、`tabs.onRemoved` 清理
- `src/popup/main.ts` + `src/popup/styles.css` — 弹窗 UI 与样式
- `src/lib/labelStorage.test.ts` — 存储层单元测试
- `docs/manual-testing.md` — 人工 QA 清单
- `CHANGELOG.md` / `CONTRIBUTING.md` / `.github/workflows/ci.yml` — 版本与工程规范
