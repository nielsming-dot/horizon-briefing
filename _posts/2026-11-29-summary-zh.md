---
layout: default
title: "Horizon Summary: 2026-11-29 (ZH)"
date: 2026-11-29
lang: zh
---

> 从 134 条内容中筛选出 11 条重要资讯。

---

**AI 动态**
1. [New study casts doubt on how AI companies test the safety systems meant to keep their agents in check](#item-ai-news-1) ⭐️ 7.0/10
2. [英国议会要求 Anthropic 交出未删减版 METR 安全评估报告](#item-ai-news-2) ⭐️ 7.0/10
3. [中国电信开源 Xing4.1-Preview：8192 张升腾 910C 训练的 285B MoE 模型及 32 页技术报告](#item-ai-news-3) ⭐️ 7.0/10

**物理学**
1. [Lab experiment shows how electrons gain energy during magnetic reconnection](#item-physics-news-1) ⭐️ 6.0/10

**天文学**
1. [12 grains of dust found high in Earth&\#x27;s atmosphere reveal secrets of water at the edge of the solar system](#item-astronomy-news-1) ⭐️ 6.0/10

**油气工业**
1. [无人机袭击致哈萨克斯坦出口码头关闭 石油产量骤降](#item-oil-gas-news-1) ⭐️ 7.0/10
2. [伊朗代理石油部长宣布 106 百万立方米天然气重返生产循环](#item-oil-gas-news-2) ⭐️ 6.0/10
3. [特朗普政府阿拉斯加油气租约拍卖吸引 1.63 亿美元投标](#item-oil-gas-news-3) ⭐️ 6.0/10

**文学动态**
1. [迈克尔·麦克道尔《黑水》在法国爆红，家乡阿拉巴马却鲜有人知](#item-literature-news-1) ⭐️ 6.0/10
2. [《纽约时报书评》专栏推介新近恐怖小说](#item-literature-news-2) ⭐️ 5.0/10
3. [文学枢纽周报：海明威百年与德布斯激进化](#item-literature-news-3) ⭐️ 4.0/10

---

## AI 动态

<a id="item-ai-news-1"></a>
### [New study casts doubt on how AI companies test the safety systems meant to keep their agents in check](https://the-decoder.com/new-study-casts-doubt-on-how-ai-companies-test-the-safety-systems-meant-to-keep-their-agents-in-check/) ⭐️ 7.0/10

A UK AI Security Institute study finds that adversarially optimized attacks dramatically degrade an OpenAI production AI-agent monitor, questioning the validity of standard simulated sabotage safety tests.

rss · The Decoder · 11月28日 18:46

**标签**: `#AI safety`, `#evaluations`, `#monitoring`, `#adversarial attacks`, `#AI agents`, `#UK AISI`

---

<a id="item-ai-news-2"></a>
### [英国议会要求 Anthropic 交出未删减版 METR 安全评估报告](https://the-decoder.com/uk-parliament-demands-unredacted-metr-safety-report-after-anthropic-redacts-most-of-the-evidence/) ⭐️ 7.0/10

英国下议院商业、创新、科学与贸易委员会主席 Liam Byrne 于 11 月 27 日致函 Anthropic 英国及爱尔兰负责人 Pip White，要求在 12 月 4 日前提交未删减的完整 METR 报告，并解释删减原因。该报告由 AI 安全组织 METR 于 11 月 5 日发布，评估了 Anthropic 在 10 月份 AI 研发加速的情况，指出其开发速度可能进一步加快 1.3 至 3 倍，且未发现明显瓶颈。METR 公开表示，Anthropic 在发布前删除了报告的大部分内容，包括其称为&\#x27;最具信息量&\#x27;的证据，使公众只能更多地依赖评估者自身的判断。Byrne 正主持一项以 AI 安全为重点的议会调查。

rss · The Decoder · 11月28日 13:42

**「背景」** METR（Model Evaluation &amp; Threat Research）是一家独立的 AI 安全评估机构，负责对前沿 AI 实验室的研发自动化能力进行测评，并依据其结果判断模型是否触发负责任扩展政策（Responsible Scaling Policies）中的更高安全等级。此类评估报告通常由实验室先行发布，实验室可在公开版本中删减涉及其模型与内部流程的敏感细节，而这次争议正是源于 Anthropic 对 2025 年 11 月 5 日 METR 报告的大幅删减——METR 公开表示，这使公众不得不更多依赖评估者的判断而非原始证据。

**「影响」** 对于采用负责任扩展政策、依赖第三方安全评估来约束前沿模型发布的实验室而言，此事件表明立法机构可能要求提供内部风险证据的完整版本，这将影响未来安全评估中保密协议和信息披露条款的谈判方式。目前该请求的结果尚未确定，Anthropic 是否配合仍有待观察。

**标签**: `#AI safety`, `#AI governance`, `#Anthropic`, `#METR`, `#UK Parliament`, `#transparency`, `#regulation`

---

<a id="item-ai-news-3"></a>
### [中国电信开源 Xing4.1-Preview：8192 张升腾 910C 训练的 285B MoE 模型及 32 页技术报告](https://www.qbitai.com/2026/11/513535.html) ⭐️ 7.0/10

中国电信发布了开源模型 Xing4.1-Preview，这是一个总参数 2850 亿、单 token 激活 170 亿的 MoE 模型，从零开始完全在 8192 张升腾 910C 芯片上用 MindSpore 训练，支持百万 token 上下文，主打代码和长程 Agent 任务，并同步公开了一份 32 页技术报告，涵盖架构选型、集群训练方案与 TeleGym 后训练体系。据团队引用的 SuperCLUE 2026 年 11 月榜单，该模型在智能体场景得 96.2 分、代码场景得 73.3 分，均列第三，但这些是第三方榜单结果，尚无独立复现。架构上采用 45 层宽专家设计使训练吞吐提升约 10%，长上下文组合机制在 256K 仿真下比纯 MLA 基线预填充吞吐最高提升 4.68 倍；训练系统以 HSDP 混合分片替代流水线并行，整体端到端吞吐提升约 15%–30%，集群可用率超过 96%。权重以原生 MindSpore 和转换后的 PyTorch 格式开源，可通过 Transformers、SGLang、vLLM 部署，同时提供 API 服务，团队还透露正在升腾平台上训练该系列万亿参数模型。

rss · 量子位 · 11月28日 14:12

**「背景」** 此前，在国产算力上训练大模型多以“成功跑通”式的简报或零星评测出现，缺少可复用的工程细节。中国电信自研的 TeleChat2 系列已覆盖 3B 至 115B 规模，TeleChat3-MoE 进一步探索了千亿到万亿级架构与集群工程；今年 9 月开源的 Xing4.0-29B（29B 端侧模型）是 Xing4 系列的前作，此次发布的 Xing4.1-Preview 是该系列向千亿参数、代码与长程 Agent 方向的延续。

**「影响」** 对于希望在非 NVIDIA 硬件上搭建大规模训练集群的团队，这份报告提供了在 8192 卡规模上验证过的具体工程参照——包括针对 910C 矩阵算力强、向量与带宽受限特点的宽浅架构设计、HSDP 分片策略、cmHC 融合算子与 CPU 绑核调度等，可直接作为实施起点。开发者也可通过转换好的 PyTorch 权重用 vLLM、SGLang 等主流工具部署该模型，无需绑定 MindSpore 生态；但需注意其性能宣称目前主要来自 SuperCLUE 榜单，实际效果仍需自行评估。

**标签**: `#open-weight-models`, `#domestic-AI-chips`, `#MoE`, `#Ascend`, `#MindSpore`, `#training-report`, `#agent-models`

---

## 物理学

<a id="item-physics-news-1"></a>
### [Lab experiment shows how electrons gain energy during magnetic reconnection](https://phys.org/news/2026-11-lab-electrons-gain-energy-magnetic.html) ⭐️ 6.0/10

A laboratory experiment reportedly demonstrates how electrons gain energy during magnetic reconnection, the plasma process behind solar flares.

rss · Phys.org Physics · 11月28日 20:00

**标签**: `#plasma physics`, `#magnetic reconnection`, `#electron acceleration`, `#laboratory astrophysics`, `#solar flares`

---

## 天文学

<a id="item-astronomy-news-1"></a>
### [12 grains of dust found high in Earth&\#x27;s atmosphere reveal secrets of water at the edge of the solar system](https://www.space.com/astronomy/solar-system/12-grains-of-dust-found-high-in-earths-atmosphere-reveal-secrets-of-water-at-the-edge-of-the-solar-system) ⭐️ 6.0/10

Twelve Kuiper Belt dust grains captured from Earth&\#x27;s stratosphere show signs of interaction with isotopically heavy water, hinting at a water reservoir in the outer solar system relevant to planet-formation models.

rss · Space.com · 11月28日 11:00

**标签**: `#solar system`, `#Kuiper Belt`, `#water isotopes`, `#cosmochemistry`, `#interplanetary dust`

---

## 油气工业

<a id="item-oil-gas-news-1"></a>
### [无人机袭击致哈萨克斯坦出口码头关闭 石油产量骤降](https://news.google.com/rss/articles/CBMixwFBVV95cUxNUEN3X1RsX3VzbUFYalIxUExOdi1DaVBsNnVkTV9LS0F4dm9XS2xxc0p5UmxzWWVzblYzZzlRMnBHMVNqX1pQeFhmcnFxX0ROQmo2TWRWYUlFZC1xdlcyUzJfT0VOMWhoaUxOZWx3OVc2M2JYQzkxeHZuakxVc2NjZ25GaGNzQjF4aThHR1lydWdXZ2NJM0ZpWERqdTN3VUxNbW01UnVwV3BPd25IZDV4d002U0RyZ0djZFVPSGdUUEZiTDIzaWp3?oc=5) ⭐️ 7.0/10

据 EnergyNow.com 援引消息人士报道,哈萨克斯坦一石油出口码头因无人机袭击被迫关闭,导致该国石油产量大幅下滑。目前消息来源为匿名消息人士,报道称未提供具体码头名称、受影响产量\(桶/日\)、预计中断时长等量化数据。相关减产规模与码头恢复时间尚待官方或运营方确认。

rss · Google News Oil &amp; Gas \(EN\) · 11月28日 12:03

**「背景」** 哈萨克斯坦是全球十大产油国之一，其原油出口高度依赖经由俄罗斯黑海之滨的里海管道联盟（CPC）主要出口终端外输。据此前报道，该终端因疑似乌克兰无人机袭击而被迫关闭后，哈萨克斯坦的日产量一度减半以上；官方随后也承认，2026 年的原油和凝析油产量将无法达到上一年的历史高位。

**「潜在影响」** 若出口码头停运持续,哈萨克斯坦原油经该终端的外运通道受阻,田吉兹等依赖该出口路线的产区可能被迫减产,短期内收紧里海原油供应并影响对欧洲及亚洲买家的交付;在缺乏具体产量数据的情况下,实际影响程度仍有待后续核实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.reuters.com/business/energy/kazakhstans-daily-oil-output-halves-after-exporting-terminal-closure-source-says-2026-07-27/">Kazakhstan&#x27;s daily oil output halves after export terminal ...</a></li>
<li><a href="https://www.upstreamonline.com/production/black-sea-terminal-attacks-dent-kazakhstan-oil-ambitions/2-1-2033986">Black Sea terminal attacks dent Kazakhstan oil ambitions</a></li>

</ul>
</details>

**标签**: `#Kazakhstan`, `#supply disruption`, `#drone attacks`, `#export terminal`, `#oil output`

---

<a id="item-oil-gas-news-2"></a>
### [伊朗代理石油部长宣布 106 百万立方米天然气重返生产循环](https://news.google.com/rss/articles/CBMirAFBVV95cUxNT283a3lwMGMyb3ZUUTIzbDJmb21vX09RcUc5TlpCRC1TQzF3eEotWXBYVmdsR3VNSGJvT1JTRzY1Z0lDdGtWTnlwOXBJR0pPTHpSZ29CVi1UcVc1VmprRVFJcXdTaFliVHE4VC1QYzdSTkhPUzlSQ0xoUFZrcENpR0x4VGNBVnpONUs3Xy1ORXFNSG51Vnh3SkhtOWhoMUUyRW9CZXVTNW1jS3hM?oc=5) ⭐️ 6.0/10

据 Tehran Times 报道，伊朗代理石油部长宣布 106 百万立方米天然气重新回归生产循环。该消息是一项具体的供应恢复公告，涉及伊朗石油部主管的天然气生产。报道未说明这些天然气来自哪些气田、复产的具体时间安排，也未解释产量此前中断的原因。

rss · Google News Oil &amp; Gas \(EN\) · 11月28日 15:48

**「背景」** 伊朗天然气产量长期受到制裁、上游投资不足和老化设施的限制，冬季高峰期国内供应缺口突出，因此恢复停产产能一直是伊朗石油部的优先任务。此次由代石油部长宣布 106 百万立方米/日的天然气重新投入生产循环，是在供应紧张的背景下对国内产气能力的常规运营层面通报。来源信息未说明涉及的具体气田、恢复时间表或产量恢复的依据细节，相关不确定性应予以保留。

**「潜在影响」** 这一复产规模相当于伊朗全国日常供气量的重要组成部分，将缓解国内冬季供暖和工业用气的供应压力。但由于公告缺少气田名称和复产时间表，其对供应持续性的实际影响尚待后续运营数据确认。

**标签**: `#Iran`, `#natural gas`, `#production`, `#oil ministry`, `#supply`

---

<a id="item-oil-gas-news-3"></a>
### [特朗普政府阿拉斯加油气租约拍卖吸引 1.63 亿美元投标](https://news.google.com/rss/articles/CBMivgFBVV95cUxNVlA0MURHODIwellzbHRRZkM2ckxaNTMwM1NNNnBrQm81MllVS0g1LWVVVHY0RXpKT3Z4SWxOQVItQU92RGVnemtUbmJMYmJvWjQzZHJZcFB3T2ROY0x4ZDlOLXp5ZWxfQ3FTOVZNZFF4R2pNUWFaa3hzOGZCTXZyYlhQVGhHV1RoMHRLWnhWdG5vVENqRDg2TkZMT1F3dy1PLVZFank3aXlabEFPM2ZNenoyUHRMdUhxTzBTYUlB?oc=5) ⭐️ 6.0/10

特朗普政府举行的阿拉斯加石油和天然气租约拍卖共吸引了 1.63 亿美元的投标,多家大型油气企业参与竞标。此次租约授予处于项目早期阶段,尚未涉及最终投资决定或产量部署。据现有报道,具体的竞标区块面积、中标企业名单及资源量数据尚未披露。

rss · Google News Oil &amp; Gas \(EN\) · 11月28日 12:57

**「背景」** 此次招标针对阿拉斯加北坡庞大的国家石油储备区（NPR-A），康菲石油和埃克森美孚等大型石油公司均参与竞标，最终高价出价总额达创纪录的 1.63 亿美元。相比之下，上一次 NPR-A 租约拍卖于 2019 年举行，当时仅吸引 1130 万美元出价，覆盖约 105 万英亩土地，此次结果标志着行业对该区域兴趣的显著回升。阿拉斯加州政府官员及部分原住民团体支持石油和天然气钻探，因为其贡献税收并创造就业机会。

**「影响分析」** 大型油气企业的参与表明主要运营商对在阿拉斯加联邦土地获取勘探权益具有持续意愿,但租约授予后项目仍需经过勘探、评估和审批阶段,短期内不会对实际供应量产生影响。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.miningweekly.com/article/trump-alaska-lease-sale-draws-record-163m-from-oil-majors-2026-03-19">Trump Alaska lease sale draws record $ 163 m from oil majors</a></li>
<li><a href="https://www.bloomberg.com/news/articles/2026-03-18/oil-giants-bid-163-million-in-trump-s-record-alaska-lease-sale">Oil Giants Bid $ 163 Million in Trump ’s Record Alaska Lease Sale</a></li>

</ul>
</details>

**标签**: `#Alaska`, `#lease sale`, `#US policy`, `#licensing`, `#majors`

---

## 文学动态

<a id="item-literature-news-1"></a>
### [迈克尔·麦克道尔《黑水》在法国爆红，家乡阿拉巴马却鲜有人知](https://www.nytimes.com/2026/11/28/books/michael-mcdowell-blackwater-perdido-alabama.html) ⭐️ 6.0/10

《纽约时报》11 月 28 日刊文，介绍迈克尔·麦克道尔的恐怖小说系列《黑水》（Blackwater）在欧洲大陆意外走红的情况。这套以麦克度成长的阿拉巴马州南部为背景的作品，在法国成为现象级畅销书，但其故事发生地——阿拉巴马州南部——当地几乎无人知晓这位作家。文章由 Georgia Gee 撰写，探讨了翻译、地方书写与一位邪典恐怖作家身后声誉之间的错位。

rss · New York Times Books · 11月28日 10:00

**「背景」** 迈克尔·麦克道尔是一位在南方阿拉巴马州长大的美国恐怖小说作家，其六部曲《黑水》以家乡的佩尔迪多地区为背景，长期属于 cult 经典，在本土读者中鲜为人知。近年来这部作品经由法语翻译在欧洲——尤其是在法国——获得意想不到的热烈反响，形成了作家声誉在异国远超其故乡的反差，这也是《纽约时报》此次报道的核心语境。

**「影响」** 《黑水》在法国的走红意味着该系列的外语市场需求已被验证，这通常会推动更多译本和英语世界的再版，让麦克道尔的作品触达更广泛的读者群体。

**标签**: `#literary news`, `#translation`, `#horror fiction`, `#Michael McDowell`, `#France`, `#reception`, `#regional literature`

---

<a id="item-literature-news-2"></a>
### [《纽约时报书评》专栏推介新近恐怖小说](https://www.nytimes.com/2026/11/28/books/review/new-horror-novels.html) ⭐️ 5.0/10

《纽约时报书评》于 2026 年 11 月 28 日刊登 Emily C. Hughes 的专栏文章，对一批新出版的恐怖小说进行盘点推荐。作者称这些作品为“精彩的新恐怖小说”，文章属于常规的新书推介栏目。来源内容未列出具体书名或作者，故本文的评论细节无法进一步说明。

rss · New York Times Books · 11月28日 16:10

**「背景」** 新书 roundup（书评合集）是《纽约时报书评》的常见栏目形式，由专栏作者按类型或主题汇总评介近期出版物。此次文章聚焦恐怖类型，反映了该类型在当代文学评论中的持续关注。由于来源未提供所评书目，本篇在书评版面上的具体分量难以判断。

**标签**: `#horror`, `#book review`, `#new releases`, `#roundup`

---

<a id="item-literature-news-3"></a>
### [文学枢纽周报：海明威百年与德布斯激进化](https://lithub.com/lit-hub-weekly-november-23-27-2026/) ⭐️ 4.0/10

Lit Hub 于 2026 年 11 月 28 日发布了 11 月 23 日至 27 日的每周文摘，汇集多家刊物的批评与随笔。重点内容包括哈里·斯特科普洛斯为《太阳照常升起》出版百年撰写的评论，探讨海明威海外生活经验与其异性恋规范的坚持之间的张力；以及一篇关于美国社会主义者尤金·V·德布斯如何走向激进化并反过来重塑国家的传记文章。其他条目涵盖理查德·拉索谈焦虑与强迫症对其写作的影响、性学先驱凯瑟琳·比门特·戴维斯的历史、劳拉·米勒重读德里罗以化名出版的曲棍球小说《亚马逊人》，以及菲利普·罗斯与珍妮特·马尔科姆之间荒诞传真往来的轶闻。文摘还收录了凯恩奖得主西姆巴拉谢·斯泰恩·昆迪泽扎回应 AI 争议的访谈，以及奥斯汀、沃顿和斯坦贝克作品改编剧集的编剧对谈。

rss · Literary Hub · 11月28日 11:30

**「背景」** Lit Hub（Literary Hub）是一家每日更新的文学网站，其每周综述汇编来自多家媒体的批评文章、传记摘录与文化随笔，本身不报道单一重大事件。本期涵盖的《太阳照常升起》百年评论延续了 2026 年海明威处女作出版百年的纪念性写作，而关于尤金·V·德布斯的文章则属于社会主义政治人物传记类内容。其余条目——如理查德·拉索谈焦虑与写作、菲利普·罗斯与珍妮特·马尔科姆的传真通信、丹·迪里奥的化名小说重估——均为常规批评与随笔的聚合，而非独立的出版新闻。

**「影响」** 对读者而言，这份周报将分散在《纽约客》《纽约书评》等多家媒体的单篇批评与随笔集中汇总，便于跟踪当前文学批评与传记写作的焦点话题。

**标签**: `#roundup`, `#criticism`, `#literary history`, `#Hemingway`, `#Eugene V. Debs`

---