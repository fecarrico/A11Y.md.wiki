# Anti-patterns and The Complex Protocol

When dealing with AI-generated code, knowing what *not* to do is often more important than knowing what to do. 

A11Y.md explicitly bans certain development patterns. If you or your AI agent attempt to use them, you are violating the core architecture of the project.

## The Ultimate Sin: The Clickable Div
This is the most prevalent anti-pattern in modern frontend development, massively accelerated by AI agents optimizing for visual aesthetics.

**The Violation:** Adding an `onClick` event to a non-semantic element like a `<div>` or a `<span>`.
```jsx
// ❌ CRITICAL VIOLATION
<div className="beautiful-button" onClick={() => submit()}>
  Submit
</div>
```

**Why it fails:** A `<div>` is invisible to a keyboard. A user navigating with `Tab` will pass right over it. A screen reader will not announce it as actionable. The feature is completely broken for assistive tech.

**The Solution:** The AI is instructed (via Rule 6 of the Behavioral Contract) to intercept this and replace it with a native `<button>`. If a `<div>` *must* be used for legacy reasons, the AI is forced to implement the entire ARIA pattern:
```jsx
// ✅ Acceptable Fallback (But native is preferred)
<div 
  role="button" 
  tabIndex={0} 
  onClick={() => submit()}
  onKeyDown={(e) => { if (e.key === 'Enter' || e.key === ' ') submit() }}
>
  Submit
</div>
```

## Leaked Focus Traps
When a modal or dialogue opens, the keyboard focus must be trapped inside it.

**The Violation:** A modal opens, but the user can press `Tab` and navigate to the links on the background page (which might be obscured by a dark overlay).

**The Solution:** When a modal opens:
1. Focus MUST move into the modal.
2. Focus MUST be trapped within the modal.
3. Focus MUST return to the triggering element when the modal is closed.

## ARIA Soup

Div soup had a sequel. The [WebAIM Million 2026](https://webaim.org/projects/million/) found pages now averaging **133+ ARIA attributes** — more than 6× the 2019 figure — and pages with more ARIA showing **more** detected errors, not fewer. Frameworks and AI agents generate ARIA confidently; most of it is noise or actively harmful.

**The Violation:** Adding ARIA where native HTML already provides the semantics.

```jsx
// ❌ VIOLATIONS — ARIA as seasoning
<button role="button">Save</button>          // redundant role — valid per ARIA in HTML, but NOT RECOMMENDED
<button aria-label="Save">Save</button>      // duplicates visible text — invites drift into an SC 2.5.3 failure
<button aria-expanded="false" onClick={toggle}>Menu</button> // hardcoded state, never synced — fails SC 4.1.2
```

**The Rule:** *No ARIA is better than bad ARIA.* ARIA is the fallback for gaps in native semantics (per the W3C's [First Rule of ARIA Use](https://www.w3.org/TR/using-aria/#rule1)) — the agent must reach for the native element first, and justify every ARIA attribute it adds.

## Text over Video
**The Violation:** A headline sitting directly on top of a background video.

```jsx
// ❌ HIGH VIOLATION — contrast that changes frame by frame
<section className="hero">
  <video autoPlay loop muted src="/hero.mp4" />
  <h1 className="hero__title">Ship accessible software</h1>
</section>
```

**Why it fails, and why nobody notices:** axe measures the text against the container's *computed* background — which is transparent — never against the pixels the user is actually looking at. The check passes on every frame, including the ones where the ratio drops below 2:1. It is the same class of failure as the silent `alt=""`: conformant to every tool, broken for the user. The `autoPlay` in the markup adds a second one — it cannot be vetoed by `prefers-reduced-motion`, and the loop has no pause mechanism (SC 2.2.2, Level A).

**The Solution:** an opaque or high-opacity layer (scrim) between the media and the text, with the contrast measured against *that layer* in the composited worst case — the lightest frame seen through the scrim. Autoplay is granted by script so the motion preference can veto it before a frame moves, and the loop gets a pause control. `text-shadow` alone is a fix for the reviewer, not for the user: it changes perceived legibility without changing the measurable ratio.

*Read more: [Time-Based Media & Motion](Reference-Library)*

## Orphaned ARIA Reference

An `aria-controls` that points nowhere. The attribute is spelled correctly, the value looks like an id, and the element it names does not exist — so the screen reader follows the pointer into nothing.

This is the **inverse** of ARIA Soup: there the problem is ARIA added where native semantics already sufficed; here the ARIA is syntactically perfect and empty at the destination. And the cause is rarely inside a component. It sits *between* two of them: each side calls its framework's id generator (`useId()` in React, its equivalents elsewhere), both are individually correct, and the reference is built from a value the other side never received.

**The Constraint:** when a relationship attribute crosses a component boundary, the id is generated on one side and passed explicitly to the other — never generated twice.

**Why it earns its own entry:** this one was found in the field, in the *guided* output, by [an independent A/B test](https://github.com/mjepis7/a11y-md-ai-test) — and it passed both axe and Lighthouse, because neither resolves a reference across components. It belongs to the same family as the silent `alt=""` and text over video: conformant to every tool, broken for the person.

## Nullified Alt

An image with a perfectly written `alt` and `aria-hidden="true"` sitting beside it. The attribute is present, non-empty and descriptive, so every automated checker passes — and the screen reader never sees the image at all, because `aria-hidden` removed it from the accessibility tree first.

**The Constraint:** never apply `aria-hidden="true"` to an image carrying a non-empty `alt`, nor `role="presentation"` to an informative image. If the image is decorative, the markup is `alt=""` — a human-confirmed decision under Image Evidence. If it is informative, it cannot be hidden. This is the same class of failure as the silent `alt=""` and text over video: conformant to every tool, broken for the user.

## Accessibility Overlays

Asked to "make this site accessible", an agent with no constraint reaches for the cheapest-looking answer: an overlay widget, an accessibility toolbar, a remediation script injected in one line.

**The Constraint:** overlays are never the answer to a violation. They do not fix the DOM that produced the barrier — they add a layer that frequently conflicts with the assistive technology the person has already configured and paid for. The IAAP and the European Disability Forum hold this position publicly, and the European Commission records that overlays do not guarantee compliance with European legislation. The fix belongs in the code that created the problem.

## Half-Climbed ARIA Ladders *(since v2.0.0)*

When native HTML resolves the interaction, no composite ARIA pattern should be attempted — a navigation of plain links needs no `role` at all. When a composite APG pattern is genuinely needed, it ships **complete** (every required attribute, state and keyboard behavior) **or not at all**: an incomplete composite announces capabilities that do not work, which is worse than the native fallback. The rule comes straight from the benchmark's mechanism finding: nearly all remaining violations in the guided arm were one half-climbed pattern replicated site-wide.

## Machine-Only Content Doors *(since v2.0.0)*

A parallel machine-facing version of the interface or content — an "agent view", llms.txt-style flattened text, cloaked markup — is never the answer to agent operability or to accessibility. Parallel versions drift, and the flattened copy strips the headings, landmarks and states assistive technology needs. One canonical, accessible interface; an *additional* action layer (WebMCP-style) may complement it, never replace it. Context: [the agentic web guide](https://github.com/fecarrico/A11Y.md/blob/main/docs/en/references/guide-agentic-web.md).

## Placeholder Labels
**The Violation:** Using the `placeholder` attribute as the only label for an input field.
```jsx
// ❌ HIGH VIOLATION
<input type="text" placeholder="Enter your email" />
```

**Why it fails:** Placeholders disappear the moment the user starts typing. This causes cognitive friction, and many screen readers ignore placeholders entirely.
**The Solution:** Always use explicit `<label>` tags tied to the input via `id` and `for` (or `htmlFor`).

---

# The Complex Component Protocol

What happens when you need to build a component no pattern covers — nothing in the §2.1 loading map matches it, and the APG has no equivalent? (A multi-axis chart used to be the example here; it has had its own guide since 1.7.0. The protocol is for what the 29 guides genuinely do not reach.)

The AI is explicitly forbidden from "guessing" or hallucinating a solution. It must follow a strict 4-step protocol:

1. **Identify:** The AI must first search the official [WAI-ARIA APG](https://www.w3.org/WAI/ARIA/apg/) to see if a similar pattern exists.
2. **Validate:** The AI must request **human validation with a screen reader**. It is explicitly forbidden from claiming this test was performed, or from fabricating its results — screen reader testing is perceptual and cannot be simulated by the model.
3. **Document:** If no exact pattern exists, the AI must explicitly document the expected keyboard behavior and screen reader announcements to align with the human developer.
4. **Scale:** Once the human validates the exotic component, the AI records the resolved pattern in `A11Y-DECISIONS.md` — indexed by pattern — so future components reuse it instead of re-deriving it.
