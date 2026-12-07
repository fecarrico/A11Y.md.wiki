# Evidence & Research

> **Why this page exists:** A11Y.md doesn't start from zero. Every hard rule in the standard responds to something measured in the field. This page collects that evidence — what each source is, where to read it, what it found, and what this project does about it. It grows as new data appears.

---

## 🔬 The A11Y.md Efficacy Benchmark (first-party, 2026)

- **What it is:** Three preregistered studies by this project measuring whether A11Y.md changes what AI agents build — 400 component generations under four conditions (bare, "make it accessible", an active placebo, A11Y.md itself), 30 whole-journey builds by real agents, and a third study putting the standard's own new version on trial: v2.0.0 against v1.8.0, same agents, same frozen journey unit. Instruments frozen by hash before any data collection, blinded human adjudication, every deviation in dated public journals. First-party evidence, measured with the same skepticism we apply to everyone else's numbers.
- **Links:** Full reports: [Studies 1–2](https://fecarrico.github.io/a11ymd/en/estudo/) · [Study 3](https://fecarrico.github.io/a11ymd/en/estudo3/) — Registrations: [Study 1](https://osf.io/pg6r5) · [Study 2](https://osf.io/mqs7x) · [Study 3](https://osf.io/wt5n4) — Datasets: [Studies 1–2](https://doi.org/10.5281/zenodo.22073025) · [Study 3](https://doi.org/10.5281/zenodo.22548474)
- **Main findings (Studies 1–2, 2026-08):**
  - Against the **placebo** (a size- and mechanics-matched performance standard): **one third the rate of serious violations** (IRR 0.34, 95% CI 0.18–0.66). Content beats form.
  - Against **"make it accessible"**: machine-detectable violations **not statistically separable** — consistent with prior literature. The differential value lives where checkers do not reach.
  - **Process emerges:** 10 of 10 A11Y.md journeys produced a verification report *and* a decision log spontaneously — 0 of 20 without it, the generic-phrase journeys included.
  - **Real agents, three vendors:** 25 of 27 fully clean pages with A11Y.md versus 10 of 27 bare.
  - **Honest costs and misses, published:** 1.4–2× more fresh tokens per screen; the registered consistency ruler did not favor the file; four instrument defects found — all by human contact with the artifacts — and dual-reported.
- **Main findings (Study 3, 2026-09 — the v2.0.0 audit):**
  - **The models hit the ceiling:** on the automatic ruler, the magic phrase, v1.8.0 and v2.0.0 all tie at zero on Claude Code; against bare, the gap stays 7 typical errors to 0.
  - **The hardest registered criterion failed — on both sides:** the half-climbed ARIA ladder appeared once per arm (1 of 9 new-version journeys, 1 of 10 old-version ones), the same carousel-as-tabs mold. Two studies earlier the class was 98 elements across 7 screens; the author of that shrinkage is the model, not the file.
  - **Accountability did not tie:** 19/19 journeys with the standard delivered the verification report and the decision log; 0/20 without it, magic phrase included — the same 100%-vs-0% as before, replicated on a stronger model generation.
  - **Why the demanding layer matters:** in the one report where the bundled contrast calculator did not run and the agent did the arithmetic by hand, 2 of 8 "verified" color pairs were wrong — findable only because the standard forces every pair to be listed with its declared number.
  - **A 22-agent, 10-lens pre-publication audit** corrected five sentences of the operator's own journal before release; everything is dated in the public deviations journal.
- **What became of it:** Studies 1–2 shipped as **[v2.0.0](https://github.com/fecarrico/A11Y.md/releases/tag/v2.0.0)** — deterministic contrast tooling, the palette-definition trigger, the Half-Climbed ARIA Ladders kill rule, hardened double governance. Study 3 collected on the pre-written consequence table: **[v2.0.1](https://github.com/fecarrico/A11Y.md/releases/tag/v2.0.1)** names the surviving mold inside Section 6, with its two honest exits.
- **What A11Y.md does about it:** The tie wrote the v3 mandate. A context standard has two layers of different natures: the one that **teaches** knowledge expires as each model generation absorbs it — Study 3 measured the moment frontier models caught up with what v1.8.0 taught; the one that **demands** behavior (reports, decision logs, tool-run arithmetic) survived two model generations at 100%-vs-0%. Each new version sheds repetition of what models already know and hardens the contract on what they do not do unless demanded.

---

## 📊 The WebAIM Million (2026 edition)

- **What it is:** The largest recurring accessibility survey on the web — an automated evaluation of the top 1,000,000 home pages, run annually by WebAIM since 2019.
- **Link:** [webaim.org/projects/million](https://webaim.org/projects/million/)
- **Main findings (2026):**
  - **95.9%** of home pages have detectable WCAG failures — the **first regression in six years**.
  - **56.1 errors per page** on average (+10.1% over 2025); one error every 26 page elements.
  - **133+ ARIA attributes per page** on average — more than **6× the 2019 number** — and pages with more ARIA correlate with **more** errors, not fewer ("ARIA soup").
  - The same six error categories (low contrast, missing alt text, unlabeled inputs, empty links…) have accounted for **96% of all errors for seven straight years**.
- **What A11Y.md does about it:** The core file's anti-patterns target exactly those six recurring categories — including a named **[ARIA Soup anti-pattern](Anti-patterns-and-Protocol#aria-soup)** (*no ARIA is better than bad ARIA*: no redundant roles, no labels duplicating visible text, no static never-updated states). The AI Behavior Contract prefers **native HTML over ARIA**: the agent reaches for semantics first, and ARIA only where the platform has no native answer. More generated markup should not mean more broken markup.

---

## 🔁 Atlassian's production test of DESIGN.md

- **What it is:** Atlassian's engineering team adopted DESIGN.md (portable markdown design context for coding agents) and published what happened when they measured it against their MCP server in real production work — the closest thing the field has to a benchmark of *markdown-as-context* itself.
- **Link:** [atlassian.com/blog/how-we-build — testing portable design context in practice](https://www.atlassian.com/blog/how-we-build/atlassians-design-md-is-here-what-we-learned-testing-portable-design-context-in-practice)
- **Main findings:**
  - **+92% token consumption** (7.21M vs 3.75M) and slower runs (6m46s vs 5m01s).
  - Context coverage of **~30% vs ~80%** via MCP, with 2.7× higher token variance.
  - The critical failure mode: the markdown context **induced agents to recreate components instead of reusing** the existing library.
- **What A11Y.md does about it:** This is the failure mode the standard's *Reinventing the Complex Wheel* anti-pattern always pointed at — and since **v1.1.0**, two contract rules close the gap directly: **Component Reuse** (the AI must extend what the project already has) and **Decision Memory** (`A11Y-DECISIONS.md` records choices between equally conformant alternatives, so twenty modals don't ship with twenty different focus patterns). Lazy Context Loading keeps the persistent core small precisely because token cost is real.

---

## 🤖 The accessibility tree is how AI agents read your site — and it's breaking

- **What it is:** A Search Engine Journal analysis (2026) connecting two curves that crossed: web accessibility regressing for the first time in years, exactly as **AI agents became the majority of HTML traffic** — and agents read pages through the accessibility tree, the same interface screen readers use.
- **Link:** [searchenginejournal.com — the accessibility tree is how AI agents read your site](https://www.searchenginejournal.com/the-accessibility-tree-is-how-ai-agents-read-your-site-its-breaking/578171/)
- **Main findings:**
  - Semantic accessibility is no longer only a compliance topic: it is now a **prerequisite for a site being readable by machines at all**.
  - The US DOJ acknowledged having overestimated overlays and AI remediation — automated detection catches only **~30% of real barriers**.
- **What A11Y.md does about it:** Remediation-after-the-fact is exactly the model the project rejects. **Principle Zero** moves accessibility to generation time: if the agent writes semantic, operable markup from the first prompt, the accessibility tree stays healthy for humans *and* machines.

---

## 🔬 Our own field failure (2026-08-01)

The only evidence here that is not somebody else's: a documented failure of this standard, in a real project.

- **What happened:** an agent applied A11Y.md v1.1.0 to a project for weeks. It followed Sections 0–6 well — no clickable divs, no unnamed controls, focus managed across routing, nothing depending on hue alone — generated and maintained `A11Y-DECISIONS.md`, and **never produced a `REPORT.md` or an `EXCEPTIONS.md`**. It then wrote a post-mortem of its own omission at the maintainer's request.
- **The finding, verifiable in the standard's own text:** obligation was not the variable — the body said MUST about those files four times. **Placement and trigger were.** The artifact that existed was the only one named inside a rule of the AI Behavior Contract; the other two were named only in the Verification Workflow and the governance guide. Agents treat the contract as executable and everything else as reference material.
- **Two compounding defects:** the core file listed the artifacts under *"Optional Templates"* while requiring them elsewhere; and the governance guide triggered the report *"in case of final delivery"* — a phase that a continuously delivered project never reaches.
- **What changed:** [v1.2.0](https://github.com/fecarrico/A11Y.md/releases/tag/v1.2.0) added **Exception Memory** and **Release Evidence** as contract rules with event triggers, renamed the artifacts, separated `templates/` from lazy loading, added the *Artifacts Present* checkpoint, the headless-agent clause and the marking legend — and shipped [`lint-standard.py`](Static-Verification-Tools), which reports all four defects when run against the previous release.
- **Honest limits:** the post-mortem is self-report by the agent that failed. The observable facts (missing files, an incorrect claim about compliance profiles) are solid; the causal narrative is a plausible reconstruction, not a measured cause. Every fix above is justified by defects in the document itself, independent of that narrative.

> A standard that only measures other people's work has a blind spot where its own failures live. This entry exists so that this one is on the record.

## 🔬 Our second field failure (2026-10-13)

The same kind of evidence as the entry above, two and a half months later, on the maintainer's own project.

- **What happened:** an agent built a landing page under the Shield profile, over four days and one context compaction. It opened the guides for the components a request was *about* (buttons, the animated hero) and built the ones that arrived inside layout requests (tabs, the skip link, a status message, the palette, reflow) from memory. Nine of the twelve guides the page called for were opened only after the maintainer found the first defects by keyboard, or never. Four of the six defects found broke rules of the core itself, not of a guide: content hidden until a script runs, reflow at 320 px, text at 200%, acronyms without expansion.
- **The mechanism that should have caught it did not run.** The static gate failed for want of a `REPORT.md`, and the agent recorded the failure as "expected for a lab" across 21 previews shared for review. The report is the one artifact that forces every guide's scenarios to run.
- **The finding, verifiable in the standard's own text:** §2.1 said *"load only the row that matches the task at hand"*, in the singular, and the core called itself *"sufficient for most generation tasks"*. The verification checked each component against *"the guide loaded for it"*, so a guide never loaded was never checked. And *"delivery to an end user"* left room to read a preview for the owner as no delivery at all.
- **What one defect taught:** the tabs guide said only that `Tab` moves into the panel. In one day the gap was read three ways: a stop on every panel (the agent, from memory), a needless stop (a keyboard pass), no stop on any panel (the fix). Those panels opened with a paragraph, and for that case the [APG](https://www.w3.org/WAI/ARIA/apg/patterns/tabs/) asks for the stop, so the first reading was right.
- **What changed:** [v2.4.0](https://github.com/fecarrico/A11Y.md/releases/tag/v2.4.0) makes the §2.1 map fire on each component the interface contains, whatever the request names, takes the verification inventory from the delivered interface, names a preview shared for review as a delivery, and puts the APG condition in the tabs guide.
- **Honest limits:** the incident report was written by the agent that failed, from its own session log, at the maintainer's request. The facts (which guide was opened when, the gate runs, the markup) come from that log. The causal narrative is a reconstruction. The reading of the tabs case was checked against the session's markup and the APG text.

## 🧪 The first independent test of this standard (2026-06-16)

Everything else on this page is either third-party research or our own failure. This is the one entry where somebody took the standard and measured it.

**[a11y-md-ai-test](https://github.com/mjepis7/a11y-md-ai-test)**, by **Maria Eduarda Iwashita** (dev intern at Taqtile, University of São Paulo), published in June against a pre-1.0.0 version — and found by us only two months later.

The method is the reason it counts: an **A/B design with a blind baseline session** to keep the experimenter from biasing the unguided output, Claude Opus generating React UI, and evaluation through four independent paths — axe-core, Lighthouse, manual keyboard testing and VoiceOver. Two scenarios, deliberately at different levels of complexity.

**The finding we did not have:** the gain scales with component complexity. On a simple checkout the two versions are near-parity (Lighthouse 16/16 vs 17/17). On an orders panel, the unguided baseline broke **five of six keyboard scenarios** — autocomplete operable by click only, a sortable table without `aria-sort`, tabs without arrow navigation, an actions menu with no accessible name, a modal with no Esc and no focus trap, and status badges at 2.4:1 contrast. That answers "is this worth it?" far more honestly than we had been answering it.

**The cost is in the study too:** ~607 lines of code became ~1185.

**And the guided version still shipped one critical bug** — an `aria-controls` pointing at an id that did not exist, because two components each called `useId()`. Both components were individually correct; the reference between them was not, and it passed axe *and* Lighthouse. That became the **Orphaned ARIA Reference** anti-pattern in [v1.6.0](https://github.com/fecarrico/A11Y.md/releases/tag/v1.6.0).

Her conclusion is the one this project wants to be held to:

> *"O A11Y.md eleva muito a qualidade do código — mas não substitui a verificação."*
> (A11Y.md raises code quality a great deal — but it does not replace verification.)

A lever, not a guarantee. A standard that advertised itself as a guarantee would be lying, and having that confirmed from outside is worth more than a triumphant result would have been.

## 📏 Measuring what Principle Zero claims

Principle Zero declares Task Completion the primary quality metric — and a standard that names a metric owes an instrument. The **Accessible Usability Scale (AUS)**, published by Fable, adapts the System Usability Scale for people using assistive technology: the same short questionnaire, revalidated with AT users, producing a comparable score instead of a pass/fail.

It measures what conformance cannot. A screen can pass every Success Criterion and still take four times as long to operate with a screen reader; AUS is where that difference becomes a number. It complements the `REPORT.md` — the report says whether the barriers are gone, AUS says whether the task got easier.

*Source: [Fable — Accessible Usability Scale](https://makeitfable.com/accessible-usability-scale/)*

## 📡 Further signals we track

- **[Anthropic brings persistent memory to Claude Managed Agents](https://www.edtechinnovationhub.com/news/anthropic-brings-persistent-memory-to-claude-managed-agents-in-public-beta)** — mounted context files became a first-class industry paradigm; A11Y.md is that paradigm applied to accessibility.
- **[AI-generated code is inaccessible by default](https://pedalpoint.com/2026/05/ai-generated-code-is-inaccessible-by-default/)** — independent confirmation of the statistical bias this project exists to counter.
- **[Early signs of EAA enforcement across Europe](https://www.deque.com/blog/early-signs-of-eaa-enforcement-across-europe/)** (Deque) — the regulatory pressure the *Certifiable* pillar and the EN 301 549 mapping prepare adopters for.

---

## 🗣️ Public mentions & recognition

Third-party voices talking about A11Y.md — kept here both as a thank-you and as a map of how the ecosystem reads the project. Quotes are verbatim from each source.

### Recognition

- **[Claude for Open Source (Anthropic)](https://www.linkedin.com/pulse/projeto-a11ymd-agora-faz-parte-do-claude-open-source-arriaga-carri%C3%A7o-rxmrf/)** — in July 2026, A11Y.md was selected for Anthropic's program supporting open-source maintainers worldwide.

### Press & newsletters

- **[Orange — Accessibility watch, June–July 2026](https://a11y-guidelines.orange.com/en/articles/watch-june-july-2026/#artificial-intelligence-ai)** — the French telecom operator, which publishes its own mobile and web accessibility guidelines, listed the project in its editorial watch (also in [French](https://a11y-guidelines.orange.com/fr/articles/veille-juin-juillet-2026/#intelligence-artificielle-ia)), under the AI section and framed as *"a safeguard for development using AI agents"* — alongside Tink, an ACM paper on AI-generated versus designer-made UIs, and Aaron Gustafson. The second entry here from an organisation whose day job is accessibility rather than developer news.
- **[OZeWAI — Weekly Reading List, 27 July 2026](https://ozewai.org/blog/ozewai-news/weekly-reading-list-27-july-2026/)** — the Australian organisation for web accessibility and inclusion listed the project in its reading list. The one entry here from an **accessibility body** rather than a developer-news outlet.
- **[Smashing Magazine — Smashing Newsletter #564](https://www.smashingmagazine.com/the-smashing-newsletter/smashing-newsletter-issue-564/)** (June 2026) — dedicated an item, *"Accessibility Context System"*, to the project: *"Felipe A. Carriço created A11Y.md, a context system for building accessible software by default."*
- **[Frontend Focus #751](https://frontendfoc.us/issues/751)** (Cooper Press, 22 July 2026) — *"A11Y.md: A Context System for Building Accessible Software by Default — Integrates with your AI agents (Cursor, Claude, etc.), based on 'enforceable rules' aligned with WCAG guidelines."*
- **[weeklyfoo #147](https://weeklyfoo.com/latest/)** (27 July 2026) — listed under 🧰 Tools: *"Context system giving AI agents enforceable accessibility rules aligned with WCAG."*
- **[Web Tools Weekly #680](https://webtoolsweekly.com/archives/issue-680/)** (31 July 2026) — listed under *AI Tools, LLMs, etc.*: *"An accessibility validation protocol and a persistent context architecture for developing accessible software with AI."*
- **[JSDev.Space — Friday Links #42](https://jsdev.space/friday/friday-42/)** (31 July 2026) — listed under *Tools* with the project's own description: *"A context system for building accessible software by default - for developers and AI, with enforceable rules aligned to WCAG."*
- **[Frontend Weekly #56](https://frontend-weekly.ru/weekly-digest-56/)** and **[#57](https://frontend-weekly.ru/weekly-digest-57/)** (Nikolai Shabalin, 27 July and 3 August 2026, in Russian) — one line in #56, next to an item on visible focus rings. In #57 the project got a paragraph of its own, in a section titled *"Accessibility becomes part of the context for agents"*. The idea, in their words, is that requirements for semantics, keyboard navigation and contrast *"don't stay a one-off request in a chat, but live next to the project"* (our translation).
- **[Jury Vetrov's Product Design Digest — April 2026](https://jvetrau.com/digest/2026-apr)** (in Russian) — listed under *Standards and best practices* as a context instruction file you load into an AI session so generated code stays accessible.
- **[Design Fragments #131](https://letter.fenx.work/p/design-fragments-131-1)** (in Chinese) — recommended as a tool for following WCAG 2.2 AA and ADA *"from the first line of code"*.
- **[en&lt;able&gt; — design & accessibility channel](https://desigram.ru/posts/346357)** (in Russian, via Desigram) — *"a ready-made context you load into Claude (or any other model) and it starts checking your layouts against WCAG 2.2."*
- **[Movimento Web para Todos — *"A11y.md: projeto usa IA para prevenir barreiras digitais"*](https://mwpt.com.br/a11y-md-projeto-usa-ia-para-prevenir-barreiras-digitais/)** (19 October 2026, in Portuguese) — the Brazilian movement for digital accessibility covered how the project works in practice, where it started (a debate on AI and accessibility at The Developers Conference) and its limits: *"Carriço destaca que o A11y.md não garante, por si só, a acessibilidade de um produto digital"* (Carriço points out that A11y.md does not, on its own, guarantee that a digital product is accessible — our translation). On 3 November, its [Instagram](https://www.instagram.com/p/DfS-FwoIxzH/) invited followers to get to know the project.

### Independent reviews

- **[Roger Wong — "A11Y.md: accessibility for AI agents"](https://rogerwong.me/2026/06/a11y-md-accessibility-for-ai-agents)** (June 2026) — dedicated post describing the project as a *"persistent context architecture"* that makes any agent (Claude, Cursor, Copilot) follow WCAG 2.2 AA from the first line of UI code, and framing it as a validation protocol rather than a passive guideline.
- **[Vitor David — "IA não conserta sistemas inacessíveis"](https://www.linkedin.com/posts/vitordavid_ia-n%C3%A3o-conserta-sistemas-inacess%C3%ADveis-ugcPost-7461505441290833922-ugXp/)** (May 2026, in Portuguese) — senior product designer and member of ABNT's CB-040 accessibility committee (the body behind Brazil's NBR 17225 web accessibility norm), arguing that AI scales existing patterns — good or bad — and recommending A11Y.md as a way to *"teach, document and build repertoire"* for the AI.

### Curated lists & ecosystem maps

- **[Frontend Dogma](https://frontenddogma.com/topics/accessibility/)** (Jens Oliver Meiert) — listed in the accessibility archive on **April 26, 2026 — the day the repository went public** — and later [shared on Bluesky](https://bsky.app/profile/frontenddogma.com/post/3mlyli5a2x42m).
- **[Sidebar — April 28, 2026](https://sidebar.io/date/2026-04-28)** — one of the five design links of the day, **two days after the repository went public**: *"A context system for building accessible software by default — for developers and AI, with enforceable rules aligned to WCAG."*
- **[jQueryScript — Weekly Collective #664](https://www.jqueryscript.net/blog/Weekly-Web-Design-Development-News-Collective-664.html)** (27 July 2026) — *"A context system for building accessible software by default."*
- **[Muzli](https://www.instagram.com/p/DbBZuKXl8IJ/)** (@usemuzli) — the design-discovery platform featured it: *"Claude Open Source Program selected a Brazilian accessibility project called A11Y.md. by Felipe Carriço — now trending on Muzli Me."*
- **[NUX-DESIGN](https://www.instagram.com/p/DcIE-C-jSsK/)** (@_nux.design_, 16 August 2026, in Thai) — presented the project as an open-source standard inspired by `CLAUDE.md`, for Cursor, Claude Code and Copilot, and made a point of saying it is not an official Anthropic product but an independent project under the MIT license.
- **[EveryDev.ai](https://www.everydev.ai/tools/a11y-md)** — a directory of AI developer tools keeps a page on the project, with its author, the three compliance profiles and links to the repository, the site and this wiki.
- **[Radar — Diyor Khakimov](https://diyor.design/en/radar)** — catalogued under *Accessibility × AI* as a *"DESIGN.md-style context file that installs WCAG rules into AI coding agents so accessible HTML is the default output."*
- **[Beacon — competitive survey of the agent ecosystem](https://github.com/chiehweihuang/beacon/blob/master/plans/2026-07-27-competitive-agent-ecosystem.md)** (27 July 2026) — not a mention but a **map**, written by someone building a competing-adjacent tool and asking what already exists. Thirteen artifacts verified one by one, with the method declared: web search plus live `gh api` metadata, API data treated as ground truth over search summaries. It sorts the field by *function* rather than popularity — audit skills, MCP wrappers over axe-core, and prevention-only rules text — and places A11Y.md in the third bucket: *"Not a scanner. A single agent-agnostic rules/context file that constrains code generation toward WCAG 2.2 AA up front. No scan, no score, no report; **a prevention layer, not a detection layer**."* That reading arrived independently at the same distinction this project took to the Agent Skills spec ([Discussion #484](https://github.com/agentskills/agentskills/discussions/484)): constraint versus capability. Its conclusion is the useful part — the two most-starred, most-active artifacts it found sit in prevention and guidance, **not** in scanning with a score, which is the gap the author set out to fill. Worth noting that prevention and detection are complementary layers, not rivals: a scanner that scores what a prevention layer helped produce closes a loop this standard declares but does not execute.
  *One dated detail, kept here on purpose:* the survey records *"no report"*, which was accurate on 27 July — `REPORT.md`, `EXCEPTIONS.md` and `A11Y-DECISIONS.md` became contract-triggered artifacts in [v1.2.0](https://github.com/fecarrico/A11Y.md/releases/tag/v1.2.0) on 2 August, six days later. This is the third catalogue on this page describing a version that had already moved (see the open-design entry above). The lesson is ours to carry, not the cataloguers': anyone surveying this project is working from a snapshot, and the snapshot ages in weeks.
- **[ACCESSIBILITY.md — ecosystem comparison](https://github.com/mgifford/ACCESSIBILITY.md/blob/main/COMPARISONS.md)** (Mike Gifford / CivicActions) — lists A11Y.md in its multi-project matrix as a *"persistent context protocol for AI-assisted accessibility"*, crediting its *"strong protocol framing and workflow/checklist orientation"*. The comparison frames the ecosystem's projects as complementary layers — a reading we share.
- **[accessibility-skills](https://github.com/mgifford/accessibility-skills)** (Mike Gifford) — the collection of Claude skills that mirrors ACCESSIBILITY.md lists A11Y.md among its *Related Projects*.
- **[a11y-llm-wiki — Soichi Masuda](https://github.com/masuP9/a11y-llm-wiki/blob/main/wiki/topics/a11y-tree-for-ai-agents.md)** (from 30 September 2026, in Japanese) — a web accessibility specialist in Tokyo runs a wiki on accessibility and LLMs, rebuilt from weekly collections of sources. The topic page on AI agents and the accessibility tree lists the project as the way to *"hand WCAG-aligned rules to AI"* (AI 向けに WCAG に沿ったルールを渡す).
- **[Awesome Agent Skills — Wellux](https://github.com/Wellux/awesome-agent-skills)** (Marco Mengele, October 2026) — a hand-picked list of skill libraries and rules files, with A11Y.md under *Rules files and AGENTS.md*: *"Context system with enforceable WCAG-aligned rules for building accessible software by default."*

### Projects building on the convention

- **[INCLUSION.md (Branon Eusebio)](https://www.branon.dev/projects/posts/inclusion-md)** (May 2026) — proposes a companion file for contextual and representational inclusion, citing A11Y.md as an established repository convention *"alongside CONTRIBUTING.md and AGENTS.md"* for shaping implementation correctness and agent behavior.
- **[open-design / `craft/accessibility-baseline.md`](https://github.com/nexu-io/open-design)** — the open-source Claude Design alternative (⭐ 85k, 10k forks; the citation travels into the forks too). Lists A11Y.md as prior art it means to improve on, and the critique was worth reading: existing OSS a11y guidance for agents *"tends to inline a checklist of WCAG SCs without versioning the legal floor or specifying which constraints survive on iOS / Android / Flutter."* Written 2026-05-06, and **both halves have since closed** — the platform half in [v1.1.0](https://github.com/fecarrico/A11Y.md/releases/tag/v1.1.0) (Platform Awareness plus the native translation guide), the legal floor in [v1.5.0](https://github.com/fecarrico/A11Y.md/releases/tag/v1.5.0) (WCAG-EM as a conditional audit track, ABNT NBR 17225 alongside ADA, EAA, EN 301 549 and Section 508). Raised with the maintainers in [issue #6875](https://github.com/nexu-io/open-design/issues/6875); they agreed the paragraph is stale and will revisit it. A critique that names a specific gap is the most useful kind of mention on this page — two releases answered this one.

---

> 📬 **Know a study we should list, a mention we missed — or a number we got wrong?** Open an issue or PR. Entries need a public source with a link; that's the whole point of this page.
