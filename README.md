# Hezhong Skill

本仓库是一个 Codex Skill：`local-hotel-trend-consultant`。

它面向芜湖和众观景酒店的本地 AI 咨询场景，核心能力是把地区信息转成经营机会。输入可以是城市新闻、政策通知、文旅活动、体育/演出/展会、百度 AI 摘要/搜索结果页、微博热搜、抖音热点、小红书、本地生活榜单、顾客评价、本地达人/城市IP或热梗；输出是酒店客房、餐饮、内容传播、销售和运营优化建议。

## 适用场景

- 给芜湖和众观景酒店做每周热点发掘。
- 把用户刷到的新闻、活动、平台趋势或本地话题转成客房、餐饮、内容和销售方案。
- 区分官方事实、搜索聚合线索、平台信号和本地达人线索。
- 将人物、赛事、网红、美食等案例作为信息输入，而不是技能边界。
- 先做酒店版本，再扩展到餐饮、景区、零售、培训等本地生活行业。

## 使用方式

把本仓库放入 Codex skills 目录，或复制到：

```text
C:\Users\admin\.codex\skills\local-hotel-trend-consultant
```

然后用类似提示触发：

```text
用 $local-hotel-trend-consultant 给芜湖和众观景酒店做本周热点发掘，重点看客房和餐饮。
```

```text
用 $local-hotel-trend-consultant 把我今天刷到的本地新闻和平台热点转成酒店可执行的经营机会清单。
```

## 文件结构

| 文件 | 用途 |
|---|---|
| `SKILL.md` | 技能主流程和触发说明 |
| `agents/openai.yaml` | Codex UI 元信息 |
| `references/platform-search-playbook.md` | 微博、抖音、小红书、本地生活平台搜索 SOP |
| `references/search-engine-verification.md` | 百度 AI 摘要、搜索结果页、用户截图核实规则 |
| `references/local-creator-food-ip.md` | 杨大牛、大司马等本地达人和芜湖美食IP借势规则 |
| `references/evidence-log-template.md` | 事实依据和平台信号记录模板 |
| `references/trend-scoring.md` | 热点评分和决策分层 |
| `references/output-template.md` | 老板版/执行版输出模板 |
| `references/test-cases.md` | 回归测试案例 |

## 证据分级

| 状态 | 用法 |
|---|---|
| 已确认 | 有官方、主办方或可信媒体来源，可以进入明确方案 |
| 高可信待核实 | 百度 AI 摘要、用户截图或多平台一致，但未追到官方源，可做预案和小成本预热 |
| 待核实 | 单一平台、达人提及或用户口述，只做观察和内容备选 |
| 不建议 | 负面、争议、无消费场景，不做商业借势 |

## 维护原则

- 不把平台传闻写成确定事实。
- 不暗示酒店和明星、达人、赛事存在合作，除非有明确授权或官方证据。
- 每次重大修改后，用 `references/test-cases.md` 至少跑一个案例回归测试。
