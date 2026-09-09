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

## 📬 Submit your project

Built something with A11Y.md in the loop — a product, a prototype, an internal tool? [Open an issue](https://github.com/fecarrico/A11Y.md/issues) with:

1. **A public link** to the shipped project (or a case study about it).
2. **How A11Y.md showed up in the work** — the rule file in your agent, a profile choice (Shield / Standard / Launchpad), an `A11Y-DECISIONS.md`, a `REPORT.md`… in your own words.
3. **Who to credit** — person or team, with a link.

Entries are curated for one thing only: that the connection to the protocol is real and publicly verifiable. Imperfect, in-progress, honest projects are welcome — that's what `EXCEPTIONS.md` is for.
