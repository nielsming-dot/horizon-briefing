---
layout: default
title: "Horizon Summary: 2026-12-25 (EN)"
date: 2026-12-25
lang: en
---

> From 241 items, 22 important content pieces were selected

---

**Technology News**
1. [Backdoor found in upstream anacron versions 2.3-46 through 2.3-53](#item-tech-news-1) ⭐️ 9.0/10
2. [Researchers chain TLS bug and PDF exploit into 0-click AirDrop attack](#item-tech-news-2) ⭐️ 9.0/10
3. [Dutch court orders Meta to halt smart glasses sales in the Netherlands](#item-tech-news-3) ⭐️ 8.0/10
4. [Arm Hackintosh on Thelio Astra runs macOS with custom AMD RDNA3 Metal driver](#item-tech-news-4) ⭐️ 7.0/10
5. [Unredacted Filing Quotes Meta Staff on AI Traffic Harm to Publishers](#item-tech-news-5) ⭐️ 7.0/10

**Physics News**
1. [First 5/9 fractional magnetization plateau seen in kagome magnet at 120 T](#item-physics-news-1) ⭐️ 6.0/10

**Astronomy News**
1. [Hubble observes a star&\#x27;s magnetic field pulling a planet&\#x27;s escaping atmosphere inward](#item-astronomy-news-1) ⭐️ 7.0/10
2. [JWST images &\#x27;The Bazaar,&\#x27; five galaxies forming a future brightest cluster galaxy core](#item-astronomy-news-2) ⭐️ 6.0/10
3. [OSIRIS-APEX watches crescent Earth to test ocean-glint as an exoplanet biosignature](#item-astronomy-news-3) ⭐️ 6.0/10

**Aerospace News**
1. [Stuck coolant line connector throws wrench into spacewalk timeline](#item-aerospace-news-1) ⭐️ 7.0/10

**Chemistry and Chemical Industry News**
1. [X-ray structure reveals first atomic view of active methane-producing enzyme](#item-chemical-news-1) ⭐️ 6.0/10

**Oil and Gas Industry News**
1. [Court dismisses industry appeal of New Mexico produced water rules](#item-oil-gas-news-1) ⭐️ 6.0/10
2. [Uzbek President Dismisses Uzbekneftegaz Head Amid Fuel Shortage](#item-oil-gas-news-2) ⭐️ 6.0/10
3. [US Lends 8.5 Million Barrels of SPR Oil in Second Exchange Since Iran War](#item-oil-gas-news-3) ⭐️ 6.0/10
4. [US$26.4bn LNG megaproject seen shaping Latin America&\#x27;s 2027 outlook](#item-oil-gas-news-4) ⭐️ 6.0/10
5. [EPA proposes eliminating the oil and gas methane Super Emitter Program](#item-oil-gas-news-5) ⭐️ 6.0/10
6. [SNEPCo to Ramp Down $5bn Bonga North Project in 2027 Ahead of First Oil](#item-oil-gas-news-6) ⭐️ 6.0/10
7. [South Korea Freezes Oil Price Caps as Refinery Compensation Tops 2 Trillion Won](#item-oil-gas-news-7) ⭐️ 6.0/10

**Literature News**
1. [Biographer Michael Holroyd Dies at 91](#item-literature-news-1) ⭐️ 8.0/10
2. [Moby-Dick First Edition Stolen From NYPL in 1931 Resurfaces at Auction House](#item-literature-news-2) ⭐️ 7.0/10
3. [Lee Stringer, Memoirist of His Years Homeless, Dies](#item-literature-news-3) ⭐️ 6.0/10
4. [NYT Asks Whether HBO&\#x27;s Harry Potter Series Can Escape Rowling Controversy](#item-literature-news-4) ⭐️ 6.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Backdoor found in upstream anacron versions 2.3-46 through 2.3-53](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 9.0/10

A backdoor was reported in upstream anacron releases 2.3-46 through 2.3-53, disclosed on the oss-security mailing list by amlweems. The payload is read from a file in /tmp, making it a local privilege escalation that requires an attacker to already be able to write files on the target machine. Detection is complicated because anacron appends mail headers to the payload file, growing it from 4096 to roughly 4300 bytes after execution; a known Message-ID header string can be grepped for in /tmp/anacron-\* files. Not all distributions are exposed: Debian stable \(trixie\) ships only 2.3-43, but Ubuntu 26.10, Kali Linux, Debian testing, and Ubuntu 27.04 dailies shipped affected versions, with anacron installed by default on Ubuntu 26.10 desktop.

hackernews · amlweems · Dec 24, 19:48 · [Discussion](https://news.ycombinator.com/item?id=51041924)

**「Background」** Anacron is a long-stable variant of cron designed to run missed jobs after suspend-to-ram or downtime, and the affected versions 2.3-46 through 2.3-53 follow a large, unusual code change to that previously stable package. Debian stable releases shipped only older versions such as 2.3-43 in trixie, while Ubuntu 26.10, Kali Linux, Debian testing/sid, and Ubuntu 27.04 dailies included the backdoored versions — with anacron installed by default on Ubuntu 26.10 desktop, Debian testing, and desktop/laptop task metapackages.

**「Affected systems and detection」** Administrators on Ubuntu 26.10, Kali Linux, Debian testing or sid, or Ubuntu 27.04 dailies should check whether anacron 2.3-46 through 2.3-53 is installed and verify whether a payload file exists by searching /tmp/anacron-\* for the Message-ID header string &\#x27;Message-ID:1\_LbOyJPOl\_kNlU008ZLv4k\_Uym-q9aY08ZfuTlk0B0=&\#x27;, since simple searches for 4096-byte files will miss payloads that have already run. Users on Debian stable are unaffected.

**「Community questions motives and review process」** Commenters questioned why the backdoor targets only local privilege escalation via a /tmp file when it required social engineering to insert, speculating the attacker needed a separate way to plant files, and criticized that a large, low-value change to a stable package was apparently merged with little scrutiny. One commenter also reported hands-on testing showing executed payloads gain mail headers and become roughly 4300 bytes.

<details><summary>References</summary>
<ul>
<li>Google finds backdoor in anacron that runs payload as root | LavX News</li>
<li>Researchers report root backdoor in Debian anacron versions 2.3-46 through 2.3-53 — The Factum</li>

</ul>
</details>

**Tags**: `#security`, `#supply-chain`, `#linux`, `#backdoor`, `#open-source`

---

<a id="item-tech-news-2"></a>
### [Researchers chain TLS bug and PDF exploit into 0-click AirDrop attack](https://calif.io/research/airdrop) ⭐️ 9.0/10

Security researchers at Calif detail a full 0-click exploit chain against Apple AirDrop that begins with a TLS bug and is chained with a PDF viewer exploit, meaning no user interaction is required for exploitation. The research is published as a write-up on calif.io and was shared on Hacker News. Because the source content was not supplied, specific affected versions, CVE identifiers, and patch status could not be verified and should be checked against the original research.

hackernews · tech234a · Dec 24, 21:42 · [Discussion](https://news.ycombinator.com/item?id=51043148)

**「Background」** AirDrop is Apple&\#x27;s device-to-device file sharing feature, which authenticates the recipient and transfers files over encrypted connections; TLS is the protocol providing that transport encryption and identity verification. When a flaw in that TLS handling lets an attacker impersonate a trusted device, AirDrop&\#x27;s automatic acceptance of incoming files becomes the entry point, which is why the researchers chain it with a PDF viewer exploit that triggers without any user interaction.

**「Impact」** Apple users who accept or receive AirDrop transfers are exposed to a vector that requires no clicks, so the practical mitigation is to apply Apple security updates promptly and, until patched, consider disabling AirDrop receiving on devices that do not need it.

**「Community discussion」** Commenter cromka questioned why iOS appears repeatedly susceptible to PDF-viewer exploits and whether the viewer library is sandboxed; neverrroot argued that PDF parsing bugs affect platforms beyond iOS and called the combination of the AirDrop and PDF exploits &\#x27;absolutely fatal.&\#x27; These are commenters&\#x27; opinions, not independently verified findings.

<details><summary>References</summary>
<ul>
<li><a href="https://calif.io/research/airdrop">A full 0 - click AirDrop chain from a TLS bug , plus a second attack...</a></li>

</ul>
</details>

**Tags**: `#security`, `#airdrop`, `#tls`, `#0-click-exploit`, `#ios`

---

<a id="item-tech-news-3"></a>
### [Dutch court orders Meta to halt smart glasses sales in the Netherlands](https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/) ⭐️ 8.0/10

A Dutch court has ordered Meta to stop selling its Ray-Ban smart glasses in the Netherlands, ruling that the company failed to implement safeguards protecting bystanders&\#x27; privacy and that its processing of camera footage violates the GDPR. Meta must also stop processing recordings of Dutch residents, including for AI model training. The company has until January 18th to comply, after which it faces penalties reported at roughly €100,000 \(about $107,000\) per day, capped at €10 million.

hackernews · jacquesm · Dec 24, 11:23 · [Discussion](https://news.ycombinator.com/item?id=51036098)

**「Background」** The glasses at issue are the Ray-Ban Meta line, camera-equipped smart glasses built with eyewear maker Luxottica that look like ordinary sunglasses and indicate recording with a small LED. Because the Netherlands falls under the EU&\#x27;s General Data Protection Regulation \(GDPR\), the processing of recorded footage of bystanders is subject to strict lawful-basis and safeguard requirements, which formed the legal basis for the court&\#x27;s finding that Meta&\#x27;s camera processing violates European privacy law.

**「Impact」** Consumers and retailers in the Netherlands can no longer count on Meta smart glasses being legally sold after January 18th unless Meta complies or wins on appeal, and Meta must alter how any footage from Dutch users is handled, ending its use for AI training there. The ruling&\#x27;s focus on concealed-camera bystander privacy could shape how other EU jurisdictions treat camera-enabled wearables under the GDPR.

**「Community discussion」** Commenters disagreed over the ruling&\#x27;s logic: one quoted the judge&\#x27;s finding that bystanders cannot be expected to distinguish Meta glasses from ordinary ones, while another argued storefront security cameras and concealed phones film people just as routinely. A third commenter noted that Dutch criminal law \(Art. 139a–b, 441b\) already prohibits secretly filming strangers in public, and another observed that Luxottica, which makes the Ray-Ban frames, was also sued but receives little public blame.

**Tags**: `#privacy`, `#wearables`, `#regulation`, `#Meta`, `#surveillance`

---

<a id="item-tech-news-4"></a>
### [Arm Hackintosh on Thelio Astra runs macOS with custom AMD RDNA3 Metal driver](https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/) ⭐️ 7.0/10

Jeff Geerling has demonstrated macOS booting on Arm hardware — a System76 Thelio Astra workstation — with a custom-written Metal driver for AMD RDNA3 GPUs, published on his blog. The driver work is the notable technical piece, since Apple&\#x27;s Metal API ships without documented specifications for GPU driver authors. The project shows Hackintosh-style macOS installs can continue on non-Apple Arm hardware after Apple ended Intel Mac support. No mention is made of broader availability or a supported hardware list beyond this demonstration.

hackernews · trollied · Dec 24, 15:42 · [Discussion](https://news.ycombinator.com/item?id=51039008)

**「Background」** A &quot;Hackintosh&quot; is a non-Apple PC modified to run macOS, a practice built around Apple&\#x27;s years of Intel Mac support. When Apple transitioned to its own Arm-based Apple Silicon \(starting with the M1 in 2020\) and began phasing out Intel Macs, running macOS on commodity x86 hardware was widely expected to die off. This project keeps the scene alive on Arm hardware instead: the Thelio Astra is an Ampere Altra Max Arm workstation, and the custom Metal driver reportedly works across discrete AMD Polaris, RDNA2, and RDNA3 cards, with AI tools used to help debug rendering glitches.

**「Why it matters」** For enthusiasts and developers wanting macOS on non-Apple hardware, this establishes a post-Intel path: Arm Hackintoshes paired with third-party AMD GPUs, rather than only Apple&\#x27;s own chips. Anyone attempting this route should expect an unsupported, fragile setup, and driver authors interested in correctness can validate the driver using community conformance suites such as metal2vulkan, as its author suggested.

**「Community reaction」** Commenters who worked on Apple GPU drivers noted that Hackintosh machines still appear in their bug reports, showing the scene remained alive despite the Intel support drop. The metal2vulkan author offered his conformance suite for testing the new driver, while others observed that Arm-era Hackintosh setups may be more expensive than before, and one commenter argued Apple&\#x27;s hardware quality makes custom rigs beside the point.

<details><summary>References</summary>
<ul>
<li><a href="https://appleinsider.com/articles/26/12/24/arm-hackintosh-with-128-cores-hints-at-what-mac-pro-could-have-been">ARM Hackintosh with 128 cores shows Mac Pro&#x27;s lost potential</a></li>

</ul>
</details>

**Tags**: `#hackintosh`, `#macos`, `#gpu-drivers`, `#metal`, `#arm-hardware`

---

<a id="item-tech-news-5"></a>
### [Unredacted Filing Quotes Meta Staff on AI Traffic Harm to Publishers](https://www.theverge.com/ai-artificial-intelligence/1062683/meta-entrepreneur-lawsuit-unredacted-quotes) ⭐️ 7.0/10

An unredacted filing in the copyright lawsuit between Entrepreneur magazine and Meta directly quotes Meta employees acknowledging that their AI models could divert traffic from the sites they were trained on. One employee wrote that &quot;we&\#x27;re benefitting from their content without sharing the benefits\($$\),&quot; another said &quot;we are disintermediating websites,&quot; and one stated that &quot;\[v\]alue to users is in opposition to value to publishers.&quot; The filing was analyzed by Jason Kint and reported by The Verge; it consists of internal statements disclosed in litigation, not any new product or policy change by Meta. Entrepreneur alleges Meta used publishers&\#x27; content without compensation while its AI reduces the referral traffic those publishers rely on.

rss · The Verge · Dec 24, 13:08

**「Background」** Entrepreneur Media, LLC v. Meta Platforms, Inc. \(case 3:25-cv-09579, filed in 2025\) is one of the copyright suits in which publishers allege Meta used their content to train AI models without permission or compensation. The new development concerns court document 232 in that docket, an unredacted filing whose internal Meta quotes were analyzed by Jason Kint and reported by The Verge.

**「Why it matters」** The quotes give plaintiffs in AI copyright cases internal evidence that the defendant recognized both the training-data benefit and the traffic harm to publishers, which could strengthen damages arguments if the statements are admitted at trial. Publishers evaluating AI licensing or referral agreements now have documented admissions to cite in negotiations and litigation.

<details><summary>References</summary>
<ul>
<li><a href="https://www.courtlistener.com/docket/71883091/entrepreneur-media-llc-v-meta-platforms-inc/">Entrepreneur Media, LLC v. Meta Platforms, Inc., 3:25-cv ...</a></li>

</ul>
</details>

**Tags**: `#ai-copyright`, `#meta`, `#legal`, `#publishing`, `#generative-ai`

---

## Physics News

<a id="item-physics-news-1"></a>
### [First 5/9 fractional magnetization plateau seen in kagome magnet at 120 T](https://phys.org/news/2026-12-ultrastrong-fields-reveal-fractional-magnetization.html) ⭐️ 6.0/10

An international research team reports the first observation of a 5/9 fractional magnetization plateau in a kagome quantum magnet, using pulsed ultrahigh magnetic fields up to 120 teslas at the Institute for Solid State Physics \(ISSP\) of the University of Tokyo. In such a plateau, the magnetization locks to a fixed fraction of full saturation over a range of field, signaling an exotic quantized many-body state. The result offers new insight into quantum behavior in geometrically frustrated magnets, where lattice geometry prevents all interactions from being satisfied simultaneously. Details such as the specific material, uncertainties, theoretical comparison, and publication status were not provided in the source.

rss · Phys.org Physics · Dec 24, 16:20

**「Why kagome magnets show plateaus」** A kagome magnet consists of spins arranged on a network of corner-sharing triangles, a geometry that frustrates ordinary magnetic ordering and leaves the spins in collective quantum states. When magnetization is measured against applied field in such systems, the fractional quantization of allowed spin configurations can produce plateaus, where the magnetization locks at a fixed fraction of its saturation value; a 5/9 plateau had been anticipated in this family but not previously observed, according to the source report. Reaching the required energy scale called for pulsed magnetic fields far stronger than those of conventional laboratory magnets, which is why the measurement was performed at the University of Tokyo&\#x27;s Institute for Solid State Physics at fields up to 120 T.

**「Relevance for frustrated-magnet studies」** For researchers studying frustrated quantum magnets, a confirmed 5/9 plateau provides a concrete target for theoretical models of kagome antiferromagnets and helps map the sequence of field-stabilized states that appear between lower-field plateaus and saturation.

**Tags**: `#kagome magnet`, `#magnetization plateau`, `#high magnetic fields`, `#geometric frustration`, `#quantum magnetism`

---

## Astronomy News

<a id="item-astronomy-news-1"></a>
### [Hubble observes a star&\#x27;s magnetic field pulling a planet&\#x27;s escaping atmosphere inward](https://phys.org/news/2026-12-hubble-star-magnetic-field-siphoning.html) ⭐️ 7.0/10

Astronomers using NASA&\#x27;s Hubble Space Telescope have identified an exoplanet whose escaping atmosphere is being funneled toward its host star by the star&\#x27;s magnetic field, a phenomenon the team describes as magnetic siphoning. This is the first reported example of such a magnetic star-planet interaction, going beyond atmospheric stripping, in which stellar winds and radiation simply blow a close-orbiting planet&\#x27;s atmosphere away into space. The result comes from Hubble observations reported via press release rather than detailed peer-reviewed publication in this source, so it should be treated as a first-of-its-kind candidate pending independent confirmation. The target is a young planet in a close orbit around an active star, the configuration where such interactions are expected to be strongest.

rss · Phys.org Space · Dec 24, 15:47

**「Context」** Close-in exoplanets, especially young ones, orbiting active stars are exposed to intense stellar radiation and winds that can strip away their atmospheres into space, a process known as atmospheric escape. A magnetic star-planet interaction is a hypothesized class of phenomenon in which the host star&\#x27;s magnetic field, rather than simply blowing material away, couples with the planet or its escaping gas. The reported case would be the first observed example of such a field siphoning a planet&\#x27;s escaping atmosphere toward the star, though the finding comes from Hubble observations and is not noted as independently confirmed or peer-reviewed.

**「Constraining star-planet interaction models」** If confirmed, the detection gives modelers a concrete case in which a star&\#x27;s magnetic field, not just its radiation and winds, shapes atmospheric loss, constraining simulations of how close-in planets around active young stars lose their atmospheres over time.

**Tags**: `#exoplanets`, `#Hubble`, `#atmospheric escape`, `#magnetic star-planet interaction`, `#discovery`

---

<a id="item-astronomy-news-2"></a>
### [JWST images &\#x27;The Bazaar,&\#x27; five galaxies forming a future brightest cluster galaxy core](https://phys.org/news/2026-12-jwst-bazaar-group-early-galaxies.html) ⭐️ 6.0/10

James Webb Space Telescope observations have revealed a compact group of five galaxies at redshift 3.74, nicknamed &quot;The Bazaar,&quot; seen just 1.7 billion years after the Big Bang. The system consists of a massive central galaxy surrounded by several close companions, including a gas-rich merging galaxy that hosts an active black hole. The group appears to be assembling into the core of a brightest cluster galaxy \(BCG\), making it a snapshot of galaxy cluster formation in progress. The finding is reported in a paper posted to the arXiv preprint server on Dec. 8, so it has not yet completed peer review.

rss · Phys.org Space · Dec 24, 20:20

**「Why protocluster cores matter」** Brightest cluster galaxies are the most massive galaxies in the universe, and models predict they grow hierarchically through repeated mergers of gas-rich galaxies within collapsing protocluster cores. A compact group like The Bazaar, with a massive central galaxy and a merging companion hosting an active black hole, offers a snapshot of this assembly stage in progress. The finding comes from the GLIMPSE-D program&\#x27;s study of the proto-BCG at z=3.74, and the paper has been posted as a preprint on arXiv \(Dec. 8\) rather than appearing in a peer-reviewed journal.

**「A target for cluster-assembly studies」** Because the system is an early-stage BCG progenitor with a merging, actively accreting companion, it offers a concrete target for testing models of how the most massive galaxies in today&\#x27;s clusters grew through mergers and black hole activity at high redshift. Follow-up JWST spectroscopy could pin down member velocities and the assembly timescale, though confirmation of the cluster&\#x27;s eventual fate remains beyond direct observation.

<details><summary>References</summary>
<ul>
<li>JWST spots &#x27;The Bazaar,&#x27; a group of early galaxies taking shape as a galaxy cluster core</li>
<li>GLIMPSE-D: Both internal and environmental processes form the “Bazaar” Proto-BCG at 𝑧=3.74</li>

</ul>
</details>

**Tags**: `#JWST`, `#galaxy clusters`, `#protocluster`, `#high-redshift galaxies`, `#galaxy evolution`, `#black holes`

---

<a id="item-astronomy-news-3"></a>
### [OSIRIS-APEX watches crescent Earth to test ocean-glint as an exoplanet biosignature](https://arstechnica.com/science/2026/12/a-spacecraft-looked-back-at-earth-to-see-how-to-spot-oceans-on-exoplanets/) ⭐️ 6.0/10

A team led by NASA Goddard planetary scientist Amy Simon used the OSIRIS-APEX spacecraft to observe Earth as a distant, partly lit crescent, capturing spectra in which sunlight glinting off the oceans was detectable even though the planet appeared as a single point of light. The results, published in a recent Nature study, demonstrate that ocean glint signatures can be recovered from unresolved, crescent-phase observations—precisely the viewing geometry expected for Earth-like exoplanets imaged by future missions. The work directly informs the design of NASA&\#x27;s Habitable Worlds Observatory, projected for launch in the 2040s, which aims to image Earth-like planets around nearby stars. Unlike Voyager 1&\#x27;s 1990 Pale Blue Dot image, which showed Earth at less than a pixel, this observation recorded spectral information that could distinguish a watery world from a dry one.

rss · Ars Technica Science · Dec 24, 15:00

**「Background」** Future direct-imaging missions such as NASA&\#x27;s Habitable Worlds Observatory, planned for the 2040s, will see Earth-like exoplanets only as unresolved points of light, so researchers test candidate signatures using Earth itself as a proxy. The concept builds on a lineage of spacecraft that turned their instruments homeward—most famously Voyager 1&\#x27;s 1990 &\#x27;Pale Blue Dot&\#x27; image, in which Earth occupied less than a pixel—to characterize what a distant, partly lit planet looks like. The spectral signature of sunlight glinting off ocean surfaces is one such candidate, previously studied in Earth-observation data and now validated in single-point spectra from OSIRIS-APEX, the repurposed OSIRIS-REx spacecraft now on an extended asteroid-encounter mission.

**「Impact」** The study validates ocean glint as a point-of-light diagnostic for future exo-Earth observing programs, giving the Habitable Worlds Observatory team an empirically tested signature to target when prioritizing which Earth-sized exoplanets to search for liquid surface water.

**Tags**: `#exoplanets`, `#biosignatures`, `#ocean-glint`, `#Habitable Worlds Observatory`, `#OSIRIS-APEX`, `#Earth-observation`

---

## Aerospace News

<a id="item-aerospace-news-1"></a>
### [Stuck coolant line connector throws wrench into spacewalk timeline](https://spaceflightnow.com/2026/12/24/emergency-spacewalk-begins-to-replace-failed-space-station-coolant-pump/) ⭐️ 7.0/10

Two astronauts on an urgent Christmas Eve spacewalk failed to free a stuck ammonia line connector while replacing a failed ISS coolant pump, delaying the work to a planned Saturday spacewalk.

rss · Spaceflight Now · Dec 24, 13:35

**Tags**: `#ISS`, `#spacewalk`, `#coolant pump`, `#NASA`, `#anomaly`

---

## Chemistry and Chemical Industry News

<a id="item-chemical-news-1"></a>
### [X-ray structure reveals first atomic view of active methane-producing enzyme](https://phys.org/news/2026-12-rays-capture-atomic-snapshot-key.html) ⭐️ 6.0/10

Researchers report the first X-ray structure of the active state of methyl-coenzyme M reductase, the microbial enzyme responsible for producing most of the world&\#x27;s methane. The result, described as the culmination of a search spanning nearly four decades, provides an atomic-resolution view of the enzyme in its catalytically active form. The work is a fundamental structural-biology and enzymology advance; no process performance, economic, or scale-up metrics are reported, and its relevance to natural gas production or methane mitigation remains a projection rather than a demonstrated application.

rss · Phys.org Chemistry · Dec 24, 14:20

**「Background」** Methyl-coenzyme M reductase \(MCR\) is the enzyme that methanogenic microbes use to generate most of the world&\#x27;s biological methane, a key component of natural gas, so structural biologists have sought an atomic picture of its catalytically active state for decades. Earlier structural work captured the enzyme in less reactive states, leaving the geometry of the active form—and thus the details of how methane formation is catalyzed—unresolved until this X-ray analysis. Because methane is both a major energy source and a potent greenhouse gas, understanding MCR&\#x27;s active-state structure has long been a prerequisite for rational studies of methanogenesis and potential methane-related applications.

**Tags**: `#structural biology`, `#enzymology`, `#methane`, `#catalysis`, `#fundamental research`

---

## Oil and Gas Industry News

<a id="item-oil-gas-news-1"></a>
### [Court dismisses industry appeal of New Mexico produced water rules](https://news.google.com/rss/articles/CBMiiAJBVV95cUxOVTJ2VGdpYzVfT09EX19jVDRqUTFrLXY4YUIyUmJwNExEM2h4LTJndi0ycHJBMEJNdU52eEJMM000NjhOdmJ6Y2lzQlAzLTRHYktXWkRsaWFhaHFlRTV6ejVWMjNjc3NNb2MwS0c2UENyRWZGbG80OFpFQ1JEaVRNUVJWVVBTSGtrbGM2THdaR2pocVZoT3ZFOUFHMDlqYl9EMExyaExlajA0eVYxS0c0eGZMZHpfWlFacjJfc1o2dWpjc0ZIWDdpNjBqeW9xU0J1Q2kybkFSWkduX1BDNzJCR2d4c0VYQ2ZBeWU5emZadVNBMC1RbmZFQmxqV01PN3FES0FzYVpKR0E?oc=5) ⭐️ 6.0/10

A court has dismissed the oil and gas industry&\#x27;s appeal of New Mexico&\#x27;s produced water regulations, according to the Santa Fe New Mexican. With the appeal rejected, the state&\#x27;s rules remain in effect. The available reporting does not identify the court, the reasoning behind the dismissal, the specific operators or trade groups involved, or whether further appeals are planned, so the scope of the decision remains limited to the headline outcome.

rss · Google News Oil &amp; Gas \(EN\) · Dec 24, 04:53

**「Regulatory context」** The dispute stems from New Mexico&\#x27;s 2025 rules governing the use, reuse, and discharge of produced water, including a ban on discharging treated industry wastewater, which the New Mexico Oil and Gas Association argued overstepped state authority. On December 22, the state Court of Appeals rejected that challenge, leaving the rules in effect.

**「Why it matters」** New Mexico is a leading oil-producing state in the Permian Basin, so the continued application of its produced water rules means operators there must treat the regulations as a settled compliance requirement rather than a contested obligation, pending any further legal challenges. Operators and water-treatment service providers may factor regulatory durability into produced water reuse and disposal planning, though the details of the rules&\#x27; effect on costs are not specified in the available reporting.

<details><summary>References</summary>
<ul>
<li><a href="https://www.santafenewmexican.com/news/local_news/court-tosses-oil-and-gas-industry-appeal-of-new-mexico-s-produced-water-rules/article_4706a130-899d-458d-b5ad-c892fea2566f.html">Court tosses oil and gas industry appeal of New Mexico’s ...</a></li>
<li><a href="https://www.riograndesierraclub.org/court-upholds-produced-water-act/">Appeals court tosses oil and gas industry bid to undo ...</a></li>

</ul>
</details>

**Tags**: `#regulation`, `#New Mexico`, `#produced water`, `#litigation`, `#Permian`

---

<a id="item-oil-gas-news-2"></a>
### [Uzbek President Dismisses Uzbekneftegaz Head Amid Fuel Shortage](https://news.google.com/rss/articles/CBMitwFBVV95cUxQMFZGUXNRX0xYbjRhT3ZhY2xsejlrdG1oZ2drNXVUX045djN3QjNjZ3ljY1NLRG13YldpWjd1NXY2YmVzenp0MHJEOEstdHdRWHRzOEdmdV8zbUVKVDl1dVVPWHA2U3RPVDZWNWtZWGo0Rjd3YXktME4ybWlLWGxhZFZkOXdrZUItczdfVWwzdVIxTnhMcndRYjRlclFpbWpNNDlUSVRHRm44Q0pkeU15V0FINkRqemc?oc=5) ⭐️ 6.0/10

Uzbekistan&\#x27;s president has dismissed the head of the state oil and gas company, Uzbekneftegaz, amid a fuel shortage in the country, according to a Reuters report. The dismissal is a leadership change at the national oil company tied directly to fuel supply difficulties. The report does not specify the identity of the dismissed official, the successor, or the magnitude of the shortfall.

rss · Google News Oil &amp; Gas \(EN\) · Dec 24, 13:42

**「Context」** President Shavkat Mirziyoyev ordered Uzbekneftegaz to remove its head via a published decree as the country faces fuel shortages attributed in part to reduced Russian supplies, alongside declining domestic gas production and depleted fields that have increased reliance on imports. The dismissal follows earlier personnel changes: Bekhzod Normatov was dismissed as energy adviser after seven months in the role, a decision attributed to shortcomings in preparations for the autumn-winter season. Pressure on fuel supply was already visible on the market, with Uzbekneftegaz selling its entire 11,000-tonne petrol supply at the commodity exchange in mid-December 2026.

**「Impact」** A leadership change at Uzbekneftegaz signals that the government is holding the state company&\#x27;s management accountable for fuel supply failures, which may lead to policy or operational shifts at the NOC. For fuel consumers and trading partners, the immediate practical effect depends on whether the change is followed by measures to restore diesel, petrol, or gas availability, which the report does not detail.

<details><summary>References</summary>
<ul>
<li><a href="https://uz.kursiv.media/en/2026-12-24/uzbekneftegaz-head-gas-shortages/">Uzbekneftegaz chief sacked amid winter energy shortages</a></li>
<li><a href="https://www.arabnews.com/world/uzbek-president-fires-state-oil-and-gas-company-head-as-fuel-runs-short-3017695">Uzbek president fires state oil and gas company head as fuel runs short</a></li>
<li><a href="https://www.spot.uz/en/2026/12/17/petrol-supply/">Uzbekneftegaz sells entire 11,000-tonne petrol supply at exchange</a></li>

</ul>
</details>

**Tags**: `#NOC leadership`, `#Uzbekistan`, `#fuel supply`

---

<a id="item-oil-gas-news-3"></a>
### [US Lends 8.5 Million Barrels of SPR Oil in Second Exchange Since Iran War](https://news.google.com/rss/articles/CBMiowFBVV95cUxNX3BNZktJMXBqOEdWZnNwTVd0T3owc2Q1TGZ5YUN6bDh0NFVXWDJDRXpYekRvTHZueldCaDFvaXFVOFh5OHJoTDJib210ZU9JRjlxeW5pS1ZaZDJZbHN0Z1dvNWZsZEZyeUtNODV0NnR6TVlTR0lwVThEM19LYzl0RkF4MnowOHpjNzdEQ3E0UEl4Tl9jTVptbld1NWlQc2x2RHFN?oc=5) ⭐️ 6.0/10

The United States is lending 8.5 million barrels of crude oil from the Strategic Petroleum Reserve, according to EnergyNow.com. This is the second SPR exchange batch since the Iran war, indicating continued use of reserve loans to support crude supply during the conflict period. The report does not specify the counterparties, exchange terms, or timelines for returning the barrels, and those details remain unclear based on the available information.

rss · Google News Oil &amp; Gas \(EN\) · Dec 24, 16:07

**「Context」** The Strategic Petroleum Reserve is the US emergency crude oil stockpile, and exchanges or loans allow refiners to borrow barrels temporarily, returning them with interest at a later date. This 8.5-million-barrel loan is reported as the second SPR batch lent since the Iran war, indicating the reserve is being used repeatedly as a short-term supply buffer during the conflict. The source snippet does not specify the counterparties, repayment terms, or timelines for the exchange.

**「Impact」** A second reserve loan since the war suggests the SPR is being drawn on repeatedly as a supply buffer, which adds barrels to near-term availability but increases the volume the government must eventually restock, a factor refiners and crude traders may weigh when assessing US supply dynamics.

**Tags**: `#SPR`, `#United States`, `#policy`, `#supply`, `#Iran`, `#oil exchanges`

---

<a id="item-oil-gas-news-4"></a>
### [US$26.4bn LNG megaproject seen shaping Latin America&\#x27;s 2027 outlook](https://news.google.com/rss/articles/CBMiswFBVV95cUxQdWN2M1ZxblRCd1QzU1B4dDFTNVU4aUxSWVhBNFp6UjRGY1Q2Y0pTVVhmS3ZDOE90SG1lMkdXTm5XbUFwRklyMW81emZHSktvT1ZkdFQza080dEhmSF9oLTRFTEZ3YS0zSl9yRmU4NFNxaEt2OFhmeEN2OWhXaGM1UHYtcWVzdWlzdUhrVGwwNnYtWVJhb1RpNTNxcDIyVXNFTlktT0N3V2tiOF9lcFpMbDFiUQ?oc=5) ⭐️ 6.0/10

A BNamericas report headlines a US$26.4bn LNG megaproject and a series of hurdles that are expected to shape Latin America&\#x27;s outlook for 2027. The available feed provides only the headline, without naming the project, operator, capacity, timeline, or decision status, so these details cannot be confirmed from the supplied content. The reported figure suggests the project is among the region&\#x27;s largest planned LNG investments, but its stage—study, final investment decision, construction, or startup—remains unverified.

rss · Google News Oil &amp; Gas \(EN\) · Dec 24, 13:15

**「Background」** The US$26.4bn figure refers to the Argentina LNG megaproject, which received formal approval under Argentina&\#x27;s RIGI investment incentive regime in late November 2026; that approval covered estimated investment through 2030, when the project is due online, across its upstream, processing, transport and liquefaction components \(tool-2-1\). The broader initiative is designed to industrialize and export natural gas from the Vaca Muerta shale formation, with total investment of roughly US$50.7bn over 24 years described as the largest in Argentina&\#x27;s history \(tool-2-3\). The current headline-only item frames this project, along with outstanding hurdles, as a key factor for Latin America&\#x27;s 2027 outlook.

**「Why it matters」** If the project advances as described, a US$26.4bn LNG development would be a material addition to Latin American LNG supply capacity heading into 2027, with implications for regional gas balances and supplier competition. Because the feed omits capacity, timeline, and decision status, no specific supply volume, cost, or schedule effect can be quantified from the available evidence.

<details><summary>References</summary>
<ul>
<li><a href="https://www.bnamericas.com/en/news/argentina-lng-gets-formal-rigi-green-light-for-us508bn-investment">Argentina LNG gets formal RIGI green light for US$50.8bn ...</a></li>
<li><a href="https://buenosairesherald.com/business/milei-hails-record-breaking-argentina-lng-investment-as-historic">Milei hails record-breaking Argentina LNG investment as ...</a></li>

</ul>
</details>

**Tags**: `#LNG`, `#Latin America`, `#megaproject`, `#headline-only`

---

<a id="item-oil-gas-news-5"></a>
### [EPA proposes eliminating the oil and gas methane Super Emitter Program](https://news.google.com/rss/articles/CBMioAFBVV95cUxPd3FzRXF0X05nNWtSN041Z2g5Y2xqUlhoalJRTURtTTRHQ2dKai12SktnUWEzWWYzQ2dYeXVZNFdTWUN3R1hMUDlLeE5jNUJyOWVzTTRVLVdkbC00cFVvYWZzbnlsWjdkWkhQTURSYkpxSnUtRTZhaGtfU0I2d29xMDFtb1JOUUw4NHRTVGF1V1BoREh0M1pwVUZ1Rm9tQzJO?oc=5) ⭐️ 6.0/10

The US Environmental Protection Agency has proposed scrapping the methane Super Emitter Program for the oil and gas sector, according to a report carried by PrimeXBT. The proposal, if finalized, would remove a regulatory mechanism that flags large methane releases from oil and gas operators for oversight. The report provides only the headline signal; no details on the proposal&\#x27;s scope, timeline, or status beyond the announced intention are available, and the item does not distinguish between a formal rulemaking and an early-stage plan.

rss · Google News Oil &amp; Gas \(EN\) · Dec 24, 14:02

**「Background on the Super Emitter Program」** The Super Emitter Program was established under EPA&\#x27;s 2024 methane rule, under which EPA-certified third parties could detect &quot;very large emissions events&quot; with approved technologies and notify the agency, which would then pass the notice to operators required to investigate and fix the leak. The program was set to take effect in January 2027, and the EPA&\#x27;s proposal to rescind it will be subject to a public comment period of at least 45 days after publication in the Federal Register. Because methane leaks are difficult to detect without external monitoring tools, the third-party certification framework was the mechanism designed to identify these very large emission events for regulatory follow-up.

**「Impact」** If adopted, elimination of the Super Emitter Program would reduce federal methane-detection and reporting obligations for US oil and gas producers, lowering compliance costs and weakening a key enforcement channel for large-emission events. Because the source item lacks detail on the proposal&\#x27;s legal basis and timeline, the actual effect on operators and suppliers cannot yet be assessed and would depend on the final rulemaking.

<details><summary>References</summary>
<ul>
<li><a href="https://breakingcolumn.com/article/epa-proposes-scrapping-methane-leak-detection-rules-for-oil-and-gas-sector/">EPA Proposes Scrapping Methane Leak Detection... | Breaking Column</a></li>
<li><a href="https://thedailyteabag.com/article/epa-proposes-rescinding-super-emitter-program-easing-oil-gas-methane-rules-marginal-wells-oct-2026/">EPA proposes scrapping the methane ‘ Super Emitter Program ’</a></li>
<li><a href="https://unitedpressdesk.com/article/epa-proposes-ending-methane-leak-monitoring-for-oil-and-gas/">EPA proposes ending methane leak monitoring... | United Press Desk</a></li>

</ul>
</details>

**Tags**: `#regulation`, `#EPA`, `#methane`, `#super-emitter-program`, `#US policy`, `#emissions`

---

<a id="item-oil-gas-news-6"></a>
### [SNEPCo to Ramp Down $5bn Bonga North Project in 2027 Ahead of First Oil](https://news.google.com/rss/articles/CBMirwFBVV95cUxNQ2MxdzNSNXY2LUJodGktbnFJS0ROWUxfY3N1YVctS0VOMlItYzN2aV91NjJNYXAwZHFXSmZ5cGVLRUNJem5FNGFmWGpIMGJNalJvMDFJUXhoYzJEUkk3cDlLbW5oejJLOGJONWp4SHIzQW42eTVjZDdJWU9PbTRJeGlMaU0tU1B1bDkxTzBhUzhRQ0Q4NGxFVUF1U3kycTlmN0dWVkxuRGV3WjU5SXpB?oc=5) ⭐️ 6.0/10

SNEPCo, Shell&\#x27;s Nigerian deepwater subsidiary, reportedly plans a $5 billion Bonga North deepwater project, with activity ramping around 2027 ahead of first oil, according to THISDAYLIVE. The report gives the project value and the 2027 timeframe but does not disclose expected production volumes or details of the ramp-down schedule. As this is a headline-level report, the plan&\#x27;s specifics remain unconfirmed and uncertainty about the timeline should be preserved.

rss · Google News Oil &amp; Gas \(EN\) · Dec 24, 15:22

**「Project Background」** SNEPCo, a Shell subsidiary, reached final investment decision on the $5 billion Bonga North development in December 2024. The project is a subsea tie-back to the existing Bonga Main FPSO in roughly 900-1,300 metres of water depth, targeting more than 300 million boe of estimated recoverable resources with peak production of 110,000 barrels per day and first oil anticipated by the end of the decade. Shell&\#x27;s December 2024 announcement first stated the first-oil timing, while 2026 reports indicate project execution is set to wind down in 2027 ahead of startup.

**「Impact」** A $5 billion investment progressing toward first oil around 2027 would sustain deepwater output from the Bonga field area, and suppliers and contractors to Nigeria&\#x27;s offshore sector can expect contracting and activity to build through 2027, though the lack of confirmed volumes limits any production forecast.

<details><summary>References</summary>
<ul>
<li><a href="https://www.shell.com/news-and-insights/newsroom/news-and-media-releases/2024/shell-invests-in-bonga-north-deep-water-project-nigeria.html">Shell invests in Bonga North deep-water project, Nigeria</a></li>
<li><a href="https://www.arise.tv/bonga-north-snepco-to-wind-down-5bn-project-execution-in-2027/">Bonga North: SNEPCo To Wind Down $5bn Project Execution In ...</a></li>
<li><a href="https://www.blackridgeresearch.com/project-profiles/bonga-fpso-project-offshore-nigeria-location-shell-operator-cost-latest-updates">Bonga FPSO Project: Latest Updates (2026)</a></li>

</ul>
</details>

**Tags**: `#Nigeria`, `#deepwater`, `#project-progress`, `#Shell`, `#Bonga`

---

<a id="item-oil-gas-news-7"></a>
### [South Korea Freezes Oil Price Caps as Refinery Compensation Tops 2 Trillion Won](https://news.google.com/rss/articles/CBMiWEFVX3lxTFBiaTI5VS16R2JFMFlleTV6b05LbTJ6dVpqYWp3dmh3b2xGWUJyQUE2UzF1VDM5Vy1NQWdPdEdHR1h6X1d5eTVZNkNYOXBZRXdxTTFMcDlfNEE?oc=5) ⭐️ 6.0/10

South Korea has decided to freeze its oil price caps, keeping the existing retail ceiling in place rather than adjusting it, according to a roundup report by Financial News \(파이낸셜뉴스\). The same report states that compensation payments to refiners for absorbing the gap between capped and market prices have now exceeded 2 trillion won. The roundup provides limited detail on the specific cap levels, the compensation mechanism&\#x27;s duration, or which refiners received the payments, so those specifics remain unstated in the available reporting.

rss · Google News Oil &amp; Gas \(EN\) · Dec 24, 09:00

**「Background」** South Korea&\#x27;s oil price caps operate as a system in which the government limits retail fuel prices and refiners that sell below cost receive taxpayer-funded compensation to offset their losses. The compensation figure exceeding 2 trillion won indicates this mechanism has been running at scale, meaning refiners have absorbed substantial margin shortfalls on capped products while the state reimburses them. Freezing the caps is therefore a continuation of an existing policy framework rather than a new intervention, keeping consumer prices unchanged and the compensation program in place.

**Tags**: `#South Korea`, `#oil price caps`, `#refining`, `#government policy`, `#refinery compensation`

---

## Literature News

<a id="item-literature-news-1"></a>
### [Biographer Michael Holroyd Dies at 91](https://www.nytimes.com/2026/12/24/books/michael-holroyd-dead.html) ⭐️ 8.0/10

The New York Times reports that Michael Holroyd, the British biographer credited with revitalizing literary biography, has died at 91. His work was known for candor about subjects such as his biographees&\#x27; money and sex lives, combined with a distinctly literary style that lifted biography beyond dry documentation. The obituary, by Rebecca Chace and Ash Wu, was published on December 24, 2026.

rss · New York Times Books · Dec 24, 22:12

**「Context」** Holroyd was regarded as an eminent biographer of authors and artists, and the Times credits him with helping transform the genre by demonstrating that lives of writers and painters could be written with narrative flair rather than as dutiful chronicles. His willingness to treat previously delicate topics openly marked a shift in what readers expected from literary biography.

**「Legacy」** For biographers and readers, Holroyd&\#x27;s death closes the career of a figure whose approach changed the conventions of the genre, making candor and literary craft standard expectations in literary life-writing rather than exceptions.

**Tags**: `#obituary`, `#biography`, `#Michael Holroyd`, `#literary history`

---

<a id="item-literature-news-2"></a>
### [Moby-Dick First Edition Stolen From NYPL in 1931 Resurfaces at Auction House](https://www.nytimes.com/2026/12/24/arts/moby-dick-first-edition-new-york-public-library-heist.html) ⭐️ 7.0/10

A first edition of &quot;Moby-Dick; or, The Whale&quot; that was stolen from the New York Public Library in 1931, when it was valued at $900, has resurfaced at an auction house. The house had estimated the book&\#x27;s current value at between $7,000 and $10,000 before learning of the theft. The case links a nearly century-old library heist to the present-day rare book market, and the report was published by Julia Jacobs in The New York Times on December 24, 2026.

rss · New York Times Books · Dec 24, 18:45

**「Background」** The 1931 theft was not an isolated incident: it rocked Manhattan&\#x27;s rare book trade and helped spur the unraveling of a notorious book theft ring. The volume itself, a red leather-bound first edition of Herman Melville&\#x27;s novel, was reportedly discovered among discarded household items on Long Island decades after it disappeared from the New York Public Library.

**「What It Means for the Book&\#x27;s Future」** Because the auction house now knows the copy was stolen from the New York Public Library, the sale cannot proceed as a normal consignment, and the book&\#x27;s disposition will hinge on questions of ownership and restitution between the library and whoever brought it to auction.

<details><summary>References</summary>
<ul>
<li><a href="https://escapeintobooks.net/moby-dick-found-library-heist/">Moby-Dick First Edition Resurfaces After Library Theft</a></li>
<li><a href="https://dnyuz.com/2026/12/24/a-rare-moby-dick-emerges-nearly-a-century-after-a-library-heist/">A Rare ‘Moby-Dick’ Emerges Nearly a Century After a Library ...</a></li>

</ul>
</details>

**Tags**: `#rare books`, `#Moby-Dick`, `#New York Public Library`, `#book theft`, `#auctions`, `#literary history`

---

<a id="item-literature-news-3"></a>
### [Lee Stringer, Memoirist of His Years Homeless, Dies](https://www.nytimes.com/2026/12/24/nyregion/caverly-lee-stringer-dead.html) ⭐️ 6.0/10

The New York Times reports the death of Lee Stringer, the author of a celebrated memoir drawing on his years of homelessness. The obituary traces his turn to writing to a chance moment: while searching for a tool to clean his crack pipe, he found a pencil instead and felt an impulse to write. That impulse, the Times notes, changed the course of his life and led to the work that drew notable critical attention.

rss · New York Times Books · Dec 25, 01:25

**「Background」** Lee Stringer was a writer whose life changed when he found a pencil while searching for a tool to clean his crack pipe and felt an impulse to write, an experience at the heart of his memoir about homelessness. The book drew notable critical attention, though his work did not reach landmark-prize or canonical status.

**Tags**: `#obituary`, `#memoir`, `#authors`, `#literature`

---

<a id="item-literature-news-4"></a>
### [NYT Asks Whether HBO&\#x27;s Harry Potter Series Can Escape Rowling Controversy](https://www.nytimes.com/2026/12/24/books/harry-potter-jk-rowling-feminism-transgender.html) ⭐️ 6.0/10

A New York Times feature by Sarah Lyall, published December 24, 2026, examines whether HBO&\#x27;s upcoming Harry Potter television series can separate itself from the ongoing controversy over J.K. Rowling&\#x27;s views on gender and sexuality. The piece frames the adaptation as the onscreen version of the series Rowling has long wanted, while asking whether the debate over her public statements will shadow the show.

rss · New York Times Books · Dec 24, 10:00

**「Context」** J.K. Rowling, whose Harry Potter novels became one of the most successful franchises in publishing history, has for years been the subject of public controversy over her views on gender and sexuality. HBO&\#x27;s upcoming television adaptation of the series returns the franchise to the screen while Rowling&\#x27;s public stance remains a flashpoint for readers, studios, and the actors associated with the property. The New York Times feature examines whether the new series can be received on its own terms or whether the debate will inevitably follow the adaptation.

**Tags**: `#J.K. Rowling`, `#HBO`, `#television adaptation`, `#gender politics`, `#publishing industry`, `#controversy`

---