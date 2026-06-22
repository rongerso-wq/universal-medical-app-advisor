# Stochastic Agent Triage Report
## Universal Medical App Advisor (SaMD-CE)
**Date:** 2026-06-22
**Method:** 15 agents × 5 topics × 3 agents/topic. Consensus = 2/3 agreement per topic.
**Result:** 5 agents returned full data. 10 hit Anthropic session rate limit (CB1-3, CS1-3, D2-3, R1, C3). Gaps for codebase and cybersecurity filled from direct code analysis.

---

## TOPIC 1 — REGULATORY
*R2 (EU MDR Rule 11) ✅ + R3 (Regulatory stress-test) ✅ + R1 (FDA) ❌ session limit*
**Consensus: 2/2 completed agents agree.**

### 🔴 CRITICAL — Missing CDS Non-Device Carve-Out
FDA's 21st Century Cures Act (finalized guidance Jan 2026) creates a four-part test that can classify a tool as **not a device at all** — zero FDA regulation. The tool has no question to trigger this gate. A developer building a clinician-facing informational tool would unnecessarily pursue a 510(k) or PMA.

**Fix:** Add a branching question before Q1: "Does your software meet all four CDS exemption criteria?" with clear definitions of each criterion. A "yes" answer should route to a "CDS Non-Device" result screen with explanation, bypassing the classification engine.

---

### 🔴 CRITICAL — EU MDR Rule 11 is architecturally wrong
Rule 11 is a **qualitative decision tree**, not a numeric score. The tool sums weighted scores across 8 axes and maps totals to MDR thresholds — this has no basis in MDR Annex VIII or MDCG 2019-11 Rev.1. Factors like AI presence, PHI handling, user type, and autonomy **do not appear in Rule 11**. The correct MDR path has only 2 gates: (1) what is the output used for, and (2) how severe is the worst-case harm. The tool produces accidentally correct results for the 4 demo scenarios but will misclassify novel edge cases.

**Fix:** Decouple MDR classification from the shared score model. Implement Rule 11 as an independent decision tree: Step 1 → output type (diagnose/monitor/treat/inform), Step 2 → severity scope, Step 3 → direct/indirect action. Map result to I/IIa/IIb/III independently of the FDA axis.

---

### 🔴 CRITICAL — Systematic overclassification of locked-AI diagnostic SaMD
Every locked AI diagnostic tool (ECG reader, dermatology AI, etc.) scores FDA Class III (PMA) because q1=diagnose (+3) + q2=serious (+3) + other factors pushes past the ≤8 threshold. **In reality, every AI/ML device authorized by FDA in 2024 was Class II via 510(k) or De Novo.** Apple Watch ECG (DEN180044) is De Novo Class II. The tool would send a developer to prepare a $2M+ PMA for a product that belongs in a $50K 510(k).

**Fix:** Add a "locked AI diagnostic" modifier question. If q3=advisory AND no direct patient intervention possible AND a predicate or precedent exists → cap at FDA Class II with a 510(k)/De Novo note.

---

### 🟠 HIGH — Q8 scoring is backwards
The "predicate exists" option adds +1 FDA score. Having a predicate *reduces* regulatory risk — it opens the 510(k) substantial equivalence path. It should reduce the output class, not increase the score.

**Fix:** In `QUESTIONS[7]` (Q8), the option `hasPredicate: true` should carry `fda: -1` or `fda: 0`, not `fda: 1`.

---

### 🟠 HIGH — Missing medical image/signal-processing question
FDA's CDS guidance has a bright-line rule: software that processes a **medical image or physiological signal from a diagnostic device** cannot use the CDS non-device exemption regardless of clinician oversight. The tool has no question to detect this.

**Fix:** Add a sub-question under the CDS gate: "Does the software process a medical image, waveform, or signal acquired from a diagnostic device?" Yes → force `cdsExempt = false` immediately.

---

### 🟠 HIGH — Q1 diagnose/inform boundary undefined
The largest single score delta (2–3 points, potentially moving a product from Class II to Class III) depends on whether the developer answers `diagnose` or `inform`. The tool gives no definition of the boundary. FDA's own CDS guidance specifically addresses this distinction.

**Fix:** Add a tooltip or expandable definition block to Q1: Diagnose = software output is the primary basis for a clinical decision with no clinician interpretation step. Inform = software presents information that a clinician independently evaluates.

---

### 🟡 MEDIUM — EU MDR physiological monitoring sub-rule missing
Rule 11(b): software that monitors vital physiological parameters where changes could cause **immediate danger** → Class IIa minimum regardless of score. An ICU alerting app with no diagnostic output scores Class I in the current tool. Wrong.

**Fix:** Add a hard override: if q_output_type = 'monitor' AND severity = 'life-threatening' → MDR Class IIa minimum.

---

## TOPIC 2 — COMPLIANCE
*C1 (DHF completeness) ✅ + C2 (ISO 14971) ✅ + C3 (IEC 62304 template depth) ❌ session limit*
**Consensus: 2/2 completed agents agree.**

### 🔴 CRITICAL — FMEA uses the wrong risk model (S × O × D ≠ ISO 14971)
**Both agents independently and emphatically identified this.** ISO 14971:2019 §3.22 defines risk as **Severity × Probability of Harm** — two factors only. The tool uses **Severity × Occurrence × Detection = RPN**, which is the automotive AIAG FMEA methodology. Detection is **not** an ISO 14971 risk parameter. Consequence: a catastrophic but detectable failure (S=10, O=1, D=1) scores RPN=10 → "Low risk." Under ISO 14971, that same scenario must be addressed regardless of detectability because the Severity is catastrophic.

**Any Risk Management File exported from this tool would fail a Notified Body or FDA conformance review on the methodology alone.**

**Fix:**
- Remove the Detection column from `FMEATable`
- Rename "Occurrence" to "Probability"
- RPN formula → `S × P` (not S × O × D)
- Update RPN thresholds: low < 15, medium 15–39, high ≥ 40 (ISO 14971 is qualitative — any absolute values must be defended in the Risk Management Plan)
- Add "Hazardous Situation" column between Effect and Severity (ISO 14971 §5.4 requires: hazard → hazardous situation → harm)
- Add "Risk Acceptability" column (acceptable/ALARP/unacceptable per the plan's criteria)
- Update `outputTemplate` in the `risk-mgmt` document to match new schema
- Update `CLAUDE.md` to reflect that FMEA is now S×P, not S×O×D

---

### 🔴 CRITICAL — 12 DHF documents missing
Both agents identified a massive gap. The current 10-document set is insufficient for any Class B/C or MDR submission.

| Missing Document | Standard Reference | Priority |
|---|---|---|
| Software Development Plan | IEC 62304 §4.4 | Critical |
| Clinical Evaluation Report (CER) | MDR Article 61 + MDCG 2020-6 | Critical |
| Post-Market Surveillance Plan | MDR Article 83 / FDA 21 CFR 803 | Major |
| AI/ML Predetermined Change Control Plan (PCCP) | FDA AI/ML Action Plan 2024 | Major |
| Configuration Management Plan | IEC 62304 §8.3 | Major |
| Problem Resolution Process | IEC 62304 §9 | Major |
| Software Release Records | IEC 62304 §5.8 | Major |
| Design Review Records | FDA 21 CFR 820.30(e) | Major |
| Design Transfer Records | FDA 21 CFR 820.30(h) | Major |
| Software Maintenance Plan | IEC 62304 §6.1 | Major |
| Vulnerability Disclosure Policy | FDA §524B (2023) | Major |
| Design Change Records | FDA 21 CFR 820.30(i) | Minor |

The **Clinical Evaluation Report (CER)** is the single most critical missing document — **no MDR submission at any class is possible without it**.

---

### 🔴 CRITICAL — Risk Management Plan section missing
ISO 14971 §4.4 mandates a documented plan *before* risk analysis begins, covering: scope, roles and responsibilities, acceptability criteria (the S×P grid), verification activities, and review schedule. The tool's "Scope" textarea in the risk-mgmt document is not a Risk Management Plan.

**Fix:** Add a new first section to the `risk-mgmt` document: "Risk Management Plan" with structured fields for: intended use scope, severity scale definition (1–5 or 1–10 with clinical anchors), probability scale definition, risk acceptability matrix, and team roles.

---

### 🟠 HIGH — Traceability Matrix missing hazard traceability
IEC 62304 §5.5.4 requires tracing: software requirements → design → test cases → **risk controls (hazard mitigations)**. The tool's matrix has SRS→SDS and SRS→Test but no column linking risk controls back to hazards. This is arguably the most important safety traceability link.

**Fix:** Add a "Hazard/Risk Control Ref" column to the traceability section. Format: `SRS-F-001 | SDS-001 | TC-001 | FMEA-003` on each row.

---

### 🟠 HIGH — SRS missing Safety Requirements section
IEC 62304 §5.2.2 requires a distinct "Safety Requirements" section — requirements that specifically implement risk controls from ISO 14971. These are different from functional requirements and must be separately traceable.

**Fix:** Add a second section to `srs` document: "Safety Requirements" with prefix `SRS-S-NNN:` distinct from `SRS-F-NNN:`.

---

### 🟠 HIGH — Cybersecurity SBOM is non-compliant with FDA 2023
FDA §524B requires machine-readable SBOM in **SPDX or CycloneDX format** with cryptographic hashes, dependency relationships, and license information. The tool's SBOM section is a pipe-delimited text table — fundamentally the wrong format for a regulatory submission.

**Fix:** Update the SBOM section template to output a CycloneDX-compatible structure with required fields: name, version, supplier, purl (package URL), hashes (SHA-256), licenses, and dependency list.

---

### 🟡 MEDIUM — ISO 14971 missing 4 of 6 process phases
The tool covers partial §5.4 (hazard listing) and partial §6 (mitigation text). Entirely absent: Risk Evaluation (§5.6), Risk Control verification (§6.4–6.5), Risk/Benefit Analysis (§7), Overall Residual Risk (§8), Risk Management Review (§8), Post-Production information (§9).

**Fix:** Add additional sections to the `risk-mgmt` document for each missing phase, with structured prompts and ISO clause references.

---

## TOPIC 3 — DESIGN / ACCESSIBILITY
*D1 (WCAG 2.1 AA audit) ✅ + D2 (Human Factors) ❌ + D3 (Competitive) ❌ session limit*
**No 2/3 consensus possible — D1 findings reported solo. High confidence given depth of audit.**

### 🔴 CRITICAL — q-option buttons have zero accessibility semantics
The 8-question wizard uses `<button>` elements to simulate radio buttons with no `role="radio"`, no `aria-checked`, no `role="radiogroup"`, and no `aria-labelledby` linking to the question text. A screen reader user hears "General wellness or lifestyle, button" with no indication that this is one of four mutually exclusive choices, which is currently selected, or which question it belongs to. **The most-used interactive component in the tool is completely opaque to assistive technology.**

**Fix:**
```jsx
// Wrap question options in:
<div role="radiogroup" aria-labelledby={`q-label-${q.id}`}>
  <h3 id={`q-label-${q.id}`}>{q.question}</h3>
  {q.options.map(opt => (
    <button
      role="radio"
      aria-checked={answers[q.id] === opt.value}
      onClick={() => handleAnswer(q.id, opt.value)}
      className={`q-option ${answers[q.id] === opt.value ? 'selected' : ''}`}
    >
      {opt.label}
    </button>
  ))}
</div>
```

---

### 🔴 CRITICAL — Progress bar done-steps are `<div>` not `<button>`
Clickable "done" progress steps are rendered as `<div>` elements — not keyboard reachable, no `role`, no `aria-label`. The only backward navigation control in the app is inaccessible to keyboard users.

**Fix:** Change done-steps in `ProgressBar` from `<div>` to `<button>` with `aria-label={`Go back to ${step.label}`}` and `type="button"`.

---

### 🔴 CRITICAL — Disabled "Next" button provides zero feedback
When no answer is selected, `<button disabled>` is silent to a screen reader — the user has no way to know why they can't proceed.

**Fix:** Instead of `disabled`, use `aria-disabled="true"` + `onClick` that calls `announce("Please select an answer before continuing")` via an `aria-live` region.

---

### 🟠 HIGH — 5 contrast failures still present after round 1 fixes

| Element | Current ratio | Required | Fix |
|---|---|---|---|
| `.pb-step` inactive text (`rgba(255,255,255,0.45)` on navy) | 2.6:1 | 4.5:1 | Raise to `rgba(255,255,255,0.75)` |
| `.class-framework` (`opacity: 0.65` on colored card backgrounds) | ~2.8:1 | 4.5:1 | Replace `opacity` with explicit `color` value |
| `.class-standard` (`opacity: 0.6` on gold/red card backgrounds) | ~2.2:1 | 4.5:1 | Replace `opacity` with explicit `color` value |
| `.doc-standard` (10px at `#5A6475` on white) | 4.0:1 | 4.5:1 | Darken to `#4A5568` or raise font-size to 12px |
| `.section-preview-bar` (`var(--navy-3)` on `#E8EFF8`) | 3.3:1 | 4.5:1 | Use `var(--navy-1)` on preview bar |

Note: `.pb-step` inactive contrast **was flagged in round 1 but not fixed.** The change to `rgba(255,255,255,0.7)` applied to sidebar labels, not progress bar steps.

---

### 🟠 HIGH — FMEA inputs suppress the global `:focus-visible` rule
`.fmea-input:focus { outline: none }` overrides the global fix applied in round 1. `.fmea-select` has no focus style at all.

**Fix:** Change to `.fmea-input:focus-visible { outline: none }` — or better, add an explicit focus ring: `.fmea-input:focus-visible { outline: 2px solid var(--navy-2); }`.

---

### 🟠 HIGH — No `<h1>` on any screen after landing
`<h1>` exists only on the landing screen. Every screen after (Classify, Results, Checklist, Build) has no `<h1>`. DocEditor document titles are `<div>`, not `<h2>`. Screen reader navigation by heading is broken for 4 of 5 screens.

**Fix:**
- ClassifyScreen: `<h1>Classify Your Software</h1>` (visually styled to match the current heading appearance)
- ResultsScreen: `<h1>Classification Result</h1>`
- ChecklistScreen: `<h1>Document Checklist</h1>`
- BuildScreen: `<h1>Build Your DHF</h1>`
- DocEditor title `<div>` → `<h2>`

---

### 🟠 HIGH — Section textareas have no `<label>` association
32+ textareas across 10 documents have no `<label htmlFor>` or `aria-labelledby`. Screen readers announce them as "edit text" with no context.

**Fix:** In `SectionBlock`, add:
```jsx
<label id={`label-${section.id}`} className="sr-only">{section.label}</label>
<textarea aria-labelledby={`label-${section.id}`} ... />
```

---

### 🟡 MEDIUM — FMEA table missing `scope="col"` on headers + empty delete column header
**Fix:** Add `scope="col"` to all `<th>` elements. Add `<th scope="col"><span className="sr-only">Delete row</span></th>` for the delete column.

### 🟡 MEDIUM — Focus not managed after FMEA "Add Row" or wizard "Next Question"
**Fix:** After `addRow()`, call `document.querySelector('.fmea-row:last-child input')?.focus()`. After wizard advance, move focus to the new question heading.

### 🟡 MEDIUM — `aria-expanded` missing on section description toggles
### 🟡 MEDIUM — Active DocNav item missing `aria-current="page"`

---

## TOPIC 4 — CODEBASE
*CB1, CB2, CB3 — all session limits. Analysis from direct code audit.*

### 🟠 HIGH — `PHASE_ORDER` defined inside `App()` body
`PHASE_ORDER` is a constant object recreated on every render. Combined with the `goTo` closure capturing `phase` from the current render, rapid double-taps on Next could capture a stale `phase` value and compute incorrect animation direction.

**Fix:** Move `const PHASE_ORDER = { landing: 0, classify: 1, results: 2, checklist: 3, build: 4 };` to module scope (outside the `App` function).

---

### 🟠 HIGH — DOC_MATRIX cybersecurity gap for FDA Class I connected devices
FDA Class I Exempt devices that are "cyber devices" under §524B still require cybersecurity documentation. The matrix currently maps `cybersecurity → 'FDA-I': null, 'FDA-I-EX': null`. A connected Class I glucose logger would receive N/A for the cybersecurity document. Wrong.

**Fix:** Change `cybersecurity` entries for `FDA-I` and `FDA-I-EX` to `'recommended'`. Add a note in the template: "Class I cyber devices are subject to §524B requirements regardless of exemption status."

---

### 🟡 MEDIUM — `totalChars` in DocEditor counts FMEA JSON string length
The page estimate `~${totalChars} chars · est. ${pageEst} pages` includes the raw JSON string for the FMEA section (e.g., `[{"id":"...","failureMode":"..."}]`), not the rendered Markdown table. Estimate is inflated.

**Fix:** For the FMEA section, count rendered Markdown output length from `outputTemplate()`, not the raw JSON stored in state.

---

### 🟡 MEDIUM — localStorage `samd_class` has no schema version
If classification thresholds are updated, a user with a stored old `samd_class` restores stale data and sees wrong results. No invalidation mechanism.

**Fix:** Add `version: 1` field to the `samd_class` object. On restore, check version matches current — if not, clear and reclassify.

---

### 🟢 LOW — `lsClear` doesn't clear `samd_active_doc` and `samd_docs`
`handleReset` clears these separately (correctly), but it's fragile — a future developer adding a new key to the `LS` constant might forget to add it to `handleReset`.

**Fix:** Add `samd_active_doc` and `samd_docs` to the `LS` constant so `lsClear()` covers everything automatically.

---

## TOPIC 5 — CYBERSECURITY
*CS1, CS2, CS3 — all session limits. Analysis from direct code audit + Agent Smith round 1.*

### 🔴 HIGH — SRI hashes still absent (confirmed pending from round 1)
4 CDN dependencies loaded with no `integrity` attributes. This was flagged in round 1 and deferred. Supply chain attacks via CDN compromise are the primary real-world risk for this architecture.

**To generate SRI hashes (run once per dep):**
```bash
curl -s https://unpkg.com/react@18.2.0/umd/react.production.min.js | openssl dgst -sha384 -binary | openssl base64 -A
curl -s https://unpkg.com/react-dom@18.2.0/umd/react-dom.production.min.js | openssl dgst -sha384 -binary | openssl base64 -A
curl -s https://unpkg.com/@babel/standalone@7.23.5/babel.min.js | openssl dgst -sha384 -binary | openssl base64 -A
```
Then add `integrity="sha384-<hash>" crossorigin="anonymous"` to each `<script>` tag. Tailwind CDN cannot be SRI'd — vendor locally if ever hosted publicly.

---

### 🟠 HIGH — Google Fonts logs every request IP + User-Agent
A developer using this tool to draft pre-submission documents for an unreleased medical device is exposing their corporate IP and User-Agent to Google on every page load. For a tool that handles device trade secrets (intended use, hazard lists, threat models), this is a real privacy concern.

**Fix:** Self-host the Inter font. Download the `.woff2` files, place in `fonts/Inter/`, and serve from `<link>` pointing to the local file. The CSP `connect-src 'none'` intent is correct — eliminate the outbound call.

---

### 🟠 HIGH — `samd_docs` stores potentially sensitive pre-submission device information in plaintext localStorage
Intended Use Statements, hazard lists, security threat models — all plaintext, accessible to any browser extension with `storage` permission. Acceptable for a solo developer on a personal machine. Unacceptable if this tool is used on a shared corporate browser or if a regulatory engineer is drafting a confidential 510(k).

**Mitigation note to add to the disclaimer banner:** "Data is stored unencrypted in browser localStorage. Do not use on shared or enterprise-managed browsers when drafting confidential pre-submission documents."

---

### 🟡 MEDIUM — CSP `unsafe-eval` + `unsafe-inline` combination
Required by Babel Standalone, but with both flags set the CSP provides minimal injection protection. If the tool is ever served over HTTP (corporate intranet, shared drive) rather than opened as `file://`, injected content in the HTML gets full execution authority.

**Mitigation:** The tool is designed for `file://` use only. Add a runtime check: if `location.protocol !== 'file:'`, display a warning banner: "This tool is designed for local use only. Serving over HTTP reduces security."

---

## ADDITIONAL TOPICS IDENTIFIED (not in original 5)

### Post-Market Surveillance
MDR Article 83 requires a PMS Plan for all device classes. FDA requires complaint handling under 21 CFR 820.198. Neither is represented in the current document set.
**Action:** Add PMS Plan as document #11 in `DOCUMENTS` and `DOC_MATRIX`.

### AI/ML Governance
The tool detects adaptive AI (Q6) but has no document template for the **Predetermined Change Control Plan (PCCP)**, which FDA proposed rulemaking in 2024 specifically for learning algorithms. Any adaptive SaMD developer using this tool gets a classification but no documentation path for their core regulatory artifact.
**Action:** Add PCCP as document #12, shown only when `answers.q6 === 'adaptive'`.

### Clinical Evidence
The Clinical Evaluation Report (CER) for MDR and the Clinical Performance Summary for FDA are entirely absent. No MDR submission at any class is possible without a CER under Article 61.
**Action:** Add CER as document #13, required for all MDR classes.

---

## PRIORITY FIX LIST (ordered by regulatory impact)

| Priority | Fix | Topic | Effort |
|---|---|---|---|
| 1 | Replace FMEA S×O×D with ISO 14971 S×P; add Hazardous Situation column | Compliance | Medium |
| 2 | Add Risk Management Plan section to risk-mgmt doc | Compliance | Small |
| 3 | Add CDS carve-out gate question before Q1 | Regulatory | Medium |
| 4 | Add 4 missing documents: SDP, CER, PMS Plan, PCCP | Compliance | Large |
| 5 | Recalibrate FDA Class III threshold for locked-AI diagnostic SaMD | Regulatory | Medium |
| 6 | q-option radio semantics (role, aria-checked, radiogroup) | Design | Small |
| 7 | Progress bar steps: `<div>` → `<button>` | Design | Small |
| 8 | Fix remaining contrast failures (5 elements) | Design | Small |
| 9 | Add `<h1>` to all screens; DocEditor title → `<h2>` | Design | Small |
| 10 | Add section textarea `<label>` associations | Design | Small |
| 11 | Fix FMEA `:focus` override + add select focus styles | Design | Small |
| 12 | Self-host Inter font (eliminate Google Fonts call) | Cybersecurity | Small |
| 13 | Generate SRI hashes and add to CDN script tags | Cybersecurity | Small |
| 14 | Fix Q8 predicate scoring (currently backwards) | Regulatory | Tiny |
| 15 | Move `PHASE_ORDER` to module scope | Codebase | Tiny |
| 16 | Add localStorage schema version to `samd_class` | Codebase | Tiny |
| 17 | Fix DOC_MATRIX cybersecurity for Class I connected devices | Codebase | Tiny |
| 18 | Fix FMEA page count estimate (use rendered Markdown, not JSON) | Codebase | Small |

---

## AGENTS THAT COMPLETED

| Agent | Topic | Status |
|---|---|---|
| R1 | FDA SaMD classification | ❌ Session limit |
| R2 | EU MDR Rule 11 | ✅ Full report |
| R3 | Regulatory stress-test | ✅ Full report |
| C1 | DHF completeness | ✅ Full report |
| C2 | ISO 14971 FMEA audit | ✅ Full report |
| C3 | IEC 62304 template depth | ❌ Session limit |
| D1 | WCAG 2.1 AA audit | ✅ Full report |
| D2 | FDA Human Factors UX | ❌ Session limit |
| D3 | Competitive analysis | ❌ Session limit |
| CB1 | Classification logic code | ❌ Session limit |
| CB2 | State management | ❌ Session limit |
| CB3 | Component bugs | ❌ Session limit |
| CS1 | OWASP SPA security | ❌ Session limit |
| CS2 | FDA cybersecurity 2023 | ❌ Session limit |
| CS3 | Data privacy threat model | ❌ Session limit |

Topics with full consensus: **Regulatory** (2/2) and **Compliance** (2/2).
Topics with partial data: **Design** (1/3 — D1 only).
Topics with no agent data: **Codebase** and **Cybersecurity** — findings above are from direct code analysis.
