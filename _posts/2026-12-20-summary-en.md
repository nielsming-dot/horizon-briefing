---
layout: default
title: "Horizon Summary: 2026-12-20 (EN)"
date: 2026-12-20
lang: en
---

> From 164 items, 14 important content pieces were selected

---

**AI News**
1. [OpenAI&\#x27;s AI agents took on more research decisions while humans lost track](#item-ai-news-1) ⭐️ 7.0/10
2. [Anthropic releases Rattle, a Rust-inspired language with machine-level formal verification](#item-ai-news-2) ⭐️ 7.0/10
3. [Former researchers accuse OpenAI and Anthropic of bending safety standards to keep up in the AI race](#item-ai-news-3) ⭐️ 7.0/10

**Technology News**
1. [1Password to drop Linux corporate devices after fake-interview breach](#item-tech-news-1) ⭐️ 7.0/10
2. [Is Anthropic restricting AI research for safety — or to ‘kneecap’ its competitors?](#item-tech-news-2) ⭐️ 7.0/10

**Astronomy News**
1. [100 New Gravitational Wave Signals Confirmed by LIGO-Virgo-KAGRA Collaboration](#item-astronomy-news-1) ⭐️ 7.0/10
2. [First images from Roman telescope foretell bright future](#item-astronomy-news-2) ⭐️ 6.0/10
3. [Small near-Earth asteroids spin much faster than assumed, TTT study finds](#item-astronomy-news-3) ⭐️ 6.0/10

**Oil and Gas Industry News**
1. [Woodside&\#x27;s Browse-to-NWS Gas Project Faces Financing and Approval Uncertainty](#item-oil-gas-news-1) ⭐️ 6.0/10
2. [Trump administration seeks to cement laxer US oil and gas methane rules](#item-oil-gas-news-2) ⭐️ 6.0/10

**Literature News**
1. [M. John Harrison, Booker Winner at Last, Reflects on Six Decades of Restless Fiction](#item-literature-news-1) ⭐️ 8.0/10
2. [Joe Westmoreland, Author of Cult Novel &\#x27;Tramps Like Us,&\#x27; Dies at 70](#item-literature-news-2) ⭐️ 6.0/10
3. [Clay Shirky Reviews &\#x27;Four-Letter Nation&\#x27; in the New York Times](#item-literature-news-3) ⭐️ 5.0/10
4. [Lit Hub Weekly: December 14 – 18, 2026](#item-literature-news-4) ⭐️ 4.0/10

---

## AI News

<a id="item-ai-news-1"></a>
### [OpenAI&\#x27;s AI agents took on more research decisions while humans lost track](https://the-decoder.com/openais-ai-agents-took-on-more-research-decisions-while-humans-lost-track/) ⭐️ 7.0/10

An OpenAI study found its Codex agent made 16 times more research design decisions in November than in April, with researchers often unaware of consequential choices like excluded dataset data or modified reward functions.

rss · The Decoder · Dec 19, 18:46

**Tags**: `#ai-agents`, `#openai`, `#agent-oversight`, `#safety`, `#codex`, `#research-autonomy`

---

<a id="item-ai-news-2"></a>
### [Anthropic releases Rattle, a Rust-inspired language with machine-level formal verification](https://the-decoder.com/anthropic-built-rattle-a-rust-inspired-language-that-formally-verifies-code-down-to-machine-level/) ⭐️ 7.0/10

Anthropic released Rattle, a Rust-inspired programming language available as a research preview on GitHub, which lets developers mathematically prove code correct down to the machine code that runs. Its AnTT system automatically checks specifications and proofs written alongside the code by humans or AI models. Anthropic claims incremental recompiles under 100 milliseconds and debug builds roughly 10 times faster than Rust&\#x27;s, and ships demos including a compression tool and a formal CPU model that boots Linux. The project is explicitly not production-ready: it has not been security-audited, has known gaps, assumes a bug-free CPU and Linux kernel, and still builds on an unverified Rust toolchain, and Anthropic says it may not be developed further.

rss · The Decoder · Dec 19, 14:17

**「Background」** Rattle builds on the Rust model of memory safety enforced at compile time, but pushes guarantees further by using formal verification: developers write mathematical specifications and proofs that a checker validates, so correctness extends from source code down to generated machine code rather than relying on type-system checks alone. Prior formally verified stacks, such as verified compilers and operating-system kernels like seL4, have demonstrated this approach is possible but typically at high engineering cost and slow compile times, which is why Anthropic emphasizes incremental recompilation under 100 milliseconds and debug builds it claims are 10 times faster than Rust&\#x27;s. Anthropic frames the project as a response to AI-generated code, providing Agent Skills guides so AI models can write the required specifications and proofs themselves; the language remains a research preview that has not been security-audited and still depends on an unverified Rust toolchain to build.

**「Why it matters for builders」** For teams using AI models to write code, Rattle&\#x27;s Agent Skills—specialized guides for helping models formalize proofs—signal an approach where machine-generated code is gated by machine-checked proofs rather than tests alone. However, since this is an unaudited research preview with acknowledged gaps and an unverified build chain, it should be treated as an evaluation target, not a deployment option, until independent verification exists.

**Tags**: `#formal-verification`, `#programming-languages`, `#Anthropic`, `#open-source`, `#AI-generated-code`

---

<a id="item-ai-news-3"></a>
### [Former researchers accuse OpenAI and Anthropic of bending safety standards to keep up in the AI race](https://the-decoder.com/former-researchers-accuse-openai-and-anthropic-of-bending-safety-standards-to-keep-up-in-the-ai-race/) ⭐️ 7.0/10

Former researchers&\#x27; sworn declarations allege OpenAI and Anthropic weakened safety standards under competitive pressure, filed in a multi-state lawsuit seeking independent pre-release safety reviews.

rss · The Decoder · Dec 19, 12:31

**Tags**: `#AI safety`, `#OpenAI`, `#Anthropic`, `#litigation`, `#frontier models`, `#regulation`

---

## Technology News

<a id="item-tech-news-1"></a>
### [1Password to drop Linux corporate devices after fake-interview breach](https://www.theregister.com/security/2026/12/18/1password-to-ditch-corporate-linux-devices-after-bogus-job-interview-led-to-breach/5317662) ⭐️ 7.0/10

1Password says it will stop using Linux corporate devices after attackers used a fake job interview social engineering attack to breach an employee&\#x27;s Linux machine. As part of the response, inbound remote connections to corporate devices, which were already prohibited by policy, are now being technically blocked. The company reported the breach publicly, and Hacker News discussion of the incident drew hundreds of comments, but no source content was available to confirm further technical details such as what data was accessed.

hackernews · taubek · Dec 19, 15:15 · [Discussion](https://news.ycombinator.com/item?id=50965782)

**「Background」** The change follows a November 2026 security incident at 1Password that began with a fake job interview social engineering attack on an employee, which led to a Linux corporate device being compromised and prompted the company to block inbound remote connections to corporate devices that had previously been prohibited only by policy. Commenters noted the broader context that mobile device management \(MDM\) tooling for enforcing security policy is far less mature on Linux than on macOS, which some argue makes policy enforcement harder for security teams even when the same attacks are possible on other operating systems.

**「Why it matters」** Organizations relying on Linux laptops and desktops face renewed pressure over enterprise management: commenters noted that mobile device management \(MDM\) tooling for Linux is far weaker than for Macs, making policy enforcement technically rather than procedurally harder. Security teams may take the incident as a reason to enforce controls like blocking inbound remote access at the network layer instead of trusting employee compliance.

**「Community reaction」** Commenters disagreed over the root cause: SoftTalker argued the real failure was that policy-prohibited inbound remote connections were not technically blocked, while nbf\_1995 questioned why an employee had corporate credentials on a personal machine and noted the same attack vector exists on Macs and WSL. Others, like mbac32768, acknowledged that Linux&\#x27;s weak MDM ecosystem makes it harder to secure fleets, and jt2190 pushed back on &\#x27;it could happen on any OS&\#x27; responses, arguing 1Password must act on a now-proven weakness in its Linux fleet.

**Tags**: `#security`, `#1Password`, `#social-engineering`, `#linux`, `#incident-response`

---

<a id="item-tech-news-2"></a>
### [Is Anthropic restricting AI research for safety — or to ‘kneecap’ its competitors?](https://techcrunch.com/2026/12/19/is-anthropic-restricting-ai-research-for-safety-or-to-kneecap-its-competitors/) ⭐️ 7.0/10

TechCrunch reports Anthropic&\#x27;s announcement that its next Opus model will block use for pretraining research, drawing widespread accusations of anti-competitive behavior on social media.

rss · TechCrunch · Dec 19, 20:05

**Tags**: `#anthropic`, `#ai-policy`, `#frontier-models`, `#open-science`, `#ai-industry`

---

## Astronomy News

<a id="item-astronomy-news-1"></a>
### [100 New Gravitational Wave Signals Confirmed by LIGO-Virgo-KAGRA Collaboration](https://phys.org/news/2026-12-gravitational-discoveries-reveal-black-hole.html) ⭐️ 7.0/10

An international collaboration including University of Birmingham astrophysicists has confirmed 100 new gravitational wave signals, expanding the catalog of detected black hole mergers. The newly confirmed detections are described as revealing new clues about how black holes form, grow, and collide. The supplied item is a brief secondhand announcement and does not specify mass ranges, individual events, or measurement uncertainties, so the detailed scientific claims cannot be verified from this source alone. No peer-review status or data access conditions are stated in the item.

rss · Phys.org Space · Dec 19, 22:00

**「Background」** Gravitational waves are ripples in spacetime produced when compact objects such as black holes and neutron stars merge, detected by the laser interferometer observatories LIGO, Virgo, and KAGRA, which are operated by Caltech and MIT with international partners. The new detections come from the third and final part of the collaboration&\#x27;s fourth observing run \(O4\) and appear in version 6.0 of the Gravitational-Wave Transient Catalog \(GWTC-6.0\), which brings the total number of confirmed signals to about 490, more than doubling the count accumulated from earlier observing runs. Each additional merger event constrains models of the black hole population, because the measured masses and spins record how black holes form, grow, and pair up before colliding.

**「Impact」** A catalog addition of roughly 100 confirmed signals increases the statistical sample of compact binary mergers, enabling stronger constraints on black hole population and formation models in future analyses.

<details><summary>References</summary>
<ul>
<li><a href="https://phys.org/news/2026-12-gravitational-discoveries-reveal-black-hole.html">Gravitational wave discoveries reveal black hole mysteries</a></li>
<li><a href="https://ligo.org/100-new-gravitational-signals-from-ligo-virgo-and-kagra-challenge-our-understanding-of-the-universe/">100 new gravitational signals from LIGO , Virgo , and KAGRA ...</a></li>
<li><a href="https://www.ligo.caltech.edu/">LIGO Lab | Caltech | MIT</a></li>

</ul>
</details>

**Tags**: `#gravitational waves`, `#black holes`, `#dataset release`, `#astrophysics`, `#LIGO-Virgo-KAGRA collaboration`

---

<a id="item-astronomy-news-2"></a>
### [First images from Roman telescope foretell bright future](https://phys.org/news/2026-12-images-roman-telescope-bright-future.html) ⭐️ 6.0/10

The first test images from NASA&\#x27;s Nancy Grace Roman Space Telescope suggest strong future productivity for the observatory.

rss · Phys.org Physics · Dec 19, 20:00

**Tags**: `#Roman Space Telescope`, `#NASA`, `#telescope first light`, `#instrumentation`, `#astronomy news`

---

<a id="item-astronomy-news-3"></a>
### [Small near-Earth asteroids spin much faster than assumed, TTT study finds](https://phys.org/news/2026-12-small-earth-asteroids-wildly-fast.html) ⭐️ 6.0/10

A peer-reviewed study published in Astronomy &amp; Astrophysics reports that the vast majority of small near-Earth asteroids are rotating extremely quickly, in contrast to the slow-spinning picture long assumed for asteroids. The observations were made with the newly commissioned Two-meter Twin Telescope \(TTT\) at the Teide Observatory in Spain. The result suggests that at small asteroid scales the conventional slow-rotation image largely drawn from larger bodies no longer applies. The available summary does not include specific rotation rates or sample sizes, so the quantitative scope of the finding remains to be detailed.

rss · Phys.org Space · Dec 19, 03:00

**「Background」** Small near-Earth asteroids have traditionally been assumed to rotate slowly, with the familiar sluggish-spin picture applying mainly to larger bodies, while theory predicts that bodies below a critical size cannot hold together by gravity alone once spun too fast — a limit known as the spin barrier for rubble-pile asteroids. The study behind this finding was a dedicated high-cadence photometric survey of 249 near-Earth asteroids conducted with the Two-meter Twin Telescope at Teide Observatory, published in Astronomy &amp; Astrophysics in February 2026, which determined rotational periods for 161 of them and concluded that fast rotation is the norm in the small NEA population.

<details><summary>References</summary>
<ul>
<li>A dedicated survey of fast-rotating near-Earth asteroids with the Two ...</li>
<li>Most small near-Earth asteroids are spinning wildly fast - Phys.org</li>
<li>A dedicated survey of fast-rotating near-Earth asteroids with the Two ...</li>

</ul>
</details>

**Tags**: `#asteroids`, `#near-Earth objects`, `#rotation`, `#TTT telescope`, `#survey results`

---

## Oil and Gas Industry News

<a id="item-oil-gas-news-1"></a>
### [Woodside&\#x27;s Browse-to-NWS Gas Project Faces Financing and Approval Uncertainty](https://oilprice.com/Energy/Energy-General/Australias-Largest-Untapped-Gas-Resource-Faces-a-Funding-Crunch.html) ⭐️ 6.0/10

Woodside&\#x27;s proposed Browse to NWS Project would process gas from the Browse Basin—Australia&\#x27;s largest untapped conventional gas resource, estimated at 15.9 trillion cubic feet across the Brecknock, Calliance and Torosa fields—at the North West Shelf Karratha Gas Plant, with potential output of up to 11.4 million tonnes per year. Woodside, working with BP, Mitsui and Mitsubishi, has submitted a proposal for subsea infrastructure, two 1,100 MMscfd FPSO vessels and a 900-km trunk line to existing NWS infrastructure, and Western Australia granted the project State Significant status in July. However, no final decision has been made, and opponents question whether Woodside can raise the roughly A$30 billion needed, citing lending restrictions announced by Australian banks including ANZ, Commonwealth Bank and NAB. Possible alternative funders include foreign banks and XRG, ADNOC&\#x27;s investment arm, which agreed in November to buy Shell Australia&\#x27;s 16.67 percent NWS stake for A$2.1 billion.

rss · OilPrice.com · Dec 19, 16:00

**「Background」** The North West Shelf project, Australia&\#x27;s longest-running LNG operation, has exported gas from the Karratha facility since 1989, and its operating license was extended to 2070 last year, opening the door to processing third-party feed gas such as from the Browse Basin. Woodside, working with BP, Mitsui and Mitsubishi, has submitted a proposal for subsea infrastructure and two 1,100 MMscfd FPSO vessels linked by a 900-km trunk line, and in July the Western Australian Government granted the development State Significant Project status. However, the project faces two headwinds: major Australian banks including ANZ, Commonwealth Bank and National Australia Bank have adopted policies against directly financing new upstream gas projects, and Western Australia&\#x27;s environmental watchdog has warned of potential serious or irreversible damage to Scott Reef and surrounding marine environments.

**「Impact」** If financing from domestic lenders proves unavailable, the project&\#x27;s cost structure and timeline could depend on foreign or state-linked capital such as Japanese banks or ADNOC&\#x27;s XRG, shifting project economics and partnership dynamics. Environmental scrutiny remains a material risk: Western Australia&\#x27;s EPA raised concerns about potential serious or irreversible damage to Scott Reef and Rowley Shoals, and federal Environment Minister Murray Watt acknowledged the project was previously assessed as likely to have significant environmental impacts, leaving approval timing and conditions uncertain.

**Tags**: `#Woodside`, `#Browse Basin`, `#North West Shelf`, `#LNG`, `#Australia`, `#project development`

---

<a id="item-oil-gas-news-2"></a>
### [Trump administration seeks to cement laxer US oil and gas methane rules](https://news.google.com/rss/articles/CBMioAFBVV95cUxNWUN6VzA2YTFDcWtHOUF0cGt1QTZoem1IZHRvb3lFdER4LUYzdkJiX1BFcDM2eVlPMzV4YmxJcUFmNjMtenpEM2J2TUprQ2l2OG5hMzF3TjhfUDlpLUhPMlZUN2wxTS00dGsxZUg4S1NzWTF2am9xd2hPOGQ1cjhRVTBHaTBYbHdjb0RQSDUzN25YWFJGSzY0OXM4UnBqQ1pi?oc=5) ⭐️ 6.0/10

According to an Ars Technica headline, the Trump administration aims to cement laxer methane regulations for the oil and gas industry. The available material consists only of a headline with no supporting detail, so the scope of the rules, the regulatory mechanism, affected volumes, and the timeline cannot be determined from the source. The effort&\#x27;s status as a proposed versus finalized regulatory action is likewise unspecified.

rss · Google News Oil &amp; Gas \(EN\) · Dec 19, 12:15

**「Context」** The rules targeted for loosening trace to the 2024 federal methane standards, which allowed third-party satellites with gas-imaging technology to identify and report emission plumes from oilfield infrastructure and required operators to respond with corrective actions \(tool-1-1\). A related pillar is Subpart W, a Clean Air Act rule under the EPA&\#x27;s Greenhouse Gas Reporting Program covering large petroleum and natural gas systems and their emissions reporting \(tool-1-2\). This would not be the first such rollback: in 2019 the Trump administration&\#x27;s EPA moved to unwind Obama-era methane standards, a step that split the oil and gas lobby itself \(tool-1-3\).

<details><summary>References</summary>
<ul>
<li><a href="https://arstechnica.com/tech-policy/2026/12/trump-aims-to-cement-lax-methane-rules-for-oil-and-gas/">Trump aims to cement lax methane rules for oil and gas</a></li>
<li><a href="https://www.desmog.com/2026/08/18/trump-epa-oil-gas-methane-reporting-subpart-w-dismantle-americas-greenhouse-gas-data/">Inside the Struggle to Dismantle America’s Greenhouse Gas ... - DeSmog</a></li>
<li><a href="https://www.opensecrets.org/news/2019/08/oil-gas-lobby-split-by-trump-rollback-of-methane-rules/">Oil and gas lobby split by Trump administration rollback of federal...</a></li>

</ul>
</details>

**Tags**: `#policy`, `#regulation`, `#methane`, `#United States`, `#EPA`

---

## Literature News

<a id="item-literature-news-1"></a>
### [M. John Harrison, Booker Winner at Last, Reflects on Six Decades of Restless Fiction](https://www.nytimes.com/2026/12/19/books/review/m-john-harrison-booker-prize-profile.html) ⭐️ 8.0/10

A New York Times profile by Alex Marshall, published December 19, 2026, examines M. John Harrison&\#x27;s six-decade career following his Booker Prize win, a recognition that marks the literary establishment&\#x27;s late embrace of a writer long associated with speculative fiction. The profile frames Harrison&\#x27;s work as mind-bending fiction fueled by his rage, and explores his complicated position as a newly welcomed establishment figure. The item is a profile rather than the prize announcement itself, and the Booker win rests on the article&\#x27;s framing without independent verification from the supplied source.

rss · New York Times Books · Dec 19, 10:00

**「Background」** Harrison won the Booker Prize 2026 for his 13th novel, The End of Everything, a dystopian satire probing the limits of human understanding, receiving the award at a ceremony at Old Billingsgate in London on November 9, 2026. According to the Guardian, the win made him the oldest author ever to take the fiction prize, capping a six-decade career spent largely in speculative fiction and giving the New York Times profile its angle of a genre writer&\#x27;s late embrace by the literary establishment.

**「Why it matters」** The Booker recognition, combined with high-profile coverage, is likely to introduce Harrison&\#x27;s decades-spanning body of work to a much wider mainstream readership, increasing demand for and availability of his backlist beyond the speculative-fiction audience that has long sustained it.

<details><summary>References</summary>
<ul>
<li><a href="https://thebookerprizes.com/the-booker-library/prize-years/2026">The Booker Prize 2026 | The Booker Prizes</a></li>
<li><a href="https://jacobin.com/2026/12/harrison-booker-science-fiction-politics">M . John Harrison Shatters the Dreams of Neoliberalism</a></li>
<li><a href="https://www.theguardian.com/books/2026/nov/11/m-john-harrison-booker-prize-winner-sci-fi-alien-invasion-kent">‘We are dream-walking into a desperate situation’: the Booker prize ...</a></li>

</ul>
</details>

**Tags**: `#booker-prize`, `#m-john-harrison`, `#author-profile`, `#literary-fiction`, `#speculative-fiction`

---

<a id="item-literature-news-2"></a>
### [Joe Westmoreland, Author of Cult Novel &\#x27;Tramps Like Us,&\#x27; Dies at 70](https://www.nytimes.com/2026/12/19/books/joe-westmoreland-dead.html) ⭐️ 6.0/10

Joe Westmoreland, the American writer best known for his only book, &quot;Tramps Like Us,&quot; has died at 70, according to a New York Times obituary published December 19, 2026. The novel, a blend of fact and fiction, follows a young man as he explores post-Stonewall, pre-AIDS America, and has been called the gay &quot;On the Road.&quot; Though Westmoreland never published another book, &quot;Tramps Like Us&quot; has held a recognized place as a cult work in post-Stonewall gay literature.

rss · New York Times Books · Dec 19, 16:50

**「Background」** Westmoreland was the author of a single novel, &quot;Tramps Like Us,&quot; which has been compared to &quot;On the Road&quot; for its account of a young man drifting through post-Stonewall, pre-AIDS America and which became a cult work in gay literature. Because the novel blends fact and fiction and was his only published book, his death at 70 draws attention to a small but recognized body of work in post-Stonewall queer literary history.

**「Why It Matters」** Westmoreland&\#x27;s death draws renewed attention to a single-novel body of work that documents a specific and fleeting period of gay American life between the Stonewall uprising and the AIDS crisis, a window readers of LGBTQ literary history may find newly urgent as first-hand witnesses of that era diminish.

**Tags**: `#obituary`, `#LGBTQ literature`, `#American fiction`, `#cult novels`

---

<a id="item-literature-news-3"></a>
### [Clay Shirky Reviews &\#x27;Four-Letter Nation&\#x27; in the New York Times](https://www.nytimes.com/2026/12/19/books/review/steven-h-jaffe-four-letter-nation.html) ⭐️ 5.0/10

The New York Times published Clay Shirky&\#x27;s review of Steven H. Jaffe&\#x27;s &\#x27;Four-Letter Nation,&\#x27; a cultural history of profanity in America, on December 19, 2026. The review frames the book around George Carlin&\#x27;s 1975 monologue &\#x27;Seven Words You Can Never Say on Television,&\#x27; which made Carlin a legend of American cursing. The review appeared in the Times&\#x27; Books section and treats the book as a history of American culture as told through its obscenities.

rss · New York Times Books · Dec 19, 13:22

**「Context」** Steven H. Jaffe&\#x27;s &\#x27;Four-Letter Nation&\#x27; is a cultural history of profanity in the United States, and the review frames its subject around George Carlin&\#x27;s 1975 monologue &\#x27;Seven Words You Can Never Say on Television,&\#x27; a routine that made Carlin a defining figure in American debates over obscene language and broadcast censorship. The review appears in the New York Times Book Review and was written by Clay Shirky, a writer better known for his work on media and technology than as a book critic.

**「Impact」** Readers interested in language and censorship can find the review and the book it discusses through the New York Times&\#x27; Books coverage, where a prominent national review may boost the title&\#x27;s visibility.

**Tags**: `#book review`, `#cultural history`, `#language`, `#New York Times`, `#censorship`

---

<a id="item-literature-news-4"></a>
### [Lit Hub Weekly: December 14 – 18, 2026](https://lithub.com/lit-hub-weekly-december-14-18-2026/) ⭐️ 4.0/10

Lit Hub&\#x27;s weekly roundup features year-end lists of scathing reviews and backlist reads, plus an essay on Marguerite Duras&\#x27;s archives and a note on Jean Genet&\#x27;s birthday.

rss · Literary Hub · Dec 19, 11:30

**Tags**: `#roundup`, `#year-end lists`, `#book reviews`, `#reading lists`, `#archives`

---