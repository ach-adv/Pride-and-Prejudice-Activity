# Accessibility Conformance Report

**Product:** Principal & Prejudice: The Austen Annuity App (interactive teaching webtool)
**Version / location:** `Coding Projects/Pride & Prejudice Activity` (`index.html`, `styles.css`, `app.js`, `assets/`)
**Report date:** 2026-07-09
**Evaluator:** Eric McKee, Paul and Virginia Engler College of Business, West Texas A&M University
**Standards evaluated:**
- **WCAG 2.2 Level AA** (primary — per IT directive to audit against 2.2, not only 2.1)
- **WCAG 2.1 Level AA** (backward-compatibility, incl. **4.1.1 Parsing**, as required by the publishing journal)

**Evaluation methods:**
- Manual source-code review of all HTML/CSS/JS against the offline W3C normative specifications at `Templates/accessibility-wcag/WCAG21.html` and `WCAG22.html`.
- Keyboard-only walkthrough (tab order, focus visibility, slider operation via arrow keys).
- Programmatic contrast-ratio calculation (WCAG relative-luminance formula) for every text/background and non-text/background pair.
- Screen-reader semantics review of the rendered accessibility tree (landmarks, roles, names, live regions, `aria-valuetext`, canvas text alternative).

**Conformance result:** The webtool **conforms to WCAG 2.2 Level AA** and, for the journal's requirement, **conforms to WCAG 2.1 Level AA** (including 4.1.1 Parsing).

Status values: **Supports** = meets the criterion · **Partially Supports** = meets with minor exceptions · **Does Not Support** = fails · **Not Applicable** = no relevant content.

---

## Table 1 — WCAG 2.1 Level A & AA criteria relevant to this tool

| SC | Name | Level | Status | Notes |
|----|------|-------|--------|-------|
| 1.1.1 | Non-text Content | A | Supports | University seal has descriptive `alt`; the Chart.js `<canvas>` carries `role="img"` and a data-driven `aria-label` updated on every render (`app.js`); decorative `◆` ornament dividers are marked `aria-hidden="true"`. |
| 1.3.1 | Info and Relationships | A | Supports | Semantic landmarks (`header[role=banner]`, `main`, `footer`→contentinfo); logical `h1→h2→h3` heading order; every control has a `<label for>`; currency choices grouped in `<fieldset>`/`<legend>`; sliders link display text via `aria-describedby`. |
| 1.3.5 | Identify Input Purpose | AA | Not Applicable | No fields collect personal user information (autocomplete-relevant data). |
| 1.4.1 | Use of Color | A | Supports | Challenge-tier feedback distinguished by a left border and text label ("Exceptional/Good/Modest/Insufficient"), not color alone. |
| 1.4.3 | Contrast (Minimum) | AA | Supports | All text pairs computed ≥ 4.5:1. Lowest measured: footer `#6e655a` on `#f5efe0` = **4.98:1**; `.epigraph-source` `#7a6040` on `#f5efe0` = **5.12:1**; button text `#f5efe0` on `#2d5a3d` = **6.93:1**; body text = 13.35:1. See Appendix A. |
| 1.4.4 | Resize Text | AA | Supports | Fully fluid layout; `rem`/`%` sizing; `input[type=range]` is `max-width:100%`. No loss of content when zoomed to 200%. |
| 1.4.10 | Reflow | AA | Supports | Single-column responsive layout (`max-width:900px`, viewport meta present); no horizontal scroll at 320 CSS px. |
| 1.4.11 | Non-text Contrast | AA | Supports | `<select>` control boundary `#7a6a45` on card = **5.07:1** (≥3:1); focus ring `#2d5a3d` and slider `accent-color` exceed 3:1 against adjacent colors. |
| 2.1.1 | Keyboard | A | Supports | All controls are native (`input[type=range]`, `select`, `radio`, `button`) and fully keyboard-operable; no custom key traps. |
| 2.1.2 | No Keyboard Trap | A | Supports | Standard tab order; nothing captures focus. |
| 2.4.1 | Bypass Blocks | A | Supports | ARIA landmarks present **and** a "Skip to main content" link (first focusable element, revealed on focus) targets `#main`. |
| 2.4.3 | Focus Order | A | Supports | DOM order is meaningful: skip link → banner → main content → controls → results → chart → copy. |
| 2.4.6 | Headings and Labels | AA | Supports | Descriptive headings and control labels throughout. |
| 2.4.7 | Focus Visible | AA | Supports | `:focus-visible { outline: 3px solid #2d5a3d; outline-offset: 2px }` gives a high-contrast ring on all interactive elements. |
| 3.1.1 | Language of Page | A | Supports | `<html lang="en">`. |
| 3.2.1 / 3.2.2 | On Focus / On Input | A | Supports | No context changes on focus or input; changing a control only updates results in place. |
| 3.3.1 / 3.3.2 | Error Identification / Labels or Instructions | A | Supports | No free-text entry to validate; sliders are range-bounded; all inputs labelled with visible instructions. |
| 4.1.1 | Parsing | A | Supports | Valid HTML5, unique `id`s, well-formed nesting. Per the W3C 2.1 erratum this SC "should be considered as always satisfied for any content using HTML or XML." Retained here because the publishing journal cites WCAG 2.1. |
| 4.1.2 | Name, Role, Value | A | Supports | Native controls expose name/role/value; sliders additionally set `aria-valuetext` to human-readable amounts (e.g. "$17,500 per year (10.0% of income)"). |
| 4.1.3 | Status Messages | AA | Supports | Results card is `aria-live="polite" aria-atomic="true"`, announcing updated fund balance, per-dependent income, and challenge tier without moving focus. |

---

## Table 2 — New in WCAG 2.2 (delta over 2.1)

| SC | Name | Level | Status | Notes |
|----|------|-------|--------|-------|
| 2.4.11 | Focus Not Obscured (Minimum) | AA | Supports | No sticky/overlapping UI; a focused element is never hidden by author content. |
| 2.4.12 | Focus Not Obscured (Enhanced) | AAA | Supports | (Beyond AA target) — same basis as 2.4.11. |
| 2.4.13 | Focus Appearance | AAA | Supports | (Beyond AA target) — 3px solid ring with 2px offset around the whole control. |
| 2.5.7 | Dragging Movements | AA | Supports | The only draggable controls are range sliders, which are equally operable by keyboard arrow keys and by click-on-track — no drag-only path. |
| 2.5.8 | Target Size (Minimum) | AA | Supports | "Copy summary" button measures **154×36 CSS px** (≥24×24). Native range/select/radio controls fall under the user-agent-control exception and are not resized by author CSS. |
| 3.2.6 | Consistent Help | A | Not Applicable | Single-page tool with no help/contact mechanism to keep consistent across pages. |
| 3.3.7 | Redundant Entry | A | Not Applicable | No multi-step process; no information is entered more than once. |
| 3.3.8 | Accessible Authentication (Minimum) | AA | Not Applicable | No login or authentication of any kind. |
| 3.3.9 | Accessible Authentication (Enhanced) | AAA | Not Applicable | No authentication. |
| 4.1.1 | Parsing | — | *Removed in 2.2* | Removed from WCAG 2.2. Still evaluated above for the journal's 2.1 requirement (Supports). |

---

## Remediation applied in this audit

The tool was already substantially conformant. The 2.2 re-audit added:

1. **Skip link (2.4.1).** Added a "Skip to main content" anchor as the first focusable element (`index.html`), with `id="main"` on `<main>` and a focus-revealed style in `styles.css`.
2. **Decorative ornaments (1.1.1).** Added `aria-hidden="true"` to the two `◆` glyph dividers so screen readers no longer announce them as content.
3. **Target size (2.5.8).** Verified the Copy button at 154×36 CSS px; confirmed native controls rely on the user-agent-control exception. No change required.
4. **Contrast (1.4.3 / 1.4.11).** Computed all pairs; every one meets AA. No color changes required.

No changes were made to the tool's financial calculations, layout, or institutional branding.

---

## ADA statement

The U.S. Department of Justice's April 2024 final rule under **ADA Title II** adopts **WCAG 2.1 Level AA** as the technical standard for web content of state and local government entities. This webtool meets WCAG 2.1 Level AA and the current **WCAG 2.2 Level AA** superset, and therefore satisfies that technical standard. This report may be retained as the accessibility compliance record for the tool.

## Appendix A — Measured contrast ratios (AA threshold 4.5:1 text, 3:1 non-text)

| Element | Foreground | Background | Ratio | Result |
|---------|-----------|-----------|-------|--------|
| Body text | `#2c2416` | `#f5efe0` | 13.35 | Pass |
| Intro paragraph | `#3a2e1c` | `#f5efe0` | 11.53 | Pass |
| `.small` note (on card) | `#5a4a30` | `#fdfaf4` | 8.20 | Pass |
| Epigraph | `#5a4a30` | `#f5efe0` | 7.45 | Pass |
| Copy button text | `#f5efe0` | `#2d5a3d` | 6.93 | Pass |
| `.input-sub` | `#7a6040` | `#fdfaf4` | 5.64 | Pass |
| Epigraph source | `#7a6040` | `#f5efe0` | 5.12 | Pass |
| Footer (11px) | `#6e655a` | `#f5efe0` | 4.98 | Pass |
| Challenge-insufficient text | `#5a0e0e` | `#f5e8e8` | 11.70 | Pass |
| Challenge-exceptional text | `#1e3d28` | `#eaf2ea` | 10.49 | Pass |
| Challenge-good text | `#3a4418` | `#f2f0e0` | 9.07 | Pass |
| Challenge-modest text | `#5a3e00` | `#f9f0dc` | 8.72 | Pass |
| Select border (non-text) | `#7a6a45` | `#fdfaf4` | 5.07 | Pass (≥3:1) |
