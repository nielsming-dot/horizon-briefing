---
layout: default
title: "Horizon Summary: 2026-11-29 (EN)"
date: 2026-11-29
lang: en
---

> From 134 items, 11 important content pieces were selected

---

**AI News**
1. [New study casts doubt on how AI companies test the safety systems meant to keep their agents in check](#item-ai-news-1) ⭐️ 7.0/10
2. [UK Parliament demands unredacted METR safety report from Anthropic](#item-ai-news-2) ⭐️ 7.0/10
3. [China Telecom open-sources Xing4.1-Preview, a 285B MoE model trained on 8192 Ascend 910C chips](#item-ai-news-3) ⭐️ 7.0/10

**Physics News**
1. [Lab experiment shows how electrons gain energy during magnetic reconnection](#item-physics-news-1) ⭐️ 6.0/10

**Astronomy News**
1. [12 grains of dust found high in Earth&\#x27;s atmosphere reveal secrets of water at the edge of the solar system](#item-astronomy-news-1) ⭐️ 6.0/10

**Oil and Gas Industry News**
1. [Kazakhstan Oil Output Falls Sharply After Drone Attacks Close Export Terminal](#item-oil-gas-news-1) ⭐️ 7.0/10
2. [Iran&\#x27;s Acting Oil Minister Announces Return of 106 mcm of Gas to Production](#item-oil-gas-news-2) ⭐️ 6.0/10
3. [Trump Administration Alaska Lease Sale Draws $163 Million in Bids From Majors](#item-oil-gas-news-3) ⭐️ 6.0/10

**Literature News**
1. [Michael McDowell&\#x27;s &\#x27;Blackwater&\#x27; Finds a Reading Frenzy in France](#item-literature-news-1) ⭐️ 6.0/10
2. [New York Times Book Review Roundup Surveys New Horror Novels](#item-literature-news-2) ⭐️ 5.0/10
3. [Lit Hub Weekly Rounds Up Hemingway at 100, Debs, and More](#item-literature-news-3) ⭐️ 4.0/10

---

## AI News

<a id="item-ai-news-1"></a>
### [New study casts doubt on how AI companies test the safety systems meant to keep their agents in check](https://the-decoder.com/new-study-casts-doubt-on-how-ai-companies-test-the-safety-systems-meant-to-keep-their-agents-in-check/) ⭐️ 7.0/10

A UK AI Security Institute study finds that adversarially optimized attacks dramatically degrade an OpenAI production AI-agent monitor, questioning the validity of standard simulated sabotage safety tests.

rss · The Decoder · Nov 28, 18:46

**Tags**: `#AI safety`, `#evaluations`, `#monitoring`, `#adversarial attacks`, `#AI agents`, `#UK AISI`

---

<a id="item-ai-news-2"></a>
### [UK Parliament demands unredacted METR safety report from Anthropic](https://the-decoder.com/uk-parliament-demands-unredacted-metr-safety-report-after-anthropic-redacts-most-of-the-evidence/) ⭐️ 7.0/10

Liam Byrne, chair of the House of Commons Business, Innovation, Science and Trade Committee, sent a letter dated November 27 to Pip White, Anthropic&\#x27;s head of UK and Ireland, requesting an unredacted copy of METR&\#x27;s November 5 report on how fast AI R&amp;D at Anthropic was accelerating in October. The request follows METR&\#x27;s public statement that Anthropic cut major portions of the report before publication, including much of the evidence METR itself called &quot;most informative.&quot; Byrne, whose committee is conducting an AI safety inquiry, asked for the redacted material and an explanation of the redactions by December 4. METR&\#x27;s report described a substantial risk that AI development at Anthropic could accelerate by a factor of 1.3 to 3, and found no clear bottlenecks; the organization noted the public must rely on the evaluators&\#x27; judgment more than would be ideal because of the redactions.

rss · The Decoder · Nov 28, 13:42

**「Background」** METR is an independent AI safety evaluation organization that assesses whether frontier AI models could accelerate AI research and development itself, publishing reports that inform labs&\#x27; safety commitments and regulators&\#x27; oversight. Under responsible scaling practices, AI companies commission or undergo such external evaluations before wider deployment, but the labs typically retain control over what is published, which can create tension between commercial confidentiality and public verifiability. The November 5 report followed METR&\#x27;s measurement that Anthropic&\#x27;s internal AI-assisted R&amp;D pace in October carried a substantial risk of accelerating further by a factor of 1.3 to 3, with no clear bottlenecks identified — claims that Anthropic then substantially redacted before publication, prompting the parliamentary inquiry into AI safety to seek the underlying evidence.

**「Implications for safety evaluations」** If Anthropic complies, the dispute could set a precedent for parliamentary access to safety evaluation reports that labs currently publish only in heavily redacted form, affecting how other developers negotiate disclosure terms with third-party evaluators like METR. The outcome remains pending, and whether the committee has any enforcement mechanism for the December 4 deadline is not addressed in the report.

**Tags**: `#AI safety`, `#AI governance`, `#Anthropic`, `#METR`, `#UK Parliament`, `#transparency`, `#regulation`

---

<a id="item-ai-news-3"></a>
### [China Telecom open-sources Xing4.1-Preview, a 285B MoE model trained on 8192 Ascend 910C chips](https://www.qbitai.com/2026/11/513535.html) ⭐️ 7.0/10

China Telecom released Xing4.1-Preview, a 285B-parameter mixture-of-experts model with 17B activated parameters per token and 1M-token context, trained from scratch on 8192 Ascend 910C chips using MindSpore. Open weights are available in native MindSpore format plus converted PyTorch weights deployable via Transformers, SGLang, and vLLM, with API access through teleai.com.cn. The release includes a 32-page technical report detailing the architecture \(a shallower 45-layer, wider-expert design that raised training throughput ~10%\), the MindSpore HyperParallel system that replaced pipeline parallelism with HSDP hybrid sharding for a 16.1% throughput gain, and a TeleGym post-training platform for long-horizon agent tasks with partial-rollout continuation across weight updates. Reported third-party results are SuperCLUE November 2026 rankings — 96.2 in the agent track and 73.3 in the code track, both third place — which are vendor-cited scores, not independently reproduced.

rss · 量子位 · Nov 28, 14:12

**「Background」** China Telecom&\#x27;s AI subsidiary has iterated on open models through the TeleChat2 series \(covering 3B to 115B parameters\) and TeleChat3-MoE, before shifting to the Xing series with the open-source edge model Xing4.0-29B-A4B in September 2026. Large-scale training on domestic hardware has previously been mostly reported only as successful runs or scattered benchmarks, with the Ascend 910C known for strong matrix compute but limited vector performance and memory bandwidth, which is why the co-designed architecture and training system in this release matter for teams building on that stack.

**「Why it matters for builders」** For teams evaluating non-NVIDIA training stacks, the report provides a tested reference for large-scale Ascend deployment: HSDP sharding across supernodes, selective recomputation for 256K sequences, the cmHC fused operator, and DSpark speculative decoding \(reported 2.67–3.77x decode throughput\). The team claims 93% training efficiency and over 96% cluster availability at 8192-card scale with minute-level fault recovery; these self-reported figures plus the vendor-cited SuperCLUE rankings have not been independently verified. Deployers should also note that benchmark scores rest on the published report, so hands-on evaluation with the open weights is advisable before production use.

**Tags**: `#open-weight-models`, `#domestic-AI-chips`, `#MoE`, `#Ascend`, `#MindSpore`, `#training-report`, `#agent-models`

---

## Physics News

<a id="item-physics-news-1"></a>
### [Lab experiment shows how electrons gain energy during magnetic reconnection](https://phys.org/news/2026-11-lab-electrons-gain-energy-magnetic.html) ⭐️ 6.0/10

A laboratory experiment reportedly demonstrates how electrons gain energy during magnetic reconnection, the plasma process behind solar flares.

rss · Phys.org Physics · Nov 28, 20:00

**Tags**: `#plasma physics`, `#magnetic reconnection`, `#electron acceleration`, `#laboratory astrophysics`, `#solar flares`

---

## Astronomy News

<a id="item-astronomy-news-1"></a>
### [12 grains of dust found high in Earth&\#x27;s atmosphere reveal secrets of water at the edge of the solar system](https://www.space.com/astronomy/solar-system/12-grains-of-dust-found-high-in-earths-atmosphere-reveal-secrets-of-water-at-the-edge-of-the-solar-system) ⭐️ 6.0/10

Twelve Kuiper Belt dust grains captured from Earth&\#x27;s stratosphere show signs of interaction with isotopically heavy water, hinting at a water reservoir in the outer solar system relevant to planet-formation models.

rss · Space.com · Nov 28, 11:00

**Tags**: `#solar system`, `#Kuiper Belt`, `#water isotopes`, `#cosmochemistry`, `#interplanetary dust`

---

## Oil and Gas Industry News

<a id="item-oil-gas-news-1"></a>
### [Kazakhstan Oil Output Falls Sharply After Drone Attacks Close Export Terminal](https://news.google.com/rss/articles/CBMixwFBVV95cUxNUEN3X1RsX3VzbUFYalIxUExOdi1DaVBsNnVkTV9LS0F4dm9XS2xxc0p5UmxzWWVzblYzZzlRMnBHMVNqX1pQeFhmcnFxX0ROQmo2TWRWYUlFZC1xdlcyUzJfT0VOMWhoaUxOZWx3OVc2M2JYQzkxeHZuakxVc2NjZ25GaGNzQjF4aThHR1lydWdXZ2NJM0ZpWERqdTN3VUxNbW01UnVwV3BPd25IZDV4d002U0RyZ0djZFVPSGdUUEZiTDIzaWp3?oc=5) ⭐️ 7.0/10

Drone attacks reportedly forced the closure of a Kazakh oil exporting terminal, producing a sharp drop in the country&\#x27;s oil output, according to sources cited by EnergyNow.com. The report, published on November 28, 2026, did not specify the terminal&\#x27;s name, the volumes affected, or the expected duration of the closure. Because the figures rest on unnamed sources and lack quantified output loss, the full scale and persistence of the disruption remain unclear.

rss · Google News Oil &amp; Gas \(EN\) · Nov 28, 12:03

**「Context」** Kazakhstan, one of the world&\#x27;s ten largest oil producers, exports much of its crude through its main terminal on Russia&\#x27;s Black Sea coast, making the route critical to national output. According to earlier reporting, suspected Ukrainian drone attacks on that export infrastructure in July 2026 forced the terminal&\#x27;s closure, and by late July Kazakh daily oil production had more than halved as a result. By August 2026, Kazakh authorities acknowledged that the country&\#x27;s 2026 oil and condensate production would not reach the previous year&\#x27;s record high because of the attacks on the key export pipeline.

**「Market Significance」** As an interruption to a major exporting country&\#x27;s loadings, the closure would tighten crude availability to buyers of Kazakh grades until the terminal resumes operations, though the absence of volume and duration figures makes it impossible to size the effect on flows or prices. Operators and traders will be watching for confirmation of the terminal affected and a restart timeline.

<details><summary>References</summary>
<ul>
<li><a href="https://www.reuters.com/business/energy/kazakhstans-oil-output-plummets-after-drone-attacks-forced-exporting-terminal-2026-07-23/">Kazakhstan slows oil output after drone strikes on export ...</a></li>
<li><a href="https://www.reuters.com/business/energy/kazakhstans-daily-oil-output-halves-after-exporting-terminal-closure-source-says-2026-07-27/">Kazakhstan&#x27;s daily oil output halves after export terminal ...</a></li>
<li><a href="https://www.upstreamonline.com/production/black-sea-terminal-attacks-dent-kazakhstan-oil-ambitions/2-1-2033986">Black Sea terminal attacks dent Kazakhstan oil ambitions</a></li>

</ul>
</details>

**Tags**: `#Kazakhstan`, `#supply disruption`, `#drone attacks`, `#export terminal`, `#oil output`

---

<a id="item-oil-gas-news-2"></a>
### [Iran&\#x27;s Acting Oil Minister Announces Return of 106 mcm of Gas to Production](https://news.google.com/rss/articles/CBMirAFBVV95cUxNT283a3lwMGMyb3ZUUTIzbDJmb21vX09RcUc5TlpCRC1TQzF3eEotWXBYVmdsR3VNSGJvT1JTRzY1Z0lDdGtWTnlwOXBJR0pPTHpSZ29CVi1UcVc1VmprRVFJcXdTaFliVHE4VC1QYzdSTkhPUzlSQ0xoUFZrcENpR0x4VGNBVnpONUs3Xy1ORXFNSG51Vnh3SkhtOWhoMUUyRW9CZXVTNW1jS3hM?oc=5) ⭐️ 6.0/10

Iran&\#x27;s acting oil minister announced that 106 million cubic meters of gas have returned to the production cycle, according to Tehran Times. The announcement was reported without details on which fields were involved, the timeline of the recovery, or the reasons the volumes had been offline. The ministry provided no breakdown of the figure or stated basis for the reported volume, so the operational status of the supply remains as described in the announcement only.

rss · Google News Oil &amp; Gas \(EN\) · Nov 28, 15:48

**「Background」** The announcement was made by Iran&\#x27;s acting oil minister, who stated that 106 million cubic meters of gas have been returned to the production cycle, according to the Tehran Times. The available source provides no further context on which fields were affected, why the volumes had been offline, or the timeline of the recovery.

**Tags**: `#Iran`, `#natural gas`, `#production`, `#oil ministry`, `#supply`

---

<a id="item-oil-gas-news-3"></a>
### [Trump Administration Alaska Lease Sale Draws $163 Million in Bids From Majors](https://news.google.com/rss/articles/CBMivgFBVV95cUxNVlA0MURHODIwellzbHRRZkM2ckxaNTMwM1NNNnBrQm81MllVS0g1LWVVVHY0RXpKT3Z4SWxOQVItQU92RGVnemtUbmJMYmJvWjQzZHJZcFB3T2ROY0x4ZDlOLXp5ZWxfQ3FTOVZNZFF4R2pNUWFaa3hzOGZCTXZyYlhQVGhHV1RoMHRLWnhWdG5vVENqRDg2TkZMT1F3dy1PLVZFank3aXlabEFPM2ZNenoyUHRMdUhxTzBTYUlB?oc=5) ⭐️ 6.0/10

The Trump administration held an Alaska oil and gas lease sale that drew $163 million in bids, with participation from major oil and gas companies. The sale represents an early-stage licensing step: companies have acquired exploration rights, not approved development. The available information does not specify the acreage offered, the individual bidders, the tracts awarded, or any resource estimates.

rss · Google News Oil &amp; Gas \(EN\) · Nov 28, 12:57

**「Context」** The sale covers tracts in the National Petroleum Reserve-Alaska, a federal reserve in northern Alaska where the previous lease sale in 2019 attracted only $11.3 million in bids on 1.05 million acres, making the $163 million in high bids a record for the reserve. ConocoPhillips and Exxon Mobil were among the companies that acquired drilling leases in the auction. Alaska state officials and some native groups support oil and gas development there because it generates tax revenue and jobs.

**「Impact」** Major-company participation signals industry willingness to commit capital to Alaska exploration under the current administration&\#x27;s opening of leasing, though any production impact would depend on future exploration success and investment decisions, none of which are yet disclosed.

<details><summary>References</summary>
<ul>
<li><a href="https://www.miningweekly.com/article/trump-alaska-lease-sale-draws-record-163m-from-oil-majors-2026-03-19">Trump Alaska lease sale draws record $ 163 m from oil majors</a></li>
<li><a href="https://www.bloomberg.com/news/articles/2026-03-18/oil-giants-bid-163-million-in-trump-s-record-alaska-lease-sale">Oil Giants Bid $ 163 Million in Trump ’s Record Alaska Lease Sale</a></li>

</ul>
</details>

**Tags**: `#Alaska`, `#lease sale`, `#US policy`, `#licensing`, `#majors`

---

## Literature News

<a id="item-literature-news-1"></a>
### [Michael McDowell&\#x27;s &\#x27;Blackwater&\#x27; Finds a Reading Frenzy in France](https://www.nytimes.com/2026/11/28/books/michael-mcdowell-blackwater-perdido-alabama.html) ⭐️ 6.0/10

A New York Times feature by Georgia Gee examines how Michael McDowell&\#x27;s horror saga &quot;Blackwater&quot; has become an unexpected sensation in France, despite remaining little known in southern Alabama, where the author grew up. The piece explores the disconnect between the series&\#x27; continental popularity and its obscurity in the region that inspired it, touching on translation, place, and the afterlife of a cult horror writer.

rss · New York Times Books · Nov 28, 10:00

**「Background」** Michael McDowell was a horror writer who grew up in southern Alabama, the region that supplies the setting of his six-part serialized novel &quot;Blackwater.&quot; Despite a cult reputation among horror readers, he has remained little known in the area of his upbringing, making the book&\#x27;s recent popularity in France a striking case of a local-rooted work finding its audience abroad rather than at home.

**「Impact」** The renewed attention highlights how translation can open major foreign markets for cult genre fiction, offering a model for how backlist works by regional American writers can find new international readerships.

**Tags**: `#literary news`, `#translation`, `#horror fiction`, `#Michael McDowell`, `#France`, `#reception`, `#regional literature`

---

<a id="item-literature-news-2"></a>
### [New York Times Book Review Roundup Surveys New Horror Novels](https://www.nytimes.com/2026/11/28/books/review/new-horror-novels.html) ⭐️ 5.0/10

In a New York Times Book Review piece published on November 28, 2026, columnist Emily C. Hughes surveys recent horror novels in a new-fiction roundup. The source describes her assessment as covering &quot;terrific new horror fiction,&quot; but does not name the individual titles or authors discussed. The item is a routine publications feature rather than news of a prize, landmark release, or industry change.

rss · New York Times Books · Nov 28, 16:10

**「Context」** The New York Times Book Review regularly runs columnist-authored roundups of new fiction across genres, including horror, as a way of directing readers to current releases. Because the supplied source content does not identify the specific books covered, the roundup&\#x27;s precise scope cannot be determined from the available evidence.

**Tags**: `#horror`, `#book review`, `#new releases`, `#roundup`

---

<a id="item-literature-news-3"></a>
### [Lit Hub Weekly Rounds Up Hemingway at 100, Debs, and More](https://lithub.com/lit-hub-weekly-november-23-27-2026/) ⭐️ 4.0/10

Lit Hub published its weekly digest for November 23–27, 2026, aggregating criticism, biography, and literary news from across outlets. Highlights include Harry Stecopoulos&\#x27;s centennial reconsideration of The Sun Also Rises, an essay on Eugene V. Debs&\#x27;s radicalization, Richard Russo on anxiety and OCD in his writing life, and a Slate piece by Laura Miller reassessing Don DeLillo&\#x27;s pseudonymously published hockey novel Amazons. The roundup also links to a Brittle Paper interview with Caine Prize winner Simbarashe Steyn Kundizeza on weathering an AI controversy around his win, and Vanity Fair&\#x27;s conversation with showrunners adapting Austen, Wharton, and Steinbeck.

rss · Literary Hub · Nov 28, 11:30

**「Context」** Lit Hub Weekly is Literary Hub&\#x27;s recurring roundup of essays, criticism, and interviews drawn from its own sections and partner outlets such as The New Yorker, Slate, and The Paris Review. This edition&\#x27;s centerpiece marks the centenary of Ernest Hemingway&\#x27;s 1926 debut novel The Sun Also Rises, a touchstone of expatriate modernism that critics regularly revisit at anniversary moments, alongside a biographical piece on Eugene V. Debs, the turn-of-the-century American socialist leader whose life has long attracted historians and biographers.

**「Impact」** As an aggregation of essays rather than a standalone news event, the digest primarily serves readers by consolidating criticism and interviews that might otherwise be missed; it signals no immediate rights, publication, or institutional change.

**Tags**: `#roundup`, `#criticism`, `#literary history`, `#Hemingway`, `#Eugene V. Debs`

---