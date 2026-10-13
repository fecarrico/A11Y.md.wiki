# A11Y.md: Accessibility Before Any Prompt

> *What if accessibility wasn't something you merely validate at the end of a sprint, but something the system already knows from the start?*

Welcome to the **A11Y.md** Wiki! This project was born from a simple realization: in the age of AI-assisted "vibe coding", interfaces are being generated at an unprecedented speed, but they are leaving people behind even faster. Accessibility is typically treated as a final checklist — a review step. By the time it reaches the reviewer, the code is already fundamentally flawed.

**A11Y.md flips this paradigm. It is a persistent context architecture.** Its goal is to ensure that accessibility is in the DNA of your project *before the very first prompt*.

> **📌 Now at [v2.0.1](https://github.com/fecarrico/A11Y.md/releases/tag/v2.0.1) — the consequence release.** Study 3, the project's third [preregistered study](Evidence-and-Research), put v2.0.0 on trial against v1.8.0: they tied at the automatic ruler's ceiling, the hardest registered criterion failed on both sides — and the pre-written consequence shipped, with Section 6 now naming the one mold that survived both versions. What did not tie: accountability, 19/19 journeys with the standard against 0/20 without. Announcement: [discussion #89](https://github.com/fecarrico/A11Y.md/discussions/89).

## The Provocation: Why isn't accessibility canonical?

Anthropic introduced `CLAUDE.md` as a canonical file to give AI agents persistent context on *how* to write code for a specific project. We treat linting configurations and code style guidelines as canonical truths that live in the root of our repositories. 

**A11Y.md is a provocation:** Accessibility *could* and *should* be canonical too. 

1. Check out the [Setup and Integration](Setup-and-Integration) page to learn how to hook A11Y.md into your AI tools (Cursor, Claude, etc).

By deliberately injecting `A11Y.md` into your AI agents (Cursor, Claude, Copilot, Gemini), you artificially create that canonical layer. You establish a universal governance that forces the AI to adhere to accessibility standards natively, from genesis.

## What kind of thing is this?

Most context packaged for AI agents is a **capability**: knowledge about *how to do X*, loaded when the task is X. A11Y.md is the other kind — a **constraint**. It answers *what may never be done, whatever is being built*, which is why it has to be in context before the agent knows what it is about to build. Nobody writes *"make this accessible"* and then ships a clickable div; they write *"build a signup form"*, and the div appears in the first generation.

That distinction has practical consequences for how this standard is installed and why it isn't shipped as an on-demand skill. The argument is developed in **[Not every skill is a capability](https://dev.to/fecarrico/not-every-skill-is-a-capability-43n9)**, and taken to the Agent Skills specification as **[discussion #484](https://github.com/agentskills/agentskills/discussions/484)**.

## The Origin & The Author

The project and its [founding manifesto](https://medium.com/ux-user-experience-design-em-portugues/a11y-md-acessibilidade-antes-de-qualquer-prompt-5c8778ccb310) were created by **Felipe A. Carriço** — a UX Design Specialist and AI Product Builder. 

As a colorblind professional, Felipe built this project with a lived understanding of how digital barriers impact users. The guidelines, especially those regarding color, contrast, and semantic redundancy, are not just theoretical WCAG copies; they are deeply informed by real-world friction and tested extensively with AI agents.

## Open Source & Community

A11Y.md is fundamentally an open-source initiative. Felipe does not claim to be a definitive accessibility expert, but rather a curious advocate deeply invested in the intersection of inclusion and artificial intelligence. 

The goal of this project is to be a living, breathing architecture. It relies on the open-source community — people far smarter and more experienced in accessibility engineering — to contribute, refine the reference library, and make this system robust enough to fundamentally change how digital solutions are created in the era of "vibe coding". 

If you have ideas on how to improve the AI Behavioral Contract or the Reference Guides, your contributions and Pull Requests are deeply appreciated.

## Why use it?

1. **Accessibility from Genesis:** Your AI agents are conditioned to prioritize semantic HTML and ARIA patterns before they even start writing styles.
2. **Deterministic Context:** AI models hallucinate when instructions are vague. A11Y.md provides strict, unambiguous rules that agents can follow. (See [Practical Examples](Practical-Examples)).
3. **Task Completion is the Metric:** Accessibility here is not about chasing audit scores; it's a precondition for use. If a user cannot complete a task, the feature is broken.

## 🎨 The Design Edition: DA11Y.md

**Make your screens and components accessible before the first pixel with [DA11Y.md](https://fecarrico.github.io/da11ymd/).**

Many accessibility decisions are made before the code exists, in the design file: contrast, touch target size, focus states, error messages, reading order. DA11Y.md is the design edition of A11Y.md and brings these rules to the moment the screen is drawn. The Figma agent reads it by link, the same way a coding agent reads A11Y.md, and the design report it leaves reaches whoever builds the product, who follows A11Y.md in code. It uses the same compliance profiles, thresholds and severity model, compiled from a pinned copy of this standard.

[Explore DA11Y.md](https://fecarrico.github.io/da11ymd/) · [Repository](https://github.com/fecarrico/DA11Y.md)
