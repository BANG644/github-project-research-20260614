# 🔬 smicallef/spiderfoot — OSINT 自动化的"数据联邦 + 规则引擎"范本，但开源版已被收购方弃养

> **调研日期**：2026-12-03 ｜ **星标**：25,192 ⭐（forks 4,208 ｜ open issues 425 ｜ 语言 Python ｜ MIT ｜ 主分支 master 最后 push **2026-04-13** ）
> **调研性质**：旧账重写（#332）。旧稿口碑零外链、源码仅骨架示意；本版补一手源码 + 收购/弃养证据 + 竞品横评。

## 一、项目定位（一句话）

把 200+ 个 OSINT 数据源（DNS、证书透明日志、WHOIS、泄露库、Shodan、Tor…）通过"模块即插件 + 事件总线"编织成自动化侦察流水线，再用 YAML 关联规则把原始观测升级为威胁结论；MIT 开源、CLI/Web 双界面，是 Maltego 的自动化开源替代——但需清醒认识其开源版已停止活跃维护。

## 二、项目亮点（差异化）

1. **真正的模块联邦**：源码树里 `modules/sfp_*.py` 实有 **233 个模块文件**，多数免 API key；一个模块产出事件喂给下一个，形成 feed-each-other 的 DAG。
2. **声明式关联引擎**：`correlations/*.yaml` 37+ 条规则（如 `cloud_bucket_open`/`vulnerability_critical`/`outlier_webserver`），5 种分析方法（exact/regex/both_collections/match_all_to_first_collection/…），支持 netaddr 网段匹配。
3. **关联规则的"只分析不采集"边界**：`correlations/README.md` 明确写"rules analyze scan data, they don't collect data from targets"——采集与分析职责分离。
4. **事件即数据血缘**：每个 `SpiderFootEvent` 带 confidence/visibility/risk 三维评分 + sourceEventHash 链，能回溯某个结论由哪些原始观测推出。
5. **老牌可信**：2012 年至今、OSINT 圈事实标准之一，有商业版 HX（攻击面监控/多用户）反哺。

## 三、核心架构（克制骨架）

```
sf.py / sfcli.py / sfwebui.py       # 三个入口（Web/CLI/UI）
sflib.py / sfscan.py                # 老入口 + 扫描编排
spiderfoot/
├── event.py        # SpiderFootEvent：三维评分 + 事件哈希链
├── plugin.py       # SpiderFootPlugin：模块生命周期契约
├── correlation.py  # SpiderFootCorrelator：YAML 规则引擎（38KB）
├── threadpool.py   # 并发调度
├── db.py           # SQLite 存储
└── target.py       # 目标类型（IP/域名/邮箱/BTC/…）
modules/sfp_*.py                    # 233 个情报模块
correlations/*.yaml                 # 37+ 关联规则
```

## 四、应用场景与启发（重点章节）

- **红队/渗透前置侦察、蓝队攻击面自查**：一条命令 `python3 sf.py -s example.com -m sfp_dnsresolve,sfp_portscan_tcp` 就能跑通"采集→关联→结论"闭环；`headless + REST API` 模式适合定时扫描把结果喂进 dashboard（Heunify 实测推荐）。
- **最有借鉴价值的架构思想**：*"数据源联邦 + 事件驱动模块图 + 声明式关联规则"* 这套三层结构，可原样迁移到任何"多源数据融合→洞察"系统（威胁情报、供应链风险、舆情聚合）。把"采集什么"和"什么是风险"分开——模块负责采，YAML 规则负责判——业务专家改规则不用碰 Python 代码。
- **规则即策略的工程约束**：关联引擎对规则做严格 schema 校验（`mandatory_components = meta/collections/headline`），且有"第一个 collection 不能对 data 用 regex""按模块名 collection 不支持 regex"这类防呆检查——写规则踩坑时在加载期就报错，而不是跑一半静默漏报。
- **⚠️ 现实约束**：项目 2022 年被 Intel 471 收购，WhoisXML API 的 2025 评测直言"GitHub 版两年未更新、20+ PR 待合并、100+ issue 待处理，开源部分基本被放弃"（与本次抓取的 425 open issue、master 最后 push 2026-04-13 相互印证）。**建议把它当架构教科书 + 轻量自托管侦察器，不要押注它持续演进。**

## 五、源码深度解读（3 个核心模块）

### 1. `spiderfoot/correlation.py` — YAML 规则如何变成结论

```python
mandatory_components = ["meta", "collections", "headline"]
components = {
    "meta":      {"strict": ["name", "description", "risk"]},
    "collections": {"strict": ["collect"]},
    "aggregation": {"strict": ["field"]},
    "analysis":  {"strict": ["method"], "optional": ["field","maximum_percent","noisy_percent",
                                                      "minimum","maximum","must_be_unique","match_method"]},
}
def analyze_events(self, rule, buckets):
    if rule['method'] == "both_collections": ...
```

独家细节：`load` 期用 `yaml.safe_load` 逐条解析并对 malformed rule 抛 `SyntaxError`；`analyze_events` 支持 `both_collections` 等 5 种匹配法，IP 匹配用 `netaddr.IPAddress(event_data) in netaddr.IPNetwork(r)` 做网段包含；`must_be_unique` 参数用于"跨多个来源都报恶意才算"这类去重逻辑。规则自带 `rawYaml` 字段保留原文，便于 UI 展示。

### 2. `spiderfoot/event.py` — 事件对象的三维评分与血缘

```python
class SpiderFootEvent():
    # confidence / visibility / risk 各 0-100；hash = SHA256 或 "ROOT"
    def __init__(self, eventType, data, module, sourceEvent):
        self._generated = time.time()
        self.confidence = 100; self.visibility = 100; self.risk = 0
        self.sourceEvent = sourceEvent
        self.__id = f"{eventType}{generated}{module}{random.SystemRandom().randint(0,99999999)}"
```

`confidence`（数据可信度）/`visibility`（多公开）/`risk`（风险高低）三个正交维度，让关联规则可按"高风险 + 高可信"组合出结论；`sourceEvent` 引用链可回溯到根事件。这是"把证据强度结构化"的简洁实现。

### 3. 一条真实规则 `correlations/open_port_version.yaml` — 从 banner 到"暴露的旧版本"

```yaml
collections:
  - collect:
      - {method: exact, field: type, value: TCP_PORT_OPEN_BANNER}
      - {method: regex, field: data, value: ".*[0-9]\\.[0-9].*"}   # 含版本号
      - {method: regex, field: data, value: "not .*Mime-Version.*"} # 排除 HTTP 噪音
      - {method: regex, field: data, value: "not .*HTTP/1.*"}
aggregation: {field: data}
headline: "Software version revealed on open port: {data}"
```

README 里的真实扫描示例：一条 `SSH-2.0-OpenSSH_7.2p2 Ubuntu...` banner 被该规则命中并报 `open_port_version` 结论——"端口横幅泄露软件版本"这样一个原本要人工看日志的判断，被 10 行 YAML 自动化了。

## 六、全网口碑（5 个独立信源 + 一手观察）

- **WhoisXML API《[16 款最佳免费 OSINT 工具](https://www.whoisxmlapi.com/blog/best-free-osint-tools-zh)》（2025）**：收录 SpiderFoot 但给出关键警告——"GitHub 版两年未更新、20+ PR 待合并、100+ issue 待处理；2022 年被 Intel 471 收购后开源部分基本被放弃"。这是本次研判的核心外部证据。
- **Heunify《[7 款 OSINT 工具横评](https://heunify.com/content/product/top-7-open-source-intelligence-tools-compared-features-apis-and-real-world-lessons)》（实战派长文）**：定位 SpiderFoot 为 "set-and-forget recon"，headless + REST API 是杀手锏（给示例 `POST /api/scan/new` + `X-API-KEY`），适合定时扫描喂 dashboard；但明确"没有图形关系图"（Maltego 才是关系映射金标准）。
- **CN-SEC《[2025 顶级 OSINT 工具](https://cn-sec.com/archives/3978463.html)》**：列为"100+ 来源自动汇总、生成风险报告"的免费工具，属国内安全圈常规定位。
- **Medium 作者自述《[Lessons learned from my 10-year open-source project](https://medium.com/@micallst/lessons-learned-from-my-10-year-open-source-project-4a4c8c2b4f64)》**（被 WhoisXML 引用）：作者本人复盘十年维护经验，侧面印证项目的长期投入与后期困境。
- **一手 GitHub 状态（2026-12-03 抓取）**：425 个 open issue；最近 issue 列表被 `@oswetu`、`Просмотр`、`idk if` 等 spam 灌水；master 最后 push 2026-04-13——活跃度与外部"弃养"判断一致。功能层面仍有真实用户诉求（模块数据源失效、API key 依赖），但维护响应已迟缓。

## 七、竞品对比 + 核心研判

| 维度 | SpiderFoot | Maltego | theHarvester | Recon-ng | Amass |
|---|---|---|---|---|---|
| 定位 | 全自动侦察引擎 | 关系图分析金标准 | 快速枚举 | 模块化 OSINT 框架 | DNS/资产测绘 |
| 数据源 | 233 模块联邦 | 100+ 连接器（免费受限） | 搜索引擎为主 | 插件 | 主动+被动 DNS |
| 关联规则 | ✅ 37+ YAML 可写 | 交互式图谱 | ❌ | 部分 | ❌ |
| 自动化/API | ✅ headless+REST | CTAS 付费自动化 | CLI 脚本 | CLI 脚本 | JSON API |
| 维护状态 | ⚠️ 开源版停滞 | 活跃（商业驱动） | 活跃 | 活跃 | 活跃（OWASP/Cisco） |

**核心研判**：
- ✅ **架构价值 > 产品价值**：*"模块即插件 + 事件总线 + 声明式关联规则"* 是值得反复读的设计范本，尤其"规则只分析不采集""加载期 schema 校验"两条，做数据融合平台可直接借鉴。
- ⚠️ **不要押注活跃度**：被 Intel 471 收购后的开源版近乎弃养（425 issue、最后 push 2026-04-13、外部评测一致）；生产依赖需评估 fork 自维护成本，关键数据源失效可能无人修。
- 🎯 **选型**：需要"设置好就后台跑的自动化侦察"→ 可用其 headless；需要"交互式关系深度分析"→ Maltego；需要"活跃维护的资产测绘"→ Amass；需要"快速邮件/子域枚举"→ theHarvester。

## 八、关键文件路径速查

- `spiderfoot/correlation.py` — 关联引擎（38KB，schema 校验 + 5 种分析方法）
- `spiderfoot/event.py` — SpiderFootEvent 三维评分与事件血缘
- `spiderfoot/plugin.py` — 模块生命周期契约（SpiderFootPlugin）
- `spiderfoot/threadpool.py` — 并发调度
- `correlations/README.md` — 规则语法权威文档（含真实扫描示例）
- `correlations/open_port_version.yaml` — 规则样例（banner→旧版本暴露）
- `modules/sfp_*.py` — 233 个情报模块
- `sf.py` / `sfcli.py` / `sfwebui.py` — Web/CLI/UI 入口
- GitHub：https://github.com/smicallef/spiderfoot
