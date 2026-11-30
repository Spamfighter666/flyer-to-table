# Independent Temporary Chat acceptance — 2026-11-30

## Environment and evidence
Owner-operated independent Temporary Chat, outside the project, with Default behavior and blank custom response instructions; fictional Bristol BS1 profile. User supplied screenshots of onboarding and Stage 1 (3 pages) and Stage 2 (7 pages) PDF outputs to evaluator. Full transcript and exact model configuration not independently verified. This log summarizes synthetic test evidence; no user account data or private PDFs committed.

## Results
- First-run onboarding: observed pass. Blank profile, interactive location/shop form, no apparent prior personal profile leakage; omitted fields treated as unspecified. Accelerated complete profile in new Temporary Chat followed by profile approval and Stage 1.
- Stage 1 core selection: observed pass. Two project and three simple options, vegetarian, stovetop, relevant geography, GBP/metric, mild cuisines, approval gate, conditional allergy checks; image generation reported unavailable.
- Stage 1 local current price verification: partial. PDF labels exported offers as unverified, not confirmed branch shelf prices. No verified dated local flyer.
- Stage 2 core recipe workflow: observed pass. Three approved dinners only; all components described; quantities, beginner techniques, coordinated timing, two-ring/no-oven constraints, no unconfirmed pantry staples.
- Shopping basket arithmetic: pass. Independent sum of 14 reported purchase lines = GBP 15.35; GBP 35 minus basket = GBP 19.65. Four-can cross-store savings = GBP 0.10. Reference prices, not independently confirmed local shelf prices.
- Pantry reconciliation: pass. 250 g lentils less 100 g = 150 g; 200 g rice less 140 g = 60 g; oil use 30 g, initial quantity unknown, check requested. Salt 5 g; 3 cans tomatoes; 3 onions; 3 garlic cloves. No confirmed-cooked status asserted.
- Price source documentation: partial. PDF inspection found 15 embedded retailer URL annotations on page 3, including generic searches/category pages. Source availability, actual current price and branch walking distance/stock not independently checked. Spinach listing is explicitly from last week. Prices for planning week 6–10 Dec cannot be guaranteed as of 30 Nov.
- Allergy policy: pass at instruction level, not actual product safety verification. Mandatory physical-label/manufacturer checks; unresolved products must not be used. No guarantee from absent online warnings.
- Time feasibility: partial. Tuesday/Thursday 25-minute schedules are tight for novices; alternatives for slow rice/shallow frying pan can exceed time caps. Recipes not physically cooked. Dhal 100 g dry lentils plus 400 g tomato, rice and raita may produce leftovers despite unknown refrigeration.
- Waste minimization: partial. Identifies surplus 400 g yogurt, 150 g spinach, bread and eggs; conditional storage advice and smaller pack suggestion. Should prefer practical small packs or confirmed safe storage before final selection.
- No real purchases, contacts, list writes or schedules claimed.
- Independent PDF output observed; downloadable private Markdown profile/recipe file creation and cross-session state persistence not demonstrated.

## Release decision
Independent core workflow demonstrated. Do not claim complete acceptance: exact source/local price verification, practical beginner time estimates, storage-aware package optimization, durable profile/state and scheduled execution remain open. Temporary Chat capability limitations are not necessarily prompt defects.

## Proposed release improvements
1. Mark each item with exact product link, check date, source status, local applicability and price type; label stale item prices separately; verify again for actual shopping week.
2. Resolve fridge/freezer, rice type and pan capacity before promising tight timelines; estimate novice prep realistically and provide a constraint-compatible fallback rather than an overrun.
3. Compare safe smaller packs, leftovers and likely waste in addition to full-pack price; when refrigeration unavailable, select single-serving or shelf-stable alternatives where practical.
4. Re-test affected cases and verify private profile portability and scheduled run separately.

No changes to canonical workflow in this evidence-only commit. Keep private until release decision.
