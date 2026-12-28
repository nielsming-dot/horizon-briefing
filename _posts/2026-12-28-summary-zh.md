---
layout: default
title: "Horizon Summary: 2026-12-28 (ZH)"
date: 2026-12-28
lang: zh
---

> 从 131 条内容中筛选出 9 条重要资讯。

---

**科技新闻**
1. [JSON Huang：一种在 GPU 上解析 JSON 的算法](#item-tech-news-1) ⭐️ 7.0/10
2. [Asahi Linux 发布 7.4 进度报告：触控板与音频逆向工程细节](#item-tech-news-2) ⭐️ 7.0/10
3. [亚太地区年末网络警报：50 余家中国支付公司遭 AI 辅助攻击](#item-tech-news-3) ⭐️ 7.0/10

**物理学**
1. [2026 年粒子与核物理亮点：反氢超精细分裂精度大幅提升](#item-physics-news-1) ⭐️ 7.0/10

**天文学**
1. [The Moon may be hiding 100 million years of exploding stars](#item-astronomy-news-1) ⭐️ 6.0/10

**油气工业**
1. [美国战略石油储备原油库存降至 1983 年以来最低水平](#item-oil-gas-news-1) ⭐️ 6.0/10
2. [Qatar to buy millions of tons of US LNG as Hormuz blockade, war cuts exports - The Jerusalem Post](#item-oil-gas-news-2) ⭐️ 6.0/10

**文学动态**
1. [《纽约时报书评》评本·拉斯曼处女作小说《杂志》](#item-literature-news-1) ⭐️ 5.0/10
2. [《纽约时报》探讨 HBO《哈利·波特》剧集能否绕开罗琳性别争议](#item-literature-news-2) ⭐️ 5.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [JSON Huang：一种在 GPU 上解析 JSON 的算法](http://chunkofcoal.com/posts/gpu-json/) ⭐️ 7.0/10

开发者 matthewmatthew 在个人博客上发布了一种在 GPU 上解析 JSON 的算法介绍，并展示了基于该算法的开源实现 pleasant（GitHub: friendlymatthew/pleasant）。作者表示这一系列文章的重点是分享底层算法，而非性能对比；他正在本地优化，目标是让该解析器在原始吞吐量和能效上超越 CPU 端的 simdjson。目前文章中尚未附上与 simdjson 的公开基准测试数据，作者称已收到不少这类请求。

hackernews · matthewmatthew · 12月27日 16:51 · [社区讨论](https://news.ycombinator.com/item?id=51075712)

**「背景」** 长期以来，JSON 解析的主流高性能方案是基于 CPU SIMD 指令的解析器 simdjson，而学术界已有针对 GPU 的解析工作，例如已发表于 ASPLOS 的 cuJSON 项目并开源了代码。将解析任务搬到 GPU 的核心难点在于：JSON 的结构解析本质上是顺序状态处理，需要借助前缀和（parallel prefix sum）等并行扫描技术才能在 GPU 上高效并行化。作者表示本系列的动机是分享其底层算法并展示其解析器 \`pleasant\`，目前仍在优化中，尚未发布与 simdjson 的对比基准数据。

**「影响」** 社区评论者 resarytrew 指出，对小型文档而言 GPU 解析的数据传输和启动开销可能抵消全部收益，该方案的实际价值取决于大文件和批处理场景下的阈值，尤其是结果能留在 GPU 上时；在作者公布计入数据传输成本的测量数据之前，其性能优势仍无法确认。

**「社区讨论」** 评论者 yangrq 质疑该工作是否重复了已有 ASPLOS 论文和开源代码的 cuJSON 项目；也有评论者（如 halflife）称赞文章对前缀和（prefix sum）并行计算及其在状态机上的应用讲解得非常清楚。作者回应称重点在于算法分享，并正在使用 graph.profile\(\) 追踪 GPU 时间以指导优化。

**标签**: `#gpu`, `#json-parsing`, `#simd`, `#performance`, `#algorithms`

---

<a id="item-tech-news-2"></a>
### [Asahi Linux 发布 7.4 进度报告：触控板与音频逆向工程细节](https://asahilinux.org/2026/12/progress-report-7-4/) ⭐️ 7.0/10

Asahi Linux 发布了 7.4 进度报告，继续记录将 Linux 移植到 Apple Silicon Mac 的逆向工程与驱动开发进展。报告包含对 Apple 触控板 Taptic Engine 机制的深入解析，以及音频采样率处理（&quot;Sample rate shenanigans&quot;）等技术细节。这是一个增量式的进度更新，而非新版本发布。

hackernews · hjun1052 · 12月27日 10:13 · [社区讨论](https://news.ycombinator.com/item?id=51072336)

**「背景」** Asahi Linux 是一个让 Linux 在 Apple Silicon（M1/M2 等 ARM 架构 Mac）上运行的开源项目，由于苹果不公开硬件文档，项目团队需要通过逆向工程来编写触控板、音频、GPU 等设备的驱动，并逐步将其合入主线内核。本次 7.4 号进度报告延续了该项目定期发布技术详尽进展说明的做法，本期内容涵盖触控板与 Taptic Engine 的逆向分析以及音频采样率处理的实现细节。

**「社区讨论」** 评论者普遍赞赏报告的技术深度，kamranjon 称其对触控板的拆解详细程度超过以往所见，cavoirom 也对采样率逆向工程所需的知识表示佩服。用户 justauserid 表示会在 Touch ID 获得支持后才正式安装；londons\_explore 则询问 Asahi 与其他 Linux on Arm Mac 项目相比的现状，认为其对三年内的较新机型支持有限。

**标签**: `#linux`, `#apple-silicon`, `#reverse-engineering`, `#device-drivers`, `#open-source`

---

<a id="item-tech-news-3"></a>
### [亚太地区年末网络警报：50 余家中国支付公司遭 AI 辅助攻击](https://techcrunch.com/2026/12/27/asia-pacific-ends-2026-on-high-cyber-alert/) ⭐️ 7.0/10

据财新报道，圣诞节期间中国 50 余家第三方支付公司据称遭到 AI 辅助网络攻击，至少一家企业损失达数十万美元。攻击者据信入侵了企业内部业务系统，并利用金蝶、用友等 ERP 软件以及直连银行的服务发起未经授权的交易。目前尚不清楚软件本身的漏洞是否起作用，也不清楚攻击者使用了哪些 AI 工具；这是自 9 月下旬全球金融系统 AI 相关攻击上升以来中国的首起报告案例。同周内，日本、韩国、新加坡和澳大利亚也披露了多起数据泄露事件，涉及日本数字厅 Mynaportal、日本邮储银行、韩国海关和 KEPCO、新加坡 NHG Health 以及澳大利亚邮政。

rss · TechCrunch · 12月27日 17:00

**「背景」** ERP（企业资源计划）软件是企业用来统一管理财务、会计和支付等运营的系统，金蝶、用友等厂商的产品在本次事件中受影响的企业里被广泛使用，部分企业还接入了将内部系统与银行直连的服务。据财新报道，自去年 9 月底全球金融系统遭遇 AI 相关网络攻击激增以来，这批针对中国第三方支付公司的袭击是该国内首次报告的此类案例。

**「影响」** 使用 ERP 软件并通过其银行直连功能处理支付的企业面临交易被劫持的风险，特别是金蝶和用友等供应商的用户；中国企业应在银行连接环节加强安全防护。韩国海关约 86 万旅客的个人信息、新加坡约 110 万人的个人数据以及日本 Mynaportal 约 30 万人的身份和银行账号信息可能已被泄露，相关个人应警惕后续的钓鱼和身份盗用风险。

**标签**: `#cybersecurity`, `#AI-assisted attacks`, `#ERP software`, `#fintech`, `#Asia-Pacific`

---

## 物理学

<a id="item-physics-news-1"></a>
### [2026 年粒子与核物理亮点：反氢超精细分裂精度大幅提升](https://physicsworld.com/a/particle-and-nuclear-physics-highlights-of-2026/) ⭐️ 7.0/10

Physics World 在 2026 年年度回顾中重点报道了 CERN 的 ALPHA 合作组对反氢原子基态超精细分裂的精确测量。结果显示，该分裂值与普通氢原子的差异在百万分之四以内，比以往实验的精度提高了两个数量级。测量未发现物质与反物质之间的不对称性，但文章将其称为反物质光谱学的一项杰作，并指出进一步改进可能揭示超出标准模型的新物理。文章还提及其他亮点，包括 BASE 团队将 92 个反质子运输 30 分钟、alpha-beta 衰变的理论预测、缪子磁矩的格点 QCD 计算刷新精度纪录、STAR 合作组对重子结图像的实验支持，以及西北大学团队首次囚禁单个正电子并分辨其最低量子态。

rss · Physics World · 12月27日 10:00

**「背景」** 反氢原子由反质子与正电子结合而成，是 CERN 反质子减速器各实验用于检验 CPT 对称性的标准体系：若物质与反物质遵循完全相同的物理规律，反氢的 every 能级结构——包括基态超精细分裂——应与普通氢一致。超精细分裂源于电子（此处为正电子）自旋与原子核（此处为反质子）自旋的磁相互作用，此前的反氢测量精度远低于氢原子光谱，精确对比如本轮实现的两数量级提升，一直是反物质谱学的主要挑战。

**「影响」** 百万分之四的测量精度显著收紧了反氢超精细分裂相对于氢的偏差上限，使 CPT 对称性检验进入更高精度区间；同时单正电子量子回旋共振阱为未来以空前精度比较正电子与电子磁矩奠定基础，若两者出现差异将指向标准模型之外的物理。

**标签**: `#antimatter`, `#antihydrogen`, `#precision measurement`, `#CPT symmetry`, `#CERN`, `#ALPHA`, `#nuclear and particle physics`

---

## 天文学

<a id="item-astronomy-news-1"></a>
### [The Moon may be hiding 100 million years of exploding stars](https://www.sciencedaily.com/releases/2026/12/261213035446.htm) ⭐️ 6.0/10

University of Hawai‘i researchers developed a model, tested against Apollo samples, showing the Moon&\#x27;s regolith preserves a record of radioactive supernova debris spanning ~100 million years.

rss · ScienceDaily Astronomy · 12月27日 15:12

**标签**: `#moon`, `#supernovae`, `#lunar-samples`, `#radioactive-isotopes`, `#modeling`

---

## 油气工业

<a id="item-oil-gas-news-1"></a>
### [美国战略石油储备原油库存降至 1983 年以来最低水平](https://news.google.com/rss/articles/CBMiowFBVV95cUxQS0ZrZmdNT0dnbGhjMG5TeG9meG0wdEU2S01tSlFud1hOcnJ3Sk1Nc1IzenF1VktUbmZvNGZCaDVkMVNWRUFJTXdkQjRjRktrajhnQU5FUDdVSXBwYnBnaGQtcFZHZThwNEtUODl3aXlqd3A2MTl4bWlnYVJ4d0FtalNzR08xQXJIZ1k4MTlaNFRHMkVtRFpPekhYUmYwQUFqWW5F?oc=5) ⭐️ 6.0/10

据 EnergyNow.com 报道，美国战略石油储备（SPR）的原油库存已降至 1983 年以来的最低水平。该消息来源为 RSS 摘要，未提供具体库存量、下降原因或相关时间节点的细节。因此，本次下降的确切幅度和驱动因素仍有待官方数据进一步确认。

rss · Google News Oil &amp; Gas \(EN\) · 12月27日 19:19

**「背景」** 美国战略石油储备（SPR）是美国政府用于应对供应中断的应急原油库存，其库存水平自 2022 年大规模释储以来持续下降。据 EnergyNow.com 报道，截至该报道发布时 SPR 原油库存已降至 1983 年以来的最低水平，但本次报道未提供具体库存量、统计日期或下降原因，相关细节尚待确认。

**「潜在影响」** 战略石油储备处于四十多年来的低位，意味着美国联邦政府应对供应中断时可动用的紧急储备规模显著缩小，这可能影响市场对紧急释放能力的预期。但由于报道未包含具体数字和成因，投资者和业界不宜据此对政策走向或油价形成确定性判断。

**标签**: `#SPR`, `#US policy`, `#inventories`, `#oil markets`

---

<a id="item-oil-gas-news-2"></a>
### [Qatar to buy millions of tons of US LNG as Hormuz blockade, war cuts exports - The Jerusalem Post](https://news.google.com/rss/articles/CBMijwFBVV95cUxOdnpsSW1ia29jcllnbUxhel9EOVdNNnY1U3BkS0hRNlRUTWNsX3BtUE5ZV2FnaXBqbThuS0ZpazBVdjhlY0hPeTJGUnJNQ1k2VzRwaHNGbS1POVhtZWU3dzVGS2RpZG9wX0ZzRGwxVGpPa09sandTcVBGb0ZmVzh1MVhZTEt1Z0w4Tl9nLVRqUQ?oc=5) ⭐️ 6.0/10

Headline-only report claiming Qatar will buy millions of tons of US LNG amid a Hormuz blockade and war cutting exports, without supporting details.

rss · Google News Oil &amp; Gas \(EN\) · 12月27日 10:55

**标签**: `#LNG`, `#Qatar`, `#US LNG`, `#Strait of Hormuz`, `#geopolitics`, `#trade flows`

---

## 文学动态

<a id="item-literature-news-1"></a>
### [《纽约时报书评》评本·拉斯曼处女作小说《杂志》](https://www.nytimes.com/2026/12/27/books/review/magazine-ben-lasman.html) ⭐️ 5.0/10

2026 年 12 月 27 日,《纽约时报书评》刊登亚历山德拉·雅各布斯对本·拉斯曼\(Ben Lasman\)处女作小说《杂志》\(Magazine\)的评论。评论称这部作品为&quot;big-hearted&quot;\(富有同情心的\)的首作,讲述一名经济境遇不断下滑的新闻记者卷入一个可疑梦想的故事。这则书评是该小说公开发表后的重要主流媒体评介之一。

rss · New York Times Books · 12月27日 20:18

**「背景」** 《Magazine》是本·拉斯曼（Ben Lasman）的长篇小说处女作，此番由《纽约时报书评》刊发书评，评论者为亚历山德拉·雅各布斯（Alexandra Jacobs）。书评称这部作品“富有真心”，讲述一位社会阶层下滑的记者被卷入一个可疑梦想的故事；由于现有资料有限，作者此前的写作经历暂无从确认。

**标签**: `#book review`, `#debut novel`, `#fiction`, `#New York Times`

---

<a id="item-literature-news-2"></a>
### [《纽约时报》探讨 HBO《哈利·波特》剧集能否绕开罗琳性别争议](https://www.nytimes.com/2026/12/24/books/harry-potter-jk-rowling-feminism-transgender.html) ⭐️ 5.0/10

《纽约时报》于 2026 年 12 月发布报道，探讨 HBO 正在制作的《哈利·波特》剧集改编。报道指出，J.K.罗琳终于将获得她一直想要的屏幕版《哈利·波特》，但核心问题在于该剧能否避开围绕她在性别与性取向议题上的立场所引发的持续争论。

rss · New York Times Books · 12月27日 03:24

**「背景」** 《哈利·波特》系列是 J.K.罗琳创作、于 1997 年起问世的七部小说，是全球最畅销的图书系列之一，此前的电影改编使她成为世界上最具商业影响力的作家之一。近年来，罗琳因在性别与性向议题上的公开言论引发持续争议，这使 HBO 新剧成为她在原著之外重返该系列核心创作的新尝试。

**「影响」** 该剧集将读者熟悉的系列以剧集形式重新呈现，但关于原作者言论的争论意味着观众和参与创作者仍需面对作品与作者立场之间的公共讨论压力。

**标签**: `#J.K. Rowling`, `#television adaptation`, `#Harry Potter`, `#publishing industry`, `#culture debate`

---