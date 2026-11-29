# NIDD (نِدّ): AI Financial Analysis prototype (IS 498, King Saud University, team 6872)

Interactive UI prototype for report section 9.3. Compares a Saudi TASI-listed company with peers from the same sector.

## Run
- `python3 -m http.server 8000` then open http://localhost:8000
- Or open `index.html` directly in a browser. No build step, no dependencies.

## Structure
- `index.html`: the whole app (HTML + CSS + vanilla JS). Sections in the script, in order:
  STR (Arabic + English strings) → mock data (RAW) → MeasureCalculator → PeerSelector →
  SufficiencyChecker → buildComparison (audit trail) → LLMConnector (mock) / ExplanationChecker /
  TemplateExplainer → views (viewSearch, viewCompare + renderTab, viewMethod, viewLogin, viewMaintainer) → router.
- `fonts/`: Thmanyah Sans + Thmanyah Serif Display (woff2).

## Rules that must not break
- Never describe a company as cheap/expensive/under- or overvalued, never suggest buying or selling.
  No red/green colouring for pricing measures. The disclaimer stays on every comparison page.
- Performance and relative pricing measures stay in separate sections.
- Peer rule v1: same sector, eligible = positive 2025 revenue + complete 2025/2024 inputs;
  features ln(revenue 2025) and operating margin 2025 → z-scores → Euclidean distance → up to 8 peers;
  ties by lower code. Pricing measures never used for peer selection.
- Sufficiency: <4 eligible → unsupported; <4 peers with a meaningful value → "insufficient data";
  zero/negative denominator → "not meaningful" with reason; missing price/shares → pricing "not available".
- Store values unrounded; round half-up to 1 decimal for display only (real system: Python Decimal).
- Every UI string goes in STR.ar and STR.en. Arabic is RTL; numbers use Western digits inside `.num`.
- Hash routes are plain names: #search, #compare-6101, #method, #login, #maintainer.

## Demo cases
6101 full comparison; 6105 EV/EBITDA insufficient; 6107 P/E not meaningful; 6108 pricing not available;
6112 unsupported (missing 2024 revenue); 4001–4004 unsupported (3 eligible); 1180 bank → out of scope.
Maintainer demo login: maintainer@test / test123.

## Font licence (Thmanyah)
The fonts may be used locally. Do NOT commit `fonts/` to a public repo or upload it to any server:
the licence forbids redistributing or hosting the font files. Add `fonts/` to .gitignore before pushing.

## Brand (NIDD identity)
- Colours: Midnight Navy #14243A, Deep Midnight #0E1A2B, Navy Tint #22385A, Champagne #B49A70, Warm Ivory #F2EFE7.
  Light: ivory page, white cards, navy text and primary buttons. Dark: deep page, navy cards, champagne primary buttons.
- Champagne marks the target company only (map dot, strip marker, table column wash). Peers are Peer Slate #6F7E93.
  Champagne is never small text on light backgrounds (use #7A6240).
- Logo files are embedded as data URIs in LOGOS (Arabic lockup, Latin lockup, symbol). Never redraw or recolour the logo.
- Signature shapes: 74° crease in the hero (desktop only), 45° corner cut on the company initials box. Miter icons from the brand set.
- No red/green: the brand reserves them for performance deltas, and this prototype does not show deltas.
