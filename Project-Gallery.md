# Project Gallery

> **Why this page exists:** context files are easy to praise and hard to prove. This gallery collects **real projects that shipped with A11Y.md in the loop** — what was built, who built it, and how the protocol showed up in the work. Every entry needs a public link; that's the entry ticket.

---

### 🏛️ CEU São Paulo

**Public education portal · Phorte × City of São Paulo · July 2026**

The portal for four Unified Educational Centers in São Paulo, Brazil — agenda, filters, unit pages, maps and enrollment paths for free education, sports, leisure and culture activities. Design led by [Marcelo Vignola Coelho](https://www.marcelovignola.com/), three sprints in four weeks.

Accessibility shipped as a structural criterion of the build: keyboard navigation, visible focus, skip link, font-size adjustment, high contrast, reduced motion, voice reading, VLibras and states that never rely on colour alone. In the team's own words, A11Y.md *"helped bring that conversation to the beginning of the process."*

🔗 [Live site](https://ceu.phorte.org.br/) · 📖 **[Read the full case →](Case-CEU-Sao-Paulo)**

---

### 🗣️ Multiforum

**Vue/Nuxt community platform · Catherine Luse (gennit-project) · September 2026**

An open-source community platform — forums with discussions, events, wikis and downloads. The integration is a first for the gallery: instead of a pasted rule sentence, the behavior contract was adapted into a **repo-local, version-controlled Claude skill** ([`.claude/skills/accessibility/SKILL.md`](https://github.com/gennit-project/multiforum-nuxt/blob/main/.claude/skills/accessibility/SKILL.md)) that loads automatically for any contributor's agent session touching UI — with MIT attribution in the header and the upstream reference guides linked for on-demand loading. The React examples were transposed to Vue single-file components with the semantics kept intact.

The project already had two *detection* layers (a11y ESLint gated in CI, an axe-core Playwright guard); A11Y.md supplied the missing **authoring-time** layer. In the maintainer's own words, the rule that changed the most is *"no inference"* — the agent no longer asserts accessibility without evidence in the code — followed by the rules that stop clickable `div`s and parallel modal implementations *from being written at all*, instead of catching them in lint after the fact.

Honest state, stated by the project itself: WCAG 2.2 AA profile, no conformance claim, no human validation yet — an automated regression guard on an in-progress codebase. Exactly the bar this gallery asks for.

🔗 [Repository](https://github.com/gennit-project/multiforum-nuxt) · [Live demo](https://www.topical.space/) · [Site](https://www.multiforum.net/) · 📬 [Submission](https://github.com/fecarrico/A11Y.md/issues/90)

---

### 🐈 Astro Cat Portfolio

**Astro portfolio and blog template · Sinduri Guntupalli · October 2026**

A personal website template built with Astro, a Vue island and Tailwind, with a contact form that runs on Cloudflare Workers. It is the first template in this gallery, and that changes what an entry means. Every site created from it with "Use this template" starts with the same accessibility floor and with the tests that keep it there. Sinduri runs her own site, sinduri.lol, on the same base.

The floor is WCAG 2.2 AA with AAA text contrast. The automated checks run in Chromium, Firefox and WebKit on every pull request, and a violation blocks the merge. In Sinduri's own words:

> *"Thanks to A11Y.md, I learned that axe, an automated accessibility checker, has some Web Content Accessibility Guidelines rules switched off by default. Both sites turn them on. They also follow two more principles from A11Y.md: every choice between conflicting access needs is recorded, and no content is held back behind a script."*

All three are in the code. The axe scans switch on five rules that ship disabled, `label-content-name-mismatch` among them ([`tests/wcag.ts`](https://github.com/sindurigf/astro-cat-portfolio/blob/main/tests/wcag.ts)). The contributor checklist in [`ACCESSIBILITY.md`](https://github.com/sindurigf/astro-cat-portfolio/blob/main/ACCESSIBILITY.md) asks anyone who meets two conflicting needs to name both groups, choose, and write down the reason, and the light and dark theme menu is the first choice recorded there. A test turns JavaScript off and checks that the cats drawn by a script still have their names in text ([`tests/no-script.spec.ts`](https://github.com/sindurigf/astro-cat-portfolio/blob/main/tests/no-script.spec.ts)).

Honest state, stated by the project itself and asserted by a test: *"Target only. No claim that the site meets it."* The known gaps are published, starting with a contact form error path that no person has tested yet and *"No screen reader testing."*

🔗 [Template repository](https://github.com/sindurigf/astro-cat-portfolio) · [Live template](https://template.sinduri.lol/) · [Sinduri's site](https://sinduri.lol/) · 📬 [Submission](https://github.com/sindurigf/astro-cat-portfolio/issues/108)

---

### 🖥️ BuddhiAI CLI

**Documentation site and agent harness · Buddhi Kavindra Ranasinghe · November 2026**

The website and user guide for BuddhiAI CLI, a command-line tool that turns a codebase into a graph and documentation that both people and AI agents can read, and sets up an agent harness for Google Antigravity on top of it.

A11Y.md shows up in two places, and the second is new for this gallery. The site was built with the standard as a repo-local skill, adapted from version 2.5.0 eight days after its release, with the 31 reference guides and the four templates carried over unchanged and the MIT credit in the header. The CLI itself ships the same rule, always on, with the guides and the templates, into the `.agents/` harness of every project that runs `buddhi init`, and runs the static gate as one of its own commands. The standard reaches every project the tool sets up, not only this site. In Buddhi's own words:

> *"BuddhiAI CLI embeds A11Y.md directly into its agent harness to ensure documentation and generated web projects honor the accessibility verification standard and produce an honest REPORT.md by default."*

The site's [`REPORT.md`](https://github.com/Buddhilive/buddhi-ai-website/blob/main/.agents/skills/a11y/REPORT.md) is the evidence. It records the static gate passing with no errors and computes every color pair with the WCAG luminance formula, with the matrix kept in [`A11Y-DECISIONS.md`](https://github.com/Buddhilive/buddhi-ai-website/blob/main/.agents/skills/a11y/A11Y-DECISIONS.md). It also checks the skip link, the landmarks and the search dialog, which closes on Escape and returns focus to the button that opened it.

Honest state, stated by the project itself: Standard profile (WCAG 2.2 AA), status CONDITIONAL, verification self-reported, and *"No screen-reader and browser pair was tested."*

🔗 [Live site](https://cli.buddhilive.com/) · [Site repository](https://github.com/Buddhilive/buddhi-ai-website) · [BuddhiAI CLI](https://github.com/Buddhilive/buddhi-cli) · 📬 [Submission](https://github.com/Buddhilive/buddhi-ai-website/issues/3)

---

## 📬 Submit your project

Built something with A11Y.md in the loop — a product, a prototype, an internal tool? [Open an issue](https://github.com/fecarrico/A11Y.md/issues) with:

1. **A public link** to the shipped project (or a case study about it).
2. **How A11Y.md showed up in the work** — the rule file in your agent, a profile choice (Shield / Standard / Launchpad), an `A11Y-DECISIONS.md`, a `REPORT.md`… in your own words.
3. **Who to credit** — person or team, with a link.

Entries are curated for one thing only: that the connection to the protocol is real and publicly verifiable. Imperfect, in-progress, honest projects are welcome — that's what `EXCEPTIONS.md` is for.
