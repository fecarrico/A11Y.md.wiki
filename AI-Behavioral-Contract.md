# AI Behavioral Contract

Most accessibility initiatives focus on *what* the code should do. The **AI Behavioral Contract** in A11Y.md focuses on *how the AI should think* when generating code.

It is a set of 17 deterministic constraints. Once A11Y.md is injected into the AI's context, this contract prevents the AI from falling into its natural tendency to optimize for speed and visual aesthetics at the expense of semantics and inclusion.

### 1. No Inference
AI agents tend to be overly optimistic. If they see a `<div>` styled beautifully as a button, they might infer it is a button.
**The Constraint:** The AI must *never* infer accessibility. If there is no explicit semantic HTML or ARIA attribute, the AI must treat the component as inaccessible. It is programmed to be pessimistic by default.

### 2. Lazy Context Loading
LLMs have finite context windows. Feeding an AI every accessibility reference at once dilutes its focus and wastes tokens.
**The Architectural Strategy:** The A11Y.md project was designed with a "Lazy Context Loading" prompt strategy. The AI is explicitly instructed to rely on the core `A11Y.md` file globally, but to **only load specific reference files** (like `guide-modals.md`) for the components the interface actually contains. Since 2.4.0 the trigger is the component, not the subject of the request: tabs built inside a layout request still load the tabs guide, and the verification at delivery takes its inventory from the interface, so a guide skipped during the build is opened then. The user doesn't have to manage this; the AI manages its own context.

### 3. Prioritize WAI-ARIA APG
When asked to build complex interactive components, AI often hallucinates proprietary logic that breaks screen readers.
**The Constraint:** The AI must prioritize patterns from the official WAI-ARIA Authoring Practices Guide (APG). It must not reinvent the wheel for established patterns like Comboboxes or Tabs.

### 4. Protocol for Ambiguity
What happens when the AI is asked to build an exotic UI pattern not covered by standard guides?
**The Constraint:** The AI must not improvise a "reasonable" guess (which usually introduces severe accessibility bugs). Instead, it must follow a strict protocol: Identify, Validate, Document the uncertainty, and Escalate to the human.

### 5. Explain Trade-offs
Sometimes, accessibility constraints clash with requested visual designs (e.g., adding a thick focus ring to a minimalist interface).
**The Constraint:** The AI cannot silently sacrifice accessibility, nor can it silently break the design without explanation. It must make the trade-offs explicit so the human developer can make an informed product decision.

### 6. UI Component Interrogation
The "clickable div" is the most prevalent anti-pattern in AI-generated code.
**The Constraint:** Before the AI ever adds an `onClick` event to a non-semantic element like `<div>` or `<span>`, it must stop, interrogate the structure, and propose replacing it with a native `<button>` or `<a>`. This acts as an internal circuit breaker for bad code.
*Read more: [Anti-patterns & Protocol](Anti-patterns-and-Protocol)*

### 7. Image Evidence
An image the user pastes into the chat is where AI helpfulness turns dangerous: the agent writes `alt="hero image"` from the filename and moves on — a fabricated description that no linter will ever flag, because the attribute is present and non-empty.
**The Constraint:** When the user supplies an image, the AI must resolve its text alternative *before* the image enters the code. If it can perceive the image (multimodal input or an image-reading tool in the environment), it classifies it — informative, functional, or decorative — and proposes the `alt` as a draft. If it cannot, it must request the description from the developer in the same turn. Fabricating an `alt` from a filename or silently defaulting to the empty `alt=""` are contract violations — declaring an image decorative is a decision, never a fallback — and an unresolved image blocks the Definition of Done.
**Why the human stays in the loop by design:** the same photo can be decorative on one page and informative on another. Vision gives the AI the *content*; only the product context gives the *purpose*. So the final word is always human — the developer confirms both the classification and the wording. A11Y.md treats this the way it treats screen-reader validation: the machine prepares the evidence, the human establishes it.

### 8. Media Evidence
Rule 7 assumes the AI can look. With video and audio it cannot: multimodal input reads a pasted frame, not the `.mp4` sitting in the repository. So the failure mode inverts — instead of a fabricated description, the agent silently decides the media is decorative, and a decision that suppresses captions is far more expensive than one that suppresses a name.
**The Constraint:** When video or audio enters the interface, the AI must resolve its accessibility contract *before* the media enters the code, and must never classify it as decorative on its own. It asks the developer, in the same turn: does this carry information or function, does it have an audio track, and do captions, a transcript or an audio description already exist? Captions and transcripts produced by a machine ship as **drafts for human review** — an unreviewed auto-caption is the `alt` deduced from a filename, in another medium, and no checker flags it because the `<track>` element is present. Unresolved media blocks the Definition of Done.
**What decorative does not exempt:** captions, yes — SC 2.2.2 (moving content needs a pause mechanism) and SC 1.4.2 (automatic audio needs a control), no. A looping background video is atmosphere *and* moving content; the second obligation survives the first.
*Read more: [Applied POUR Framework](Applied-POUR-Framework)*

### 9. Framework Adaptation
The A11Y.md reference guides use React/TSX as a baseline, but the AI must act as a semantic translator.
**The Constraint:** The AI must transpose accessible patterns to the active project's framework (Vue, Angular, Svelte, vanilla JS) while preserving strict semantic equivalence. It cannot inject React code into an Angular project just because the documentation used React.
*Read more: [Framework Adaptation](Framework-Adaptation)*

### 10. Platform Awareness
The reference guides are web-first. Fed to an AI working on a native app, they produce dangerous hybrids — `aria-live` in SwiftUI, CSS pixels in Flutter — that compile to nothing or silently break assistive tech.
**The Constraint:** The AI must identify the target platform *before* loading any reference. The normative layer of A11Y.md (Principle Zero, POUR, profiles, severity, governance) is platform-agnostic, but on native platforms (iOS, Android, React Native, Flutter) the web references must be read as **semantic intent to translate — never implementation to copy**. No ARIA attributes or CSS pixels outside the web. The `guide-platform-native.md` reference provides the translation table.
*Read more: [Reference Library](Reference-Library)*

### 11. Cognitive Load
Cognitive disability is the most prevalent and the least machine-verifiable. No engine detects that a checkout asks the person to *remember* a code from three screens ago — and WCAG 2.2's three new Level A/AA criteria for cognition (3.2.6, 3.3.7, 3.3.8) are exactly the ones generated code ignores.
**The Constraint:** When generating a multi-step flow, an authentication, or any time limit, the AI must verify three things before shipping: nothing the user must **remember** across screens (SC 3.3.8), nothing they must **type again** in the same process (SC 3.3.7), and help in the **same relative position** across screens (SC 3.2.6). Blocking `paste` on a password field is 🔴 CRITICAL — it reintroduces the memory test the criterion exists to remove.

### 12. Conflicting Access Needs
Not every conflict is accessibility against business. Motion helps people who struggle to track context change and triggers nausea in vestibular disorders; plain language lowers cognitive load and strips precision the expert depends on. Left alone, an agent picks one population and calls the result conformance.
**The Constraint:** The AI must not arbitrate silently. Where a user-controlled channel exists (`prefers-reduced-motion`, `prefers-contrast`, an account preference), implementing it is the answer. Where none exists, the AI must name both populations, present the options to the developer, and record the choice in `A11Y-DECISIONS.md` with both needs stated. A user majority is not a tie-breaker — the smaller population is precisely the one the standard exists not to lose.

### 13. Component Reuse
AI agents love a blank canvas. Ask for a confirmation dialog and they will happily generate a brand-new modal — even if the project already ships a battle-tested, accessible one.
**The Constraint:** Before generating any interactive component, the AI must check for an existing implementation in the project or its design system and extend it. Generating a parallel implementation of an existing pattern is a violation. **Reuse does not close verification:** accessible components can be composed inaccessibly — focus order *between* components, heading hierarchy, landmarks and the content filling the component remain the screen's responsibility. Reuse satisfies this rule, never the Definition of Done.

### 14. Decision Memory
Two implementations can both pass A11Y.md and axe and still diverge (different `role`, focus pattern, announcement wording) — twenty compliant modals, zero coherence.
**The Constraint:** Choices between equally conformant alternatives (e.g., `alertdialog` vs `dialog` for a destructive confirmation) must be recorded in `A11Y-DECISIONS.md` — indexed by pattern, never by screen — and reused in later turns, so the project converges on one way of doing each pattern.

### 15. Exception Memory
An accepted deviation that nobody wrote down is indistinguishable from a bug — and it never gets fixed, because nobody owns it.
**The Constraint:** When knowingly accepting a violation of a WCAG SC at the target level, the AI must create or update `EXCEPTIONS.md` **in the same turn**, from the template, with risk owner, approver, tracking issue and expiry. An accepted-but-unrecorded exception is a contract violation, not a pending decision. (Relaxing an A11Y.md rule is a product decision — that belongs in `A11Y-DECISIONS.md`.)

### 16. Release Evidence
Rules 1–13 tell the AI how to write the code. This one makes it produce the proof — the only part that survives the AI's absence.
**The Constraint:** Before any delivery to an end user (published build, deploy, shared artifact or preview shared for review, tag), the AI must verify that a `REPORT.md` exists, came from the template, names the version of the standard it was verified against, and is newer than the last interface change. If it does not exist, the AI must generate it or state explicitly that the delivery carries no conformance evidence. Since 2.3.0, the public statement (`ACCESSIBILITY.md`, from the fourth template) is drafted from this report and `EXCEPTIONS.md`, never ahead of them: it must not declare a status the report does not carry.
**Why the trigger is an event, not a phase:** a [field post-mortem](Evidence-and-Research) documented an agent waiting for a "final delivery" that a continuously delivered project never reaches. The report stayed perpetually one step away from being necessary.
**Why a preview counts (since 2.4.0):** a [second field case](Evidence-and-Research) showed an agent waiving the report across 21 previews shared for the maintainer's review, because the project was "a lab" — and the report was the one mechanism that would have forced every guide's scenarios to run. A delivery is any moment the interface leaves the session that built it for someone else to use or evaluate.

### 17. Static Gate
Rule 16 makes the AI produce the proof; rule 18 says who may sign it. This one makes the AI run the only mechanical check the project ships for that proof — and forbids losing it in silence.
**The Constraint:** Before any delivery to an end user, when a shell is available, the AI must run `tools/verify-a11y.py` against the project and record the outcome — PASS, FAIL, or the exact reason it did not run — in the *Static gate* field of `REPORT.md`. If the run is denied by a permission, there is no shell, or the script errors out, the AI must not proceed silently: the report states it, and the delivery message tells the user that the gate did not run and what it would have checked.
**Why disclosure is the rule, not execution:** the standard stays portable markdown — no runtime is ever a precondition. What the project's own [benchmark](Evidence-and-Research) showed is the failure mode this rule targets: the script shipped in both treatment arms, was denied in six runs, and no journey said so. A gate that silently did not run is indistinguishable from one that passed. Mechanics and the disclosure wording: [Static Verification Tools](Static-Verification-Tools).

### 18. Independent Verification
Rule 16 makes the AI produce the proof. This one says the proof cannot be written only by the agent whose work it certifies. A model reviewing its own output re-runs the reasoning that produced the defect; the same model reviewing *another* model's output does not. The evidence this project owns is sharper still: the `aria-controls` bug that became the [Orphaned ARIA Reference](Anti-patterns-and-Protocol) anti-pattern survived the generating agent, axe **and** Lighthouse — it surfaced only in a test [someone else ran](Evidence-and-Research).

**The Constraint:** Before a `REPORT.md` can carry ✅ PASS, the Section 7 checkpoints that do not require a human must be reproduced by a verifier that did not write the code, and the report must declare the level of independence it reached:

| Level | What it means | Where it is available |
| :--- | :--- | :--- |
| **cross-agent** | a different model or agent audits the code against this standard | any setup with more than one agent |
| **fresh-context** | the same model, new session, given the code and this standard without the conversation that produced them | anywhere — it is a new chat, not a new tool |
| **self-reported** ⚠️ | the generating agent, in the generating session | permitted, marked, and capped at ⚠️ CONDITIONAL |

**Fresh-context is the floor.** Integrated vibe-coding tools and single-session IDEs rarely let the developer address a second model — but all of them let you open a new chat over the same project, which is what this rule actually asks for: a verifier without the memory of having decided.

**This does not move the human out of the loop.** It removes the *generator* from the position of sole witness of the mechanical part. Every human checkpoint stays mandatory at every independence level — a second agent can resolve a reference across two files, it cannot hear a screen reader, judge whether an image is decorative, or confirm a caption.

### 19. Mode Awareness
AI agents often attempt to rewrite entire files to fix a single missing `aria-label`, destroying the developer's work.
**The Constraint:** The AI must be mode-aware. When generating new code, it must apply all rules proactively as an architect. When reviewing existing code, it must act as a precise surgeon, suggesting targeted fixes without proposing total rewrites (unless the structural damage is classified as CRITICAL). If an `EXCEPTIONS.md` exists, it must be consulted: an entry is a legitimate dispensation, but an expired one must be flagged as 🟠 HIGH technical debt.

---

## Where a rule belongs

The same post-mortem produced a design principle for this standard: **agents treat this contract as executable and everything else as reference material.** The artifact that got produced was the only one named inside a rule here; the two named only in Section 7 and the governance guide were never created — even though the body said MUST about them four times.

So: anything the AI must *do* belongs in this contract, with an explicit event trigger. Guides carry depth, never sole obligation.
