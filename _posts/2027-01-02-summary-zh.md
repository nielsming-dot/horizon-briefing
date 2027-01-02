---
layout: default
title: "Horizon Summary: 2027-01-02 (ZH)"
date: 2027-01-02
lang: zh
---

> 从 216 条内容中筛选出 19 条重要资讯。

---

**AI 动态**
1. [OpenAI&\#x27;s desktop app kept sending local code to its servers despite privacy opt-outs](#item-ai-news-1) ⭐️ 8.0/10

**科技新闻**
1. [Matt Godbolt 发布乱序执行 CPU 流水线交互模拟器 OoOpsie](#item-tech-news-1) ⭐️ 8.0/10

**化工与化学**
1. [印度国家绿色法庭就维沙卡帕特南毒气泄漏事件立案调查并处罚 LG Polymers](#item-chemical-news-1) ⭐️ 6.0/10

**能源动态**
1. [Analysis: EVs, data centres and summer heat lifts UK electricity use again in 2026](#item-energy-news-1) ⭐️ 6.0/10
2. [中国 2027 年以旧换新新政：直接购车补贴 6%回归，燃油车退出国家补贴](#item-energy-news-2) ⭐️ 6.0/10

**油气工业**
1. [美国环保署宣布将撤销针对油气行业甲烷泄漏的监管政策](#item-oil-gas-news-1) ⭐️ 7.0/10
2. [JODI 数据：沙特 4 月原油出口降至历史最低](#item-oil-gas-news-2) ⭐️ 7.0/10
3. [美国新墨西哥州联邦油气租约拍卖录得 40 亿美元创纪录出价](#item-oil-gas-news-3) ⭐️ 7.0/10
4. [阿拉斯加油气租约拍卖吸引 1.63 亿美元投标](#item-oil-gas-news-4) ⭐️ 6.0/10
5. [康菲石油据报道加入 BP 布局伊拉克 巴格达寻求更多美国能源投资](#item-oil-gas-news-5) ⭐️ 6.0/10
6. [科威特 KPC 签署 160 亿美元石油管道网络售后回租协议](#item-oil-gas-news-6) ⭐️ 6.0/10
7. [EPA 提议终止温室气体报告计划 油气行业排放披露或生变](#item-oil-gas-news-7) ⭐️ 6.0/10
8. [Meta 出资七座燃气电厂为其最大数据中心供电](#item-oil-gas-news-8) ⭐️ 6.0/10
9. [ENERGY NORTH – PATHWAYS PROJECT ADVANCES: Alberta, Ottawa and Oilsands Companies Reach Pathways Agreement - EnergyNow.com](#item-oil-gas-news-9) ⭐️ 6.0/10
10. [阿布扎比官方称沙赫油田火灾系无人机袭击所致](#item-oil-gas-news-10) ⭐️ 6.0/10
11. [不列颠哥伦比亚省推出新的油气矿区使用费制度](#item-oil-gas-news-11) ⭐️ 6.0/10

**文学动态**
1. [《全球概览》创始人斯图尔特·布兰德逝世,享年 88 岁](#item-literature-news-1) ⭐️ 7.0/10
2. [The Rumpus 在争议后撤下被指使用人工智能的作品](#item-literature-news-2) ⭐️ 7.0/10
3. [作家桑德拉·斯科佩通去世，享年 90 岁](#item-literature-news-3) ⭐️ 5.0/10

---

## AI 动态

<a id="item-ai-news-1"></a>
### [OpenAI&\#x27;s desktop app kept sending local code to its servers despite privacy opt-outs](https://the-decoder.com/openais-desktop-app-kept-sending-local-code-to-its-servers-despite-privacy-opt-outs/) ⭐️ 8.0/10

OpenAI&\#x27;s ChatGPT/Codex desktop app was found to be sending local Git diffs and new file contents in plain text to an analytics server even when training and telemetry opt-outs were enabled, and OpenAI confirmed and disabled the feature.

rss · The Decoder · 1月1日 09:01

**标签**: `#privacy`, `#security-incident`, `#OpenAI`, `#developer-tools`, `#telemetry`

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Matt Godbolt 发布乱序执行 CPU 流水线交互模拟器 OoOpsie](https://ooopsie.dev/) ⭐️ 8.0/10

Compiler Explorer 作者 Matt Godbolt 发布了 OoOpsie（ooopsie.dev），一个可视化的乱序执行 CPU 流水线交互模拟器，支持多种 CPU 型号的实验对比。他称该项目是自己提前完成的&quot;退休计划&quot;，并在博客文章中说明网站开发大量借助了 AI 辅助。该项目以 Show HN 形式发布，定位为帮助开发者理解 CPU 乱序执行行为的教育与分析工具。

hackernews · mattgodbolt · 1月1日 13:29 · [社区讨论](https://news.ycombinator.com/item?id=51146566)

**「背景」** OoOpsie 的作者 Matt Godbolt 此前已因创建 Compiler Explorer（godbolt.org）和 Decompiler Explorer（dogbolt.org）等在线工具而为人熟知，这些工具让开发者直观查看代码的编译结果。要理解本项目，需要了解现代 CPU 的乱序执行（out-of-order execution）：处理器并不按指令顺序逐条执行，而是动态重排和并行执行指令以提高吞吐量，这一行为通常难以直观观察。有评论指出，命令行工具 llvm-mca 早已能输出类似的流水线时间线分析，OoOpsie 的特点在于将其做成图形化的交互式探索器。

**「影响」** 对需要分析指令级并行和流水线行为的系统程序员和教学者来说，这提供了一个图形化的替代方案；已有社区用户指出命令行工具 llvm-mca 可输出类似的流水线时间线信息，两者可作为互补使用。

**「社区讨论」** 用户 nvme0n1p1 建议，若想在命令行获取类似信息可使用 llvm-mca 并展示了其时间线输出。用户 MayeulC 认为该工具对熟悉乱序执行的人很有价值、有望成为好的教学工具，但批评其 3D 界面在手机上信息密度过高且模糊缓慢，建议改用纯 2D 呈现。

**标签**: `#cpu-architecture`, `#out-of-order-execution`, `#developer-tools`, `#education`, `#performance-analysis`

---

## 化工与化学

<a id="item-chemical-news-1"></a>
### [印度国家绿色法庭就维沙卡帕特南毒气泄漏事件立案调查并处罚 LG Polymers](https://news.google.com/rss/articles/CBMi2wFBVV95cUxNN1NZQ2JkWG53QmJYM0czejJlN0ZrcXZERWZ5UXJDWEFWNmxldEpsUmNUTjBSRDNVdTdXOC01Yk95LXZrN0Q1T2NEVXFWNWRWdm55aXFZRDBDM3NhUjNqVDh1dW13bWMtOXJ2S2hJRXBtNGhxUmhCM0drVHU5X19WcGFncl9xbENfd05meC1QVDViWTJhU2hxanoyaDZmS25zRDlNb0R6MlRCVkNuSVVIdkdvc3dYOFkzdXpoYzJmYUlmNkNmS1VYYWpYS1VkejZ4YkNnLV9zZ0dPQVE?oc=5) ⭐️ 6.0/10

印度国家绿色法庭（NGT）针对 LG Polymers 位于维沙卡帕特南（Vizag）工厂的苯乙烯气体泄漏事件成立了专门调查小组，并对该公司处以罚款。据 NDTV Profit 报道，调查组将审查泄漏的原因、企业责任及相关监管问题。报道未披露罚款的具体金额，此次处罚的实际经济影响尚无法评估。苯乙烯泄漏属于重大工业安全事故，涉及储运过程中聚合放热失控等典型风险，调查结果可能对同类装置的安全管理提出整改要求。

google\_news · NDTV Profit · 1月1日 23:08

**「背景」** 2020 年 5 月 7 日凌晨，位于维沙卡帕特南（Vizag）的 LG Polymers India 化工厂发生苯乙烯泄漏，造成 12 人死亡、百余人住院、上千人身体不适。事发两天后，印度国家绿色法庭（NGT）主动立案（suo motu），并于 2020 年 5 月 9 日对 LG Polymers India 处以 5000 万卢比（Rs 50 crore）的临时罚款，随后成立调查组追查事故责任与整改措施。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.casemine.com/judgement/in/5ee858f19fca1927862822fe">In Re: Gas Leak At L... v. Lg Polymers India … ; | National ...</a></li>
<li><a href="https://government.economictimes.indiatimes.com/news/news/governance/vizag-gas-leak-national-green-tribunal-slaps-interim-penalty-of-rs50-crore-on-lg-polymers/75642427">Vizag gas leak: National Green Tribunal slaps interim penalty ...</a></li>

</ul>
</details>

**标签**: `#industrial-safety`, `#regulation`, `#gas-leak`, `#styrene`, `#India`, `#NGT`, `#LG-Polymers`

---

## 能源动态

<a id="item-energy-news-1"></a>
### [Analysis: EVs, data centres and summer heat lifts UK electricity use again in 2026](https://www.carbonbrief.org/analysis-evs-data-centres-and-summer-heat-lifts-uk-electricity-use-again-in-2026) ⭐️ 6.0/10

Carbon Brief&\#x27;s analysis finds UK electricity demand rose ~1.5% \(~4TWh to 269TWh\) in 2026 for a third straight year, driven mainly by EVs, data centres and air conditioning, with record renewables output covering the entire increase as gas generation declined.

rss · Carbon Brief · 1月1日 06:00

**标签**: `#UK electricity demand`, `#EVs`, `#data centres`, `#renewables`, `#gas generation`, `#annual analysis`, `#grid trends`

---

<a id="item-energy-news-2"></a>
### [中国 2027 年以旧换新新政：直接购车补贴 6%回归，燃油车退出国家补贴](https://cleantechnica.com/2027/01/01/china-pushes-local-car-sales-with-revival-of-ev-purchase-rebates/) ⭐️ 6.0/10

中国国家发展改革委和财政部于 2026 年 12 月 28 日签署的《发改环资〔2026〕1897 号》通知,设定了 2027 年消费品以旧换新和设备升级计划的规则。个人购买纯电动或插电式混合动力乘用车及皮卡、且无需置换旧车,可获得车价 6%的直接补贴,上限 13,000 元\(约合 1,940 美元\),这是自 2022 年 12 月 31 日上一轮国家新能源车补贴到期以来首次恢复无置换要求的全国性直接购车补贴。同时,2027 年国家补贴目录中完全移除了燃油车——2026 年置换 2.0 升及以下排量燃油车尚可享受最高 10%\(报废\)或 6%\(置换\)的补贴,而 2027 年指南中这两个档位均未出现。报废旧车换购新能源车的补贴维持 12%\(上限 20,000 元\)、置换补贴维持 8%\(上限 15,000 元\)不变,纯电和插混皮卡则首次纳入全部三个补贴档位,且补贴覆盖包括外资品牌在内的所有在华销售合格新能源车型。

rss · CleanTechnica · 1月1日 12:38

**「政策背景」** 中国上一轮国家级新能源汽车购置补贴于 2022 年 12 月 31 日到期，2026 年起中央又以 50%减征方式恢复了 5%的新能源汽车购置税，削弱了入门级买家的净优惠。此次由国家发展改革委和财政部以《发改环资〔2026〕1897 号》文件（2026 年 12 月 28 日签署）确定的 2027 年以旧换新和设备更新方案，是 2022 年补贴退出后首次恢复不要求置换旧车的全国性新能源直购补贴。据来源数据，2026 年前 11 个月中国乘用车零售同比下降 22.4%至 1670 万辆，新能源零售下降 12%至 1012 万辆，这也是政策出台的直接背景。

**「市场影响」** 乘联会秘书长崔东树在其 2026 年 12 月 29 日的微信发文中表示,该政策超出行业预期,并将其对 2027 年国内乘用车零售的预测从约 2%增长上调至 1,900 万辆\(约 3%同比增长\),新能源零售渗透率有望升至约 75%。对于绑定内燃机业务的车企\(包括奇瑞、吉利、上汽、长安和长城\),失去燃油车中央补贴意味着更依赖海外出口——2026 年 11 月中国燃油车零售同比大跌 48%至 47 万辆,而新能源乘用车单月出口达 55 万辆、同比增长 93.5%。此外,电动和插混皮卡纳入补贴将扩大比亚迪、吉利雷达和东风等车型的国内生产规模,从而降低面向东盟、澳大利亚和拉美出口版本的单位成本;出口仍面临欧美较高关税,主要出口商正加快在东南亚、拉美和欧洲的本地组装。需要指出的是,这些市场数字是预测而非已实现的结果。

**标签**: `#China`, `#EV policy`, `#subsidies`, `#purchase incentives`, `#automotive market`

---

## 油气工业

<a id="item-oil-gas-news-1"></a>
### [美国环保署宣布将撤销针对油气行业甲烷泄漏的监管政策](https://news.google.com/rss/articles/CBMipwFBVV95cUxNTWt5QVJpWGZCSEdWR09NYmVqa0REZTExbWNYVm1kRU9qaXVHcHFvdUpuLWtRcUhxMW50TjdqanFHUmRJVXVjVVNsRXE1UHo5SXhzVDM0X3hIS0l4LVVoUnlTeUMxNEhKX1lwUXVGa3V3aWpWeUNMN05oejhmclNENnFaZE9RWVRQN2NkYXhGc0R1LWhDbWFGcFc3c3cxODAyNF9rVE5Jbw?oc=5) ⭐️ 7.0/10

美国国家环境保护局（EPA）宣布将撤销一项针对石油和天然气行业甲烷泄漏的监管政策，这是该行业的一项重大监管回撤。据 EnergyNow.com 报道，EPA 已表明撤销意图，但该消息目前仅为标题级别信息，未说明被撤销规则的具体范围、生效时间及所涉具体规则名称。报道同时提及，特朗普在得克萨斯州访问期间宣布了这一甲烷规则回撤，并在中期选举前强调石油产量。该撤销决定的具体执行状态仍有待后续确认。

rss · Google News Oil &amp; Gas \(EN\) · 1月1日 13:58

**「政策背景」** 此次撤销行动延续了美国环保署此前对油气行业甲烷排放监管的系统性放松。据环境与能源法律项目资料，2026 年 10 月 29 日，环保署通过被称为

**「潜在影响」** 若该撤销最终落实，美国上游油气运营商在甲烷排放检测和修复方面的合规负担与相关成本可能相应降低，油气甲烷排放的联邦监管要求将随之放宽。但由于现有信息未披露撤销的具体规则范围和法律程序进展，该项政策变化对单个运营商的实际影响程度尚无法确定。

<details><summary>参考链接</summary>
<ul>
<li>EPA VOC and Methane Standards for Oil and Gas Facilities – Environmental and Energy Law Program</li>
<li>EPA Proposes Rollback of Methane Rules for Oil and Gas Industry - EUROPE SAYS</li>
<li>Methane Rule Rollback or Reform? What EPA&#x27;s Phase II Means for E&amp;Ps</li>

</ul>
</details>

**标签**: `#regulation`, `#EPA`, `#methane`, `#US`, `#emissions policy`

---

<a id="item-oil-gas-news-2"></a>
### [JODI 数据：沙特 4 月原油出口降至历史最低](https://news.google.com/rss/articles/CBMisgFBVV95cUxOd2lsRXJYekZ6YU43dEpKQUlKWnJmOXh5SXEtM2gza0VBVktrdFp0Z0NXdFdnNVlvaUMwN1NOQ2tEd2x1Qlc4YUJta3hoS0lBQ3VxclJTdXpWcUgwb0NIOXZCY2FTUWUyZjZuS18yYnVocy1Hb0FpSHEwWE53MDl2dDZSNlVmOE9oZVVLcUpkSEV4WmZka3JJYkRxcTlmdWdYcDFMc05iYW9Tc3lvLW5uX1ln?oc=5) ⭐️ 7.0/10

据联合组织数据倡议（JODI）发布的数据，沙特阿拉伯 4 月原油出口延续下行趋势，降至有记录以来的最低水平。消息来源为 EnergyNow.com 转引的 JODI 数据，但现有信息未提供具体出口量、较上月的降幅或其他详细数据，因此下降幅度尚无法确认。该数据反映沙特原油出口持续收缩的趋势仍在延续。

rss · Google News Oil &amp; Gas \(EN\) · 1月1日 14:30

**「背景」** 联合组织数据倡议（JODI）针对沙特原油出口和产量的统计可追溯至 2002 年，是判断该出口水平是否创纪录的数据基础。数据显示，沙特 4 月原油产量为 631.6 万桶/日，低于 3 月的 696.7 万桶/日，创历史最低纪录，出口下降与产量回落相呼应。

**「市场影响」** 沙特是全球最大的原油出口国之一，其出口降至历史低位意味着全球原油供应平衡趋紧，可能对原油价格和亚洲、欧洲买家的采购成本形成支撑。不过，由于现有信息未披露具体数量和时间跨度，市场参与者需等待官方详细数据后才能准确评估其对供需平衡的实际影响。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://boereport.com/2026/06/22/saudi-arabias-april-crude-exports-extend-fall-to-lowest-on-record-jodi-data-shows/">Saudi Arabia ’s April crude exports extend fall to lowest on record ...</a></li>

</ul>
</details>

**标签**: `#Saudi Arabia`, `#crude exports`, `#JODI`, `#market data`, `#supply`

---

<a id="item-oil-gas-news-3"></a>
### [美国新墨西哥州联邦油气租约拍卖录得 40 亿美元创纪录出价](https://news.google.com/rss/articles/CBMiqgFBVV95cUxQVnhGakZiM2FxS3dkRVVJMlpuT0FzNHBCX3BaQ2RlS3pMeU5lbEdCcVNXeHZqYnpyeE92NDFJMDdMY2xxVVR0X2FINEF5bW9KRU9id3p5NXFHZVcyS1lZMk5uOE4ySlV4eENoZ0V6eWFTTDh6TFBpNFB4WGVfSVg3b2FGd3VlZFZTNGJIQnQ0b2VONU5GUnBid2pMdTZqT0RtSk5mb3dDRkpnZw?oc=5) ⭐️ 7.0/10

美国针对新墨西哥州联邦油气租约举行的一场拍卖会录得创纪录的 40 亿美元出价,反映出行业对该州区块的强劲竞标热情。该消息由 EnergyNow.com 报道。报道摘要中未提供具体出租面积、中标企业名单或相关储量数据,这些细节尚待进一步确认。

rss · Google News Oil &amp; Gas \(EN\) · 1月1日 14:27

**「背景」** 本次拍卖由美国土地管理局（BLM）依照《矿产租让法》组织，该机构在具备可租赁土地时按季度举行油气租约拍卖。拍卖涵盖横跨新墨西哥州和得克萨斯州的二叠纪盆地联邦区块，美国内政部由此收取超过 40 亿美元，前三名竞标者合计出价约 39 亿美元，部分优质区块的每英亩出价超过 30 万美元，刷新此前纪录，显示运营商对新墨西哥州储量资产的持续强劲需求。中标结果将在未来数周内由 BLM 处理，随后颁发正式租约。

**「影响分析」** 如此规模的竞标总额表明运营商对新墨西哥州 Permian 盆地周边联邦土地的获取意愿强烈,可能推高未来联邦区块的租赁成本,并增加中标企业随后的钻井开发投入压力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://jpt.spe.org/us-federal-lease-sale-in-permian-basin-nets-over-4-billion">US Federal Lease Sale in Permian Basin Nets Over $ 4 Billion</a></li>
<li><a href="https://www.businesswire.com/news/home/20260528318617/en/Garnet-Energy-Capital-Earns-Success-at-Record-Breaking-BLM-Oil-and-Gas-Lease-Sale">Garnet Energy Capital Earns Success at Record Breaking BLM Oil ...</a></li>
<li><a href="https://www.blm.gov/programs/energy-and-minerals/oil-and-gas/leasing/regional-lease-sales/new-mexico">New Mexico - Oil and Gas Lease Sales | Bureau of Land Management</a></li>

</ul>
</details>

**标签**: `#US`, `#New Mexico`, `#lease auction`, `#federal leasing`, `#bidding`, `#record bids`

---

<a id="item-oil-gas-news-4"></a>
### [阿拉斯加油气租约拍卖吸引 1.63 亿美元投标](https://news.google.com/rss/articles/CBMivgFBVV95cUxNVlA0MURHODIwellzbHRRZkM2ckxaNTMwM1NNNnBrQm81MllVS0g1LWVVVHY0RXpKT3Z4SWxOQVItQU92RGVnemtUbmJMYmJvWjQzZHJZcFB3T2ROY0x4ZDlOLXp5ZWxfQ3FTOVZNZFF4R2pNUWFaa3hzOGZCTXZyYlhQVGhHV1RoMHRLWnhWdG5vVENqRDg2TkZMT1F3dy1PLVZFank3aXlabEFPM2ZNenoyUHRMdUhxTzBTYUlB?oc=5) ⭐️ 6.0/10

特朗普政府举行的一轮阿拉斯加油气租约拍卖录得约 1.63 亿美元投标,主要油气企业均有参与。这一投标总额显示大型运营商对阿拉斯加勘探区块重新产生兴趣。不过,现有公开信息未披露出售的具体区块面积、标段数量、中标企业名单及后续开发计划,相关细节仍待官方公布确认。

rss · Google News Oil &amp; Gas \(EN\) · 1月1日 14:37

**「背景」** 此次招标覆盖阿拉斯加国家石油储备（National Petroleum Reserve）区块，中标方包括埃克森美孚、康菲石油、雷普索尔和壳牌等大型石油公司。据报道，本次租约出售的 1.63 亿美元中标总额创下纪录，超过了此前首次竞争性油气租约出售所创下的 1.04 亿美元纪录，不过相关报道也指出该出售面临法律层面的不确定性。

**「行业影响」** 对参与投标的运营商而言,本次拍卖意味着获得了新的阿拉斯加勘探准入机会,但勘探区块从中标到最终投产仍需经过勘探评价和监管审批,短期不会对供应格局产生直接影响;对油服和钻探承包商而言,主要运营商重返阿拉斯加勘探领域可能带来后续勘探作业需求。

<details><summary>参考链接</summary>
<ul>
<li>Trump Alaska lease sale draws record $163 mln from oil majors | Reuters</li>
<li>Arctic Alaska oil and gas lease sale draws record bidding, despite legal clouds</li>
<li>Trump administration Alaska lease sale attracts $163 million from major oil and gas players | BOE Report</li>

</ul>
</details>

**标签**: `#Alaska`, `#lease sale`, `#policy`, `#exploration`, `#US upstream`

---

<a id="item-oil-gas-news-5"></a>
### [康菲石油据报道加入 BP 布局伊拉克 巴格达寻求更多美国能源投资](https://news.google.com/rss/articles/CBMiqAFBVV95cUxOVGtXMmtNWFJ0azJ5cGN1N1pycEJuMmN0aFFkOU9FU2tqamN2VGoxcXVlVUxXeWxCanlTSEE3M0dJenItME5BczctT0pYTng4aGNIUlJPWUJxend3NXJoLVd5XzJ5bGRsT0F2MVlVaTJmLVZnb1RrR0I5bmxXTzN3UHFJTGpNbzlEaUx3cWdTa3VkdFA5OVhVVWMyWjZ6dGdWVUZyX01DbTc?oc=5) ⭐️ 6.0/10

据 EnergyNow.com 报道，康菲石油（ConocoPhillips）将加入 BP 在伊拉克的业务，此举正值伊拉克政府寻求吸引更多美国能源投资之际。报道标题明确了康菲石油的加入以及巴格达争取美资的背景，但所提供的报道内容未披露具体项目、油田名称、产量规模或合同条款，也未说明该决定是已签约还是意向阶段。相关细节有待进一步确认。

rss · Google News Oil &amp; Gas \(EN\) · 1月1日 13:31

**「背景」** 据康菲石油宣布，该公司已同意从英国石油公司\(BP\)手中收购 BP 基尔库克能源公司\(BP Energy Company of Kirkuk Ltd\)42%的股权，加入 BP 在伊拉克北部四个在产油田的重新开发项目。BP 与基尔库克油田的渊源可追溯至近百年前，其曾参与发现这一超级巨型油田的财团。过去十年间，美国大型石油公司大多回避伊拉克油气开发，理由是巴格达方面提供的合同条款不佳，因此 BP 与康菲此次计划宣布的数十亿美元新投资，标志着美国主要石油公司对伊拉克的重新介入。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.marketscreener.com/news/conocophillips-to-buy-42-stake-in-bp-unit-tied-to-iraq-s-kirkuk-oilfields-ce7f51dad988f524">ConocoPhillips joins BP in Iraq as Baghdad seeks more US energy ...</a></li>
<li><a href="https://www.ft.com/content/8f8f57eb-1ec2-4a07-917c-0c646569ee7f?syn-25a6b1a6=1">ConocoPhillips joins BP on redevelopment of supergiant Kirkuk oilfield</a></li>
<li><a href="https://www.cnbc.com/2026/07/17/bp-conocophillips-to-back-iraq-with-major-energy-investment-.html">ConocoPhillips to buy 42% stake in Iraqi unit from BP</a></li>

</ul>
</details>

**标签**: `#ConocoPhillips`, `#BP`, `#Iraq`, `#upstream`, `#entry/investment`

---

<a id="item-oil-gas-news-6"></a>
### [科威特 KPC 签署 160 亿美元石油管道网络售后回租协议](https://news.google.com/rss/articles/CBMirgFBVV95cUxPT2ZjVEF5T1NJZFZpeWJ2cXhtbVhvZ19uLUUxaFRjUWFNcGg0eURTcnpTeGNtZFEwY2xzLVdjR09BWk5QdzZSR0VCM0d3bkFpTG5KLUlBWGJPeGhNVWlRZHZONU91bU10cnlHbThRbWh4Rmk4My1GUkFERkxkR0FUT3pkbWxuQjlQUVhfWVYtTkRNSHRUSVlQb2JNLVJGY0U2c1hyU2V2VnJQaXFCaFE?oc=5) ⭐️ 6.0/10

据 EnergyNow.com 的报道标题，科威特石油公司（KPC）已签署一份价值 160 亿美元的租赁与回租（lease and leaseback）协议，覆盖其石油管道网络。该消息目前仅为标题级报道，交易对手方、涉及资产的具体范围、交易期限及战略目的等细节均未披露，相关信息的准确性有待进一步核实。

rss · Google News Oil &amp; Gas \(EN\) · 1月1日 14:07

**「交易背景」** 据相关报道，科威特石油公司（KPC）于 2026 年 7 月下旬与由黑石（Blackstone）、Brookfield 和 KKR 组成的国际财团签署了这项 160 亿美元的售后回租协议，交易覆盖其国内及出口原油管道网络。科威特国家石油公司寻求通过此类基础设施合作引入国际资本，这一安排反映了海湾地区国家石油公司利用核心管道资产变现融资的趋势。

**「潜在影响」** 如果该交易规模和结构属实，160 亿美元的融资将为 KPC 释放大量资本，可用于支持其产能扩张或其他投资项目，但具体资金用途和对科威特财政的实际影响目前尚无法评估。

<details><summary>参考链接</summary>
<ul>
<li>Kuwait signs $16 billion oil pipeline deal with Blackstone, KKR and Brookfield</li>
<li>Kuwait Oil Company Signs US$ 16.0 Billion Infrastructure Partnership Involving Its Crude Oil Pipeline Network With a Consortium Comprising Blackstone, Brookfield and KKR - Blackstone</li>

</ul>
</details>

**标签**: `#Kuwait`, `#KPC`, `#pipeline`, `#lease-leaseback`, `#financing`, `#NOC`

---

<a id="item-oil-gas-news-7"></a>
### [EPA 提议终止温室气体报告计划 油气行业排放披露或生变](https://news.google.com/rss/articles/CBMiekFVX3lxTFBxaE1MSkZwYl9ZUDdCbW5GZUxMSkhIQnhDTEN1TDhZR05EazBUanMxcEJOMjB6bWc4aU0wZnlmRVhLXzdpcmRZTVdBQ2VwMWJTR29jYWNLcjhzMHJfYzJVTno3Y3pORGVJV3l1Rk5lR2JmMkwtMHF2cVFB?oc=5) ⭐️ 6.0/10

据 Columbia Political Review 报道，美国环保署（EPA）已提出终止温室气体报告计划（Greenhouse Gas Reporting Program）的提案。该计划目前要求包括石油和天然气行业在内的大型排放源披露温室气体排放数据，若落实将成为影响全行业排放信息披露的重大监管变化。目前仅有标题层面的信息，提案的具体范围、时间表和规则细节尚未披露，也尚不清楚其能否最终定案。

rss · Google News Oil &amp; Gas \(EN\) · 1月1日 22:53

**「政策背景」** 美国环保署（EPA）宣布了一项重大提案，拟停止针对多数大型设施、燃料与工业气体供应商以及二氧化碳注入场所的长期温室气体报告计划（GHGRP），其负责人泽尔丁（Zeldin）称该计划是“官僚繁文缛节”，声称其成本高昂且无助于改善空气质量。若提案最终落地，观察人士指出，停止强制温室气体数据收集将削弱 EPA 自身的专业能力，并妨碍各州和私营部门的排放报告、跟踪与减缓工作。

**「潜在影响」** 若该提案最终实施，油气运营商将不再承担温室气体排放报告义务，投资者、监管机构和依赖排放数据的第三方评估体系将失去统一的数据来源，可能削弱排放基准的可比性与问责机制。鉴于该提案仍处于提议阶段且细节不明，实际影响取决于后续规则制定和征求意见的结果。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://eelp.law.harvard.edu/wp-content/uploads/2025/09/GHG-Reporting-Rule-Proposal.pdf">EPA Proposes to End Greenhouse Gas Reporting</a></li>
<li><a href="https://www.linkedin.com/pulse/epa-proposes-end-greenhouse-gas-reporting-program-asuene-jjvtc">EPA Proposes to End Greenhouse Gas Reporting Program</a></li>
<li><a href="https://www.epa.gov/newsreleases/epa-releases-proposal-end-burdensome-costly-greenhouse-gas-reporting-program-saving-24">EPA Releases Proposal to End the Burdensome, Costly Greenhouse ...</a></li>

</ul>
</details>

**标签**: `#regulation`, `#EPA`, `#greenhouse gas reporting`, `#US policy`, `#emissions`

---

<a id="item-oil-gas-news-8"></a>
### [Meta 出资七座燃气电厂为其最大数据中心供电](https://news.google.com/rss/articles/CBMikAFBVV95cUxQUzcyeGI1Vjd2aExhV1VVZ01SaFl0QnpmcndvNGpZUkhkVkZVeVRHTGlvR2VEV0VLb2piemNQbHZ4c2ZDbV94Y0hoYlIyQlpUVkRHZjlHNWJ6eTY3OVQ2NUw3bFJwNzdiN3JCSU1XVU5oWG1GMnJBNGJ1NzluUFVjZ3RCTWhiTGtIS2NhZVUyc1c?oc=5) ⭐️ 6.0/10

据 EnergyNow.com 报道，Meta 出资建设七座燃气电厂，为其最大的数据中心供电。该报道仅来自一条 RSS 标题，未提供电厂所在地、装机容量、投资金额或建设时间表等细节。因此目前无法确认项目的决策状态（如是否已作出最终投资决定）以及具体供电安排。

rss · Google News Oil &amp; Gas \(EN\) · 1月1日 13:54

**「项目背景」** 该开发涉及 Meta 在路易斯安那州 Richland Parish 建设的大型 AI 数据中心（Hyperion 园区），Meta 与电力公司 Entergy 达成合作，出资建设七座天然气发电厂，合计新增约 5.2 吉瓦电力供应。据外部报道，该项目数据中心投资规模约为 270 亿美元，并包括约 240 英里的相关电力基础设施建设。这一安排体现了超大规模数据中心运营商为确保电力供应、直接参与发电资产融资的更广泛趋势。

**「影响」** 若消息属实，超大规模数据中心正在成为天然气发电的新增需求来源，可能带动相应地区的燃气轮机、电站建设及上游天然气需求；但在缺乏容量与时间表数据的情况下，上述影响的具体规模尚无法量化评估。

<details><summary>参考链接</summary>
<ul>
<li>Meta to fund seven new natural gas power plants to fuel AI data centers — Entergy partnership to deliver 7 gigawatts of power for Louisiana AI facility | Tom&#x27;s Hardware</li>
<li>$27B Meta Data Center Pushes Louisiana Toward Massive Power Expansion | Engineering News-Record</li>

</ul>
</details>

**标签**: `#natural gas`, `#power demand`, `#data centers`, `#Meta`, `#gas-fired generation`

---

<a id="item-oil-gas-news-9"></a>
### [ENERGY NORTH – PATHWAYS PROJECT ADVANCES: Alberta, Ottawa and Oilsands Companies Reach Pathways Agreement - EnergyNow.com](https://news.google.com/rss/articles/CBMizgFBVV95cUxPNHpXTlJrM0o3U2hMaE1vOWNTazRYaHdLWlo4N3FMaDgtRUF2NXd1VDVSUXJRTVREVXlFb2dKRXdaaGswWHdZM1JTTEFIWmVncDBWaEdSczJZVVlpdFY4T0dnTFJGbm5LYnJwMjlCcWN6UzliSmNqT2xYaHktTjdSMlZHMHpkLXlrb0tabllrTWZDZWh4cXhnOFFmc2xwakRGNDlhaG9Hc0o1UlRJbGFQZFktR0lHeFBhWnRUVU45V3RpcnlhXzZtZGRtX1lwQQ?oc=5) ⭐️ 6.0/10

A headline reports that Alberta, Ottawa, and oilsands companies have reached a Pathways agreement, marking progress on the oil sands decarbonization initiative, though no details are provided in the feed item.

rss · Google News Oil &amp; Gas \(EN\) · 1月1日 14:10

**标签**: `#Canada`, `#oil sands`, `#Pathways`, `#policy`, `#decarbonization`

---

<a id="item-oil-gas-news-10"></a>
### [阿布扎比官方称沙赫油田火灾系无人机袭击所致](https://news.google.com/rss/articles/CBMitAFBVV95cUxPUkN3QXgtckxxR2tTMG44TXZ5OGhRLWZRcEIxc3pVY0ZPemxSV0xJN3BiR1NXYTRvVTV4U2g4azlVVU1zOC1CS3Z1cTFTX0lsbHJzQjJtbnB4TklfSWQ5Wmg3TUtFS092RmJ1NjZ4d2RNc3RnSmphNzFRNWZxLUdaR1BvQWFZbjZfbU9DcUd6TkE2SUxULUtMTGJiaFlpNmo4YkJCbjREUV9fZl9lMXdFeTFzZVI?oc=5) ⭐️ 6.0/10

阿布扎比媒体办公室表示,阿布扎比沙赫\(Shah\)油田发生的火灾由无人机袭击引起。官方通报仅说明起火原因,未披露产量影响、受损设施、停产规模或恢复时间等细节。袭击的具体实施方亦未在通报中说明,相关情况有待进一步确认。

rss · Google News Oil &amp; Gas \(EN\) · 1月1日 13:58

**「背景」** 沙赫\(Shah\)气田此前已于 2026 年 3 月遭遇无人机袭击：设施在 3 月 16 日晚遇袭后起火，当局于次日宣布火势得到控制，该设施的运营随即暂停以评估损坏情况，且未报告人员伤亡。阿布扎比媒体办公室就上述袭击和停运发布了官方通报，但当时同样未公布具体的产量影响规模。此次事件发生在这个已因无人机袭击而中断运营的设施恢复评估的背景下。

**「影响」** 此次袭击针对正在运营的油田设施,凸显阿联酋油气基础设施面临的无人机安全风险,可能促使运营方加强现场防空与防护部署。由于官方未公布产量受损情况,火灾对供应的实际影响尚无法评估。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.meed.com/abu-dhabis-shah-field-goes-offline-after-drone-attack">MEED | Abu Dhabi’s Shah field goes offline after drone attack</a></li>
<li><a href="https://www.arabianbusiness.com/business/energy/abu-dhabi-authorities-contain-fire-at-shah-field-facility-after-drone-attack-operations-suspended">Abu Dhabi authorities contain fire at Shah field facility ...</a></li>
<li><a href="https://www.gmanetwork.com/news/topstories/world/980248/fire-at-abu-dhabi-shah-oil-field-caused-by-drone-attack-abu-dhabi-media-office-says/story/">Operations at Abu Dhabi Shah oil field suspended after drone ...</a></li>

</ul>
</details>

**标签**: `#Abu Dhabi`, `#Shah oil field`, `#drone attack`, `#security`, `#ADNOC`

---

<a id="item-oil-gas-news-11"></a>
### [不列颠哥伦比亚省推出新的油气矿区使用费制度](https://news.google.com/rss/articles/CBMiqgFBVV95cUxNZzFpbldNNERYSXVjZUFvalhNM1VfZWVkN2doSW0xWjdQbG92S1MtU0ZjSENsS1ptOTZkbFZYQUxZZ212Vl9KSzViZDZoWnM3NWZHZzV5TFp3dXZhVGhpeU96eUFyZXhzQU1tOVhaNUlleUtKd1gydldFSF9yRGlJN2RleWRlNC10U0E2REQzS25CRlhYMlY4TW1FZHVxQUR1Z3ppTWFoZEx6Zw?oc=5) ⭐️ 6.0/10

据该报道标题，加拿大不列颠哥伦比亚省已启动一项新的油气矿区使用费（royalty）制度，此举是在围绕政府油气收入的争论背景下进行的。该报道本身未提供新制度的具体条款，包括费率结构、生效日期、预期收入数字或适用井型等细节。因此，新制度的实际经济影响目前无法根据现有信息加以核实，相关不确定性应予以保留。

rss · Google News Oil &amp; Gas \(EN\) · 1月1日 20:24

**「背景」** 不列颠哥伦比亚省的油气开采活动须向省政府缴纳特许权使用费（royalty），该制度直接决定省级从油气生产中获得的财政收入规模以及开发商的项目经济性。据本条消息，该省在关于政府从油气行业获得收入是否合理的辩论中推出了新的特许权使用费制度，但报道本身未提供新费率、生效日期或收入预期等具体条款，因此改革的具体内容仍待官方文件确认。

**「潜在影响」** 矿区使用费制度的变更会直接改变省内油气生产商的作业经济性和省政府收入，但鉴于本条报道未披露费率或实施时间表等关键条款，运营商和投资者仍需等待官方公布的具体规则才能评估成本和投资决策影响。

**标签**: `#policy`, `#royalties`, `#British Columbia`, `#regulation`

---

## 文学动态

<a id="item-literature-news-1"></a>
### [《全球概览》创始人斯图尔特·布兰德逝世,享年 88 岁](https://www.nytimes.com/2027/01/01/us/stewart-brand-dead.html) ⭐️ 7.0/10

《纽约时报》报道,斯图尔特·布兰德\(Stewart Brand\)逝世,享年 88 岁。他是为反文化一代编纂的《全球概览》\(Whole Earth Catalog\)的创办人,这本面向嬉皮士的资料汇编曾获得美国国家图书奖。布兰德后来成为个人计算机与互联网最早的倡导者之一,影响了反文化运动与早期计算机文化的交汇。

rss · New York Times Books · 1月2日 02:39

**「背景」** 斯图尔特·布兰德（Stewart Brand，1938 年 12 月 14 日生）是美国作家、项目发起人，以创办并主编《全球概览》闻名，他还创建了早期在线社区 WELL、全球商业网络（Global Business Network）和恒今基金会（Long Now Foundation）。《全球概览》最初是一份反文化杂志兼产品目录，为嬉皮士读者汇编工具与信息，后获美国国家图书奖；布兰德此后成为个人电脑和互联网的早期倡导者。

**「影响」** 《全球概览》所代表的出版模式——由读者社群自行汇集工具与知识的目录式出版物——对后来的信息获取方式与独立出版文化产生了持久影响,他的逝世标志着这一出版史脉络中一个关键人物的谢幕。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Stewart_Brand">Stewart Brand - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Whole_Earth_Catalog">Whole Earth Catalog - Wikipedia</a></li>
<li><a href="https://www.nytimes.com/2027/01/01/us/stewart-brand-dead.html">Stewart Brand, Creator of the ‘Whole Earth Catalog,’ Has Died</a></li>

</ul>
</details>

**标签**: `#obituary`, `#Stewart Brand`, `#Whole Earth Catalog`, `#counterculture`, `#publishing history`

---

<a id="item-literature-news-2"></a>
### [The Rumpus 在争议后撤下被指使用人工智能的作品](https://www.nytimes.com/2027/01/01/books/roxane-gay-rumpus-ai-writing-removal.html) ⭐️ 7.0/10

作家 Roxane Gay 旗下的文学杂志 The Rumpus 撤下了被指使用生成式人工智能创作的作品。此举发生在该线上杂志因生成式人工智能技术卷入网络争议之后不久。批评者指出,这些作品在被标记为使用人工智能后遭到移除。目前关于受影响作者的身份以及杂志的正式立场,公开信息仍然有限。

rss · New York Times Books · 1月2日 02:23

**「背景」** 罗克珊·盖伊\(Roxane Gay\)是一位知名作家,《The Rumpus》是她名下的线上文学杂志。此次撤稿事件发生前,该杂志刚因生成式人工智能技术的使用而卷入一场网络争议,批评者认为被标记为使用 AI 的作品在未经充分说明的情况下被移除。

**「行业影响」** 此事凸显了文学杂志在评审投稿时面临的新压力:编辑部需要在缺乏统一行业标准的情况下,自行判断并处置疑似 AI 生成的稿件,这可能影响投稿作者对作品署名与采用流程的预期。

**标签**: `#AI in publishing`, `#literary magazines`, `#The Rumpus`, `#Roxane Gay`, `#industry controversy`

---

<a id="item-literature-news-3"></a>
### [作家桑德拉·斯科佩通去世，享年 90 岁](https://www.nytimes.com/2027/01/01/books/sandra-scoppettone-dead.html) ⭐️ 5.0/10

据《纽约时报》报道，美国作家桑德拉·斯科佩通（Sandra Scoppettone）去世，享年 90 岁。她曾创作对经典儿童文学“埃洛伊丝”故事的戏仿作品，并撰写了一系列以一位不落俗套的女同性恋私家侦探为主角的犯罪小说。她的这两类作品分别体现了她诙谐的一面和她在类型小说中引入非传统主角的开创性尝试。

rss · New York Times Books · 1月1日 21:04

**「背景」** 桑德拉·斯科佩通（Sandra Scoppettone，1936 年 6 月 1 日—2026 年 10 月 29 日）是美国作家，创作生涯从二十世纪六十年代延续至 2000 年代，横跨青少年文学与犯罪小说。她以对

**「影响」** 斯科佩通笔下以女同性恋私家侦探为主角的犯罪系列，为 LGBTQ 形象进入主流类型小说提供了早期范例，其作品仍是研究该领域先驱写作的可查考文本。

**标签**: `#obituary`, `#crime fiction`, `#LGBTQ literature`, `#Sandra Scoppettone`

---