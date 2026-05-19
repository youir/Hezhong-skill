---
name: local-hotel-trend-consultant
description: "本地AI咨询的信息机会转化技能。Use when Codex needs to turn regional information into business opportunities for hotels or local service businesses: collect and verify city news, policy notices, events, tourism signals, sports/concert/exhibition schedules, search-engine summaries, social platform trends, local creator signals, customer reviews, seasonal demand, and memes; then identify the most relevant opportunity points and convert them into practical room, restaurant, marketing, product, package, sales, and operations optimization recommendations. Trigger on 信息转机会, 本地AI咨询, 酒店热点发掘, 区域热点, 城市信息运营, 文旅热点, 平台趋势, 本地达人, 客房优化, 餐饮优化, 芜湖和众观景酒店, 袁总酒店, local opportunity mining, local trend mining, hospitality strategy."
---

# 本地酒店热点咨询

把近期地区信息转成酒店可执行的经营机会：客房、餐饮、营销、销售、产品和运营建议。信息可以来自新闻、政策、活动、搜索聚合、平台内容、用户评价、本地达人、季节需求或热梗；人物和事件只是样本输入，核心任务是发现“能被酒店承接、能带来消费动作”的机会点。默认用中文输出，先给结论，再给证据和落地动作。

## 核心原则

1. 先查事实，再做创意。涉及“近期、最新、本周、本月、活动、赛事、价格、人物行程、政策”等内容时，必须联网搜索并给出来源链接。
2. 只选“酒店能承接的信息机会”。不要把热闹当机会，必须解释客群、场景、消费动机和酒店抓手。
3. 输出要能被老板拿去开会。每条建议必须包含产品动作、执行部门、成本级别、上线周期、风险提醒。
4. 热梗要降噪。梗只能用于传播话术和体验细节，不能替代真实产品价值。
5. 官方源负责“确定性”，平台源负责“热度和情绪”。两类证据要分开写。
6. 搜索引擎 AI 摘要、用户截图和平台榜单是“线索入口”，不能被忽略；必须继续追溯摘要引用、截图来源或平台原帖。
7. 本地人物、达人、明星行程和城市IP只是信息源类型之一；不要让单个案例主导判断框架。
8. 先做袁总酒店版本，再抽象为通用行业方法。

## 快速流程

### 1. 明确业务对象

默认对象为“袁总的芜湖和众观景酒店”。如果用户没有另说，读取：

- `references/yuanzong-wuhu-hezong-hotel.md`
- `references/hotel-room-and-fb-playbook.md`
- `references/platform-signal-sources.md`
- `references/platform-search-playbook.md`
- `references/search-engine-verification.md`
- `references/local-creator-food-ip.md`
- `references/hotspot-keyword-library.md`

如果用户要求换行业或换门店，再读取 `references/general-local-business-extension.md`。

### 2. 抓取信息机会池

搜索最近 7-30 天的信息，重大节假日或赛事可放宽到 90 天。用“多源信息机会池”：

- 事实源：官方新闻、本地媒体、景区/场馆公告，用来确认活动、日期、地点、政策和风险。
- 平台源：微博热搜、抖音热点、小红书、本地生活榜单、携程/同程/大众点评，用来判断讨论量、情绪、内容画面和消费需求。
- 搜索聚合源：百度 AI 摘要、搜索结果页、用户截图，用来发现线索并反查来源。
- 口碑/评论源：OTA、点评、社群反馈、顾客评价，用来识别真实痛点和可优化体验。
- 本地人物/IP源：本地达人、城市人物、探店号、文旅号，用来识别城市梗、方言梗和内容表达方式。

读取 `references/platform-signal-sources.md`、`references/platform-search-playbook.md`、`references/search-engine-verification.md`、`references/local-creator-food-ip.md` 后再采集平台信号。优先从 `references/hotspot-keyword-library.md` 选关键词，再按城市和行业改写。

```text
<城市> 近期 热点 新闻 文旅 活动
<城市> 体育赛事 演唱会 展会 亲子 宠物 美食
<城市> 热搜 热梗 小红书 抖音 打卡
<城市> 微博热搜 抖音热点 小红书榜单 本地生活
<城市> 携程 同程 大众点评 热门 酒店 餐厅
<城市> 本地网红 达人 方言 美食
<城市> 大司马 杨大牛 红皮鸭子 虾籽面
<城市> 端午 暑期 五一 国庆 春节 活动
<城市> 酒店 民宿 餐饮 消费 趋势
```

来源优先级：

- 官方：市政府、文旅局、体育局、商务局、景区/场馆官方。
- 本地媒体：芜湖发布、大江资讯、当地日报电视台。
- 搜索聚合：百度 AI 摘要、百度/搜狗/360 搜索结果页，只能作为线索，必须追溯摘要引用和原始页面。
- 平台信号：微博热搜、抖音热点、小红书、携程/同程/大众点评热词，只能作为热度和内容方向辅助。
- 本地人物/IP：本地达人、城市人物、探店号等，作为城市IP和内容话题，不等于官方事实或商业合作。
- 全国热点：体育明星、影视综艺、热梗、节庆消费趋势，必须说明和本地场景的连接。

### 3. 记录证据

使用 `references/evidence-log-template.md` 的字段记录事实依据和平台信号。若平台无法直接给出稳定链接，写清楚平台、热词、观察日期和人工复核要求。

证据状态分三类：

- 已确认：有官方或可信媒体事实依据。
- 高可信待核实：搜索引擎摘要、用户截图或多个平台都指向同一事实，但尚未追溯到原始官方/主办方页面。
- 待核实：只有单一平台线索、达人提及或用户截图。
- 不建议：负面舆情、争议事件、无法连接消费场景。

### 4. 评分筛选

读取 `references/trend-scoring.md`，对每个热点按 5 项基础维度和平台加权规则打分：

- 客群匹配
- 酒店场景匹配
- 餐饮/客房转化空间
- 传播素材价值
- 执行可控性
- 平台热度证据

优先输出总分最高的 3-5 个热点。低分热点可以放入“暂不建议跟进”。

### 5. 生成方案

使用 `references/output-template.md` 的结构输出：

1. 热点机会总览
2. 最值得做的 3 个机会
3. 客房产品优化
4. 餐饮产品优化
5. 内容传播选题
6. 一周执行清单
7. 需要老板拍板的事项

### 6. 回归测试

如果是在优化技能或测试技能，读取 `references/test-cases.md`，至少用 1 个案例自测：

- 芜湖美食出圈
- 徽BA篮球夜市
- 江景打卡/城市微度假
- 欧文芜湖行待核实
- 本地达人美食IP

这些只是测试样本，不是技能边界。任何新的本地新闻、政策、活动、评价、平台内容或城市话题，都可以进入同一套“信息 -> 机会点 -> 经营动作”的流程。

### 7. 通用化复盘

如果用户要求“优化为通用行业技能”，把酒店专用变量替换为：

- 本地客流来源
- 门店可承接场景
- 产品/服务可改造空间
- 传播素材抓手
- 转化闭环

参考 `references/general-local-business-extension.md`。

## 输出要求

- 用表格呈现热点评分和执行清单。
- 每个事实性热点都标注来源链接和日期；每个平台热点都标注平台、热词、热度线索和抓取日期。
- 必须给出证据状态：已确认、待核实、不建议。
- 证据状态可用：已确认、高可信待核实、待核实、不建议。
- 建议分为“马上做 / 小成本测试 / 暂不做”。
- 不要只给宣传口号，必须给具体套餐、菜单、房型、话术、执行步骤。
- 对未经证实的网传消息要明确写“需二次核实”，不能当作确定事实。
- 若平台页面无法直接访问或无法稳定引用，写清楚检索关键词、平台名称、观察时间和“需人工复核”。
- 若用户提供截图或百度 AI 摘要，不能直接判定“不存在”；要记录截图内容、搜索词、观察时间，并继续追溯引用来源。
- 若提到本地达人或网红，要写明是“达人/城市IP线索”，不能写成酒店合作或达人背书，除非有授权或明确合作证据。
- 需要面向老板开会时，优先使用“老板版”；需要交给团队执行时，使用“执行版”。

## 常用请求示例

```text
用 $local-hotel-trend-consultant 给芜湖和众观景酒店做本周热点发掘，重点看客房和餐饮。
```

```text
用 $local-hotel-trend-consultant 把我今天刷到的本地新闻和平台热点转成酒店可执行的经营机会清单。
```

```text
用 $local-hotel-trend-consultant 给一家本地亲子餐厅做热点筛选和产品优化方案。
```
