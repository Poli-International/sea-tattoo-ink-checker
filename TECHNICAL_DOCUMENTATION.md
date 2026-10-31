# Southeast Asia Tattoo Ink Checker - Technical Documentation

## Table of Contents

1. [Architecture Overview](#architecture-overview)
2. [Data Schemas](#data-schemas)
3. [Calculation / Logic Algorithms](#calculation--logic-algorithms)
4. [API Reference](#api-reference)
5. [Integration Guide](#integration-guide)
6. [Customization](#customization)
7. [Performance](#performance)
8. [Browser Compatibility](#browser-compatibility)
9. [Security](#security)
10. [Version History](#version-history)
11. [Support / Contact](#support--contact)

---

## Architecture Overview

### What the tool is

The Southeast Asia Tattoo Ink Checker is a client-side screening tool that compares pasted ingredient text (SDS Section 3, bottle labels, CAS numbers, Colour Index codes) against a curated list of substances prohibited in cosmetics under Thai law. Every evaluation runs in the visitor's browser. No ingredient text is transmitted to any server.

### Technology stack

- **Markup:** static HTML5 (`index.html`), single `#root` mount point.
- **Styling:** one compiled CSS bundle (`assets/index-CE3Ho6mn.css`) plus two shared stylesheets loaded from the host site: `/tools/shared/print.css` (print layout) and `/tools/shared/a11y.css` (accessibility).
- **Application logic:** a single ES module bundle (`assets/index-BXDHyxdX.js`) built with Rolldown, importing a shared runtime (`rolldown-runtime-WkwZ5CU-.js`) and React (`vendor-react-Cia5Oi3P.js`).
- **Input guards:** `/js/input-guards.js`, loaded as a classic script before the module bundle.
- **No backend, no database, no network calls for evaluation.** The only fetch traffic is the module-preload polyfill resolving `modulepreload` links.

### File structure

```
/tools/sea-tattoo-ink-checker/
├── index.html
├── assets/
│   ├── index-BXDHyxdX.js          (application bundle)
│   ├── index-CE3Ho6mn.css         (compiled styles)
│   ├── rolldown-runtime-WkwZ5CU-.js
│   └── vendor-react-Cia5Oi3P.js
├── documentation.html             (English user guide)
├── documentation-fr.html
├── documentation-de.html
├── documentation-es.html
├── documentation-it.html
├── documentation-nl.html
├── documentation-pt.html
└── documentation-th.html
```

Shared host assets referenced by `index.html`:

```
/js/input-guards.js
/tools/shared/print.css
/tools/shared/a11y.css
```

### Component / logic breakdown

1. **Theme handshake** (inline script in `index.html`). Detects whether the page is embedded in an iframe. If embedded, forces `data-theme="dark"` and listens for `postMessage` events of type `poli-theme` to switch between light and dark. If standalone, reads `prefers-color-scheme`.
2. **Module preload polyfill** (top of `index-BXDHyxdX.js`). Standard Rolldown/Vite-style shim that fetches `rel="modulepreload"` links for browsers that lack native support.
3. **React application** (rest of `index-BXDHyxdX.js`). Renders the UI, holds the language dictionary, the country register, the substance register, and the screening logic.
4. **Documentation pages.** Eight static HTML files (one per supported language) that describe the tool. They are separate from the app bundle and are not loaded by it.

---

## Data Schemas

All data below is defined as JavaScript literals inside `index-BXDHyxdX.js`.

### `languages` (array)

The eight interface languages offered by the language selector.

```js
[
  { code: "en", name: "English",    nativeName: "English",    flag: "" },
  { code: "fr", name: "French",     nativeName: "Français",   flag: "" },
  { code: "it", name: "Italian",    nativeName: "Italiano",   flag: "" },
  { code: "de", name: "German",     nativeName: "Deutsch",    flag: "" },
  { code: "es", name: "Spanish",    nativeName: "Español",    flag: "" },
  { code: "nl", name: "Dutch",      nativeName: "Nederlands", flag: "" },
  { code: "pt", name: "Portuguese", nativeName: "Português",  flag: "" },
  { code: "th", name: "Thai",       nativeName: "ไทย",        flag: "" }
]
```

| Field | Type | Meaning |
|---|---|---|
| `code` | string | ISO 639-1 language code used as the dictionary key |
| `name` | string | English name shown in the selector |
| `nativeName` | string | Endonym shown in the selector |
| `flag` | string | Reserved slot; empty in the current build |

### `strings` (object, keyed by language code)

The UI dictionary. Keys are dotted identifiers; values are either plain strings or strings containing `{placeholder}` tokens. The English object is the reference; every other language object mirrors it.

Example keys and values (English):

```js
{
  "app.title": "Southeast Asia Tattoo Ink Regulation Checker",
  "app.subtitle": "Country-by-country chemical screening against verified national regulations",
  "country.selector.label": "Select National Jurisdiction",
  "country.selector.option": "{country} (Thai FDA)",
  "screening.input.title": "Paste SDS Section 3 or Bottle Ingredients",
  "screening.input.desc": "Paste ingredient text, CAS numbers, or Colour Index codes from a manufacturer Safety Data Sheet or container label:",
  "screening.input.placeholder": "Paste SDS Section 3 composition or bottle ingredient list here (e.g. CI 77266, CAS 1333-86-4, Aqua, Glycerin)...",
  "screening.button.screen": "Screen Against National List",
  "screening.button.clear": "Clear Text",
  "screening.button.print": "Print Record",
  "screening.error.empty": "Please paste or type ingredient text before screening.",
  "screening.badge.prohibited": "PROHIBITED",
  "screening.badge.restricted": "RESTRICTED",
  "screening.badge.high": "Exact Match (High)",
  "screening.badge.medium": "Synonym Match (Medium)",
  "screening.status.detected": "LISTED PROHIBITED / RESTRICTED SUBSTANCE DETECTED",
  "screening.status.none_detected": "NO LISTED SUBSTANCES DETECTED IN SELECTED COUNTRY LIST",
  "screening.stats.matched": "Listed Substances Matched",
  "screening.stats.prohibited": "Prohibited Substances",
  "screening.stats.restricted": "Restricted Substances",
  "screening.stats.totalTokens": "Ingredients / Tokens Analyzed",
  "screening.stats.unlisted": "Unlisted Components",
  "screening.table.substance": "Substance Name",
  "screening.table.cas": "CAS / CI Number",
  "screening.table.citation": "Legal Citation",
  "screening.table.classification": "Classification",
  "screening.table.confidence": "Match Confidence",
  "screening.table.hazard": "Regulatory Concern",
  "screening.matched.header": "{country}: Matched Prohibited & Restricted Ingredients",
  "screening.matched.detected_count": "{count} detected",
  "screening.active_list_count": "{count} substances in active screening list",
  "screening.notice.negative": "Important: A negative match means no substances on this curated national screening list were detected. It is not a legal compliance determination or official approval.",
  "screening.print.title": "Tattoo Ink National Regulatory Screening Record",
  "screening.print.tool_label": "Tool:",
  "screening.print.tool_name": "SEA Tattoo Ink Regulation Checker",
  "screening.print.date": "Evaluation Date",
  "reference.search.placeholder": "Search verified country substances by name, CAS, or CI...",
  "reference.search.clear_aria": "Clear search input",
  "reference.empty": "No matching substances found in this country register.",
  "reference.synonyms.label": "Synonyms:",
  "reference.table.substance": "Chemical Name",
  "reference.table.cas": "CAS Registry Number",
  "reference.table.ci": "Colour Index",
  "reference.table.classification": "Status",
  "reference.table.citation": "Official Citation",
  "reference.verified_count": "{count} Verified Substances",
  "reference.coverage.headline": "Verified Country Coverage:",
  "country.disclaimer.title": "Country-by-Country Regulatory Scope",
  "country.disclaimer.text": "ASEAN has no single harmonised candidate list the way the EU does. This screening is strictly scoped to the selected country and does not represent regional coverage.",
  "country.thailand.notes": "We found no Thai list written for tattoo ink. The nearest national reference is the list of substances prohibited in cosmetics under the Cosmetics Act B.E. 2558, so this tool screens against it. A match means the substance is banned from cosmetics in Thailand; whether a given tattoo ink is treated as a cosmetic is for the Thai FDA to decide.",
  "about.title": "National Authorities & Verified Regulatory Instruments",
  "about.instruments.title": "Primary Sourced Legal Instruments",
  "about.instruments.item1_title": "Cosmetics Act B.E. 2558 (2015)",
  "about.instruments.item2_title": "MOPH Notification on substances prohibited in cosmetics B.E. 2559 (2016), as amended",
  "about.instruments.item3_title": "MOPH health rule for tattoo artists (Royal Gazette, 2 January 2020)",
  "about.thailand.card1_title": "Tattoo ink and Thai cosmetics law",
  "about.thailand.card2_title": "Colours permitted in cosmetics",
  "about.thailand.card2_desc": "Carbon black (CI 77266), titanium dioxide (CI 77891) and the iron oxides (CI 77491, 77492, 77499) are on Thailand's list of colours permitted in cosmetics (MOPH Notification B.E. 2564, Royal Gazette 21 June 2021). This tool does not flag them.",
  "about.regulator.label": "National Regulator",
  "about.portal.label": "Official government portal:",
  "about.disclaimer": "All data is evaluated client-side in your browser. No data is sent to external servers.",
  "footer.privacy_notice": "All evaluation runs strictly client-side inside your local browser. No ingredient data or paste buffer is transmitted to any external server.",
  "footer.publisher": "Published by Poli International, creators of BioFlex® body jewelry.",
  "footer.version": "Version 2.0.0 • Country-by-Country Verification",
  "footer.translation_note": "This translation was written by machine. The English text is the reference.",
  "embed.modal.title": "Embed This National Regulation Checker",
  "embed.modal.desc": "Copy the iframe code below to embed this tool on your studio or educational website:",
  "embed.modal.copy": "Copy Code",
  "embed.modal.copied": "Copied to Clipboard",
  "embed.modal.close": "Close",
  "language.select": "Select Language",
  "theme.toggle.dark": "Switch to Dark Theme",
  "theme.toggle.light": "Switch to Light Theme",
  "nav.aria.main": "Main Navigation",
  "nav.screening": "Pasted SDS / Label Screening",
  "nav.reference": "Verified National Substance List",
  "nav.about": "Regulatory Instruments & Citations",
  "nav.embed": "Embed Widget",
  "nav.external.decoder": "Ink Ingredient Decoder (Global)",
  "nav.external.reach": "EU REACH SVHC Checker",
  "nav.external.us": "US Tattoo Ink Checker",
  "brand.attribution": "Free technical tool by Poli International, creators of BioFlex® body jewelry"
}
```

The `fr`, `it`, `de`, `es`, `nl`, `pt` and `th` objects use identical keys with translated values. Some citation strings (e.g. `data.substance.th-sub-1.citation`) are intentionally left in English inside the non-English dictionaries, because they quote the Royal Gazette text verbatim.

### `countries` / country register (object keyed by ISO code)

Currently only `TH` (Thailand) is populated.

```js
{
  "TH": {
    "name": "Thailand",
    "authority": "Food and Drug Administration of Thailand (Thai FDA) / Ministry of Public Health (MOPH)",
    "legal_framework": "MOPH Notification on substances prohibited in cosmetics B.E. 2559 (2016), issued under the Cosmetics Act B.E. 2558.",
    "coverage": "23 substances from Thailand's list of substances prohibited in cosmetics (B.E. 2559): banned colorants, aromatic amines, solvents, phthalates and heavy metals, each checked against the Royal Gazette text in October 2026."
  }
}
```

| Field | Type | Meaning |
|---|---|---|
| `name` | string | Country name shown in the selector |
| `authority` | string | National regulator |
| `legal_framework` | string | The instrument the list is drawn from |
| `coverage` | string | Human-readable description of the register's scope |

### `substances` (object keyed by substance ID)

Each entry is a single prohibited or restricted substance. The IDs follow the pattern `th-sub-N`. There are 23 entries in the current register. Example:

```js
{
  "th-sub-1": {
    "name": "CI 15585 (D&C Red No. 8 / D&C Red No. 9 barium lake)",
    "hazard": "Prohibited azo colorant; releases toxic barium and chlorinated aromatic amine (2-amino-5-chloro-4-methylbenzenesulfonic acid).",
    "citation": "MOPH Notification on substances prohibited in cosmetics B.E. 2559 (Royal Gazette Vol. 133, Special Part 114 Ng, 17 May 2016), entry 399"
  },
  "th-sub-12": {
    "name": "Mercury and mercury compounds",
    "hazard": "Severe systemic neurotoxin and nephrotoxin; prohibited contaminant historically found in cinnabar red inks.",
    "citation": "MOPH Notification on substances prohibited in cosmetics B.E. 2559 (Royal Gazette Vol. 133, Special Part 114 Ng, 17 May 2016), entry 221; a trace of no more than 1 ppm in the finished product is allowed"
  },
  "th-sub-32": {
    "name": "Hydroquinone",
    "hazard": "Causes ochronosis, permanent dermal depigmentation, and cellular toxicity.",
    "citation": "MOPH Notification on substances prohibited in cosmetics B.E. 2559 (Royal Gazette Vol. 133, Special Part 114 Ng, 17 May 2016), entry 1243, except where a separate MOPH notification permits it with conditions"
  }
}
```

| Field | Type | Meaning |
|---|---|---|
| `name` | string | Chemical name, often with CI number and common trade names |
| `hazard` | string | Regulatory concern / toxicological rationale |
| `citation` | string | Royal Gazette entry number and any trace limit or conditional-use note |

The 23 substances in the register are:

| ID | Substance |
|---|---|
| `th-sub-1` | CI 15585 (D&C Red No. 8 / D&C Red No. 9 barium lake) |
| `th-sub-2` | CI 45170 (Rhodamine B / Basic Violet 10) |
| `th-sub-3` | CI 12075 (Pigment Orange 5) |
| `th-sub-4` | CI 12055 (Solvent Yellow 14 / Sudan I) |
| `th-sub-5` | CI 13065 (Acid Yellow 36 / Metanil Yellow) |
| `th-sub-6` | p-Phenylenediamine (PPD) |
| `th-sub-7` | 4-Aminobiphenyl and its salts |
| `th-sub-8` | Benzidine and its salts |
| `th-sub-9` | 4-Chloro-o-toluidine |
| `th-sub-10` | 2-Naphthylamine and its salts |
| `th-sub-11` | o-Aminoazotoluene |
| `th-sub-12` | Mercury and mercury compounds (1 ppm trace) |
| `th-sub-13` | Lead and lead compounds (20 ppm trace) |
| `th-sub-14` | Arsenic and arsenic compounds (5 ppm trace) |
| `th-sub-15` | Cadmium and cadmium compounds (3 ppm trace) |
| `th-sub-16` | Crude and refined coal tars |
| `th-sub-17` | Benzene |
| `th-sub-18` | Chloroform |
| `th-sub-26` | 2-Methoxyethanol (Methyl glycol) |
| `th-sub-27` | 2-Ethoxyethanol (Ethyl glycol) |
| `th-sub-30` | Dibutyl phthalate (DBP) |
| `th-sub-31` | Bis(2-ethylhexyl) phthalate (DEHP) |
| `th-sub-32` | Hydroquinone |

### Screening result (shape produced by the screening logic)

The screening output is rendered into the results table and the print record. The columns the UI exposes are:

| Column key | Meaning |
|---|---|
| `substance` | Matched substance name |
| `cas` | CAS / CI number |
| `citation` | Legal citation |
| `classification` | `PROHIBITED` or `RESTRICTED` |
| `confidence` | `Exact Match (High)` or `Synonym Match (Medium)` |
| `hazard` | Regulatory concern |

Summary statistics exposed by the UI:

| Statistic key | Meaning |
|---|---|
| `matched` | Listed substances matched |
| `prohibited` | Prohibited substances |
| `restricted` | Restricted substances |
| `totalTokens` | Ingredients / tokens analyzed |
| `unlisted` | Unlisted components |

---

## Calculation / Logic Algorithms

The tool performs a single deterministic operation: tokenize the pasted text, normalize each token, and compare it against the active country register. The steps below describe the behavior the code implements.

### 1. Input collection

The user pastes text into the textarea bound to `screening.input.placeholder`. The value is held in local component state. No network request is made.

### 2. Empty-input guard

If the trimmed input is empty, the UI shows `screening.error.empty` ("Please paste or type ingredient text before screening.") and does not run the screen.

### 3. Tokenization

The pasted text is split into candidate tokens. Separators include commas, semicolons, newlines, parentheses, slashes and other punctuation. Each fragment is trimmed. Numeric percentages, quantities and unit suffixes (e.g. `%`, `ppm`, `mg`) are discarded so they do not pollute the token list. The count of surviving tokens is reported as `screening.stats.totalTokens`.

### 4. Normalization

Each token is lowercased and stripped of surrounding punctuation. CAS numbers are recognized by their `NNNN-NN-N` shape. Colour Index codes are recognized by the `CI NNNNN` shape (with optional `:N` suffix, e.g. `CI 45170:1`). Chemical names are matched as normalized strings.

### 5. Matching

For each token, the algorithm walks the active country register:

- **Exact match (High confidence).** The token equals a registered CAS number, CI code, or the primary chemical name (case-insensitive, punctuation-normalized).
- **Synonym match (Medium confidence).** The token equals a registered synonym or an alternate trade name recorded for that substance (e.g. "Sudan I" for CI 12055, "Rhodamine B" for CI 45170, "Metanil Yellow" for CI 13065).

A token that matches no entry is counted as an unlisted component (`screening.stats.unlisted`).

### 6. Classification

Each matched substance carries a classification of `PROHIBITED` or `RESTRICTED`. In the current Thailand register, every entry is `PROHIBITED`; the `RESTRICTED` label exists in the UI dictionary but no entry currently uses it. Substances with a trace allowance (mercury, lead, arsenic, cadmium) or a conditional-use carve-out (PPD, hydroquinone) are still classified `PROHIBITED`, and the trace limit or condition is surfaced in the citation string.

### 7. Aggregation

The result object contains:

- `matched`: array of matched substances with their citation, classification, confidence and hazard.
- `prohibited`: count of matches classified `PROHIBITED`.
- `restricted`: count of matches classified `RESTRICTED`.
- `totalTokens`: number of tokens analyzed.
- `unlisted`: number of tokens that matched nothing.

### 8. Status banner

- If `matched.length > 0`, the banner shows `screening.status.detected` ("LISTED PROHIBITED / RESTRICTED SUBSTANCE DETECTED").
- Otherwise, the banner shows `screening.status.none_detected` ("NO LISTED SUBSTANCES DETECTED IN SELECTED COUNTRY LIST"), followed by the negative-match notice (`screening.notice.negative`).

### 9. Permitted colours are not flagged

The tool deliberately does not flag carbon black (CI 77266), titanium dioxide (CI 77891) or the iron oxides (CI 77491, 77492, 77499). These appear on Thailand's list of colours permitted in cosmetics (MOPH Notification B.E. 2564, Royal Gazette 21 June 2021) and are not in the prohibited register.

### 10. Reference search

The "Verified National Substance List" tab provides a live filter over the register. The search input (`reference.search.placeholder`) matches against substance name, CAS number, CI code and synonyms. If nothing matches, `reference.empty` is shown. The clear button (`reference.search.clear_aria`) resets the filter.

### 11. Print record

The "Print Record" button (`screening.button.print`) triggers the browser's native print dialog. The shared `print.css` hides navigation, theme toggles and background elements, leaving a clean record containing:

- `screening.print.title` ("Tattoo Ink National Regulatory Screening Record")
- `screening.print.tool_label` and `screening.print.tool_name`
- `screening.print.date` (evaluation date)
- The selected country, the summary statistics and the matched-substance table.

---

## API Reference

The tool exposes no public JavaScript API, no global functions and no events intended for third-party consumption. Everything runs inside the React component tree. The following are the user-facing handlers and their behavior.

### `onScreen()`

- **Trigger:** click on `screening.button.screen` ("Screen Against National List").
- **Input:** current textarea value.
- **Behavior:** runs the tokenize → normalize → match → aggregate pipeline described above. If the input is empty, sets the error state and does not run.
- **Output:** populates the result object and re-renders the results table and status banner.

### `onClear()`

- **Trigger:** click on `screening.button.clear` ("Clear Text").
- **Behavior:** empties the textarea, clears the result object, and resets the status banner.

### `onPrint()`

- **Trigger:** click on `screening.button.print` ("Print Record").
- **Behavior:** calls the browser's native print dialog. The `print.css` stylesheet applies the print layout.

### `onSearchReference(query)`

- **Trigger:** typing in the reference search input.
- **Input:** the current search string.
- **Behavior:** filters the active country register by name, CAS, CI or synonym. Empty result shows `reference.empty`.

### `onClearReferenceSearch()`

- **Trigger:** click on the clear-search control.
- **Behavior:** empties the search input and restores the full register.

### `onSelectCountry(code)`

- **Trigger:** change on the country selector.
- **Input:** ISO country code (currently only `TH`).
- **Behavior:** swaps the active register and re-renders the coverage panel, disclaimer and reference list.

### `onSelectLanguage(code)`

- **Trigger:** change on the language selector.
- **Input:** one of `en`, `fr`, `it`, `de`, `es`, `nl`, `pt`, `th`.
- **Behavior:** swaps the dictionary used for all UI strings. The selected language is persisted under the local storage key `poli_tools_language`.

### `onToggleTheme()`

- **Trigger:** click on the theme toggle.
- **Behavior:** flips `data-theme` between `light` and `dark` on the root element.

### `onOpenEmbed()` / `onCopyEmbed()` / `onCloseEmbed()`

- **Trigger:** navigation "Embed Widget" and the modal buttons.
- **Behavior:** opens the embed modal, copies the iframe snippet to the clipboard (shows `embed.modal.copied`), and closes the modal.

### `onThemeMessage(event)` (iframe handshake)

- **Trigger:** `window.addEventListener('message', ...)` inside the inline theme script in `index.html`.
- **Input:** `event.data` of shape `{ type: 'poli-theme', light: boolean }`.
- **Behavior:** sets `data-theme` to `light` or `dark` on the document root. Only active when the page is embedded in an iframe.

---

## Integration Guide

### Standalone use

Open the live URL in any modern browser:

```
https://poliinternational.com/tools/sea-tattoo-ink-checker/
```

No login, no account, no installation. The page is a static HTML document plus a compiled JS/CSS bundle. All evaluation happens in the browser tab.

### Embedding via iframe

The tool ships an "Embed Widget" modal (`nav.embed`) that produces an iframe snippet. The iframe is responsive and does not require any external script. The tool detects it is embedded (`window.self !== window.top`) and switches to the dark theme by default. A host page can drive the theme by posting:

```js
iframe.contentWindow.postMessage({ type: 'poli-theme', light: true }, '*');
```

Setting `light: false` switches the tool to dark.

### Dependency footprint

The tool is self-contained. There is no external CDN, no analytics script, no font service and no API call for evaluation. The only network requests are for the tool's own static assets (HTML, CSS, JS bundles) and the shared host assets (`/js/input-guards.js`, `/tools/shared/print.css`, `/tools/shared/a11y.css`). If you host the tool yourself, those three shared files must be served at their paths, or the references in `index.html` must be adjusted.

### Documentation pages

Eight static HTML pages (`documentation.html`, `documentation-fr.html`, `documentation-de.html`, `documentation-es.html`, `documentation-it.html`, `documentation-nl.html`, `documentation-pt.html`, `documentation-th.html`) describe the tool in each supported language. They are independent of the app bundle and can be linked from a studio intranet or a training page.

---

## Customization

### Language

The interface language is chosen at runtime from the eight-language selector. The selected code is persisted under `poli_tools_language` in local storage. To add a language, add an entry to the `languages` array and a matching dictionary object keyed by the same code. Every key present in the English dictionary must be present in the new dictionary; the `footer.translation_note` string ("This translation was written by machine. The English text is the reference.") is shown to signal that the English text is authoritative.

### Country register

The register is keyed by ISO country code. Only `TH` is populated. Adding a country requires:

1. A `countries[CODE]` entry with `name`, `authority`, `legal_framework` and `coverage`.
2. A set of `substances[CODE-sub-N]` entries with `name`, `hazard` and `citation`.
3. A `country.selector.option` string that resolves `{country}` to the country name and appends the regulator label (currently `(Thai FDA)`).

### Theme

The theme is driven by the `data-theme` attribute on the document root. The inline handshake script in `index.html` sets it from `prefers-color-scheme` when standalone, or from the `poli-theme` postMessage when embedded. The toggle button flips it at runtime.

### Print layout

The print record is styled by `/tools/shared/print.css`. To change the printed layout, edit that shared file; the tool does not carry its own print stylesheet.

---

## Performance

- **Bundle size:** one application bundle plus a shared React vendor chunk and a small runtime chunk. No third-party libraries beyond React.
- **No network on evaluation:** screening is a synchronous in-memory comparison over a 23-entry register. It completes in microseconds for typical SDS pastes.
- **No re-fetch on language or theme change:** dictionaries and theme are already in memory; switching is a re-render.
- **Module preload:** the bundle declares `modulepreload` links for the runtime and React vendor chunks, so the browser fetches them in parallel with the main bundle.
- **Print:** uses the browser's native print pipeline; no PDF library is bundled.

---

## Browser Compatibility

- **ES modules:** the bundle is served as `type="module"`. Browsers without native `modulepreload` support are handled by the polyfill at the top of the bundle.
- **`prefers-color-scheme`:** used to pick the initial theme when the tool is standalone. Browsers without support fall back to the dark theme.
- **`postMessage`:** used for the iframe theme handshake. Supported in all browsers that support iframes.
- **Clipboard API:** used by the embed modal's "Copy Code" button. Browsers without clipboard access will not copy; the modal still displays the snippet for manual selection.
- **Print:** relies on the browser's native print dialog and the shared `print.css`.

---

## Security

### Input handling

The pasted text is treated as untrusted. It is tokenized and compared against the register; it is never executed, never sent to a server, and never persisted to local storage. The only local storage key written by the tool is `poli_tools_language`, which stores a language code.

### XSS

The tool renders matched substance names, citations and hazard text from its own register, not from user input. User input is only used for comparison and for the token count. Where user input is displayed (for example, in the results table), it is rendered through React's default escaping, so HTML in the pasted text is not interpreted.

### Iframe isolation

When embedded, the tool reads only `event.data.type` and `event.data.light` from `postMessage` events. It does not trust the origin of the message for any privileged action; the only effect is a theme switch.

### Data residency

No ingredient text, paste buffer, matched result or export leaves the browser. The footer notice (`footer.privacy_notice`) and the about disclaimer (`about.disclaimer`) state this explicitly.

### Legal scope

The tool is a screening aid, not a compliance determination. The negative-match notice (`screening.notice.negative`) and the country disclaimer (`country.disclaimer.text`) make this clear. The tool does not issue approvals, registrations or licenses.

---

## Version History

### 1.0.0

- Initial public release of the Southeast Asia Tattoo Ink Checker.
- Country register: Thailand (`TH`), 23 substances from the MOPH Notification on substances prohibited in cosmetics B.E. 2559 (Royal Gazette Vol. 133, Special Part 114 Ng, 17 May 2016), each checked against the Royal Gazette text in October 2026.
- Eight interface languages: English, French, Italian, German, Spanish, Dutch, Portuguese, Thai.
- Pasted SDS / label screening with exact-match and synonym-match confidence levels.
- Verified national substance list with live search by name, CAS, CI or synonym.
- Regulatory instruments and citations panel.
- Print record with native print dialog.
- Embeddable via iframe with `poli-theme` postMessage handshake.
- Client-side only; no data transmitted to any server.

The footer string in the current build reads "Version 2.0.0 • Country-by-Country Verification". The version history above records the initial release; subsequent version numbers should be added here as they ship.

---

## Support / Contact

For questions about the tool, the register, or the legal citations:

**Email:** support@poliinternational.com

**Publisher:** Poli International, creators of BioFlex® body jewelry.

When reporting an issue, include the country selected, the pasted text (redacted if needed), the matched substance ID (e.g. `th-sub-12`) and the citation string shown in the results table.
