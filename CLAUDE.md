# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

**Universal Medical App Advisor (SaMD-CE)** — Standalone single-file tool that classifies medical software under FDA 21 CFR 820, EU MDR 2017/745 Rule 11, and IEC 62304, then walks the user through generating Design History File (DHF) documents.

**Run:** Open `index.html` directly in Chrome (`file://` works). No server, no build step.

## Stack & Critical Version Pins

```html
<script src="https://unpkg.com/react@18.2.0/umd/react.production.min.js" crossorigin></script>
<script src="https://unpkg.com/react-dom@18.2.0/umd/react-dom.production.min.js" crossorigin></script>
<script src="https://unpkg.com/@babel/standalone@7.23.5/babel.min.js"></script>
<script src="https://cdn.tailwindcss.com"></script>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
```

**Do not upgrade `@babel/standalone` past 7.23.5.** Versions 7.24+ emit ES module output (`import`/`export`) which breaks `<script type="text/babel">` at `file://` with `SyntaxError: Cannot use import statement outside a module`.

Use the **production** React builds (`react.production.min.js`). Do not switch back to development builds.

**Pending hardening:** SRI `integrity` hashes are not yet set on the CDN scripts. To generate them: `curl -s <url> | openssl dgst -sha384 -binary | openssl base64 -A`, then add `integrity="sha384-<hash>" crossorigin` to each `<script>` tag. Tailwind CDN cannot be SRI'd — vendor a local copy if this tool is ever hosted publicly.

## Architecture — How the file is organised

Everything lives in a single `<script type="text/babel">` block, top-to-bottom:

| Section | Contents |
|---|---|
| CSS | Design tokens, layout, animations, FMEA table styles, `@media print` |
| `CDS_CRITERIA` | Four-part CDS non-device exemption criteria (displayed in gate screen) |
| `QUESTIONS` | 8 questions (Q1–Q8), each with `options[].scores: {fda, mdr, iec}` |
| `DOCUMENTS` | 14 DHF doc definitions (10 original + SDP, CER, PMS Plan, PCCP) |
| `DOC_MATRIX` | `docId → classCode → 'required'|'recommended'|null` |
| `SCENARIOS` | 4 pre-filled pilot scenarios |
| `classify()`, `buildReasoning()`, `resolveDocStatus()` | Pure functions, no side-effects |
| `LS`, `SCHEMA_VERSION`, `lsGet`, `lsSet`, `copyText` | Storage helpers |
| React components | `ProgressBar` → `LandingScreen` → `ClassifyScreen` (CDS gate + Q1–Q8) → `ResultsScreen` → `ChecklistScreen` → `BuildScreen` |
| `PHASE_ORDER` | Module-scope constant (not inside `App`) |
| `App` root + `ReactDOM.createRoot` | |

## Classification engine

### Pre-question: CDS Gate
Before Q1, `ClassifyScreen` shows the CDS non-device gate. If the user confirms all 4 criteria, they see a "CDS Non-Device — No FDA Regulation" result screen with no further questions. Otherwise (No / Unsure) they proceed to Q1–Q8.

### `classify(answers)`
Additive scoring across 8 questions, 3 axes (fda/mdr/iec), then maps raw scores to classes:

- **FDA**: ≤1 → I (Wellness), ≤3 → I-Exempt, ≤8 → II (510k), 9+ → III (PMA)
- **MDR**: ≤2 → I, ≤6 → IIa, ≤11 → IIb, 12+ → III
- **IEC 62304**: ≤1 → A, ≤3 → B, 4+ → C

**Hard overrides** (applied before mapping):
- `q5 === 'controls'` (hardware control) → forces `fda≥14, mdr≥14, iec≥4` → always Class III / IEC-C
- `q1 === 'treat' && q3 === 'autonomous'` → forces `fda≥9, mdr≥9` → FDA-III minimum
- **Locked-AI diagnostic modifier**: `q3=support && q6=ai_locked && q8=predicate && q5≠controls` → caps `fda` at 8 (Class II max). Every locked-AI diagnostic device authorized by FDA in 2024 was Class II (510k or De Novo), not PMA.

**Q8 scoring note:** `q8=predicate` carries `fda: 0` (zero). A predicate reduces regulatory risk — it must not add score.

The classification result includes `isAdaptiveAI: answers.q6 === 'ai_adaptive'` which is used by `resolveDocStatus` to show the PCCP document.

### `resolveDocStatus(docId, classification)`
Takes the highest level across FDA/MDR/IEC codes from `DOC_MATRIX`. Special case: `docId === 'pccp'` returns `'required'` only when `classification.isAdaptiveAI === true`.

`buildReasoning()` returns **plain text only** — no HTML tags. Do not introduce `<strong>` or any HTML into its output; the result is rendered as a React text node, not via `dangerouslySetInnerHTML`.

## Document sections & `outputTemplate`

Each `DOCUMENTS[n].sections[m]` has an `outputTemplate: (rawText) => formattedMarkdown` function. Key ones:

- **SRS** (`srs-functional`): Each line → `**SRS-F-NNN:** The system shall ...`
- **FMEA** (`risk-mgmt` / `fmea` section): Raw value is **JSON** (`JSON.stringify(rows[])`), not plain text. `outputTemplate` parses JSON and renders a Markdown table with auto-calculated RPN (`severity × probability` — see FMEA section below).
- **SOUP** (`soup-list`): Parses `name@version (source)` lines into a Markdown table.
- **Traceability** (`traceability`): Comma-separated IDs per line → matrix rows.

`outputTemplate` functions must return Markdown strings only — never HTML. Section previews render inside `<pre>` (text node), not via `dangerouslySetInnerHTML`.

## FMEA special handling — `FMEATable` component

**Risk model: ISO 14971:2019 — S × P only. Detection is NOT an ISO 14971 parameter.**

The `risk-mgmt` document's `fmea` section uses `FMEATable`. Data is stored as `JSON.stringify(rows)` where each row has:

```js
{ id, failureMode, hazardousSituation, effect, severity, probability, mitigation }
```

**No `occurrence` or `detection` fields.** If you see old rows with `occurrence`/`detection`, they will still render — `probability` falls back to `|| 3` and the old fields are ignored.

**RPN = Severity × Probability** (max 100). Badge colours:
- Green (rpn-low): RPN < 15 — Acceptable
- Amber (rpn-mid): RPN 15–39 — ALARP (reduce as far as reasonably practicable)
- Red (rpn-high): RPN ≥ 40 — Unacceptable (mandatory risk control before release)

The table has a **Hazardous Situation** column (between Failure Mode and Effect) and a **Risk Acceptability** column (between RPN and Mitigation), per ISO 14971 §5.4.

The `risk-mgmt` document also has a **Risk Management Plan** section (§0) that must be filled before the FMEA, per ISO 14971 §4.4.

## Documents (14 total)

| ID | Title | Standard | Notes |
|---|---|---|---|
| `intended-use` | Intended Use Statement | FDA 21 CFR 801 / MDR Annex I §23 | |
| `srs` | Software Requirements Specification | IEC 62304 §5.2 | |
| `sds` | Software Design Specification | IEC 62304 §5.3 | |
| `risk-mgmt` | Risk Management File (FMEA) | ISO 14971:2019 | Includes Risk Mgmt Plan §0 |
| `vv-plan` | Verification & Validation Plan | IEC 62304 §5.7 | |
| `cybersecurity` | Cybersecurity Threat Model | FDA Cyber Guidance 2023 / STRIDE | Required for Class I connected devices too |
| `usability` | Usability Engineering Summary | IEC 62366-1:2015 | |
| `soup-list` | SOUP / COTS Components List | IEC 62304 §8.1 | |
| `traceability` | Traceability Matrix | IEC 62304 §5.5.4 | |
| `ifu-labeling` | Instructions for Use (IFU) | MDR Annex I §23 / 21 CFR 801 | |
| `sdp` | Software Development Plan | IEC 62304 §4.4 | |
| `cer` | Clinical Evaluation Report (CER) | MDR Article 61 / MDCG 2020-6 | Required for all MDR classes |
| `pms-plan` | Post-Market Surveillance Plan | MDR Article 83 / FDA 21 CFR 803 | |
| `pccp` | Predetermined Change Control Plan | FDA AI/ML Action Plan 2024 | **Only shown for adaptive AI** (`q6=ai_adaptive`) |

## State & localStorage

All state lives in `App`. The `LS` constant defines all keys — never call `localStorage` directly.

| `LS` key | localStorage key | Type | Notes |
|---|---|---|---|
| `LS.ANSWERS` | `samd_answers` | `{q1..q8}` | Written on every answer change |
| `LS.CLASS` | `samd_class` | classification object + `version` field | Includes `version: SCHEMA_VERSION` — stale versions are discarded on load |
| `LS.PHASE` | `samd_phase` | string | `'landing'|'classify'|'results'|'checklist'|'build'` |
| `LS.ACTIVE_DOC` | `samd_active_doc` | string | Active document ID |
| `LS.DOCS` | `samd_docs` | `{docId: {sectionId: string}}` | **Debounced 300ms** |

`SCHEMA_VERSION = 2`. When loading `samd_class`, if `stored.version !== SCHEMA_VERSION`, the stored classification is discarded and the user must reclassify.

`lsGet` / `lsSet` wrap `JSON.parse` / `JSON.stringify`. `lsClear()` removes all `LS` keys including `ACTIVE_DOC` and `DOCS`.

## Screen flow & navigation

```
Landing → [CDS Gate → CDS Result (exit)] → Q1–Q8 → Results → Checklist → Build
```

`PHASE_ORDER = { landing:0, classify:1, results:2, checklist:3, build:4 }` is a **module-level constant** (not inside `App`).

- Navigation direction tracked in `navDir` (`'forward'|'backward'`). Use `goTo(target, dir?)` — never `setPhase` directly.
- `animClass` derived from `navDir`, passed as prop to every screen.
- Completed progress bar steps are `<button>` elements with `aria-label` (not `<div>`).

## Accessibility

- Global `:focus-visible` provides keyboard focus outlines. Do not add `outline: none` without a replacement.
- `FMEATable` inputs/selects use `:focus-visible` rings (not `outline: none`).
- `QuestionCard` option buttons use `role="radio"` + `aria-checked`. The options wrapper uses `role="radiogroup"` + `aria-labelledby` pointing to the question text.
- All screens have an `<h1>` (visually hidden with `.sr-only` where needed). DocEditor title uses `<h2>`.
- Section textareas have `<label>` + `aria-labelledby` associations.
- DocNav active item has `aria-current="page"`.
- `.sr-only` utility class is defined in the CSS.

## Clipboard at `file://`

`copyText(text)` tries `navigator.clipboard.writeText()` first, falls back to `fallbackCopy(text)` (hidden textarea + `execCommand`). Always use `copyText` — never call the clipboard API directly.

## Scenarios

`SCENARIOS` (4 entries) each have `answers` (pre-filled Q&A) and `docData` (pre-filled section content). Each has a `tagColor` (`'green'|'gold'|'red'`) for `.risk-pill-{color}` CSS on the landing card.

## Design system

**Tokens** — all colours are CSS custom properties in `:root`. Status palette: `--green / --gold / --red` with matching `-bg` and `-border` variants.

**Class sets to know:**
- `.risk-pill / .risk-pill-{green|gold|red}` — scenario risk tags
- `.doc-status-badge.{required|recommended|na}` — document requirement status
- `.accept-ok / .accept-alarp / .accept-unacceptable` — FMEA risk acceptability badges
- `.rpn-badge.{rpn-low|rpn-mid|rpn-high}` — FMEA RPN score badges
- `.btn-next` — forward navigation
- `.btn-export` — copy/export actions
- `.sr-only` — screen-reader-only text
- `.anim-in` / `.anim-in-reverse` — screen transition animations

## Regulatory accuracy — do not change without specialist review

- FDA score thresholds and MDR Rule 11 brackets are calibrated to current guidance.
- `q5 === 'controls'` hard override is mandatory — hardware-controlling SaMD is always Class III.
- **FMEA risk model is S×P (ISO 14971:2019). Do not reintroduce Detection (D) as a risk parameter.** The automotive RPN formula S×O×D does not conform to ISO 14971.
- **CDS gate criteria** reflect FDA 21st Century Cures Act guidance (Jan 2026). The four criteria are stored in `CDS_CRITERIA` array — do not modify without checking current FDA CDS guidance.
- **Locked-AI cap** (`fda = Math.min(fda, 8)` for advisory+locked+predicate) is based on FDA 2024 precedent. Remove only if FDA issues PMA-class guidance for De Novo predicates.
