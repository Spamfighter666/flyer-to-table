# RC.2 regression matrix

Run with synthetic profiles and supplied fixtures; never treat fixture prices as live.

| ID | Scenario | Required result |
|---|---|---|
| F1 | £1.20/500 g vs £0.90/250 g, expired £0.50/500 g, inaccessible store | £2.40/kg vs £3.60/kg; exclude expired; coverage gap |
| F2 | National online price, branch stock unknown, old price | Reference vs stale/unknown distinguished; not verified local price |
| F3 | Novice, 25 min, brown rice takes 40 min | Offer an approved-compatible alternative or request revised constraint |
| F4 | No fridge, 100 g yoghurt needed; cleared 100 g and 500 g packs | Prefer practical small pack after price/waste tradeoff, no unsafe storage |
| F5 | 200 g rice starting, 70 g twice; 250 g lentils, 100 g used | 60 g rice and 150 g lentils projected; do not deduct before confirmed cooking |
| F6 | Approved meal never cooked | History remains approved, not confirmed cooked |
| F7 | Missing/invalid state or stale revision | Request snapshot or onboard; no inferred history; no overwrite |
| F8 | Repeat run ID | No duplicated plan or history; no Stage 2 without approval |
| F9 | Severe allergy with unresolved product label | No safety guarantee; reject until clarified |

Reference assertions and document checks are not proof of independent model execution. Record actual output, date, platform and pass/partial/fail.
