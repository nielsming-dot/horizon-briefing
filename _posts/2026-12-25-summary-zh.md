---
layout: default
title: "Horizon Summary: 2026-12-25 (ZH)"
date: 2026-12-25
lang: zh
---

> 从 241 条内容中筛选出 22 条重要资讯。

---

**科技新闻**
1. [上游 anacron 2.3-46 至 2.3-53 版本被发现植入后门](#item-tech-news-1) ⭐️ 9.0/10
2. [研究者在 AirDrop 中发现从 TLS 缺陷出发的全链 0-click 漏洞利用](#item-tech-news-2) ⭐️ 9.0/10
3. [荷兰法院下令 Meta 停售智能眼镜](#item-tech-news-3) ⭐️ 8.0/10
4. [Jeff Geerling 在 Arm 主机上跑通 macOS,并自研 AMD RDNA3 Metal 驱动](#item-tech-news-4) ⭐️ 7.0/10
5. [法庭文件曝光：Meta 员工承认 AI 可能分流出版商流量](#item-tech-news-5) ⭐️ 7.0/10

**物理学**
1. [超强磁场下笼目量子磁体首次呈现 5/9 分数磁化平台](#item-physics-news-1) ⭐️ 6.0/10

**天文学**
1. [哈勃首次观测到恒星磁场虹吸系外行星逃逸大气](#item-astronomy-news-1) ⭐️ 7.0/10
2. [韦布望远镜发现早期星系群&quot;The Bazaar&quot;，正在形成星系团核心](#item-astronomy-news-2) ⭐️ 6.0/10
3. [OSIRIS-APEX 回望地球：以单点光谱识别海洋耀光](#item-astronomy-news-3) ⭐️ 6.0/10

**航天动态**
1. [Stuck coolant line connector throws wrench into spacewalk timeline](#item-aerospace-news-1) ⭐️ 7.0/10

**化工与化学**
1. [X 射线首次捕获产甲烷关键酶活性状态的原子结构](#item-chemical-news-1) ⭐️ 6.0/10

**油气工业**
1. [法院驳回油气行业对新墨西哥州采出水规则的上诉](#item-oil-gas-news-1) ⭐️ 6.0/10
2. [乌兹别克斯坦总统因燃油短缺解职国家油气公司负责人](#item-oil-gas-news-2) ⭐️ 6.0/10
3. [美国第二次借出 850 万桶战略石油储备原油](#item-oil-gas-news-3) ⭐️ 6.0/10
4. [264 亿美元 LNG 巨型项目及多重挑战料将影响 2027 年拉美天然气格局](#item-oil-gas-news-4) ⭐️ 6.0/10
5. [EPA 提议取消油气行业甲烷超级排放源监测计划](#item-oil-gas-news-5) ⭐️ 6.0/10
6. [SNEPCo 计划 2027 年前后推进 50 亿美元 Bonga North 深水项目投产](#item-oil-gas-news-6) ⭐️ 6.0/10
7. [韩国冻结油价上限机制，炼厂补偿款已超 2 万亿韩元](#item-oil-gas-news-7) ⭐️ 6.0/10

**文学动态**
1. [传记作家迈克尔·霍尔罗伊德去世，享年 91 岁](#item-literature-news-1) ⭐️ 8.0/10
2. [被窃近百年后,《白鲸》初版书重现拍场](#item-literature-news-2) ⭐️ 7.0/10
3. [以无家可归经历回忆录闻名的作家李·斯特林格逝世](#item-literature-news-3) ⭐️ 6.0/10
4. [《纽约时报》探讨 HBO 版《哈利·波特》剧集能否回避罗琳性别政治争议](#item-literature-news-4) ⭐️ 6.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [上游 anacron 2.3-46 至 2.3-53 版本被发现植入后门](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 9.0/10

上游 anacron 的近期版本 2.3-46 至 2.3-53 中被发现植入了后门，相关报告发布于 oss-security 邮件列表，引发了供应链安全分析。受影响的版本比 Debian 稳定版（trixie 仅为 2.3-43）中的包更新，因此 Debian 稳定版用户不受影响，但 Ubuntu 26.10 和 Kali Linux 已发布了受影响的包版本。该后门的载荷从 /tmp 读取，本质上是本地提权，而非远程利用。

hackernews · amlweems · 12月24日 19:48 · [社区讨论](https://news.ycombinator.com/item?id=51041924)

**「背景」** anacron 是 cron 的补充工具，为挂起（suspend-to-ram）等场景提供定时任务回补能力，在桌面和笔记本 Linux 发行版中常随 task-desktop、task-laptop 等默认安装。据后续报道，该后门自 2025 年 12 月起存在于上游版本 2.3-46 至 2.3-53 中，Google 安全研究人员称其允许攻击者以 root 身份执行与硬编码 SHA-256 哈希匹配的约 4KB 载荷。

**「影响与排查建议」** 运行 Ubuntu 26.10、Kali Linux、Debian testing/sid 或 27.04 日常构建版并安装了 anacron 的系统可能受影响，其中 Ubuntu 26.10 桌面版默认安装 anacron。社区成员 shmulc 指出，在 anacron 运行后仅查找 /tmp 下 4096 字节的文件是无效的，因为 anacron 会添加邮件头，使文件大小达到约 4300 字节；他建议使用 grep 在 /tmp/anacron-\* 中查找特定 Message-ID 头来进行检测（前提是文件未被删除）。

**「社区讨论」** 评论者 mzajc 和 aphysically 对攻击者的目标提出了疑问：该载荷需要攻击者至少能够在 /tmp 写入文件，因此后门只能实现本地提权，对于费力进行社工渗透来说收益似乎有限。eikenberry 则质疑如此大规模的改动为何能合入一个老旧稳定的项目，怀疑审查流程形同虚设。

<details><summary>参考链接</summary>
<ul>
<li>Google finds backdoor in anacron that runs payload as root | LavX News</li>
<li>Google Security uncovers year-long root backdoor in upstream Debian anacron | MLQ.ai</li>

</ul>
</details>

**标签**: `#security`, `#supply-chain`, `#linux`, `#backdoor`, `#open-source`

---

<a id="item-tech-news-2"></a>
### [研究者在 AirDrop 中发现从 TLS 缺陷出发的全链 0-click 漏洞利用](https://calif.io/research/airdrop) ⭐️ 9.0/10

安全研究人员公开了一条针对苹果 AirDrop 的完整 0-click 漏洞利用链：攻击起点是一个 TLS 缺陷，随后进一步串联了一个 PDF 查看器漏洞，攻击者无需用户任何交互即可完成利用。该研究针对广泛使用的苹果设备上的 AirDrop 功能，表明即使不点击任何内容，附近攻击者也可能通过文件共享机制发起攻击。目前来源材料未说明具体受影响的系统版本、漏洞编号或苹果是否已发布修复。

hackernews · tech234a · 12月24日 21:42 · [社区讨论](https://news.ycombinator.com/item?id=51043148)

**「背景」** AirDrop 是苹果设备间通过无线方式分享文件的功能，其握手过程依赖 TLS（传输层安全协议）来验证 nearby 设备的身份。研究者描述的攻击正是利用该 TLS 验证中的一个缺陷，使攻击者的笔记本电脑能冒充目标手机的所有者，从而让目标设备自动接受并打开攻击者发送的 PDF，再借此触发 PDF 查看器漏洞，形成无需用户点击的完整五阶段攻击链。

**「影响」** 使用 AirDrop 的苹果设备用户面临无需交互的远程攻击面，尤其是在公共场所开启 AirDrop 对所有人可见的场景。用户应关注苹果的后续安全更新，并在补丁发布前考虑将 AirDrop 接收范围限制为仅联系人或关闭该功能。

**「社区讨论」** 有评论者质疑 iOS 的 PDF 查看器为何频繁成为漏洞利用目标，并认为其似乎缺乏足够的沙箱隔离；另一位评论者则指出 PDF 漏洞并非 iOS 独有，但承认 AirDrop 漏洞与 PDF 漏洞的组合攻击链尤其危险。这些属于社区观点，具体沙箱实现细节仍需以官方技术资料为准。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://calif.io/research/airdrop">A full 0 - click AirDrop chain from a TLS bug , plus a second attack...</a></li>

</ul>
</details>

**标签**: `#security`, `#airdrop`, `#tls`, `#0-click-exploit`, `#ios`

---

<a id="item-tech-news-3"></a>
### [荷兰法院下令 Meta 停售智能眼镜](https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/) ⭐️ 8.0/10

荷兰阿姆斯特丹法院于 2026 年 12 月 24 日下令 Meta 立即停止在荷兰销售其智能眼镜,理由是 Meta 未能为旁观者提供隐私保护,且在处理摄像头拍摄内容时违反了欧盟 GDPR。除停止销售外,法院还禁止 Meta 处理荷兰居民的录像数据或将其用于 AI 模型训练。Meta 须在 1 月 18 日前合规,否则将面临每天约 107,000 欧元\(约 10 万美元\)、上限 1,000 万欧元的罚款。

hackernews · jacquesm · 12月24日 11:23 · [社区讨论](https://news.ycombinator.com/item?id=51036098)

**「背景」** 涉事产品是 Meta 与雷朋母公司陆逊梯卡合作推出的雷朋 Meta 智能眼镜，其摄像头指示灯在拍摄时会亮起，但旁观者往往难以察觉。欧盟《通用数据保护条例》（GDPR）要求对个人数据的处理必须有合法依据并采取充分保护措施，此前的监管实践通常针对网站和企业数据处理，而此次是法院将该框架适用于消费级可穿戴设备的隐蔽拍摄场景。多家外媒证实了法院裁定 Meta 违反 GDPR、罚款自 1 月 18 日起生效的细节。

**「影响」** 荷兰消费者将无法合法购买 Ray-Ban Meta 等 Meta 智能眼镜,而已售设备的录像数据处理也被禁止,Meta 需在 1 月 18 日前调整其在荷兰的数据处理流程,否则将累积巨额罚款。

**「社区讨论」**  Hacker News 上有评论者赞赏法院的立场,引用判决理由称旁观者被迫自行判断眼前的&quot;普通眼镜&quot;是否正在偷拍;也有评论者质疑其一致性,认为商店监控和隐藏的手机摄像头同样存在,不应有差别待遇。另有用户指出,在荷兰用隐蔽设备偷拍陌生人本已触犯刑法\(Art. 139a–b、441b\),且被告还包括眼镜巨头 Luxottica,而 Ray-Ban 品牌在舆论中几乎未受影响。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.yahoo.com/news/world/articles/dutch-court-orders-meta-pull-155929967.html?fr=sycsrp_catchall">Dutch Court Orders Meta to Pull Smart Glasses From Sale in ...</a></li>
<li><a href="https://www.aljazeera.com/news/2026/12/24/dutch-court-orders-meta-to-halt-sales-of-smart-glasses-over-privacy-fears">Dutch court orders Meta to halt sales of smart glasses over ...</a></li>

</ul>
</details>

**标签**: `#privacy`, `#wearables`, `#regulation`, `#Meta`, `#surveillance`

---

<a id="item-tech-news-4"></a>
### [Jeff Geerling 在 Arm 主机上跑通 macOS,并自研 AMD RDNA3 Metal 驱动](https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/) ⭐️ 7.0/10

Jeff Geerling 演示了在 System76 Thelio Astra\(基于 Arm 的主机\)上运行 macOS,并为此编写了支持 AMD RDNA3 GPU 的自定义 Metal 显卡驱动。这表明在 Apple 于 2020 年转向自研 Arm 芯片并宣布终止 Intel 支持、社区普遍认为 Hackintosh 已终结之后,这一玩法仍能延续。这是一个个人项目演示,尚无迹象表明可以在主流硬件上稳定日用。

hackernews · trollied · 12月24日 15:42 · [社区讨论](https://news.ycombinator.com/item?id=51039008)

**「背景」** 传统 Hackintosh 是指通过 OpenCore 等引导工具把 macOS 安装在 Intel 架构的 PC 硬件上，这条路线在苹果转向自研 Apple Silicon 并宣布放弃 Intel Mac 支持后普遍被认为已走到尽头，因为新版 macOS 不再支持 x86。此次 Geerling 的实现则是在 Arm 架构的 System76 Thelio Astra（搭载 Ampere Altra Max 处理器）上运行 macOS，并自行编写了支持 AMD Polaris、RDNA2 和 RDNA3 显卡的 Metal 驱动，其中开发过程借助 AI 辅助调试渲染问题。

**「影响」** 对 Hackintosh 爱好者而言,这条路已从购买兼容 Intel 配件转为复刻 Arm 硬件并自行补齐 GPU 驱动,门槛和成本都更高,且 Metal 驱动没有官方规范文档,兼容性和正确性需自行验证。

**「社区讨论」** 自称曾维护 macOS GPU 驱动相关工作的 matthewfcarlson 表示,即便 Intel 支持终止后,他的团队仍不断收到看似 Bug 报告实为 Hackintosh 的问题;metal2vulkan 作者 steelbrain 则主动提供了一套 Metal 一致性测试套件,建议 Geerling 用它验证该驱动的正确性。也有评论如 orthogonal\_cube 指出,这类 Arm 方案的成本可能比过去的 Intel Hackintosh 更高。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/">An Arm Hackintosh with a Metal driver for AMD ... - Jeff Geerling</a></li>
<li><a href="https://appleinsider.com/articles/26/12/24/arm-hackintosh-with-128-cores-hints-at-what-mac-pro-could-have-been">ARM Hackintosh with 128 cores shows Mac Pro&#x27;s lost potential</a></li>

</ul>
</details>

**标签**: `#hackintosh`, `#macos`, `#gpu-drivers`, `#metal`, `#arm-hardware`

---

<a id="item-tech-news-5"></a>
### [法庭文件曝光：Meta 员工承认 AI 可能分流出版商流量](https://www.theverge.com/ai-artificial-intelligence/1062683/meta-entrepreneur-lawsuit-unredacted-quotes) ⭐️ 7.0/10

在《Entrepreneur》杂志起诉 Meta 的版权诉讼中，一份去除遮盖的法庭文件直接引用了 Meta 员工对其 AI 模型的内部讨论。有员工承认&quot;我们正在去中介化网站&quot;，并指出风险在于&quot;我们把流量从出版商的链接上引走&quot;；另一人直言&quot;我们正从他们的内容中获益，却不分享收益&quot;。这些引述由 Jason Kint 对该文件的分析披露，目前属于原告方在诉讼中提交的材料，尚不构成法院对 Meta 行为的最终认定。

rss · The Verge · 12月24日 13:08

**「背景」** 此案为 Entrepreneur Media 诉 Meta Platforms 版权诉讼（案号 3:25-cv-09579），《Entrepreneur》杂志指控 Meta 未经许可使用其内容训练 AI 模型。此次曝光的关键在于一份此前被遮盖的法庭文件被解除涂黑处理，直接引用了 Meta 员工的内部言论，使其成为 AI 训练数据与版权争议中少见的来自被告内部的第一手表述。

**「影响」** 这些员工内部言论可能成为该案中的关键证据，支持出版商关于 AI 公司在未获补偿的情况下使用其内容、同时削弱其流量与广告收入的指控。对于内容行业而言，此案的走向可能影响未来 AI 训练数据授权与诉讼策略，出版商或会援引类似证据推进索赔或谈判。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.courtlistener.com/docket/71883091/entrepreneur-media-llc-v-meta-platforms-inc/">Entrepreneur Media, LLC v. Meta Platforms, Inc., 3:25-cv ...</a></li>

</ul>
</details>

**标签**: `#ai-copyright`, `#meta`, `#legal`, `#publishing`, `#generative-ai`

---

## 物理学

<a id="item-physics-news-1"></a>
### [超强磁场下笼目量子磁体首次呈现 5/9 分数磁化平台](https://phys.org/news/2026-12-ultrastrong-fields-reveal-fractional-magnetization.html) ⭐️ 6.0/10

一个国际研究团队利用东京大学物性研究所（ISSP）高达 120 特斯拉的超高强度脉冲磁场，首次在一种笼目（kagome）量子磁体中观测到 5/9 分数磁化平台。磁化平台指磁化强度在一段磁场区间内保持不变，而 5/9 这一分数值此前未在此类几何受阻挫材料中被观测到。该结果为理解几何受阻挫磁体的量子行为提供了新线索，但据现有报道，材料的具体成分、测量不确定度、与理论模型的定量比较以及发表状态（是否经同行评审）均未披露。

rss · Phys.org Physics · 12月24日 16:20

**「背景」** 在笼目（kagome）晶格中，自旋排列在共顶点的三角形网络上，几何阻挫使自旋无法同时满足所有相互作用，从而催生丰富的量子态。磁化平台是指磁化强度在一段磁场范围内保持不变的现象，而其取值为饱和值的有理分数（如此次观测到的 5/9）被认为是量子化自旋构型如“自旋晶体”或磁多体局域态的特征。此类平台通常出现在中等磁场区间，5/9 这一比例需要在极端强场下才能探测到，因此世界各地的脉冲强磁场装置成为观测这类分数磁化平台的关键手段。

**「影响」** 5/9 平台的观测为受阻挫磁体亚领域的理论工作提供了新的实验基准，可用来检验关于笼目晶格上磁化平台序列及其与磁有序、量子涨落关系的模型预测。

**标签**: `#kagome magnet`, `#magnetization plateau`, `#high magnetic fields`, `#geometric frustration`, `#quantum magnetism`

---

## 天文学

<a id="item-astronomy-news-1"></a>
### [哈勃首次观测到恒星磁场虹吸系外行星逃逸大气](https://phys.org/news/2026-12-hubble-star-magnetic-field-siphoning.html) ⭐️ 7.0/10

天文学家利用 NASA 哈勃太空望远镜观测到一个近距离绕其恒星运行的系外行星，其大气不仅被活跃恒星的风与辐射剥离，还被恒星的磁场引导流向恒星。这是首次观测到这种“磁虹吸”现象，属于磁恒星-行星相互作用（magnetic star-planet interaction）的一种。该结果目前基于单一未证实的观测，尚待后续观测确认。

rss · Phys.org Space · 12月24日 15:47

**「背景」** 近距离轨道上的年轻系外行星会持续暴露于主星强烈的风与辐射之下，这些作用足以剥离行星大气，使其逃逸到太空中。此类大气逃逸在以往的观测中已被确认，但本次哈勃观测显示，行星大气不仅被移除，还被恒星磁场引导流向恒星本身，这属于磁恒星-行星相互作用的一种形式，此前从未被观测到。

**「影响」** 这一观测为磁场主导的恒星-行星相互作用提供了首个实例，有助于约束大气逃逸模型中恒星磁场对逃逸物质输运方向的修正。

**标签**: `#exoplanets`, `#Hubble`, `#atmospheric escape`, `#magnetic star-planet interaction`, `#discovery`

---

<a id="item-astronomy-news-2"></a>
### [韦布望远镜发现早期星系群&quot;The Bazaar&quot;，正在形成星系团核心](https://phys.org/news/2026-12-jwst-bazaar-group-early-galaxies.html) ⭐️ 6.0/10

天文学家利用詹姆斯·韦布空间望远镜（JWST）观测到一个位于红移 3.74 的紧凑星系群，昵称&quot;The Bazaar&quot;，即大爆炸后仅约 17 亿年时的宇宙结构。该系统由一个质量较大的中央星系和若干近距伴星系组成，其中一颗富含气体的并合星系中存在一个活动黑洞。研究团队认为该星系群正在组装成最亮团星系（BCG）的核心。这一结果来自 12 月 8 日提交至 arXiv 预印本服务器的论文，尚未经过同行评审。

rss · Phys.org Space · 12月24日 20:20

**「背景」** 最亮星系团星系（BCG）是星系团中央的巨型星系，通常被认为是通过吸积和并合周围星系逐步成长起来的。红移 3.74 对应的宇宙年龄仅约 17 亿年，此类正在组装中的 BCG 前身（proto-BCG）为直接检验星系并合与气体消耗模型提供了观测窗口。该结果以预印本形式发布于 arXiv（编号 arXiv.2612.13863），尚未经同行评审。

<details><summary>参考链接</summary>
<ul>
<li>JWST spots &#x27;The Bazaar,&#x27; a group of early galaxies taking shape as a galaxy cluster core</li>
<li>GLIMPSE-D: Both internal and environmental processes form the “Bazaar” Proto-BCG at 𝑧=3.74</li>
<li>Webb telescope spots &#x27;The Bazaar&#x27;, a young galaxy-cluster core forming 1.7 billion years after the Big Bang - NewsLantern</li>

</ul>
</details>

**标签**: `#JWST`, `#galaxy clusters`, `#protocluster`, `#high-redshift galaxies`, `#galaxy evolution`, `#black holes`

---

<a id="item-astronomy-news-3"></a>
### [OSIRIS-APEX 回望地球：以单点光谱识别海洋耀光](https://arstechnica.com/science/2026/12/a-spacecraft-looked-back-at-earth-to-see-how-to-spot-oceans-on-exoplanets/) ⭐️ 6.0/10

由 NASA 戈达德航天中心行星科学家 Amy Simon 领导的团队在近期发表于《自然》的研究中,利用 OSIRIS-APEX 航天器在地球呈现为遥远、部分被照亮的月牙形时对其进行了观测。观测光谱捕捉到太阳光从地球海洋表面反射形成的耀光信号,表明在仅能将行星视为一个光点的情况下,仍可能探测到液态水海洋。这项工作为计划于 2040 年代发射、旨在对近邻恒星周围类地行星成像的宜居世界天文台\(Habitable Worlds Observatory\)提供了方法学验证。与 1990 年旅行者 1 号拍摄的不足一个像素的&quot;暗淡蓝点&quot;相比,此次研究展示了通过光谱学而非成像来识别水世界的可行路径。

rss · Ars Technica Science · 12月24日 15:00

**「背景」** 海洋镜面反射（glint）是阳光在液体表面发生的镜面散射，会让行星光谱在特定相位角出现明显增亮，因此被视为液态水的潜在标志。然而，从远处看去，地球等类地行星只是一个单点光源，无法直接分辨明暗表面，这就需要用单点光谱来确认该信号是否仍然可辨。此前 NASA 的旅行者 1 号在 1990 年拍摄过不足一个像素的地球影像，而计划于 2040 年代发射的宜居世界天文台，将需要这类以地球为参照的校准数据来判断遥远行星上是否存在海洋。

**「影响」** 该结果为宜居世界天文台的观测策略提供了直接依据:未来任务可将海洋耀光作为单点光谱中的可识别特征,用于在系外行星中筛选液态水世界,而无需分辨行星圆面。

**标签**: `#exoplanets`, `#biosignatures`, `#ocean-glint`, `#Habitable Worlds Observatory`, `#OSIRIS-APEX`, `#Earth-observation`

---

## 航天动态

<a id="item-aerospace-news-1"></a>
### [Stuck coolant line connector throws wrench into spacewalk timeline](https://spaceflightnow.com/2026/12/24/emergency-spacewalk-begins-to-replace-failed-space-station-coolant-pump/) ⭐️ 7.0/10

Two astronauts on an urgent Christmas Eve spacewalk failed to free a stuck ammonia line connector while replacing a failed ISS coolant pump, delaying the work to a planned Saturday spacewalk.

rss · Spaceflight Now · 12月24日 13:35

**标签**: `#ISS`, `#spacewalk`, `#coolant pump`, `#NASA`, `#anomaly`

---

## 化工与化学

<a id="item-chemical-news-1"></a>
### [X 射线首次捕获产甲烷关键酶活性状态的原子结构](https://phys.org/news/2026-12-rays-capture-atomic-snapshot-key.html) ⭐️ 6.0/10

研究人员利用 X 射线技术首次解析了产甲烷微生物关键酶——甲基辅酶 M 还原酶活性状态的原子级结构，为历时近四十年的结构性研究工作画上句点。该酶负责产生全球大部分甲烷，而甲烷是天然气的主要成分。这是基础科学层面的重大进展，目前尚无量化的工艺或经济影响被证实。

rss · Phys.org Chemistry · 12月24日 14:20

**「背景」** 甲基辅酶 M 还原酶（MCR）是产甲烷古菌合成地球大部分甲烷的关键酶，也是甲烷氧化代谢的核心。尽管该酶自上世纪八十年代末以来已被广泛研究，此前的结构生物学工作主要针对非活性状态，其活性状态下的原子级结构细节长期缺失。此次 X 射线晶体学结果填补了这一近四十年的结构生物学空白。

**标签**: `#structural biology`, `#enzymology`, `#methane`, `#catalysis`, `#fundamental research`

---

## 油气工业

<a id="item-oil-gas-news-1"></a>
### [法院驳回油气行业对新墨西哥州采出水规则的上诉](https://news.google.com/rss/articles/CBMiiAJBVV95cUxOVTJ2VGdpYzVfT09EX19jVDRqUTFrLXY4YUIyUmJwNExEM2h4LTJndi0ycHJBMEJNdU52eEJMM000NjhOdmJ6Y2lzQlAzLTRHYktXWkRsaWFhaHFlRTV6ejVWMjNjc3NNb2MwS0c2UENyRWZGbG80OFpFQ1JEaVRNUVJWVVBTSGtrbGM2THdaR2pocVZoT3ZFOUFHMDlqYl9EMExyaExlajA0eVYxS0c0eGZMZHpfWlFacjJfc1o2dWpjc0ZIWDdpNjBqeW9xU0J1Q2kybkFSWkduX1BDNzJCR2d4c0VYQ2ZBeWU5emZadVNBMC1RbmZFQmxqV01PN3FES0FzYVpKR0E?oc=5) ⭐️ 6.0/10

一家法院驳回了油气行业对新墨西哥州采出水（produced water）监管规则提出的上诉，使现行规则继续有效。据《圣菲新墨西哥人报》报道，此次上诉被法院驳回，规则维持原状。报道来源仅为该报标题，未披露具体法院名称、裁决理由或受影响的运营商名单，相关细节尚待确认。

rss · Google News Oil &amp; Gas \(EN\) · 12月24日 04:53

**「背景」** 新墨西哥州 2025 年出台了一项限制油气行业采出水（produced water）的使用、回用和排放的州规则，其中禁止经处理的工业废水外排，新墨西哥油气协会随后提起上诉，声称该规则超越了州政府的权限。12 月 22 日，新墨西哥州上诉法院驳回了该上诉，使相关规则得以继续实施。采出水是二叠纪盆地等主力产区的核心监管议题，此案是该规则面临的主要司法挑战。

**「行业影响」** 作为美国主要产油州之一，新墨西哥州的采出水规则在上诉被驳回后继续实施，在 Permian 盆地作业的运营商需按现行合规要求处理采出水，短期内通过诉讼推翻监管框架的路径受阻。具体合规成本和执法力度仍取决于后续法院文件与监管机构的执行情况。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.santafenewmexican.com/news/local_news/court-tosses-oil-and-gas-industry-appeal-of-new-mexico-s-produced-water-rules/article_4706a130-899d-458d-b5ad-c892fea2566f.html">Court tosses oil and gas industry appeal of New Mexico’s ...</a></li>
<li><a href="https://www.riograndesierraclub.org/court-upholds-produced-water-act/">Appeals court tosses oil and gas industry bid to undo ...</a></li>

</ul>
</details>

**标签**: `#regulation`, `#New Mexico`, `#produced water`, `#litigation`, `#Permian`

---

<a id="item-oil-gas-news-2"></a>
### [乌兹别克斯坦总统因燃油短缺解职国家油气公司负责人](https://news.google.com/rss/articles/CBMitwFBVV95cUxQMFZGUXNRX0xYbjRhT3ZhY2xsejlrdG1oZ2drNXVUX045djN3QjNjZ3ljY1NLRG13YldpWjd1NXY2YmVzenp0MHJEOEstdHdRWHRzOEdmdV8zbUVKVDl1dVVPWHA2U3RPVDZWNWtZWGo0Rjd3YXktME4ybWlLWGxhZFZkOXdrZUItczdfVWwzdVIxTnhMcndRYjRlclFpbWpNNDlUSVRHRm44Q0pkeU15V0FINkRqemc?oc=5) ⭐️ 6.0/10

据路透社报道，乌兹别克斯坦总统解除了国家石油天然气公司（Uzbekneftegaz）负责人的职务，此举发生在该国燃油短缺之际。该消息来源为标题报道，未提供涉事负责人的姓名、具体解职日期或短缺规模等细节。解职与燃油供应不足之间的关联是报道所陈述的背景。

rss · Google News Oil &amp; Gas \(EN\) · 12月24日 13:42

**「背景」** 乌兹别克斯坦总统沙夫卡特·米尔济约耶夫通过一项于周四公布的法令，指示国家石油天然气公司 Uzbekneftegaz 撤换其负责人，此时中亚国家正面临燃料短缺，部分原因是俄罗斯供应减少。此次人事调整发生在国内天然气产量下降、油田枯竭以及冬季短缺导致对进口依赖加大的背景下。此前几天，Uzbekneftegaz 刚在交易所售出全部 11,000 吨汽油供应，且总统已以秋冬季节准备工作不力为由，解除了能源顾问 Bekhzod Normatov 的职务——他在该职位任职仅七个月。

**「潜在影响」** 此次高层人事变动发生在燃油短缺期间，可能预示着国家将加大对国家石油公司运营和燃料供应改善的问责力度，但具体政策或供应方面的变化尚待后续官方信息确认。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://uz.kursiv.media/en/2026-12-24/uzbekneftegaz-head-gas-shortages/">Uzbekneftegaz chief sacked amid winter energy shortages</a></li>
<li><a href="https://www.arabnews.com/world/uzbek-president-fires-state-oil-and-gas-company-head-as-fuel-runs-short-3017695">Uzbek president fires state oil and gas company head as fuel runs short</a></li>
<li><a href="https://www.spot.uz/en/2026/12/17/petrol-supply/">Uzbekneftegaz sells entire 11,000-tonne petrol supply at exchange</a></li>

</ul>
</details>

**标签**: `#NOC leadership`, `#Uzbekistan`, `#fuel supply`

---

<a id="item-oil-gas-news-3"></a>
### [美国第二次借出 850 万桶战略石油储备原油](https://news.google.com/rss/articles/CBMiowFBVV95cUxNX3BNZktJMXBqOEdWZnNwTVd0T3owc2Q1TGZ5YUN6bDh0NFVXWDJDRXpYekRvTHZueldCaDFvaXFVOFh5OHJoTDJib210ZU9JRjlxeW5pS1ZaZDJZbHN0Z1dvNWZsZEZyeUtNODV0NnR6TVlTR0lwVThEM19LYzl0RkF4MnowOHpjNzdEQ3E0UEl4Tl9jTVptbld1NWlQc2x2RHFN?oc=5) ⭐️ 6.0/10

据 EnergyNow.com 报道，美国将借出 850 万桶战略石油储备（SPR）原油，这是自伊朗战争爆发以来的第二次此类交换（exchange）。借出（loan）形式意味着接收方需在约定时间后归还原油并附加实物利息，而非直接出售。报道片段未提供借出的具体日期、交易对手方或归还期限等条款细节，这些信息尚不确定。

rss · Google News Oil &amp; Gas \(EN\) · 12月24日 16:07

**「背景」** 战略石油储备（SPR）是美国政府用于应对供应中断的应急库存，可通过与炼油商或贸易商的借油交换（loan/exchange）在危机期间向市场短期放油，借出方日后需连本带息归还原油。据 EnergyNow.com 报道，此次出借 850 万桶是伊朗战争爆发以来美国以 SPR 交换形式放出的第二批原油，表明美国政府正延续在冲突期间动用应急储备缓冲市场供应的做法。由于原始报道摘要未提供交易对手、归还期限及第一批借油的具体条款，相关细节仍不明确。

**「影响分析」** 850 万桶的规模相对美国约 1500 万桶/日的消费量属于温和补充，但其连续第二次借出表明政府在冲突期间持续动用 SPR 来平滑短期供应紧张，可能对炼厂原料获取和地区现货价差提供局部缓解；同时储备库存的反复外借降低了未来应对更大供应中断的缓冲能力，后续归还安排值得跟踪。

**标签**: `#SPR`, `#United States`, `#policy`, `#supply`, `#Iran`, `#oil exchanges`

---

<a id="item-oil-gas-news-4"></a>
### [264 亿美元 LNG 巨型项目及多重挑战料将影响 2027 年拉美天然气格局](https://news.google.com/rss/articles/CBMiswFBVV95cUxQdWN2M1ZxblRCd1QzU1B4dDFTNVU4aUxSWVhBNFp6UjRGY1Q2Y0pTVVhmS3ZDOE90SG1lMkdXTm5XbUFwRklyMW81emZHSktvT1ZkdFQza080dEhmSF9oLTRFTEZ3YS0zSl9yRmU4NFNxaEt2OFhmeEN2OWhXaGM1UHYtcWVzdWlzdUhrVGwwNnYtWVJhb1RpNTNxcDIyVXNFTlktT0N3V2tiOF9lcFpMbDFiUQ?oc=5) ⭐️ 6.0/10

根据 BNamericas 的报道标题，一个投资额达 264 亿美元的液化天然气（LNG）巨型项目，以及一系列相关障碍，预计将塑造拉丁美洲 2027 年的行业格局。目前 RSS 信息源仅提供标题，未披露具体项目名称、作业者、产能规模、时间表或决策状态，因此无法核实项目细节。读者应以原文报道为准获取进一步信息。

rss · Google News Oil &amp; Gas \(EN\) · 12月24日 13:15

**「项目背景」** 该头条所指的 26.4 亿美元（应为 264 亿美元，US$26.4bn）LNG 巨型项目指向阿根廷 LNG 项目：2026 年 11 月底该项目通过 RIGI 制度获得正式批准，截至 2030 年投产的投资额估计为 264 亿美元，涵盖上游、处理、运输和液化环节。项目旨在开发并出口 Vaca Muerta 页岩气藏，总统米莱将其称为阿根廷历史上规模最大的投资，未来 24 年总投资额约 507 亿美元。不过，来源信息尚未明确项目最终推进情况及其对拉美地区 LNG 供应的具体影响。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.bnamericas.com/en/news/argentina-lng-gets-formal-rigi-green-light-for-us508bn-investment">Argentina LNG gets formal RIGI green light for US$50.8bn ...</a></li>
<li><a href="https://www.oilfocus.com/news/a-us264bn-lng-megaproject-and-a-string-of-hurdles-to-shape-latin-americas-2027">A US$26.4bn LNG megaproject and a string of hurdles to shape ...</a></li>
<li><a href="https://buenosairesherald.com/business/milei-hails-record-breaking-argentina-lng-investment-as-historic">Milei hails record-breaking Argentina LNG investment as ...</a></li>

</ul>
</details>

**标签**: `#LNG`, `#Latin America`, `#megaproject`, `#headline-only`

---

<a id="item-oil-gas-news-5"></a>
### [EPA 提议取消油气行业甲烷超级排放源监测计划](https://news.google.com/rss/articles/CBMioAFBVV95cUxPd3FzRXF0X05nNWtSN041Z2g5Y2xqUlhoalJRTURtTTRHQ2dKai12SktnUWEzWWYzQ2dYeXVZNFdTWUN3R1hMUDlLeE5jNUJyOWVzTTRVLVdkbC00cFVvYWZzbnlsWjdkWkhQTURSYkpxSnUtRTZhaGtfU0I2d29xMDFtb1JOUUw4NHRTVGF1V1BoREh0M1pwVUZ1Rm9tQzJO?oc=5) ⭐️ 6.0/10

美国环境保护署（EPA）已提出取消针对石油和天然气行业的甲烷&quot;超级排放源计划&quot;（Super Emitter Program）。该计划此前依托第三方监测数据识别大规模甲烷泄漏并通知运营方整改。目前消息仅有标题层面报道，提案的具体范围、时间表及后续监管程序细节尚未公布，且该举措仍处于提案阶段，并非最终决定。

rss · Google News Oil &amp; Gas \(EN\) · 12月24日 14:02

**「背景：超级排放者监测机制的由来」** 根据 2024 年制定的规则，美国环保署（EPA）建立了“超级排放者计划”（Super Emitter Program），允许经 EPA 认证的第三方使用获准技术探测石油天然气设施上的“特大规模排放事件”，并向 EPA 通报，EPA 再将通知转给运营方，后者须调查并修复泄漏，该计划原定于 2027 年 1 月生效。EPA 此次提出撤销该计划，属规则废除提案，将在《联邦公报》发布后开放至少 45 天的公众意见征询期，尚需完成相关程序才能最终生效。

**「潜在影响」** 若提案最终落地，美国油气运营商基于该计划的大规模甲烷泄漏排查和报告义务可能减轻，相关合规成本与第三方监测服务需求或将下降。但鉴于提案细节和程序进展尚不明朗，对行业排放合规要求的实际影响程度目前无法确定。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://breakingcolumn.com/article/epa-proposes-scrapping-methane-leak-detection-rules-for-oil-and-gas-sector/">EPA Proposes Scrapping Methane Leak Detection... | Breaking Column</a></li>
<li><a href="https://thedailyteabag.com/article/epa-proposes-rescinding-super-emitter-program-easing-oil-gas-methane-rules-marginal-wells-oct-2026/">EPA proposes scrapping the methane ‘ Super Emitter Program ’</a></li>
<li><a href="https://unitedpressdesk.com/article/epa-proposes-ending-methane-leak-monitoring-for-oil-and-gas/">EPA proposes ending methane leak monitoring... | United Press Desk</a></li>

</ul>
</details>

**标签**: `#regulation`, `#EPA`, `#methane`, `#super-emitter-program`, `#US policy`, `#emissions`

---

<a id="item-oil-gas-news-6"></a>
### [SNEPCo 计划 2027 年前后推进 50 亿美元 Bonga North 深水项目投产](https://news.google.com/rss/articles/CBMirwFBVV95cUxNQ2MxdzNSNXY2LUJodGktbnFJS0ROWUxfY3N1YVctS0VOMlItYzN2aV91NjJNYXAwZHFXSmZ5cGVLRUNJem5FNGFmWGpIMGJNalJvMDFJUXhoYzJEUkk3cDlLbW5oejJLOGJONWp4SHIzQW42eTVjZDdJWU9PbTRJeGlMaU0tU1B1bDkxTzBhUzhRQ0Q4NGxFVUF1U3kycTlmN0dWVkxuRGV3WjU5SXpB?oc=5) ⭐️ 6.0/10

据 THISDAY 报道，壳牌旗下 SNEPCo 计划在 2027 年前后加大 Bonga North 深水项目施工与建设活动，随后实现首次投产。该项目投资规模约为 50 亿美元，位于尼日利亚。报道未披露产能、产量目标以及最终投资决策的具体细节，相关时间表仍属媒体披露的安排而非项目方正式确认的投产日期。

rss · Google News Oil &amp; Gas \(EN\) · 12月24日 15:22

**「项目背景」** Bonga North 是壳牌旗下 SNEPCo 运营的尼日利亚深水项目，经过多年评估后于 2024 年 12 月 16 日正式作出最终投资决定，投资额约 50 亿美元。该项目预计可采资源量超过 3 亿桶油当量，作业水深约 900 至 1300 米，采用海底回接至现有 Bonga Main 浮式生产储卸油装置（FPSO）的开发方式，设计峰值产量为每日 11 万桶石油。根据项目方公布的时间表，首批石油预计在本十年末之前产出，此次报道所述 2027 年前后的收尾安排是该项目建设执行阶段的后续进展。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.shell.com/news-and-insights/newsroom/news-and-media-releases/2024/shell-invests-in-bonga-north-deep-water-project-nigeria.html">Shell invests in Bonga North deep-water project, Nigeria</a></li>
<li><a href="https://www.arise.tv/bonga-north-snepco-to-wind-down-5bn-project-execution-in-2027/">Bonga North: SNEPCo To Wind Down $5bn Project Execution In ...</a></li>
<li><a href="https://www.blackridgeresearch.com/project-profiles/bonga-fpso-project-offshore-nigeria-location-shell-operator-cost-latest-updates">Bonga FPSO Project: Latest Updates (2026)</a></li>

</ul>
</details>

**标签**: `#Nigeria`, `#deepwater`, `#project-progress`, `#Shell`, `#Bonga`

---

<a id="item-oil-gas-news-7"></a>
### [韩国冻结油价上限机制，炼厂补偿款已超 2 万亿韩元](https://news.google.com/rss/articles/CBMiWEFVX3lxTFBiaTI5VS16R2JFMFlleTV6b05LbTJ6dVpqYWp3dmh3b2xGWUJyQUE2UzF1VDM5Vy1NQWdPdEdHR1h6X1d5eTVZNkNYOXBZRXdxTTFMcDlfNEE?oc=5) ⭐️ 6.0/10

据韩国媒体《金融新闻》的一篇综述报道，韩国政府已决定冻结现行油价上限机制，即不再调整对该机制的参数设置。与此同时，为弥补炼油企业因油价上限而承担的损失，政府已支付的补偿金额累计超过 2 万亿韩元。该报道为综述性质，未披露冻结的具体期限、补偿发放对象明细或后续政策调整的时间表。

rss · Google News Oil &amp; Gas \(EN\) · 12月24日 09:00

**「政策背景」** 韩国政府长期通过对成品油适用低税率或价格上限的方式,在国内油价高企时抑制零售价格并稳定物价,当炼油企业因限价政策承受利润损失时,政府通过补贴或补偿机制弥补其收入缺口。本轮报道显示,该限价与补偿机制仍在延续,炼油企业累计补偿金额已超过 2 万亿韩元,表明限价措施持续时间较长、财政承担规模较大,但报道为综述性质,未披露政策调整的具体时间表和下一步安排。

**「影响分析」** 油价上限机制的延续意味着韩国炼厂将继续在限价环境下销售成品油，其成本缺口需依赖政府补偿弥补，补偿规模超过 2 万亿韩元表明该机制对炼厂盈利的拖累已相当可观。机制维持现状为炼厂的收入预期提供了一定确定性，但持续扩大的补偿支出也构成财政压力，后续政策是否调整仍存不确定性。

**标签**: `#South Korea`, `#oil price caps`, `#refining`, `#government policy`, `#refinery compensation`

---

## 文学动态

<a id="item-literature-news-1"></a>
### [传记作家迈克尔·霍尔罗伊德去世，享年 91 岁](https://www.nytimes.com/2026/12/24/books/michael-holroyd-dead.html) ⭐️ 8.0/10

据《纽约时报》报道，以写作手法革新文学传记的英国传记作家迈克尔·霍尔罗伊德（Michael Holroyd）去世，享年 91 岁。他的传记作品直面金钱与性等以往避讳的话题，并以坦率与文学笔触著称。讣告于 2026 年 12 月 24 日发表。

rss · New York Times Books · 12月24日 22:12

**「背景」** 霍尔罗伊德以撰写作家与艺术家的传记闻名，被广泛认为 revitalized 了文学传记这一文体。他将坦率的态度与文学性的叙事风格引入传记写作，使传记不再局限于对传主生平的恭敬记录。

**「影响」** 他的离世意味着文学传记领域失去了一位塑造文体规范的重要人物；他对题材坦白与文学风格的坚持，仍将继续影响后来的传记作者处理传主私生活与物质生活的写作方式。

**标签**: `#obituary`, `#biography`, `#Michael Holroyd`, `#literary history`

---

<a id="item-literature-news-2"></a>
### [被窃近百年后,《白鲸》初版书重现拍场](https://www.nytimes.com/2026/12/24/arts/moby-dick-first-edition-new-york-public-library-heist.html) ⭐️ 7.0/10

一册《白鲸;或,雄鲸》\(Moby-Dick; or, The Whale\)初版书在 1931 年从纽约公共图书馆被盗,如今在一处拍卖行重新出现。该拍卖行在得知此书为赃物之前,曾将其估价定为 7000 至 10000 美元;而 1931 年遭窃时,这本书的估值仅为 900 美元。这册书在近一个世纪后重见天日,使这起尘封已久的图书馆失窃案再度浮出水面。

rss · New York Times Books · 12月24日 18:45

**「背景」** 赫尔曼·梅尔维尔的《白鲸》（Moby-Dick; or, The Whale）于 1851 年出版，其初版本如今被视为珍稀善本。这本红皮装帧的初版书在被盗时估值为 900 美元，1931 年的这起盗窃案曾震动曼哈顿的珍本书界，并最终促成了一个臭名昭著的盗窃团伙的瓦解；近年来拍卖行曾将其估价定在 7,000 至 10,000 美元之间——而当时他们尚不知此书系被盗。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://dnyuz.com/2026/12/24/a-rare-moby-dick-emerges-nearly-a-century-after-a-library-heist/">A Rare ‘Moby-Dick’ Emerges Nearly a Century After a Library ...</a></li>

</ul>
</details>

**标签**: `#rare books`, `#Moby-Dick`, `#New York Public Library`, `#book theft`, `#auctions`, `#literary history`

---

<a id="item-literature-news-3"></a>
### [以无家可归经历回忆录闻名的作家李·斯特林格逝世](https://www.nytimes.com/2026/12/24/nyregion/caverly-lee-stringer-dead.html) ⭐️ 6.0/10

据《纽约时报》讣告报道，作家李·斯特林格\(Lee Stringer\)逝世。他曾以一部讲述自身无家可归经历的回忆录广受评论界关注。据该报记述，他的人生转折源于一次偶然：在寻找清理快克烟斗的工具时捡到一支铅笔，由此萌生了写作的冲动，这一冲动改变了他此后的生命轨迹。

rss · New York Times Books · 12月25日 01:25

**「背景」** 李·斯特林格最广为人知的身份是一位以自身无家可归经历为题材撰写回忆录的作家。据《纽约时报》讣闻所述，他人生的转折点颇具戏剧性：他在寻找清理吸毒工具时捡到一支铅笔，由此萌生了写作的冲动，这次冲动改变了他此后的人生轨迹。这一从街头毒瘾到写作者的转变，正是他回忆录受到评论界关注的核心。

**标签**: `#obituary`, `#memoir`, `#authors`, `#literature`

---

<a id="item-literature-news-4"></a>
### [《纽约时报》探讨 HBO 版《哈利·波特》剧集能否回避罗琳性别政治争议](https://www.nytimes.com/2026/12/24/books/harry-potter-jk-rowling-feminism-transgender.html) ⭐️ 6.0/10

《纽约时报》于 2026 年 12 月 24 日刊发记者莎拉·莱尔的专题报道，探讨 HBO 即将推出的《哈利·波特》剧集能否与原著作者 J.K.罗琳在性别与性取向议题上的争议立场切割。报道指出，罗琳终于得到了她一直以来期望的《哈利·波特》荧屏改编版本，但其性别政治引发的持续争论仍是该剧无法回避的背景。

rss · New York Times Books · 12月24日 10:00

**「背景」** J.K.罗琳是当代最具商业影响力的作家之一，哈利·波特系列自 1997 年出版以来已被改编为全球卖座的系列电影。近年来，她因公开表达关于性别与跨性别议题的立场而持续引发争议，这也使任何新的改编项目都难以与原作者的政治观点完全切割。HBO 的剧集版是这一系列首次以电视剧形式进行的全面重拍，因此围绕其能否与争议保持距离的讨论，既是改编项目的宣传问题，也是出版与影视行业面对的更广泛议题。

**标签**: `#J.K. Rowling`, `#HBO`, `#television adaptation`, `#gender politics`, `#publishing industry`, `#controversy`

---