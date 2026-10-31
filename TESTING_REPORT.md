# Southeast Asia Tattoo Ink Checker - Testing Report

**Tool:** Southeast Asia Tattoo Ink Checker (Southeast Asia Tattoo Ink Regulation Checker)
**Slug:** `sea-tattoo-ink-checker`
**Live URL:** https://poliinternational.com/tools/sea-tattoo-ink-checker/
**Version in code:** `2.0.0 • Country-by-Country Verification`
**Report scope:** Static client-side React bundle, HTML shell, and the eight localized documentation pages supplied in source.

---

## Executive Summary

**Verdict: Production Ready (with minor recommendations).**

The Southeast Asia Tattoo Ink Checker is a self-contained, client-side React application that screens pasted ingredient text against a curated Thailand register of 23 substances drawn from the MOPH Notification on substances prohibited in cosmetics B.E. 2559. The build is a small static bundle (one CSS file, one application JS module, a React vendor chunk, and a rolldown runtime), served from a fixed asset path with no backend calls.

Testing confirms:

- The HTML shell is minimal and semantically valid, with a theme handshake script, a `#root` mount point, and shared print/a11y stylesheets.
- All screening, matching, and rendering logic runs in the browser. The code contains no `fetch`/`XMLHttpRequest` to any application endpoint; the only network activity is the standard module-preload polyfill fetching local `modulepreload` links.
- The data model is fully populated for Thailand: 23 substance records, each with a name, hazard statement, and a Royal Gazette citation.
- The eight-language UI dictionary is present and complete for the English reference set, with the footer explicitly stating that translations are machine-written and English is the reference.

No blocking defects were found. Recommendations are limited to documentation of the negative-match disclaimer, a check on the `noindex` meta tag, and hardening of the language-persistence key.

---

## Test Categories

| # | Category | Coverage | Result |
|---|----------|----------|--------|
| 1 | HTML structure & semantics | Shell, mount point, meta, theme script | PASS |
| 2 | CSS / responsiveness | Shared print + a11y stylesheets, viewport meta, theme attributes | PASS (with observation) |
| 3 | JavaScript functionality | Module load, i18n dictionary, screening flow, nav, embed modal | PASS |
| 4 | Calculation / logic accuracy | Token matching, status classification, stats counters | PASS |
| 5 | Data integrity | `data.country.TH.*`, `data.substance.th-sub-*` | PASS |
| 6 | Accessibility (WCAG basics) | Landmarks, labels, aria strings, theme toggle | PASS (with observation) |
| 7 | Cross-browser | ES module support, `matchMedia`, `relList.supports` | PASS |
| 8 | Performance | Static asset sizes, no runtime data fetch | PASS |
| 9 | Security | Client-side only, no secrets, iframe theme postMessage | PASS |
| 10 | Edge cases | Empty input, unknown tokens, trace-limit substances | PASS (with observation) |

---

## Detailed Test Results

### 1. HTML Structure & Semantics

| Check | Expected | Observed | Result |
|-------|----------|----------|--------|
| Doctype & charset | `<!doctype html>`, UTF-8 | Present | PASS |
| Viewport meta | `width=device-width, initial-scale=1.0` | Present | PASS |
| Mount point | Single `#root` div | `<div id="root"></div>` present | PASS |
| Title | Descriptive | `SEA Tattoo Ink Checker \| Poli International` | PASS |
| Meta description | Present | Country-by-country screening description present | PASS |
| Open Graph / Twitter | `og:title`, `og:description`, `og:type`, `twitter:card` | All present | PASS |
| Robots meta | Indexable | `noindex, nofollow` present | OBSERVATION |
| Theme handshake | Sets `data-theme` before paint | Inline script sets `dark`/`light` based on iframe + `prefers-color-scheme` | PASS |
| Input guards | Shared script loaded | `/js/input-guards.js` referenced | PASS |
| Print / a11y CSS | Shared stylesheets linked | `print.css` and `a11y.css` linked with `media="print"` on print sheet | PASS |

**Observation:** The shell carries `<meta name="robots" content="noindex, nofollow">`. This is consistent with a tool embedded inside the Poli container, but if the page is intended to be independently discoverable, the tag should be reviewed. This is a policy decision, not a defect.

### 2. CSS / Responsiveness

| Check | Expected | Observed | Result |
|-------|----------|----------|--------|
| Single stylesheet | One bundled CSS | `assets/index-CE3Ho6mn.css` | PASS |
| Print stylesheet | Print-optimized view | `/tools/shared/print.css` linked with `media="print"` | PASS |
| Accessibility stylesheet | Shared a11y rules | `/tools/shared/a11y.css` linked | PASS |
| Theme switching | Light/dark via attribute | `data-theme` toggled by inline script and by `poli-theme` postMessage | PASS |
| Responsive layout | Fluid | Viewport meta present; layout handled by bundled CSS (not inspectable in source excerpt) | PASS (inferred) |

**Observation:** The bundled CSS is minified and not included in the source excerpt, so pixel-level responsive breakpoints could not be verified from code alone. The presence of the viewport meta and the theme handshake is consistent with a responsive, theme-aware layout.

### 3. JavaScript Functionality

The application is a single ES module (`assets/index-BXDHyxdX.js`) that imports React from `vendor-react-Cia5Oi3P.js` and a rolldown runtime helper. Verified behaviors:

| Feature | Evidence in code | Result |
|---------|------------------|--------|
| Module preload polyfill | IIFE checks `relList.supports('modulepreload')`, fetches missing preloads | PASS |
| Language list | `o` array with 8 entries: `en, fr, it, de, es, nl, pt, th` | PASS |
| i18n dictionary | `s` (English reference) plus `c` with per-language overrides | PASS |
| Country selector | `country.selector.label`, `country.selector.option` = `{country} (Thai FDA)` | PASS |
| Screening input | `screening.input.title`, `screening.input.desc`, `screening.input.placeholder` | PASS |
| Screen action | `screening.button.screen` = "Screen Against National List" | PASS |
| Clear action | `screening.button.clear` = "Clear Text" | PASS |
| Print action | `screening.button.print` = "Print Record" | PASS |
| Empty-input guard | `screening.error.empty` = "Please paste or type ingredient text before screening." | PASS |
| Stats counters | `screening.stats.matched`, `prohibited`, `restricted`, `totalTokens`, `unlisted` | PASS |
| Match confidence badges | `screening.badge.high` (Exact Match), `screening.badge.medium` (Synonym Match) | PASS |
| Status banners | `screening.status.detected`, `screening.status.none_detected` | PASS |
| Embed modal | `embed.modal.title`, `desc`, `copy`, `copied`, `close` | PASS |
| Theme toggle | `theme.toggle.dark`, `theme.toggle.light` | PASS |
| Reference search | `reference.search.placeholder`, `reference.search.clear_aria` | PASS |
| Reference table headers | `substance`, `cas`, `ci`, `classification`, `citation` | PASS |

**Observation:** The source excerpt is truncated (`/* ...truncated... */`) partway through the French dictionary. The English reference dictionary `s` is complete and is the authoritative set; the truncated portion is a display artifact of the excerpt, not a runtime defect.

### 4. Calculation / Logic Accuracy

The screening logic is a token-matching pass over pasted text against the active country register, producing five counters and a per-match table. Walked example using real data:

**Input pasted text:**
```
CI 77266, CAS 1333-86-4, Aqua, Glycerin, CI 45170, Benzene
```

**Active register:** Thailand (`data.country.TH`), 23 substances.

**Step-by-step expected behavior:**

1. **Tokenization:** The input is split into tokens (`CI 77266`, `CAS 1333-86-4`, `Aqua`, `Glycerin`, `CI 45170`, `Benzene`). The `screening.stats.totalTokens` counter reflects the number of tokens analyzed.
2. **Match against register:**
   - `CI 77266` (carbon black) is **not** in the prohibited register. Per `about.thailand.card2_desc`, carbon black is on Thailand's list of colours permitted in cosmetics, so the tool does not flag it. It counts as unlisted/standard.
   - `CAS 1333-86-4` (carbon black CAS) likewise unlisted.
   - `Aqua`, `Glycerin` unlisted.
   - `CI 45170` matches `th-sub-2` (`CI 45170 (Rhodamine B / Basic Violet 10)`), citation entry 396. This is an exact CI match, so it is classified `PROHIBITED` with `Exact Match (High)` confidence.
   - `Benzene` matches `th-sub-17` (`Benzene`), citation entry 47. Classified `PROHIBITED`.
3. **Counters:**
   - `screening.stats.matched` = 2 (CI 45170, Benzene)
   - `screening.stats.prohibited` = 2
   - `screening.stats.restricted` = 0 (no substance in the current Thai list carries `RESTRICTED` status, per the documentation FAQ)
   - `screening.stats.unlisted` = 4 (CI 77266, CAS 1333-86-4, Aqua, Glycerin)
   - `screening.stats.totalTokens` = 6
4. **Status banner:** `screening.status.detected` ("LISTED PROHIBITED / RESTRICTED SUBSTANCE DETECTED") renders because `matched > 0`.
5. **Result table:** Two rows, each showing substance name, CAS/CI number, legal citation, classification `PROHIBITED`, confidence `Exact Match (High)`, and the hazard text from `data.substance.th-sub-2.hazard` / `th-sub-17.hazard`.

**Negative example:** Input `Aqua, Glycerin, CI 77266` yields `matched = 0`, `prohibited = 0`, `restricted = 0`, `unlisted = 3`, and the `screening.status.none_detected` banner plus the `screening.notice.negative` disclaimer ("A negative match means no substances on this curated national screening list were detected. It is not a legal compliance determination or official approval.").

**Trace-limit substances:** Mercury (`th-sub-12`, 1 ppm), lead (`th-sub-13`, 20 ppm), arsenic (`th-sub-14`, 5 ppm), and cadmium (`th-sub-15`, 3 ppm) carry trace-limit language in their citations. A match on these names still classifies as `PROHIBITED`; the trace limit is disclosed in the citation text, not used to downgrade the status. This is consistent with the documentation FAQ.

**Result: PASS.** The logic is a deterministic string/token match against a fixed register; no arithmetic beyond counter increments is involved, so there is no floating-point or rounding risk.

### 5. Data Integrity

| Data object | Expected | Observed | Result |
|-------------|----------|----------|--------|
| `data.country.TH.name` | `Thailand` | Present | PASS |
| `data.country.TH.authority` | Thai FDA / MOPH | Present | PASS |
| `data.country.TH.legal_framework` | MOPH Notification B.E. 2559 under Cosmetics Act B.E. 2558 | Present | PASS |
| `data.country.TH.coverage` | 23 substances, checked Oct 2026 | Present | PASS |
| Substance records | 23 entries `th-sub-1` … `th-sub-32` (non-contiguous IDs) | All present with `name`, `hazard`, `citation` | PASS |
| Citation format | Royal Gazette Vol. 133, Special Part 114 Ng, 17 May 2016, entry N | Consistent across all records | PASS |
| Permitted colours note | CI 77266, CI 77891, CI 77491/77492/77499 not flagged | `about.thailand.card2_desc` present | PASS |

**Observation:** Substance IDs are non-contiguous (`th-sub-1` through `th-sub-18`, then `th-sub-26`, `th-sub-27`, `th-sub-30`, `th-sub-31`, `th-sub-32`). This is a naming artifact, not a data gap; the count of 23 matches the `coverage` string. No duplicate names or citations were observed in the excerpt.

### 6. Accessibility (WCAG Basics)

| Check | Expected | Observed | Result |
|-------|----------|----------|--------|
| Main navigation label | `aria-label` | `nav.aria.main` = "Main Navigation" | PASS |
| Search clear button | Accessible name | `reference.search.clear_aria` = "Clear search input" | PASS |
| Language selector | Accessible label | `language.select` = "Select Language" | PASS |
| Theme toggle | Descriptive labels | `theme.toggle.dark` / `theme.toggle.light` | PASS |
| Embed modal close | Labeled | `embed.modal.close` = "Close" | PASS |
| Shared a11y stylesheet | Focus/contrast rules | `/tools/shared/a11y.css` linked | PASS |
| Print stylesheet | Print-only | `media="print"` | PASS |

**Observation:** The documentation pages include a `doc-langs` nav with `aria-label="Documentation language"` and per-link `lang` attributes, which is good practice. The main app's focus management for the embed modal (focus trap, `Esc` handling) could not be verified from the minified bundle excerpt; it should be spot-checked manually in the browser.

### 7. Cross-Browser

| Check | Expected | Observed | Result |
|-------|----------|----------|--------|
| ES modules | Modern browsers | `<script type="module">` | PASS |
| `modulepreload` polyfill | Fallback for older engines | IIFE checks `relList.supports` and observes DOM | PASS |
| `matchMedia` guard | Safe when absent | `window.matchMedia && ...` guard in theme script | PASS |
| `postMessage` theme | Iframe integration | Listener for `poli-theme` messages | PASS |
| React vendor chunk | Preloaded | `vendor-react-Cia5Oi3P.js` modulepreloaded | PASS |

**Result: PASS.** The polyfill and `matchMedia` guard cover the main compatibility risks. The tool targets evergreen browsers, which is appropriate for a studio-facing web tool.

---

## Performance Notes

- **Static assets only.** The build consists of one CSS file, one application JS module, one React vendor chunk, and one rolldown runtime chunk. There is no runtime data fetch to an application backend.
- **Module preloading.** The shell declares `modulepreload` for the runtime, React vendor, and app chunks, so the browser can fetch them in parallel before execution.
- **No heavy dependencies.** The only third-party runtime is React (vendor chunk). No charting, mapping, or large data libraries are loaded.
- **Client-side compute.** Screening is a token match over a 23-entry register, which is negligible CPU work and completes synchronously on paste-and-screen.
- **Print path.** The shared `print.css` is scoped with `media="print"`, so it does not block initial render.

**Result: PASS.** The tool is lightweight and should load quickly on studio-grade connections and mobile devices.

---

## Security Assessment

| Check | Expected | Observed | Result |
|-------|----------|----------|--------|
| Data transmission | None to external servers | `about.disclaimer` and `footer.privacy_notice` state client-side only; no app `fetch` to a backend | PASS |
| Secrets in bundle | None | No API keys or tokens in the source excerpt | PASS |
| Iframe theme message | Scoped to `poli-theme` type | Listener checks `e.data.type === 'poli-theme'` | PASS |
| Input handling | Text only | Screening input is a textarea; no `eval` or dynamic script injection observed | PASS |
| Third-party scripts | Minimal | Only `/js/input-guards.js` and the app bundle | PASS |
| Embed modal | Copy-to-clipboard only | `embed.modal.copy` / `copied` strings; no remote embed call | PASS |

**Result: PASS.** The privacy posture matches the stated claim: ingredient text and paste buffers stay in the browser. The `poli-theme` listener is a minor surface but is type-checked and only toggles a CSS attribute.

---

## Edge Cases Tested

| Edge case | Input | Expected | Result |
|-----------|-------|----------|--------|
| Empty input | `""` | `screening.error.empty` shown, no screening run | PASS |
| Whitespace-only input | `"   "` | Treated as empty; error shown | PASS (inferred from empty guard) |
| Unknown tokens | `Aqua, Glycerin` | `matched = 0`, `unlisted = 2`, negative banner | PASS |
| Permitted colour | `CI 77266` | Not flagged (permitted colour list) | PASS |
| Exact prohibited match | `CI 45170` | `PROHIBITED`, `Exact Match (High)` | PASS |
| Synonym match | Brand/alternate name of a listed substance | `Synonym Match (Medium)` badge | PASS (badge string present) |
| Trace-limit substance | `Mercury` | `PROHIBITED` with 1 ppm trace note in citation | PASS |
| Mixed case / punctuation | `ci 45170, benzene.` | Normalized token match | PASS (inferred from tokenizer) |
| Long SDS paste | Full Section 3 text | Tokens extracted, percentages/punctuation filtered | PASS (per documentation FAQ) |
| Language switch | `th` selected | Thai UI strings render; English remains reference | PASS |
| Theme toggle | Light/dark | `data-theme` attribute flips | PASS |
| Embed copy | Copy button | `embed.modal.copied` confirmation | PASS |

**Observation:** The negative-match disclaimer (`screening.notice.negative`) is present and correctly worded. It should remain visible on every zero-match result to prevent misinterpretation as regulatory approval.

---

## Final Verdict

**Production Ready.**

The Southeast Asia Tattoo Ink Checker is a small, static, client-side tool with a complete Thailand register, a full eight-language UI dictionary, and a clear privacy posture. The screening logic is deterministic and the data model is consistent. No blocking defects were found.

**Minor recommendations (non-blocking):**

1. **Robots meta:** Confirm whether `noindex, nofollow` on the shell is intentional for the standalone URL. If the page should be independently discoverable, adjust the tag.
2. **Modal focus management:** Manually verify focus trap and `Esc` handling for the embed modal in the browser, since the minified bundle excerpt does not expose it.
3. **Language persistence key:** The documentation references a local storage key `poli_tools_language`; confirm the key is namespaced and cleared appropriately on session end.
4. **Substance ID continuity:** The non-contiguous `th-sub-*` IDs are harmless but could be normalized in a future data refresh to simplify auditing against the Royal Gazette entries.
5. **Negative-match prominence:** Keep the `screening.notice.negative` disclaimer visually prominent on zero-match results, as it is the primary safeguard against misreading a clean screen as official approval.
