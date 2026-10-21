# Operational Templates

A11Y.md provides four templates in the `templates/` folder: `REPORT.md`, `EXCEPTIONS.md`, `A11Y-DECISIONS.md` and, since 2.3.0, `ACCESSIBILITY.md`.

These are not documentation files for you to read. They are **active process tools** meant to be integrated into your development lifecycle, acting as the bridge between the AI's generated code and human validation.

> [!IMPORTANT]
> **They are project artifacts, not optional extras** — versioned in the adopting project's repository, never gitignored. Until v1.2.0 the core file listed them under "Optional Templates" while four MUST rules elsewhere required them; that contradiction is [what caused a documented field failure](Evidence-and-Research), and the label is gone.
>
> Each has an **event trigger** in the [AI Behavioral Contract](AI-Behavioral-Contract), which is what makes the AI produce it: a decision taken (Decision Memory), an exception accepted (Exception Memory), a delivery shipped (Release Evidence). They are lifecycle context — the Lazy Context Loading rule that defers the `references/` guides explicitly does **not** apply to them.

### The marking legend (REPORT.md)

An empty checkbox is ambiguous: not verified, not applicable, or verified and failed? Ambiguity rewards marking whatever "is probably fine", and the report becomes fiction. Since v1.2.0 the template requires:

`[x]` verified, with the evidence described beside it · `[!]` verified and **failed** · `[~]` partially verified, with what is missing written down · `[ ]` **not verified** — the reason must be written beside it.

**Agents without a browser** must still produce the report, marking the checkpoints they cannot run and naming who must run them. A partial, honest report is evidence; a missing report is not. Status stays CONDITIONAL — never PASS — while any `[ ]` or `[!]` remains.

### One living report, not one per publish

The report tracks the **interface**, not the release count. If nothing changed since the last one, it stands. When the interface changes, update the date and revisit only the entries that change affects; human checkpoints (screen reader, colour simulator) keep their `[x]` and the date of the session that produced them.

## 1. REPORT.md (The QA Checklist)

While the AI can generate accessible code, **accessibility ultimately requires human validation**. You cannot automate empathy or perceptual testing with 100% accuracy.

Before merging a Pull Request (PR) for a new feature, a developer should copy the `REPORT.md` template into the PR description or ticket.

It forces the developer to manually verify the 5-step workflow:
- The linter passes.
- The `Tab` key was manually tested.
- Screen reader feedback was verified for dynamic events.
- Text resizes to 200% (SC 1.4.4) and content reflows at 320 CSS px — equivalent to 400% zoom on a 1280px viewport (SC 1.4.10) — without breaking the layout.
- The interface is still understandable in grayscale.

## 2. EXCEPTIONS.md (The Debt Ledger)

This is the most critical template if you are using the **Launchpad (A) Profile**.

When a startup is moving fast, they might decide that shipping text below the 4.5:1 contrast ratio (SC 1.4.3) on a dense dashboard is acceptable for now, because fixing it requires a design overhaul. They consciously decide to accept the technical debt.

**The Rule:** If you skip a **WCAG Success Criterion** at your target level, you MUST document it in `EXCEPTIONS.md`. (Relaxing an **A11Y.md rule†** — like dropping from the 44x44px design target to the 24x24px WCAG floor of SC 2.5.8 — is a product decision instead, recorded in `A11Y-DECISIONS.md`.)

### Why is this powerful?
1. **Traceability:** It proves that the team didn't just "forget" accessibility; they made a conscious, temporary business decision.
2. **Audit Defense:** If a client asks for a VPAT (Accessibility Conformance Report), a populated `EXCEPTIONS.md` shows maturity and a roadmap for remediation.
3. **The AI Context:** Because `EXCEPTIONS.md` lives in the repository, the AI knows what technical debt exists. When you eventually command the AI to *"Upgrade our project from Launchpad to Standard Profile,"* it can read the `EXCEPTIONS.md` file and know exactly which components to refactor first.

## 3. A11Y-DECISIONS.md (The Pattern Memory)

New in 1.1.0, this template is the AI's **cross-turn memory of choices between equally conformant alternatives**. Two implementations can both pass A11Y.md and axe and still diverge (different `role`, focus pattern, announcement wording) — twenty compliant modals, zero coherence.

**The Rules:** One line per decision, **indexed by pattern, never by screen** (e.g., *"Destructive confirmation modal → `alertdialog`"*). Only record what is not derivable from A11Y.md or the code itself, and keep it lean — tens of lines, not hundreds, since it shares the context budget with Lazy Loading.

### Why is this powerful?
1. **Coherence:** Before generating any interactive component, the AI reads this log and reuses the recorded pattern (see *Component Reuse* and *Decision Memory* in the Behavioral Contract) instead of re-deriving it.
2. **A11Y.md rule ledger:** Relaxing an A11Y.md rule† (a product decision, unlike skipping a WCAG SC) is recorded here — keeping `EXCEPTIONS.md` reserved for true normative debt.
3. **Escalation:** The Complex Component Protocol ends here — once a human validates an exotic component, the resolved pattern is recorded so future components inherit it.

## 4. ACCESSIBILITY.md (The Public Statement)

New in 2.3.0, this template is the only one of the four written for the people who **use** the product rather than the people who build or audit it. GitHub shows a file named `ACCESSIBILITY.md` — at the repository root, in `.github/` or in `docs/` — as an **Accessibility** tab beside the README, and the same text serves the public declaration the EAA and the Brazilian LBI ask for.

**The Rules:** it is **derived, never original**. The declared status, standard version and verification level come from `REPORT.md`; supported environments are the screen reader + browser pairs that actually ran; known barriers are every open `EXCEPTIONS.md` entry and every `[ ]`/`[!]` checkpoint, in plain language, with the workaround. The AI drafts it only when a report exists, and must not declare a status the report does not carry. A named person reviews, publishes and answers, and the file is re-issued on events: a status change, an exception opened or closed, a release.

### Why is this powerful?
1. **The receipt becomes public.** `REPORT.md` and `EXCEPTIONS.md` are evidence for auditors. The statement is the same evidence in words a user can act on, where GitHub puts it in front of every visitor.
2. **Honesty is the default.** A statement written from the report says CONDITIONAL when the report does, and lists the barriers the exceptions log already records. [This project's own statement](https://github.com/fecarrico/A11Y.md/blob/main/ACCESSIBILITY.md) does exactly that.
3. **One line tells the next reader where the rules are.** *"Interfaces in this project follow [A11Y.md](https://github.com/fecarrico/A11Y.md) version x.y.z under the Standard profile"* names the standard, its version and its URL: an auditor knows which rules the artifacts answer to, the next agent knows what to load, and a code search for the URL finds the adoption.
