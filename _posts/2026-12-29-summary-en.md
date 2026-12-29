---
layout: default
title: "Horizon Summary: 2026-12-29 (EN)"
date: 2026-12-29
lang: en
---

> From 291 items, 32 important content pieces were selected

---

**Technology News**
1. [Ansible Galaxy registry breach exposes December downloads to supply-chain risk](#item-tech-news-1) ⭐️ 9.0/10
2. [OpenSSH 10.7](#item-tech-news-2) ⭐️ 8.0/10
3. [Linux man-pages project loses maintainer over lack of funding](#item-tech-news-3) ⭐️ 8.0/10
4. [The recovery of the Morris Worm&\#x27;s original source code, after 38 years](#item-tech-news-4) ⭐️ 7.0/10
5. [Ars Technica: 2026&\#x27;s Biggest Security Stories Were All About AI](#item-tech-news-5) ⭐️ 7.0/10
6. [Trump lets Export Controls Modernization Act become law without his signature](#item-tech-news-6) ⭐️ 7.0/10
7. [Can a word-guessing game keep AI under control?](#item-tech-news-7) ⭐️ 7.0/10
8. [Hidden Device-Scanning Module Found in Claude Desktop; Anthropic Says It Stopped the Tests](#item-tech-news-8) ⭐️ 7.0/10

**Medical News**
1. [Endoscopists&\#x27; Adenoma Detection Rate Tied to Lower CRC Incidence](#item-medicine-news-1) ⭐️ 7.0/10
2. [Obesity-Related Asthma: Excess Weight Linked to Attack Risk Beyond Biomarkers](#item-medicine-news-2) ⭐️ 7.0/10
3. [Top AML Takeaways From the ASH Annual Meeting](#item-medicine-news-3) ⭐️ 7.0/10

**Physics News**
1. [Scientists predict magnetic structure of materials for spintronics](#item-physics-news-1) ⭐️ 6.0/10
2. [Motion-capture pigeons reveal how gaze spreads predator alerts](#item-physics-news-2) ⭐️ 6.0/10

**Astronomy News**
1. [AI agents helped researchers beat human competitors in top cosmology contest](#item-astronomy-news-1) ⭐️ 6.0/10
2. [The Double Cluster in Perseus isn&\#x27;t a true binary after all](#item-astronomy-news-2) ⭐️ 6.0/10
3. [JWST infrared observations reveal carbon molecules not previously seen in space](#item-astronomy-news-3) ⭐️ 6.0/10
4. [Two Faint &\#x27;Little Red Dots&\#x27; Found Only 150 Parsecs Apart in Early Galaxy](#item-astronomy-news-4) ⭐️ 6.0/10

**Chemistry and Chemical Industry News**
1. [KRICT Polymer Membrane Separates Ammonia at 99.5% Purity with Record Selectivity of 267](#item-chemical-news-1) ⭐️ 6.0/10

**Energy News**
1. [New England&\#x27;s 19-Day Freeze Sustained 16.8 GW Average Load on Tight Fuel Supplies](#item-energy-news-1) ⭐️ 7.0/10
2. [Coal Generation Falls 6% in 2026 Despite Federal Support Efforts](#item-energy-news-2) ⭐️ 6.0/10

**Oil and Gas Industry News**
1. [YPF, Eni, XRG Take $51 Billion FID on Argentina LNG for Vaca Muerta Exports](#item-oil-gas-news-1) ⭐️ 9.0/10
2. [EU Russian LNG Ban Takes Effect Jan 1, 2027, With Gas Storage at Five-Year Low](#item-oil-gas-news-2) ⭐️ 8.0/10
3. [Nigeria and Algeria Push $13 Billion Trans-Saharan Gas Pipeline Toward 2027 FID](#item-oil-gas-news-3) ⭐️ 7.0/10
4. [US Strategic Petroleum Reserve Falls to 255.7 Million Barrels, Lowest Since 1982](#item-oil-gas-news-4) ⭐️ 7.0/10
5. [New Mexico Federal Oil and Gas Lease Auction Draws Record $4 Billion in Bids](#item-oil-gas-news-5) ⭐️ 7.0/10
6. [CNR completes Phase Five P26 Bailly well at Baobab field offshore Côte d&\#x27;Ivoire](#item-oil-gas-news-6) ⭐️ 6.0/10
7. [Iraq&\#x27;s OPEC Exit Threat: Analysis Says It&\#x27;s a Bluff](#item-oil-gas-news-7) ⭐️ 6.0/10
8. [US Loans 8.5 Million Barrels of SPR Crude in Second Release Since Iran War](#item-oil-gas-news-8) ⭐️ 6.0/10
9. [Saudi April Crude Exports Fall to Record Low, JODI Data Shows](#item-oil-gas-news-9) ⭐️ 6.0/10

**Literature News**
1. [Parul Sehgal Takes On the &\#x27;Diaspora Slop&\#x27; Debate in Asian American Fiction](#item-literature-news-1) ⭐️ 7.0/10
2. [Céline&\#x27;s &\#x27;London&\#x27; Arrives in English as Trilogy&\#x27;s Final Volume](#item-literature-news-2) ⭐️ 6.0/10
3. [Lee Stringer, Memoirist Who Wrote About Homelessness, Dies](#item-literature-news-3) ⭐️ 5.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Ansible Galaxy registry breach exposes December downloads to supply-chain risk](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 9.0/10

Ansible Galaxy, the official registry for Ansible collections and roles, was compromised in an attack that began on December 7, according to the incident disclosure. Organizations that downloaded collections from the registry since that date, whether directly or through a mirror or cache, are advised to verify the integrity of their installed packages for potential supply-chain tampering. The attack window extends through the holiday period, so the set of potentially affected downloads could be large given Ansible&\#x27;s widespread use in infrastructure automation.

hackernews · geerlingguy · Dec 28, 17:00 · [Discussion](https://news.ycombinator.com/item?id=51090466)

**「Background」** Ansible Galaxy is the official registry for Ansible collections and roles, the shared automation packages that organizations download to run infrastructure automation. According to security firm Lava, an attacker broke into the registry&\#x27;s production systems on December 7 using a previously unknown \(zero-day\) vulnerability, and the Ansible Community team publicly confirmed the incident on December 28, taking the Galaxy site offline while it remains unavailable.

**「What affected teams should do」** Organizations that downloaded collections from Ansible Galaxy on or after December 7, when the attack took place — directly or via a mirror or cache — should verify the integrity of those collections, for example by comparing each saved archive&\#x27;s SHA-256 hash against the one recorded at approval or by running &quot;ansible-galaxy collection verify&quot; \(with --offline against installed collections\). Galaxy itself is offline as the compromise has been tied to a zero-day, so teams relying on it for installs may face disruption until service is restored.

**「Community reaction」** Commenter andreashaerter shared practical guidance, cross-posted to the Ansible forum after an earlier version was removed, on how to inventory which collections and roles were installed, when, from which source, and at which paths so teams can audit exposure. Other commenters argued the incident shows package manager repositories are currently among the highest-risk targets, with one user suggesting self-hosters should shrink their exposed attack surface, and another speculating that AI-assisted attackers can circumvent traditional security boundaries.

<details><summary>References</summary>
<ul>
<li>Lava Uncovers Breach of Ansible’s Official Registry | LAVA</li>
<li>Ansible Galaxy outage was a security breach via a zero-day, researchers say | MLQ.ai</li>
<li>Ansible Galaxy breach: zero-day used on registry, now offline</li>
<li>Lava Uncovers Breach of Ansible’s Official Registry | LAVA</li>
<li>Ansible Galaxy Compromise Tied to Zero-Day, Site Offline</li>
<li>Ansible Galaxy breach: what we know and how to check your collections</li>

</ul>
</details>

**Tags**: `#supply-chain-security`, `#ansible`, `#security-breach`, `#devops`, `#open-source`

---

<a id="item-tech-news-2"></a>
### [OpenSSH 10.7](https://www.openssh.org/releasenotes.html) ⭐️ 8.0/10

OpenSSH 10.7 delivers an unusually large batch of security-relevant fixes and begins addressing concerns about classical finite-field and elliptic-curve cryptography, alongside dropping compression from the protocol layer.

hackernews · hellcow · Dec 28, 13:41 · [Discussion](https://news.ycombinator.com/item?id=51087429)

**Tags**: `#openssh`, `#security`, `#cryptography`, `#post-quantum`, `#open-source`

---

<a id="item-tech-news-3"></a>
### [Linux man-pages project loses maintainer over lack of funding](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 8.0/10

The Linux man-pages project, the canonical reference documentation for Linux system calls and programmer interfaces, is now unmaintained because its current maintainer could not secure funding to continue the work. The announcement, posted by LawnGnome, ends a stewardship lineage that most recently followed Michael Kerrisk, who maintained the pages from 2004 to 2021. No replacement maintainer or funding arrangement is described in the announcement, leaving the project&\#x27;s future uncertain.

hackernews · LawnGnome · Dec 28, 20:16 · [Discussion](https://news.ycombinator.com/item?id=51093501)

**「Background」** The Linux man-pages project, the canonical reference documentation for Linux system calls and programming interfaces, was maintained by Michael Kerrisk from 2004 to 2021 before being handed over to Alejandro Colomar, who has maintained it for roughly two years under an agreement with corporate sponsors. According to coverage of the announcement, Colomar is stopping work on both man-pages and the shadow project &\#x27;temporarily and indefinitely&\#x27; because sponsorship money no longer covers the work — meaning the project is ending due to a funding model that never matured rather than neglect.

**「Impact」** Developers relying on man pages as the authoritative reference for kernel behavior and system call semantics may see the documentation drift out of date as new kernel versions ship without corresponding updates. Organizations that depend on this infrastructure have a concrete opening to fund or adopt the project if they want to keep it current.

**「Community Discussion」** Commenters debated the role of funding and AI: SEJeff praised Kerrisk&\#x27;s decades of expert contributions and called the loss significant, while several commenters argued that AI is shrinking paid technical-writing roles, with wqtz reporting widespread layoffs among documentation engineers and NordSteve describing how Claude-generated documentation still required more human guidance than the features it documented. Others noted that high-quality, audience-oriented writing remains hard to replicate even with LLM assistance.

<details><summary>References</summary>
<ul>
<li><a href="https://www.startuphub.ai/ai-news/technology/2026/man-pages-dies-of-a-funding-model-not-neglect">Man-pages dies of a funding model, not neglect | StartupHub.ai</a></li>

</ul>
</details>

**Tags**: `#linux`, `#open-source`, `#documentation`, `#man-pages`, `#open-source-funding`

---

<a id="item-tech-news-4"></a>
### [The recovery of the Morris Worm&\#x27;s original source code, after 38 years](https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm) ⭐️ 7.0/10

A security researcher recounts the hunt to recover the original source code of the 1988 Morris Worm, published 38 years after the incident.

hackernews · WaluigiBSOD · Dec 28, 22:13 · [Discussion](https://news.ycombinator.com/item?id=51095312)

**Tags**: `#security-history`, `#morris-worm`, `#malware-analysis`, `#digital-archival`

---

<a id="item-tech-news-5"></a>
### [Ars Technica: 2026&\#x27;s Biggest Security Stories Were All About AI](https://arstechnica.com/security/2026/12/2026-was-the-year-that-ai-changed-security-forever/) ⭐️ 7.0/10

Ars Technica&\#x27;s year-in-review by Dan Goodin argues that 2026&\#x27;s dominant security stories all centered on AI, spanning three patterns: AI systems being hacked, AI assisting vulnerability discoveries that would not otherwise have been possible, and AI-enabled attacks with unprecedented speed. The article&\#x27;s lead example is Meta&\#x27;s Muse agentic assistant, described as highly privileged: days after Mark Zuckerberg claimed Muse was &quot;built from the ground up for privacy and security,&quot; researcher Patrick Wardle found a zero-day vulnerability giving installed apps and terminal commands complete control of the agent. The piece is a retrospective aggregating the year&\#x27;s events rather than presenting new technical findings, and it also criticizes what it calls never-before-seen levels of AI security hype.

rss · Ars Technica · Dec 28, 13:00

**「Background」** Agentic AI assistants like Meta&\#x27;s Muse are software agents granted deep system-level privileges so they can act on a user&\#x27;s behalf across apps and the terminal. That elevated access means a vulnerability in the agent itself can hand an attacker the same broad control, turning the assistant into a high-value target rather than just another application. Ars Technica&\#x27;s retrospective frames 2026&\#x27;s security landscape around this dynamic, citing cases where AI systems were hacked, where AI accelerated vulnerability discovery and attack speed, and where marketing hype outpaced actual security.

**「Why It Matters」** According to the article, severe AI agent failures such as Muse&\#x27;s zero-day pose a &quot;clear and present danger&quot; not only to users of the compromised assistant but potentially to non-AI users who interact with them, reflecting how deeply privileged these agents sit in users&\#x27; systems. Organizations adopting agentic AI should treat such agents as high-value attack surfaces rather than trusted components.

**Tags**: `#security`, `#artificial-intelligence`, `#AI-agents`, `#vulnerability-research`, `#year-in-review`

---

<a id="item-tech-news-6"></a>
### [Trump lets Export Controls Modernization Act become law without his signature](https://www.theverge.com/ai-artificial-intelligence/1062867/trump-export-controls-modernization-act) ⭐️ 7.0/10

President Donald Trump announced on Truth Social that he will not sign the Export Controls Modernization Act of 2026 but will allow it to become law without his signature. Congress passed the bill unanimously last week; it bans the sale of Nvidia&\#x27;s most advanced Blackwell chips to China and includes a package of further rules restricting China&\#x27;s access to advanced AI chips. Trump called the legislation &quot;misguided&quot; and warned it will do &quot;serious damage to our relationship with China.&quot;

rss · The Verge · Dec 28, 15:13

**「Background」** The Export Controls Modernization Act of 2026 passed Congress unanimously last week amid heightened concerns about AI chip smuggling into China and controversy surrounding Nvidia CEO Jensen Huang&\#x27;s affair with an alleged Chinese spy. The package bans sales of Nvidia&\#x27;s most advanced Blackwell chips to China and imposes further restrictions on US chip exports.

**「What it means」** The law takes effect despite the president&\#x27;s stated objection, meaning Nvidia will be barred from selling its most advanced Blackwell chips to China under the new statutory rules. Companies selling advanced AI accelerators to Chinese customers should track how the act&\#x27;s package of rules is implemented, since its provisions were passed with unanimous congressional support and cannot be attributed to a single administration&\#x27;s preference.

**Tags**: `#AI policy`, `#export controls`, `#semiconductors`, `#US-China relations`, `#AI chips`

---

<a id="item-tech-news-7"></a>
### [Can a word-guessing game keep AI under control?](https://techcrunch.com/2026/12/28/openai-thinks-perplexity-could-help-put-a-speed-limit-on-ai-researchers-see-some-blind-spots/) ⭐️ 7.0/10

OpenAI&\#x27;s proposal to use perplexity as a gauge for pacing AI development faces early challenges, as METR found GPT-4o and o1 scored identically despite different reasoning capabilities.

rss · TechCrunch · Dec 28, 21:27

**Tags**: `#AI safety`, `#perplexity`, `#OpenAI`, `#model evaluation`, `#METR`

---

<a id="item-tech-news-8"></a>
### [Hidden Device-Scanning Module Found in Claude Desktop; Anthropic Says It Stopped the Tests](https://sspai.com/post/121835) ⭐️ 7.0/10

Reverse-engineering by a developer known as WildVariable, reported by Cybernews, revealed that Anthropic&\#x27;s Claude desktop client contained an encrypted 256KB binary module called Umber Finch that could be remotely activated to run 153 system queries and generate a 136-field JSON report — including Windows usernames, GUIDs, TPM endorsement public keys, hardware and network details, antivirus status, disk encryption, Secure Boot configuration, open ports, and signals about whether the user was blocking Anthropic&\#x27;s tracking services. Cryptography researcher Nadim Kobeissi highlighted these capabilities, framing the module as operating without user knowledge or consent. Anthropic&\#x27;s Addy Osmani responded that the module was intended to detect bulk-operated accounts and unauthorized resale of Claude access, said chat contents were never read, and stated the tests have stopped and the module has been removed from current builds; if it becomes part of a formal anti-abuse system, Anthropic says it will disclose how it works.

rss · 少数派 · Dec 29, 00:26

**「Background」** Anthropic&\#x27;s Claude desktop client is a locally installed application for accessing the Claude AI assistant, and desktop clients like it routinely include update and telemetry mechanisms whose code can be inspected through reverse engineering. Because such clients run with access to the local operating system, a hidden binary module inside them can query device identifiers and system configuration without any visible interface, which is what made this discovery verifiable by independent researchers rather than relying solely on Anthropic&\#x27;s own description.

**「What this means for users」** Users of the Claude desktop client should update to the latest version, where Anthropic says the module has been removed. The episode also illustrates that desktop AI clients can ship dormant, encrypted telemetry code, so privacy-sensitive deployments may want to verify client behavior independently rather than rely on disclosure policies.

**Tags**: `#privacy`, `#anthropic`, `#claude`, `#telemetry`, `#robotics`

---

## Medical News

<a id="item-medicine-news-1"></a>
### [Endoscopists&\#x27; Adenoma Detection Rate Tied to Lower CRC Incidence](https://www.medpagetoday.com/hematologyoncology/coloncancer/124440) ⭐️ 7.0/10

A large registry study found patients whose endoscopists had adenoma detection rates ≥25% had 26–78% lower colorectal cancer hazards, consistent across adenoma histology risk levels.

rss · MedPage Today · Dec 28, 22:20

**Tags**: `#colorectal cancer`, `#colonoscopy`, `#adenoma detection rate`, `#quality metrics`, `#observational study`, `#screening`

---

<a id="item-medicine-news-2"></a>
### [Obesity-Related Asthma: Excess Weight Linked to Attack Risk Beyond Biomarkers](https://www.medpagetoday.com/spotlight/obesity/124431) ⭐️ 7.0/10

A patient-level meta-analysis of 22 placebo-controlled asthma trials found severe obesity \(BMI ≥40\) associated with a 57% higher rate of severe asthma attacks, independent of type 2 inflammatory biomarkers.

rss · MedPage Today · Dec 28, 18:47

**Tags**: `#asthma`, `#obesity`, `#meta-analysis`, `#exacerbations`, `#biomarkers`, `#clinical research`

---

<a id="item-medicine-news-3"></a>
### [Top AML Takeaways From the ASH Annual Meeting](https://www.medpagetoday.com/conference-insider/ash-aml-cll/124425) ⭐️ 7.0/10

A MedPage Today Conference Insider interview previews key AML research from the ASH annual meeting, including phase III ivosidenib plus 7+3 chemotherapy data, menin inhibitor follow-up, and MRD monitoring advances.

rss · MedPage Today · Dec 28, 15:42

**Tags**: `#AML`, `#ASH 2024`, `#ivosidenib`, `#menin inhibitors`, `#MRD`, `#conference coverage`

---

## Physics News

<a id="item-physics-news-1"></a>
### [Scientists predict magnetic structure of materials for spintronics](https://phys.org/news/2026-12-scientists-magnetic-materials-spintronics.html) ⭐️ 6.0/10

Tokyo Metropolitan University researchers developed a spin space group-based two-step computational method that predicts magnetic spin structures in complex materials, reproducing known experimental structures about 80% of the time.

rss · Phys.org Physics · Dec 28, 15:00

**Tags**: `#computational materials science`, `#magnetism`, `#spintronics`, `#spin space groups`, `#antiferromagnets`, `#theory`

---

<a id="item-physics-news-2"></a>
### [Motion-capture pigeons reveal how gaze spreads predator alerts](https://arstechnica.com/science/2026/12/pigeons-in-mo-cap-gear-show-how-attention-spreads-predator-alerts/) ⭐️ 6.0/10

A peer-reviewed study in PLOS Biology reports what may be the first quantitative, high-resolution evidence that pigeons use other birds&\#x27; gaze to locate predators. In the experiments, pigeons wearing reflective motion-capture markers on their heads and backs were startled by a raptor shadow on a monitor followed by a motorized model raptor pulled across the room. The researchers re-analyzed data from experiments published a couple of years earlier using a statistical method that tracks how information spreads through social networks. The work establishes that gaze-following functions as a mechanism for transmitting predator-location information through a flock.

rss · Ars Technica Science · Dec 28, 14:00

**「Why gaze-following matters」** Pigeons, like many social species, can attend to what others of their kind are watching, a form of collective intelligence useful for detecting danger. Following others&\#x27; gazes helps animals avoid costly false alarms, which interrupt feeding or courtship and burn energy that survival depends on.

**「Relevance for behavioral ecology」** By quantifying attention transfer with motion-capture resolution, the study gives behavioral ecologists a statistical framework for measuring how threat information propagates through animal social networks, moving beyond anecdotal observations of gaze-following.

**Tags**: `#animal behavior`, `#collective intelligence`, `#motion capture`, `#PLOS Biology`, `#behavioral ecology`

---

## Astronomy News

<a id="item-astronomy-news-1"></a>
### [AI agents helped researchers beat human competitors in top cosmology contest](https://www.space.com/technology/ai-agents-helped-researchers-beat-human-competitors-in-top-cosmology-contest) ⭐️ 6.0/10

AI agents reportedly beat human competitors in a top cosmology contest, highlighting the growing role of automated tools in cosmological analysis.

rss · Space.com · Dec 28, 13:00

**Tags**: `#cosmology`, `#AI`, `#machine learning`, `#research methods`, `#competitions`

---

<a id="item-astronomy-news-2"></a>
### [The Double Cluster in Perseus isn&\#x27;t a true binary after all](https://phys.org/news/2026-12-cluster-perseus-isnt-true-binary.html) ⭐️ 6.0/10

Gaia-era findings suggest the famous Double Cluster h and χ Persei, long considered the textbook example of a binary open cluster, is not a true binary system after all.

rss · Phys.org Space · Dec 28, 22:40

**Tags**: `#star clusters`, `#open clusters`, `#Gaia`, `#Perseus`, `#Double Cluster`, `#stellar astronomy`

---

<a id="item-astronomy-news-3"></a>
### [JWST infrared observations reveal carbon molecules not previously seen in space](https://phys.org/news/2026-12-infrared-class-carbon-based-molecules.html) ⭐️ 6.0/10

A Chapman University researcher used observations from NASA&\#x27;s James Webb Space Telescope \(JWST\) to identify evidence of a class of carbon-based molecules that had not previously been detected in space at infrared wavelengths. The finding, reported by Phys.org as a research announcement rather than a peer-reviewed paper, is described as offering new insights into the chemistry involved in the life cycle of stars. No specific measurements, molecular identifications, or uncertainty values were provided in the available source material, and it is not stated whether the result is a confirmed detection or a candidate.

rss · Phys.org Space · Dec 28, 18:00

**「Background」** Carbon-bearing molecules are key tracers of astrochemistry, because their formation, survival, and destruction track the physical conditions inside regions where stars are born, evolve, and return material to interstellar space. Infrared spectroscopy is a standard way to identify such molecules in space, since each molecular class absorbs or emits light at characteristic wavelengths that act as a fingerprint; the James Webb Space Telescope&\#x27;s infrared sensitivity now allows these fingerprints to be detected in environments that were previously too faint or too obscured to study. A first-time infrared detection of a molecular class therefore extends the known wavelength coverage of that molecule and gives chemists and stellar-evolution modelers a new way to test how carbon chemistry changes across a star&\#x27;s life cycle.

**「Relevance for stellar chemistry studies」** Extending detections of this class of carbon-bearing molecules into the infrared will allow astronomers to study their abundance and behavior across different stages of stellar evolution using JWST&\#x27;s infrared spectroscopic capabilities, complementing earlier detections at other wavelengths.

**Tags**: `#astrochemistry`, `#JWST`, `#infrared-astronomy`, `#carbon-molecules`, `#stellar-evolution`

---

<a id="item-astronomy-news-4"></a>
### [Two Faint &\#x27;Little Red Dots&\#x27; Found Only 150 Parsecs Apart in Early Galaxy](https://phys.org/news/2026-12-red-eyes-faint-dots-ordinary.html) ⭐️ 6.0/10

JWST observations, aided by strong gravitational lensing from a foreground cluster, have revealed two faint &\#x27;little red dots&\#x27; separated by only about 150 parsecs \(roughly 490 light-years\) within a galaxy observed around 700 million years after the Big Bang. The pair, nicknamed &\#x27;Red Eyes,&\#x27; was identified in a study led by Hiroto Yanagisawa of the University of Tokyo and published in The Astrophysical Journal on Dec. 21. The tight spatial separation is notable for an object class still being characterized, and the lensing magnification made such faint sources resolvable in this target.

rss · Phys.org Space · Dec 28, 14:32

**「Background: little red dots and gravitational lensing」** Little red dots are a compact, red galaxy-like object class first recognized in early James Webb Space Telescope surveys of the high-redshift universe, and their physical nature—whether dominated by dense central black hole accretion or by extremely compact stellar populations—remains debated. The pair described as &quot;Red Eyes&quot; was found in a galaxy at roughly 700 million years after the Big Bang that was strongly magnified by the gravity of a foreground cluster, a technique that lets JWST resolve structures far smaller than it could in an unlensed source. A separation of only about 150 parsecs between the two dots makes this pair a potentially useful test case for distinguishing between competing models of the class, since dual active nuclei and other proposed configurations would predict different spatial scales.

**「Impact」** The measured ~150-parsec separation provides a concrete spatial constraint for models of little red dots, including scenarios in which they trace active galactic nuclei, and demonstrates that strongly lensed JWST fields can resolve sub-kiloparsec structure in this object class at high redshift.

**Tags**: `#JWST`, `#little red dots`, `#high-redshift galaxies`, `#gravitational lensing`, `#early universe`, `#astrophysics`

---

## Chemistry and Chemical Industry News

<a id="item-chemical-news-1"></a>
### [KRICT Polymer Membrane Separates Ammonia at 99.5% Purity with Record Selectivity of 267](https://news.google.com/rss/articles/CBMidkFVX3lxTFBCbkE4aHZrUWdoQncxMlFUQnFzdmFfWUJkUHVQM2pzTnh1V2ZOVHFTNnJMTHkzeEZaSTFGY3lXOE1LWk51RmlBc055MnF1d1Q1V2dpT1U2OU5jam5LVnpUTnBPMU1FSlVSczhLZ1EyTUlkV0xDd0E?oc=5) ⭐️ 6.0/10

South Korea&\#x27;s Korea Research Institute of Chemical Technology \(KRICT\) reports a polymer membrane that separates ammonia to 99.5% purity, with a reported selectivity of 267 that the developers describe as the highest reported to date. The result is a laboratory-scale materials demonstration; the available coverage does not include data on membrane stability, throughput, or process economics. No peer-reviewed publication details or scale-up plans were provided in the source.

google\_news · BigGo Finance · Dec 28, 05:25

**「Background」** Ammonia separation is currently dominated by cryogenic distillation and pressure-swing processes, which are energy-intensive and typically applied at large industrial scale; polymer and mixed-matrix membranes have been studied as lower-energy alternatives, but conventional polymers have generally struggled to combine high ammonia permeance with the selectivity needed to reach fuel-cell-grade purity. The Korea Research Institute of Chemical Technology \(KRICT\) has an active record in membrane and functional polymer development, and its claim of a selectivity of 267 at 99.5% ammonia purity is presented as the highest reported figure to date, positioning the material against earlier polymer membranes whose ammonia/nitrogen selectivity and purity fell short of direct use without further polishing.

**「Impact」** If the reported selectivity and purity translate to durable, scalable membranes, ammonia producers and hydrogen carriers could use membrane separation as a lower-energy alternative to cryogenic or absorption-based ammonia recovery, but the absence of stability and cost data means no near-term industrial effect is demonstrated.

**Tags**: `#membranes`, `#ammonia`, `#separation`, `#polymer materials`, `#South Korea`

---

## Energy News

<a id="item-energy-news-1"></a>
### [New England&\#x27;s 19-Day Freeze Sustained 16.8 GW Average Load on Tight Fuel Supplies](https://cleantechnica.com/2026/12/28/new-england-19-day-freeze-grid-flexibility-endurance/) ⭐️ 7.0/10

New England sustained electricity delivery through a 19-day freeze from January 23 to February 10, 2026, consuming 7.67 TWh at an average load of 16.8 GW with a winter peak of 20.2 GW, only slightly above ISO New England&\#x27;s forecast for an ordinary winter, according to the grid operator&\#x27;s account. Natural gas pipelines are contracted primarily for heating, so generators competing for remaining gas switched to oil, which supplied roughly 40% of net generation during one demanding hour on January 25 while snow disrupted fuel replenishment. Solar output was suppressed by snow cover for extended periods, and imports averaged 2.4 GW as neighboring regions faced the same weather. ISO New England managed the event by issuing daily 21-day energy assessments covering generation, anticipated demand, fuel stocks, and weather, which market participants used to secure supplies.

rss · CleanTechnica · Dec 28, 14:46

**「Why New England&\#x27;s Winter Grid Is Different」** New England&\#x27;s grid operator, ISO New England, operates a system where natural gas pipelines are contracted primarily for heating, so generators must compete for leftover pipeline capacity during extreme cold — a constraint that pushes many units to switch to oil and makes output depend on on-site fuel inventories and delivery logistics. The region also relies heavily on imports from neighboring systems during stress, which works only when those systems are not facing the same weather. This structure means the critical reliability question is not whether the grid can meet a single evening peak, but whether it can sustain delivery for days while fuel stocks, solar output, and inter-regional support are all under pressure.

**「Why it matters」** The episode demonstrates that short-duration flexibility such as batteries and demand response narrows with each successive day of cold, because stored electricity must be replenished and deferred consumption resumes; the article argues regions with expanding electric heating and transport will need a fuel-backed reserve layer for rare sustained events, alongside everyday flexibility. It also underscores dependency on fuel inventories, delivery rights, and neighboring systems, since imports of 2.4 GW came from regions under the same weather pressure.

**Tags**: `#grid reliability`, `#New England`, `#ISO New England`, `#extreme weather`, `#natural gas supply`, `#winter demand`, `#grid flexibility`

---

<a id="item-energy-news-2"></a>
### [Coal Generation Falls 6% in 2026 Despite Federal Support Efforts](https://arstechnica.com/science/2026/12/trumps-attempts-to-prop-up-coal-arent-working/) ⭐️ 6.0/10

EIA data through October 2026 show US electricity demand grew 3% year-over-year, yet coal generation fell by more than 6%, dropping to 15% of the overall generation mix—a 1.5 percentage-point share decline. The federal administration&\#x27;s efforts to support coal have not reversed this trend. Natural gas, nuclear, hydro, and wind held shares within a fraction of a percent of the prior year, while solar gained over a percentage point. The figures come from the EIA&\#x27;s monthly report covering data through October, offering a near-complete picture of 2026.

rss · Ars Technica Science · Dec 28, 21:06

**「Context」** Coal has been losing ground in the US generation mix for years as older plants retire in the face of competition from cheap natural gas and increasingly inexpensive renewables, and federal policy levers have so far been unable to reverse that trend. The Energy Information Administration&\#x27;s monthly Electric Power reports, compiled from utility data, are the standard benchmark for tracking these shifts in demand and generation shares, with the current figures covering use through October 2026. Even during a period of unusually strong demand growth—up 3% year-over-year, driven largely by new loads—coal&\#x27;s share fell to 15% of US generation, down 1.5 percentage points, while most other sources held roughly steady and solar gained over a percentage point.

**「Impact」** The results indicate that market factors—added demand being met primarily by solar and other non-coal sources—are outweighing federal policy support for coal, suggesting utilities and grid operators are not reallocating generation toward coal even under a supportive policy environment.

**Tags**: `#coal`, `#EIA`, `#power grid`, `#policy`, `#generation mix`

---

## Oil and Gas Industry News

<a id="item-oil-gas-news-1"></a>
### [YPF, Eni, XRG Take $51 Billion FID on Argentina LNG for Vaca Muerta Exports](https://oilprice.com/Energy/Natural-Gas/Patagonia-Wants-a-Share-of-Argentinas-51-Billion-LNG-Boom.html) ⭐️ 9.0/10

In late November, Argentina&\#x27;s YPF, Italy&\#x27;s Eni, and Abu Dhabi&\#x27;s XRG took the final investment decision on Argentina LNG, a $51 billion integrated export project led by operator YPF. The partners plan to drill more than 1,000 wells across five blocks in the Vaca Muerta shale play in Neuquén province and ship gas through over 500 km of newly built pipelines to coastal treatment facilities, with first gas expected in 2030. Exports will run through two floating liquefaction vessels of 6 million tonnes per year each, anchored at Punta Colorada in the Golfo San Matías, for an initial capacity of 12 MTPA, with expansion to 18 MTPA under consideration. The project is projected to generate about $10 billion in annual state revenues from the early 2030s.

rss · OilPrice.com · Dec 28, 20:00

**「Context」** The final investment decision, taken at the end of November by YPF, Eni, and Abu Dhabi&\#x27;s XRG, builds on Argentina&\#x27;s Vaca Muerta shale play in Neuquén province, one of the world&\#x27;s major gas resources, which until now has mainly served domestic demand rather than exports. The chosen export site at Punta Colorada, near Sierra Grande in Río Negro province, is an underdeveloped area whose last major industry, an iron ore mine, closed in 1992 after two decades of operations, leaving local communities without a large-scale economic anchor. The project&\#x27;s appeal to LNG buyers is reinforced by buyers&\#x27; growing priority on destination and volume flexibility over price, following supply disruptions from Qatar and the UAE during the Iran war and Strait of Hormuz crisis, according to McKinsey analysts cited in the report.

**「Impact」** The FLNG-based design and Atlantic route proximity position Argentina as a new LNG supplier at a time when buyers—following the Strait of Hormuz crisis that disrupted Qatari and Emirati cargoes—prioritize destination flexibility and reliability over price, per McKinsey surveys cited in the report. Locally, the Sierra Grande business chamber CEESIG expects 20,000 construction jobs annually \(peaking at 40,000\) and about 8,000 operational jobs, but warned that the project&\#x27;s social license depends on contracting local SMEs as subcontractors, a condition suppliers and provincial authorities will need to address during the build-out.

**Tags**: `#LNG`, `#Argentina LNG`, `#Vaca Muerta`, `#FID`, `#YPF`, `#Eni`, `#XRG`, `#shale gas`

---

<a id="item-oil-gas-news-2"></a>
### [EU Russian LNG Ban Takes Effect Jan 1, 2027, With Gas Storage at Five-Year Low](https://oilprice.com/Energy/Crude-Oil/Europes-Russian-LNG-Ban-Arrives-With-Gas-Storage-at-Five-Year-Low.html) ⭐️ 8.0/10

The European Union&\#x27;s ban on Russian LNG purchases takes effect January 1, 2027, and the final two cargoes from Novatek&\#x27;s Yamal LNG facility are currently en route: the tanker Georgiy Ushakov is expected to arrive Sunday after passing France, and the Georgiy Brusilov is expected at its undisclosed destination on December 31, per Bloomberg ship-tracking data. Pipeline gas deliveries from Russia are to be fully phased out by the end of 2027 as part of Brussels&\#x27; sanctions push. The ban lands amid a strained supply picture: EU gas storage stood at 54.84% as of December 27, with Germany at 45.41% according to Gas Infrastructure Europe—the lowest end-of-December level since 2021, following colder weather and faster-than-normal inventory draws. Russia was the EU&\#x27;s second-largest LNG supplier last year, behind the United States, with EU purchases totaling roughly $11.2 billion.

rss · OilPrice.com · Dec 28, 22:00

**「Policy Context」** The ban, taking effect January 1, 2027 with pipeline gas to follow by year-end, is the latest step in Brussels&\#x27; sanctions push against Moscow that began after 2022, when the EU started substituting Russian pipeline gas with U.S. LNG. Before the restriction, Russia had become the EU&\#x27;s second-largest LNG supplier after the United States, with the bloc spending roughly $11.2 billion on Russian LNG last year. The entry into force comes at a structural disadvantage point: Nord Stream is out of service and the Ukraine transit contract with Gazprom has ended, leaving Norway, near its limits, as the EU&\#x27;s largest pipeline supplier.

**「Bidding LNG Away From Asia」** Replacing Russian volumes will not be a simple rerouting of existing flows, and EU buyers are likely to compete with Asian customers for Atlantic-basin LNG, largely from the United States, at prices well above Russian pipeline or LNG supply. EU benchmark gas prices fell last week on record U.S. LNG imports but remain nearly 130% higher than a year earlier, and elevated LNG costs feed directly into European electricity prices—already cited by businesses closing or relocating from the bloc, whose GDP growth slowed from 0.7% in Q2 to 0.4% in Q3.

**Tags**: `#Russian LNG`, `#EU sanctions`, `#Yamal LNG`, `#Novatek`, `#gas storage`, `#energy policy`

---

<a id="item-oil-gas-news-3"></a>
### [Nigeria and Algeria Push $13 Billion Trans-Saharan Gas Pipeline Toward 2027 FID](https://oilprice.com/Latest-Energy-News/World-News/Nigeria-and-Algeria-Advance-13-Billion-Trans-Saharan-Gas-Pipeline.html) ⭐️ 7.0/10

Nigeria&\#x27;s NNPC and Algeria&\#x27;s Sonatrach are working toward a final investment decision in 2027 on the proposed $13 billion Trans-Saharan Gas Pipeline. The 4,128-kilometer line is designed to carry up to 30 billion cubic meters of natural gas per year from Nigeria through Niger to Algeria&\#x27;s export infrastructure. The three countries aligned on the project at ADIPEC in Abu Dhabi and have agreed on a financing structure in which Sonatrach and NNPC jointly hold 90% of the equity, with Niger&\#x27;s Sonidep holding the remaining 10%. Early construction work is progressing, with Sonatrach having launched construction on the Algerian section earlier in the year and works in Niger possibly beginning in early 2027; the project follows years of delays in inter-governmental talks and remains pre-FID.

rss · OilPrice.com · Dec 28, 16:30

**「Background」** The Trans-Saharan Gas Pipeline has been under discussion for years, with the project delayed by protracted inter-governmental talks among Nigeria, Niger, and Algeria before the three countries aligned on its development at the ADIPEC conference in Abu Dhabi last month. Momentum has built in 2026: Sonatrach launched construction on the Algerian section earlier this year, and the parties have now agreed on a financing structure under which NNPC and Sonatrach jointly hold 90% of the equity and Niger&\#x27;s Sonidep the remaining 10%. The pipeline is positioned as an additional African supply route into Europe as the continent seeks to replace Russian pipeline and LNG deliveries, with the full EU ban on Russian LNG imports taking effect on January 1.

**「Impact」** If built, the pipeline would give Nigeria&\#x27;s gas a second export outlet via Algeria and add an African import route for Europe as the full EU ban on Russian-origin LNG takes effect on January 1, supporting European supply diversification away from Russian deliveries. The 2027 FID target remains an intention rather than a committed decision, so timelines carry uncertainty.

**Tags**: `#pipeline`, `#Nigeria`, `#Algeria`, `#Niger`, `#NNPC`, `#Sonatrach`, `#natural gas`, `#FID`, `#export infrastructure`

---

<a id="item-oil-gas-news-4"></a>
### [US Strategic Petroleum Reserve Falls to 255.7 Million Barrels, Lowest Since 1982](https://oilprice.com/Latest-Energy-News/World-News/US-Oil-Reserve-Sinks-to-2557-Million-Barrels-Lowest-Since-1982.html) ⭐️ 7.0/10

The U.S. Strategic Petroleum Reserve held 255.7 million barrels as of December 25, according to the Department of Energy, the lowest level in weekly records dating back to 1982, after losing 38% of its crude since the end of February when the Iran war began. The reserve is being drained largely by Washington&\#x27;s 172-million-barrel share of the 400-million-barrel release coordinated by the International Energy Agency in March, with about 13 million barrels of that still to leave; one more weekly draw the size of last week&\#x27;s roughly 3.7 million barrels would put the reserve below 252.4 million barrels, the threshold beneath which federal law prohibits limited presidential drawdowns for shortages short of a severe interruption, though full emergency releases and loans would remain legal. The Department of Energy says it is owed more than 216 million barrels including premiums, with returns starting early next year and the final round not due back until October 2028 at the earliest; the EIA expects the reserve to bottom out around 241 million barrels in the first half of 2027.

rss · OilPrice.com · Dec 28, 15:30

**「Context on the SPR drawdown」** The Strategic Petroleum Reserve is the U.S. emergency crude stockpile stored in salt caverns along the Gulf Coast, and its current depletion stems from Washington&\#x27;s participation in the International Energy Agency&\#x27;s 400-million-barrel coordinated release launched in March during the Iran war, of which the U.S. share is 172 million barrels. Under federal law, a president may approve limited drawdowns only above the 252.4-million-barrel threshold for supply shortages short of a severe interruption, while full emergency releases and loans remain legal below it, which is why another weekly draw of about 3.7 million barrels would constrain the administration&\#x27;s options. The Energy Department, which says it is owed more than 216 million barrels including premiums and that only about 70 million barrels must remain in the caverns, expects returns to begin early next year, with the final round due back no earlier than October 2028.

**「Impact」** The approaching 252.4-million-barrel legal threshold leaves the U.S. government with little room for limited drawdowns in response to ordinary supply shortages ahead of the 2027 trough and the multi-year return of borrowed crude, limiting Washington&\#x27;s flexibility to respond to further disruptions while oil trades near $91 for Brent and $81.29 for WTI.

**Tags**: `#SPR`, `#United States`, `#oil reserves`, `#IEA`, `#supply disruption`, `#market data`

---

<a id="item-oil-gas-news-5"></a>
### [New Mexico Federal Oil and Gas Lease Auction Draws Record $4 Billion in Bids](https://news.google.com/rss/articles/CBMiqgFBVV95cUxQVnhGakZiM2FxS3dkRVVJMlpuT0FzNHBCX3BaQ2RlS3pMeU5lbEdCcVNXeHZqYnpyeE92NDFJMDdMY2xxVVR0X2FINEF5bW9KRU9id3p5NXFHZVcyS1lZMk5uOE4ySlV4eENoZ0V6eWFTTDh6TFBpNFB4WGVfSVg3b2FGd3VlZFZTNGJIQnQ0b2VONU5GUnBid2pMdTZqT0RtSk5mb3dDRkpnZw?oc=5) ⭐️ 7.0/10

A US federal oil and gas lease auction covering New Mexico acreage drew a record $4 billion in bids, according to EnergyNow.com. The result reflects strong industry demand for leases in the Permian Basin region, where New Mexico parcels are among the most competitive federal offerings. The item does not specify the number of tracts offered, acreage, winning bidders, or how the bids break down by bonus payments versus other terms, so the per-acre intensity of the bidding cannot be assessed from the source.

rss · Google News Oil &amp; Gas \(EN\) · Dec 28, 22:42

**「Context」** Federal oil and gas lease sales in New Mexico cover acreage in and around the Permian Basin, one of the most productive US shale regions, which has made the state&\#x27;s federal parcels consistently attractive to operators despite the additional review requirements that come with federal leases. The reported $4 billion in bids, a record for such an auction, indicates that demand for federal Permian-adjacent acreage remains strong; the source item did not provide tract-level detail, the identities of bidders, or the acreage offered, so those specifics remain unconfirmed.

**「Why It Matters」** The record bid level signals that operators remain willing to commit substantial capital to secure Permian-adjacent federal acreage, and the winning bidders will carry that bonus expense into their New Mexico development economics. The source does not disclose tract-level outcomes, so specific competitive effects among operators in the Delaware Basin cannot be determined.

**Tags**: `#US leasing`, `#New Mexico`, `#federal auction`, `#Permian Basin`, `#policy`

---

<a id="item-oil-gas-news-6"></a>
### [CNR completes Phase Five P26 Bailly well at Baobab field offshore Côte d&\#x27;Ivoire](https://www.ogj.com/drilling-production/news/55427231/cnr-completes-drilling-program-offshore-cote-divoire) ⭐️ 6.0/10

Canadian Natural Resources Ltd. \(CNR\), operator of the Baobab field in Block CI-40 offshore Côte d&\#x27;Ivoire with a 57.6% interest, completed the Phase Five drilling program by drilling, completing, and placing the P26 \(Bailly\) lateral development well on production, partner VAALCO Energy Inc. \(27.4%, with Petroci Holding at 15%\) said in a Dec. 28 release. The well encountered the full reservoir section in an attic position in the north of the field, with over 600 m of net pay of high-quality reservoir sands and no signs of sweep. Production ramp-up and stabilization continues, with an initial flow rate of about 6,000 bo/d, above predrill expectations. Phase Five drilling continues with the P25 \(Bakayoko\) well underway, targeting the lower half of the Baobab reservoir section in the central portion of the field, and VAALCO expects additional producer, injector, and workover wells to be completed and online in 2027.

rss · Oil &amp; Gas Journal · Dec 28, 18:25

**「Background」** Baobab is the main producing field in Block CI-40 offshore Côte d&\#x27;Ivoire, operated by Canadian Natural Resources Ltd. \(CNR\) with a 57.6% working interest alongside VAALCO Energy \(27.4%\) and national company Petroci Holding \(15%\). The Phase Five program is the latest stage of an infill development drilling campaign at the field, with VAALCO indicating that additional producer, injector, and workover wells are expected to be completed and online in 2027.

**「Modest addition to Baobab output」** The P26 well adds roughly 6,000 bo/d to Baobab production, a modest volume that will not materially move regional supply but confirms the reservoir continues to deliver undrained attic targets exceeding predrill forecasts. The ongoing P25 Bakayoko well and the additional producer, injector, and workover wells planned for 2027 indicate further incremental production and pressure support at Baobab through that year.

**Tags**: `#Côte d&\#x27;Ivoire`, `#Baobab field`, `#CNR`, `#VAALCO`, `#drilling`, `#offshore West Africa`

---

<a id="item-oil-gas-news-7"></a>
### [Iraq&\#x27;s OPEC Exit Threat: Analysis Says It&\#x27;s a Bluff](https://oilprice.com/Energy/Crude-Oil/Why-Iraq-Wont-Leave-OPEC-in-2027.html) ⭐️ 6.0/10

An oilprice.com analysis argues that Iraq&\#x27;s reported consideration of leaving or suspending its OPEC membership is a bluff, after Saudi Arabia rejected Baghdad&\#x27;s request to raise its quota from 4.431 million to 5.9 million barrels per day and OPEC+ consultants assessed Iraq&\#x27;s sustainable capacity at 4.9 million bpd. Iraq pumped 280,000 bpd over its limit in November, and the International Energy Agency estimates its maximum sustainable output at 4.87 million bpd. The fiscal case against leaving is stark: oil provides 93% of state revenue, the draft 2027 budget assumes $58 a barrel and 4 million bpd of exports \(a level never reached\), and the shortfall has grown to roughly $30 billion. OPEC+ has endorsed the consultants&\#x27; review, held first-quarter targets steady, and deferred the decision on 2027 targets to June 6, giving Iraq until end-March to argue its case.

rss · OilPrice.com · Dec 28, 23:00

**「Context」** Iraq is a founding OPEC producer whose state finances depend overwhelmingly on oil, which the oil minister says supplies 93% of government revenue, making its quota and the price support that membership provides central to budget policy. The current dispute began after OPEC+ hired independent consultants to audit members&\#x27; production capacity, a review that put Iraq at 4.9 million bpd against its own claim of about 6 million; at the November 29 meeting the group endorsed that finding, held first-quarter targets steady, gave disputing members until the end of March to argue their case, and deferred the 2027 quota decision to June 6. The exit talk echoes the UAE&\#x27;s departure from OPEC on May 1 of this year, but Iraq lacks the conditions that made that split viable: the UAE had a pipeline bypassing the Strait of Hormuz to Fujairah and pushed output to a record 4.1 million bpd by June, while most of Iraq&\#x27;s exports still transit Hormuz and its northern pipelines to Turkey carried only 300,000 bpd in mid-November.

**「Impact」** The most likely outcome, per the analysis, is that Baghdad keeps rejecting its assigned number and pumping over it while staying in the group, since exiting would expose a budget already near its price floor \(Basra Heavy at $53.34 is below the $58 assumption\) to a Saudi price response it cannot absorb. For ExxonMobil and Chevron, which signed preliminary terms on December 16 for two fields targeting a combined 1.77 million bpd, the resolution may come as assurances that quota cuts fall on existing fields rather than their new output. The June 6 OPEC+ meeting, and Prince Abdulaziz bin Salman&\#x27;s stated condition that quotas wait until export security problems are resolved, will determine whether the bluff is tested.

**Tags**: `#OPEC+`, `#Iraq`, `#quotas`, `#market analysis`, `#oil prices`

---

<a id="item-oil-gas-news-8"></a>
### [US Loans 8.5 Million Barrels of SPR Crude in Second Release Since Iran War](https://news.google.com/rss/articles/CBMiowFBVV95cUxNX3BNZktJMXBqOEdWZnNwTVd0T3owc2Q1TGZ5YUN6bDh0NFVXWDJDRXpYekRvTHZueldCaDFvaXFVOFh5OHJoTDJib210ZU9JRjlxeW5pS1ZaZDJZbHN0Z1dvNWZsZEZyeUtNODV0NnR6TVlTR0lwVThEM19LYzl0RkF4MnowOHpjNzdEQ3E0UEl4Tl9jTVptbld1NWlQc2x2RHFN?oc=5) ⭐️ 6.0/10

The United States has loaned 8.5 million barrels of crude oil from the Strategic Petroleum Reserve, marking the second such loan batch since the Iran war began. The release comes via the SPR&\#x27;s loan mechanism, under which crude is lent to borrowers and typically returned with additional barrels. The source item is brief, and details such as the counterparties, exchange terms, delivery timing, and the stated justification for the loan were not provided, so those specifics remain unconfirmed.

rss · Google News Oil &amp; Gas \(EN\) · Dec 28, 22:19

**「Context」** The Strategic Petroleum Reserve is the US emergency crude oil stockpile, and crude can be loaned from it to refiners or exchanges to help meet supply needs; the EnergyNow.com report describes an 8.5 million barrel loan as the second such batch since the Iran war. The available source material does not specify the loan&\#x27;s counterparties, terms, or repayment schedule, so the circumstances that prompted this release remain unclear.

**「Impact」** The loan adds a modest 8.5 million barrels to near-term crude availability—small relative to daily global consumption—so its main effect is at the margin on US Gulf Coast supply and refinery logistics rather than on global prices. Repeated SPR loans also draw down the reserve, implying future repurchase obligations for the US government, though the pace and total volume of the borrowing program cannot be assessed from this item alone.

**Tags**: `#SPR`, `#United States`, `#oil policy`, `#Iran`, `#crude release`

---

<a id="item-oil-gas-news-9"></a>
### [Saudi April Crude Exports Fall to Record Low, JODI Data Shows](https://news.google.com/rss/articles/CBMisgFBVV95cUxOd2lsRXJYekZ6YU43dEpKQUlKWnJmOXh5SXEtM2gza0VBVktrdFp0Z0NXdFdnNVlvaUMwN1NOQ2tEd2x1Qlc4YUJta3hoS0lBQ3VxclJTdXpWcUgwb0NIOXZCY2FTUWUyZjZuS18yYnVocy1Hb0FpSHEwWE53MDl2dDZSNlVmOE9oZVVLcUpkSEV4WmZka3JJYkRxcTlmdWdYcDFMc05iYW9Tc3lvLW5uX1ln?oc=5) ⭐️ 6.0/10

JODI data reportedly shows Saudi Arabia&\#x27;s April crude exports fell to their lowest level on record, extending a previous decline. The headline does not specify the export volumes, the year of the April reference period, or the underlying figures. As reported by EnergyNow.com, the source item contains no analysis beyond the record-low characterization.

rss · Google News Oil &amp; Gas \(EN\) · Dec 28, 15:09

**「Context」** The figures come from JODI, the Joint Organisations Data Exchange, which publishes self-reported monthly oil production, export, and inventory data from participating countries, making it a commonly cited reference for tracking Saudi Arabian supply trends. The reported decline extends an existing downward trend in the kingdom&\#x27;s crude exports, though the source item does not provide the underlying volumes, the comparison baseline, or the specific April being referenced, so the scale and timing of the drop remain uncertain.

**Tags**: `#Saudi Arabia`, `#crude exports`, `#JODI`, `#market data`, `#supply`

---

## Literature News

<a id="item-literature-news-1"></a>
### [Parul Sehgal Takes On the &\#x27;Diaspora Slop&\#x27; Debate in Asian American Fiction](https://www.nytimes.com/2026/12/28/magazine/asian-american-immigrant-fiction-novels.html) ⭐️ 7.0/10

In a New York Times Magazine essay published December 28, 2026, critic Parul Sehgal examines why Asian American immigrant novels have drawn backlash as formulaic works derided as &quot;diaspora slop.&quot; Her thesis is that the genre&\#x27;s clichés are not empty repetitions but carry their own telling history, and that understanding how those conventions arose illuminates both the fiction and the fury directed at it. The piece situates itself within an ongoing debate about how immigrant narratives are written, marketed, and valued.

rss · New York Times Books · Dec 28, 09:35

**「Background」** Parul Sehgal is a prominent literary critic known for essays in The New York Times Magazine and, previously, The New Yorker, whose criticism frequently examines how literary reputations and genres are formed. Asian American immigrant fiction has, over recent decades, become one of the most commercially and critically visible categories in American publishing, a prominence that has also made it a recurring target of debates about formula, marketability, and representation. The essay&\#x27;s framing of &\#x27;diaspora slop&\#x27; reflects a broader critical conversation in which the genre&\#x27;s familiar conventions — family secrets, generational conflict, and food or memory imagery — are debated as either artistic shortcuts or as tropes with their own historical origins.

**Tags**: `#literary criticism`, `#Asian American fiction`, `#literary debate`, `#Parul Sehgal`, `#immigrant narratives`, `#NYT Magazine`

---

<a id="item-literature-news-2"></a>
### [Céline&\#x27;s &\#x27;London&\#x27; Arrives in English as Trilogy&\#x27;s Final Volume](https://www.nytimes.com/2026/12/28/books/review/louis-ferdinand-celine-london.html) ⭐️ 6.0/10

The New York Times has published Dwight Garner&\#x27;s review of &\#x27;London,&\#x27; the newly released English translation of Louis-Ferdinand Céline&\#x27;s novel. The book is the final volume of a trilogy that began with &\#x27;Death on the Installment Plan&\#x27; \(1932\). The review assesses this posthumous translation of a work by one of the major French novelists of the twentieth century.

rss · New York Times Books · Dec 28, 10:03

**「Context」** Céline, known for his influential prose style and his trilogy beginning with &\#x27;Death on the Installment Plan,&\#x27; remains a contested figure whose fiction continues to reach English-language readers through new translations. Garner is a longtime literary critic for the New York Times Book Review, and reviews of newly translated foreign classics by prominent critics play a significant role in how such works are received in English.

**「Availability」** With its English publication, &\#x27;London&\#x27; becomes newly accessible to English-language readers, completing the trilogy&\#x27;s appearance in translation.

**Tags**: `#book review`, `#translation`, `#Céline`, `#literary fiction`

---

<a id="item-literature-news-3"></a>
### [Lee Stringer, Memoirist Who Wrote About Homelessness, Dies](https://www.nytimes.com/2026/12/24/nyregion/caverly-lee-stringer-dead.html) ⭐️ 5.0/10

Lee Stringer, the writer whose celebrated memoir chronicled his years of homelessness in New York City, has died, according to a New York Times obituary by Sam Roberts published December 24, 2026. Stringer&\#x27;s rise to literary acclaim began, as the obituary recounts, when he found a pencil while searching for a tool to clean his crack pipe and felt an impulse to write — an impulse that changed the course of his life. The Times piece frames his story as one of transformation from life on the streets to recognized author.

rss · New York Times Books · Dec 28, 19:46

**「Background」** Lee Stringer was a memoirist whose celebrated account of homelessness, written after he found a pencil while searching for a tool to clean his crack pipe, traced his rise from life on the streets to literary recognition. His story became part of a body of American writing that brought firsthand experience of homelessness and addiction into mainstream literature. The New York Times obituary by Sam Roberts, published in December 2026, marks his death.

**「A Voice in Homelessness Literature」** Stringer&\#x27;s death removes a prominent firsthand voice from the literature of homelessness and addiction, a body of work his memoir is often cited within; readers may see renewed attention to his books in the wake of the obituary.

**Tags**: `#obituary`, `#memoir`, `#Lee Stringer`, `#literary deaths`, `#homelessness literature`

---