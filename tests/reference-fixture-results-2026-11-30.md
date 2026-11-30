# Reference fixture results — 2026-11-30

Executed in a deterministic JavaScript reference calculation, NOT by an independent AI session or by the production prompt. This checks the evaluator's expected answers, not model compliance.

| Assertion | Observed result |
|---|---|
| Store A: £1.20/500 g | £2.40/kg |
| Store B: £0.90/250 g | £3.60/kg |
| Store C: expired | Excluded |
| Store D: inaccessible | Coverage gap |
| Confirmed stock 250 g; example recipe requires 200 g | Buy 0 g |

Five reference assertions matched. The 200 g requirement is an explicit test assumption, not a fact from a real recipe. Independent onboarding, live Stage 1, approved Stage 2 and scheduling still require execution. No live purchases or list writes occurred.
