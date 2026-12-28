---
layout: default
title: "Horizon Summary: 2026-12-28 (EN)"
date: 2026-12-28
lang: en
---

> From 131 items, 9 important content pieces were selected

---

**Technology News**
1. [JSON Huang: a GPU JSON-parsing algorithm explained](#item-tech-news-1) ⭐️ 7.0/10
2. [Asahi Linux 7.4 Progress Report Details Reverse Engineering Advances](#item-tech-news-2) ⭐️ 7.0/10
3. [50+ Chinese payment firms hit by AI-assisted attacks amid region-wide breaches](#item-tech-news-3) ⭐️ 7.0/10

**Physics News**
1. [ALPHA Measures Antihydrogen Hyperfine Splitting to Four Parts per Million](#item-physics-news-1) ⭐️ 7.0/10

**Astronomy News**
1. [The Moon may be hiding 100 million years of exploding stars](#item-astronomy-news-1) ⭐️ 6.0/10

**Oil and Gas Industry News**
1. [US Strategic Petroleum Reserve Stocks Fall to Lowest Level Since 1983](#item-oil-gas-news-1) ⭐️ 6.0/10
2. [Qatar to buy millions of tons of US LNG as Hormuz blockade, war cuts exports - The Jerusalem Post](#item-oil-gas-news-2) ⭐️ 6.0/10

**Literature News**
1. [New York Times Reviews Ben Lasman&\#x27;s Debut Novel &\#x27;Magazine&\#x27;](#item-literature-news-1) ⭐️ 5.0/10
2. [NYT Asks Whether HBO&\#x27;s Harry Potter Series Can Escape the Rowling Controversy](#item-literature-news-2) ⭐️ 5.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [JSON Huang: a GPU JSON-parsing algorithm explained](http://chunkofcoal.com/posts/gpu-json/) ⭐️ 7.0/10

A blog post by matthewmatthew describes an algorithm for parsing JSON on GPUs, built around parallel prefix sums applied to a state machine, and accompanies his parser project \`pleasant\` on GitHub. The post is a technical write-up rather than a release with published benchmarks: the author says he is working locally to beat simdjson in raw throughput and energy efficiency, but no measured results are included. The Hacker News thread drew 473 points and 90 comments, including requests for benchmark comparisons.

hackernews · matthewmatthew · Dec 27, 16:51 · [Discussion](https://news.ycombinator.com/item?id=51075712)

**「Background」** JSON parsing on CPUs is already highly optimized: simdjson is a widely used library that parses JSON at gigabytes-per-second speeds using SIMD instructions, so new parsing approaches are typically measured against it. GPU-based JSON parsing has been explored before, notably by cuJSON, which published an ASPLOS paper and open-source implementation; commenters questioned whether this algorithm reinvents that work. The post&\#x27;s approach centers on prefix sums \(parallel scan\) applied to a state machine, a standard parallel primitive the author uses to track parsing state across a GPU&\#x27;s many threads.

**「Why it matters」** For developers evaluating GPU-based parsing, the practical takeaway is unresolved: commenters note that for small documents the transfer and launch overheads will likely eat the gains, so GPU parsing matters mainly for large files or batches, ideally with results kept on the GPU. Until the author publishes benchmarks that account for data transfer, the algorithm should be treated as a promising demonstration rather than a proven simdjson replacement.

**「Community discussion」** Commenter yangrq asked whether the work reinvents cuJSON, an existing ASPLOS-published GPU JSON parser with code on GitHub, while ashvardanian reported real-world use of GPU JSON parsing via StringZilla&\#x27;s CPU and GPU backends. Others reacted positively to the explanation: halflife called it a very good introduction to prefix sums in parallel computation, and resarytrew, while praising the write-up, stressed that without transfer-inclusive measurements it remains a nice demonstration of parallel scan rather than evidence of practical speedups.

**Tags**: `#gpu`, `#json-parsing`, `#simd`, `#performance`, `#algorithms`

---

<a id="item-tech-news-2"></a>
### [Asahi Linux 7.4 Progress Report Details Reverse Engineering Advances](https://asahilinux.org/2026/12/progress-report-7-4/) ⭐️ 7.0/10

The Asahi Linux project published its 7.4 progress report on December 27, 2026, detailing ongoing reverse engineering and driver development work that brings Linux to Apple Silicon Macs. The report covers areas such as the trackpad&\#x27;s Taptic Engine behavior and audio sample rate handling, alongside continued advancement of mainline Linux support. As with prior reports, this is an incremental progress update documenting reverse engineering results rather than the announcement of a finished feature or release.

hackernews · hjun1052 · Dec 27, 10:13 · [Discussion](https://news.ycombinator.com/item?id=51072336)

**「What Asahi Linux is」** Asahi Linux is a community project that reverse engineers Apple Silicon hardware so that Linux and its mainline kernel can run natively on Apple&\#x27;s M-series Macs, which Apple does not officially support with the operating system. Because Apple ships no documentation or drivers for these components, the team&\#x27;s progress reports describe manual reverse engineering work — such as decoding the trackpad&\#x27;s Taptic Engine and audio sample-rate behavior highlighted in this report — rather than conventional driver releases based on vendor specifications.

**「Community Discussion」** Commenters praised the report&\#x27;s technical depth, with one describing the Taptic Engine breakdown as more detailed than anything previously published, and others expressing admiration for the reverse engineering work on audio sample rate handling. One user said they would hold off installing until Touch ID is supported, while another asked for a broader comparison of Asahi versus other Linux-on-Apple-Silicon projects, arguing Asahi supports mostly older hardware — though that characterization is contested opinion rather than established fact.

**Tags**: `#linux`, `#apple-silicon`, `#reverse-engineering`, `#device-drivers`, `#open-source`

---

<a id="item-tech-news-3"></a>
### [50+ Chinese payment firms hit by AI-assisted attacks amid region-wide breaches](https://techcrunch.com/2026/12/27/asia-pacific-ends-2026-on-high-cyber-alert/) ⭐️ 7.0/10

More than 50 third-party payment firms in China were reportedly hit by AI-assisted cyberattacks during Christmas week, with at least one company losing hundreds of thousands of dollars, according to a Caixin report. Attackers are believed to have compromised internal business systems running ERP software from providers such as Kingdee and Yony, then used built-in bank connections to initiate unauthorized transactions. These are the first reported cases in China since AI-linked attacks on financial systems surged in late September, though it remains unclear whether software vulnerabilities played a role or which AI tools were used. The incidents came amid a broader wave of Asia-Pacific breaches disclosed in Japan, South Korea, Singapore, and Australia.

rss · TechCrunch · Dec 27, 17:00

**「Background」** The reported attacks on Chinese payment firms follow a rise in AI-linked cyberattacks targeting financial systems worldwide that began in late September, according to Caixin, and these are the first such cases reported in China since that escalation. The incidents also point to a previously underlined risk in ERP software such as Kingdee and Yonyoong providers&\#x27; systems that connect corporate operations directly to banks, which attackers allegedly abused to initiate unauthorized transactions.

**「Impact」** Organizations using ERP software with direct bank connectivity should review and harden those integrations and transaction controls, and Chinese financial authorities have reportedly called for stronger cybersecurity safeguards. Affected consumers in the region include roughly 300,000 people whose data may have been exposed via Japan&\#x27;s Mynaportal, around 860,000 travelers in South Korea&\#x27;s customs incident, and about 1.1 million people in Singapore&\#x27;s NHG Health breach, so monitoring financial statements and identity-theft alerts is warranted for those groups.

**Tags**: `#cybersecurity`, `#AI-assisted attacks`, `#ERP software`, `#fintech`, `#Asia-Pacific`

---

## Physics News

<a id="item-physics-news-1"></a>
### [ALPHA Measures Antihydrogen Hyperfine Splitting to Four Parts per Million](https://physicsworld.com/a/particle-and-nuclear-physics-highlights-of-2026/) ⭐️ 7.0/10

The ALPHA collaboration at CERN has measured the ground-state hyperfine splitting of antihydrogen, finding it identical to that of ordinary hydrogen to within four parts per million — a precision two orders of magnitude better than previous experiments. The measurement was made by spectroscopy on antihydrogen atoms, which are assembled at CERN by binding positrons to antiprotons. No asymmetry between matter and antimatter was observed, consistent with CPT symmetry, and the result is described in a Physics World year-in-review of particle and nuclear physics highlights for 2026. The article notes the work as a benchmark in antimatter spectroscopy, with future precision gains potentially probing physics beyond the Standard Model.

rss · Physics World · Dec 27, 10:00

**「Why this comparison matters」** ALPHA&\#x27;s measurement builds on a long-running CERN program that traps positrons bound to antiprotons as neutral antihydrogen so their spectra can be compared directly with hydrogen. Under the Standard Model&\#x27;s charge-parity-time \(CPT\) symmetry, antimatter must have identical spectra to matter, so the ground-state hyperfine splitting is a sensitive test of that principle. The new agreement with hydrogen to within four parts per million — reported as roughly two orders of magnitude more precise than previous antihydrogen experiments — tightens an experimental benchmark that has historically lagged far behind hydrogen spectroscopy.

**「Why it matters」** By tightening the comparison of antihydrogen and hydrogen hyperfine structure to four parts per million, ALPHA substantially narrows the window in which any CPT-violating difference between matter and antimatter could hide, setting the precision target that next-generation antimatter spectroscopy must beat to uncover new physics.

**Tags**: `#antimatter`, `#antihydrogen`, `#precision measurement`, `#CPT symmetry`, `#CERN`, `#ALPHA`, `#nuclear and particle physics`

---

## Astronomy News

<a id="item-astronomy-news-1"></a>
### [The Moon may be hiding 100 million years of exploding stars](https://www.sciencedaily.com/releases/2026/12/261213035446.htm) ⭐️ 6.0/10

University of Hawai‘i researchers developed a model, tested against Apollo samples, showing the Moon&\#x27;s regolith preserves a record of radioactive supernova debris spanning ~100 million years.

rss · ScienceDaily Astronomy · Dec 27, 15:12

**Tags**: `#moon`, `#supernovae`, `#lunar-samples`, `#radioactive-isotopes`, `#modeling`

---

## Oil and Gas Industry News

<a id="item-oil-gas-news-1"></a>
### [US Strategic Petroleum Reserve Stocks Fall to Lowest Level Since 1983](https://news.google.com/rss/articles/CBMiowFBVV95cUxQS0ZrZmdNT0dnbGhjMG5TeG9meG0wdEU2S01tSlFud1hOcnJ3Sk1Nc1IzenF1VktUbmZvNGZCaDVkMVNWRUFJTXdkQjRjRktrajhnQU5FUDdVSXBwYnBnaGQtcFZHZThwNEtUODl3aXlqd3A2MTl4bWlnYVJ4d0FtalNzR08xQXJIZ1k4MTlaNFRHMkVtRFpPekhYUmYwQUFqWW5F?oc=5) ⭐️ 6.0/10

Oil inventories in the US Strategic Petroleum Reserve have fallen to their lowest level since 1983, according to an EnergyNow.com report. The available source does not provide current stock volumes, the date of the reading, or the specific drawdowns behind the decline, so the scale and pace of the reduction cannot be confirmed from the excerpt. The figure marks a roughly four-decade low for the emergency crude oil stockpile.

rss · Google News Oil &amp; Gas \(EN\) · Dec 27, 19:19

**「Context on the Strategic Petroleum Reserve」** The US Strategic Petroleum Reserve is the federal emergency crude oil stockpile managed by the Department of Energy, built up after the 1970s oil shocks and drawn down in recent years through emergency releases and repurchase delays. A level not seen since 1983, when the reserve was still being filled, means inventories are near their earliest accumulation-era lows, though the source excerpt provides no volume figures or dates to quantify the decline.

**「Why it matters」** A reserve at its lowest level since 1983 reduces the federal government&\#x27;s capacity to respond to supply disruptions with emergency releases, and refilling the SPR would add a source of government demand for crude over time. Without volume figures in the source, the magnitude of these effects remains uncertain.

**Tags**: `#SPR`, `#US policy`, `#inventories`, `#oil markets`

---

<a id="item-oil-gas-news-2"></a>
### [Qatar to buy millions of tons of US LNG as Hormuz blockade, war cuts exports - The Jerusalem Post](https://news.google.com/rss/articles/CBMijwFBVV95cUxOdnpsSW1ia29jcllnbUxhel9EOVdNNnY1U3BkS0hRNlRUTWNsX3BtUE5ZV2FnaXBqbThuS0ZpazBVdjhlY0hPeTJGUnJNQ1k2VzRwaHNGbS1POVhtZWU3dzVGS2RpZG9wX0ZzRGwxVGpPa09sandTcVBGb0ZmVzh1MVhZTEt1Z0w4Tl9nLVRqUQ?oc=5) ⭐️ 6.0/10

Headline-only report claiming Qatar will buy millions of tons of US LNG amid a Hormuz blockade and war cutting exports, without supporting details.

rss · Google News Oil &amp; Gas \(EN\) · Dec 27, 10:55

**Tags**: `#LNG`, `#Qatar`, `#US LNG`, `#Strait of Hormuz`, `#geopolitics`, `#trade flows`

---

## Literature News

<a id="item-literature-news-1"></a>
### [New York Times Reviews Ben Lasman&\#x27;s Debut Novel &\#x27;Magazine&\#x27;](https://www.nytimes.com/2026/12/27/books/review/magazine-ben-lasman.html) ⭐️ 5.0/10

The New York Times Book Review published Alexandra Jacobs&\#x27;s review of &quot;Magazine,&quot; the debut novel by Ben Lasman, on December 27, 2026. The review describes a big-hearted novel centered on a downwardly mobile journalist who signs on to a dubious dream. It appeared in the Times&\#x27; regular books coverage as a standard review notice of a first novel.

rss · New York Times Books · Dec 27, 20:18

**「About the Author」** &\#x27;Magazine&\#x27; is Ben Lasman&\#x27;s debut novel, meaning this review marks his first major work of long fiction and his first prominent notice in a national publication. A debut novel about journalism, appearing in a New York Times Book Review notice, places Lasman among the many writers whose first books draw on media-industry experience, though no further biographical or publication history is provided in the source.

**Tags**: `#book review`, `#debut novel`, `#fiction`, `#New York Times`

---

<a id="item-literature-news-2"></a>
### [NYT Asks Whether HBO&\#x27;s Harry Potter Series Can Escape the Rowling Controversy](https://www.nytimes.com/2026/12/24/books/harry-potter-jk-rowling-feminism-transgender.html) ⭐️ 5.0/10

The New York Times, in a Books section piece by Sarah Lyall, examines whether HBO&\#x27;s upcoming Harry Potter television series can avoid the ongoing debate over J.K. Rowling&\#x27;s views on gender and sexuality. The article frames the adaptation as the onscreen version of the series Rowling has long wanted, while posing the question of whether the show can be received separately from its author&\#x27;s public positions. The piece situates the franchise&\#x27;s television future against the controversy that has surrounded Rowling in recent years.

rss · New York Times Books · Dec 27, 03:24

**「Background」** J.K. Rowling, the author of the Harry Potter novels, has in recent years become a polarizing public figure because of her stated views on gender and sexuality, drawing both criticism and support. HBO&\#x27;s new television adaptation of the series arrives with Rowling involved, which is why the show is widely seen as a test of whether the franchise can be separated from the debate surrounding its creator. The New York Times piece by Sarah Lyall frames the question of whether the production can avoid that controversy.

**Tags**: `#J.K. Rowling`, `#television adaptation`, `#Harry Potter`, `#publishing industry`, `#culture debate`

---