# Static Verification Tools

> **These scripts are not part of the standard.** A11Y.md is portable markdown: it must keep working for anyone whose agent can read a file, with no runtime installed. Nothing in the normative core requires running them — and nothing ever should. They exist because a gate that fails a build is stronger than a rule an agent has to remember.

The closing argument of the [field post-mortem](Evidence-and-Research) was blunt: *prose depends on reading, and reading fails.* Two dependency-free Python scripts live in [`tools/`](https://github.com/fecarrico/A11Y.md/tree/main/tools), added in v1.2.0.

> [!WARNING]
> **Experimental (v0).** Exercised against fixtures and this repository, not against a wide range of real projects. A false positive in your pipeline costs more trust than a missing gate buys — start with `--warn-only` and [report anything it gets wrong](https://github.com/fecarrico/A11Y.md/issues).

Neither script establishes conformance. Automated tooling detects only a fraction of real barriers; the human checkpoints in `REPORT.md` are what establish the rest, and both scripts print that on every run.

## `verify-a11y.py` — for projects adopting the standard

```bash
python3 verify-a11y.py [PROJECT_DIR] [--src SUBDIR] [--warn-only]
```

| Check | What it catches |
|---|---|
| `artifacts` | `REPORT.md` missing before a delivery (Release Evidence) |
| `freshness` | report older than the last interface change |
| `report-status` | report claiming PASS while carrying `[ ]`, `[~]` or `[!]` checkpoints |
| `exceptions` | entries without risk owner, approver, tracking issue or expiry — and expired ones |
| `registers` | what the project already recorded is printed as registered, not failed: a finding covered by an exception in force, signed by a person (its *Gate finding* field names the check and each file, never a directory) or by a decision ending in ``(gate: `aria-soup` · `role="list"`)``. Decisions cover only checks that flag a choice; an expired exception stops covering |
| `gitignore` | project artifacts excluded from version control |
| `independence` | report with no *Verification Independence* field, or claiming PASS on `self-reported` |
| `gate-declared` | no *Static gate* field, PASS declared while the run finds errors, NOT RUN declared while running |
| `standard-version` | report that does not name the A11Y.md version it was verified against (warning), or left the template placeholder in the field (error) — evidence must be re-readable against the rules in force |
| `contrast-evidence` | every contrast pair recorded in the report is **recomputed** with the WCAG formula — a ratio that does not match, or a ✅ below its floor, fails |
| `guide-coverage` | a component in the source (roles set by script included) whose guide `REPORT.md` §3 does not name — warns; fails on a report that claims PASS anyway. The inventory comes from the interface, not from the guides the agent opened |
| `clickable-div` · `placeholder-label` · `half-climbed-aria` · `aria-soup` · `nullified-alt` · `orphaned-aria` · `overlay` | the Section 6 anti-patterns a text search can catch and axe cannot see: handlers in source (React, Vue, Svelte, Angular), placeholder as the only label, `tablist` without `tab`, redundant roles, `alt` cancelled by `aria-hidden`, overlay vendor scripts |
| source scan | clickable divs, positive `tabindex`, `outline: none`, redundant ARIA roles |

Exit code is `1` on errors, `0` on warnings only.

**GitHub Actions** — pin to a tag, never to `main`: this is executable code pulled over the network.

```yaml
- name: A11Y.md static gate
  run: |
    curl -sO https://raw.githubusercontent.com/fecarrico/A11Y.md/v2.1.0/tools/verify-a11y.py
    python3 verify-a11y.py . --src src --warn-only   # drop --warn-only once the team is ready
```

**When it cannot run, say so.** Since the *Static Gate* rule (§2), the agent records the outcome of every run — `PASS`, `FAIL`, or `NOT RUN` with the exact reason — in the *Static gate* field of `REPORT.md`, and a run that was denied, had no shell or errored out is also stated in the delivery message, in words the user can act on. The script prints the line to record at the end of every run. A gate that silently did not run is indistinguishable from one that passed — which is exactly what the project's own benchmark found when the script was denied in six runs and no journey said so.

Vendoring the script into your own repository is equally valid, and gives you a reviewable diff when you upgrade.

## `contrast-check.py` — deterministic WCAG contrast *(since v2.0.0)*

```bash
python3 contrast-check.py --bg '#121212' '#f2f2f2' '#5a5a5a'   # verdict per pair; exits non-zero on failure
python3 contrast-check.py --css styles.css --page-bg '#fff'     # triage: full pair matrix, never gates
```

Born from the project's own benchmark: contrast was the failure present in every condition of Study 2 — and it is arithmetic, so the standard now says **computed, never estimated**. Pair mode gates CI against the Standard/Shield floors; CSS mode extracts every color literal (alpha composited) and flags failing pairs as triage. The rendered-page check in `REPORT.md` remains mandatory.

## `lint-standard.py` — for maintaining the standard itself

Checks parity between `docs/en` and `docs/pt-BR` (file list, headings, contract rule count), orphaned reference guides, broken relative links, phase triggers that never fire in continuous delivery, and any label calling the project artifacts optional.

Every check exists because the corresponding defect actually shipped: the ten guides orphaned in 1.0.0, and the "Optional Templates" label and phase trigger that together caused the 2026-08-01 field failure. Run against the release before v1.2.0, it reports all four.

**Requirements:** Python 3.9+, standard library only. A Node port may follow if adoption shows real friction; until then this is a deliberate choice of zero dependencies over toolchain familiarity.
