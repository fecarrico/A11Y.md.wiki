# The Reference Library

The core `A11Y.md` file is the command center, but it cannot contain the specific ARIA logic for every single component in existence. That is why the project includes a massive **Reference Library**.

Currently containing **31 engineering guides** (`guide-*.md`), this library is an actionable, code-ready database of accessibility protocols.

## The Taxonomy of the 31 Guides

To manage complexity, the library is divided into four logical domains:

### Domain 1: Interactive Components & APG
Focused on expected behavior (keyboard, ARIA roles, focus management) based on the W3C standards.
- `guide-buttons.md` — Buttons, CTAs, actions.
- `guide-forms.md` — Inputs, validations, explicit label binding, `fieldset`/`legend` grouping.
- `guide-form-controls.md` — Checkbox, radio group, switch, slider, native select and the disabled state: the native control is the pattern, a custom one owes name, role, state and the same keys.
- `guide-modals.md` — Native dialogs, focus trapping.
- `guide-tabs-accordion.md` — Hidden panels, aria-expanded, arrow key navigation.
- `guide-carousels-sliders.md` — Auto-advance as *the* problem: pause first in tab order, rotation stops on focus, off-screen slides `inert`, auto-rotation never announced.
- `guide-autocomplete.md` — Comboboxes, aria-activedescendant, aria-controls.
- `guide-tooltips-popovers.md` — Popover API, hover timeout, aria-describedby.
- `guide-tables.md` — Complex data grids, associated headers (scope).
- `guide-consent-banners.md` — Cookie and consent notices: modal vs non-modal, focus not obscured, accept/reject parity, third-party CMPs.
- `guide-datepicker.md` — Date fields and calendar grids: the typed input is the feature, grid keyboard model, month announcement, ranges, when the native input wins.
- `guide-treeview.md` — Tree views and hierarchies: deciding whether it is a tree at all, roving focus, `aria-level`/`setsize`/`posinset`, expansion vs selection.

### Domain 2: Interface Patterns & Experience
Lidando com a macro-escala de como o usuário navega e percebe o conteúdo.
- `guide-navigation.md` — Landmarks, skip links, link purpose, headings, breadcrumbs.
- `guide-sign-language-br.md` — Libras translators (Hand Talk/VLibras), sign-language window, avatar limits.
- `guide-agentic-web.md` — How AI agents read pages; the overlap with accessibility, the two traps.
- `guide-media.md` — Time-based media: captions and audio description, background video, autoplay, parallax, text over moving media.
- `guide-visual-perception.md` — Colors, contrasts (APCA/WCAG), color blindness rules.
- `guide-images.md` — Alt text heuristics (decorative vs informative vs complex).
- `guide-charts.md` — Charts and dashboards: a chart is data drawn, so its alternative is the data — the equivalent table, the three shapes (static, inline SVG, interactive), keyboard navigation between points.
- `guide-maps.md` — Interactive maps: the list is the alternative and the primary path, keyboard pan/zoom, `role="application"` as a loaded gun, third-party providers.
- `guide-responsive-mobile.md` — Text resize up to 200% (SC 1.4.4), reflow at 320 CSS px ≈ 400% zoom (SC 1.4.10), touch targets.
- `guide-cognitive.md` — Cognitive accessibility: accessible authentication, redundant entry, consistent help, text spacing, timing, plain language, and the protocol for conflicting access needs.

### Domain 3: Dynamic & Modern Patterns
Focused on Single Page Applications (SPAs) and rich interactions that typically break screen readers.
- `guide-toasts-notifications.md` — A toast the user cannot perceive, reach or outlive was never sent: status vs alert, no focus stealing, nothing actionable on a timer.
- `guide-drag-drop.md` — Dragging is a shortcut, never the mechanism (SC 2.5.7): the grab/move/drop keyboard model, three announcements, single-pointer alternative.
- `guide-infinite-scroll.md` — "Load more" as the accessible default: the fleeing footer, focus on new content, recoverable position, `role="feed"`.
- `guide-loading-skeleton.md` — A loading state is a promise: one status in, one out, skeletons as scenery — and JS-gated content, the loading state that never resolves.
- `guide-generative-ui.md` — Chat and streaming model output: why streaming and live regions are natural enemies, the conversation as `role="log"`, stop generating, and UI a model assembles at runtime — markup no code review ever sees.

### Domain 4: Governance, Architecture & Compliance
Guides geared towards software architecture, accessibility DevOps, and auditing.
- `guide-governance.md` — Audit prep (EN 301 549, ADA), legal documentation.
- `guide-compliance-profiles.md` — How to apply and transition between Shield, Standard, and Launchpad.
- `guide-framework-mapping.md` — How to transpose semantic patterns across React, Vue, Svelte, and Angular.
- `guide-platform-native.md` — The web→native translation layer: how to map semantic intent (never web idioms) to iOS, Android, React Native, and Flutter.

---

## Lazy Context Loading in Action

If you ask your AI to *"Build a DataGrid with drag & drop and infinite pagination"*, you do not want it to load all 31 guides into its memory. Doing so would bloat the prompt, waste tokens, and confuse the AI.

Because of **Rule 2 of the AI Behavioral Contract (Lazy Context Loading)**, the AI is programmed to manage its own context. It will surgically search your repository and load only:
1. `A11Y.md` (The core rules)
2. `guide-tables.md`
3. `guide-drag-drop.md`
4. `guide-infinite-scroll.md`

The reference library is not a book to read front-to-back; it is a **queryable database for your AI agent**.
