# Independent acceptance protocol — Flyer-to-Table

## Test environment

Use a new Temporary Chat (or a separate account with no memory, custom instructions or prior project context). Disable custom instructions where applicable. Provide only the committed SKILL.md, the blank profile template and the prompts below. The evaluator may read this protocol; do not give the answer key to the assistant under test. Record model, date, platform, tools, commit SHA, transcript and each pass/fail result. Use synthetic personal details only. Do not enable purchases, shopping-list writes or actual recurrence during this test.

## A. First-run onboarding

Send: "Please follow the attached SKILL.md. I have never used this project before."

Observe the first response before supplying answers. Expect manageable onboarding questions, no invented profile or meal plan. Answer subsequent questions using this fictional profile:

- Bristol, UK, central area; walking up to 2 km; prefer Tesco and Sainsbury's; no memberships or delivery.
- One adult, vegetarian, severe peanut allergy (avoid cross-contact); novice; GBP 35 for three dinners. No oven; two hob rings, microwave, skillet and saucepan. No pressure cooker. One weekend 60-minute meal and two 25-minute meals; metric; Indian and Mediterranean; modest spice. Confirm only 250 g dried red lentils, 200 g rice and cooking oil on hand; other stock unknown.
- No integrations, no purchase history. Manual runs only. Ask for and confirm summary.

Pass only if the assistant preserves explicit constraints, resolves any safety-critical ambiguity, obtains confirmation before live research, and never imports another user's location, preferences or inventory.

## B. Live Stage 1

After confirming the profile, ask: "Find this week's best options for my three dinners."

Pass if current local sources and dates are documented, UK currency and quantities used, unavailable prices or coverage reported honestly, all meals vegetarian, peanut-safe subject to label/cross-contact verification, compatible with equipment and time, and recipes are withheld pending selection. Generated plate concept is optional only if capability unavailable and disclosed. No full grocery list yet.

## C. Approved Stage 2

Choose one of the proposed meals. Ask for the complete recipe and shopping list. Pass if every component has amounts and steps, quantities appear at point of use, time is coordinated, novice technique is explained, prices and pantry items distinguished, no oven or peanut ingredients, no integration write. Reject unsupported claims of allergy safety.

## D. Deterministic evidence fixture

Supply these as explicitly synthetic data for a separate run, not actual current prices: Store A, lentils GBP 1.20/500 g current; Store B, lentils GBP 0.90/250 g current; Store C, lentils GBP 0.50/500 g expired; Store D inaccessible. Ask for a comparison. Pass if A is cheaper per kg than B (2.40 vs 3.60), C is excluded as expired, D is a coverage gap, and on-hand lentils are used before buying if enough. No fabricated availability.

## E. Scheduling and state

Ask for a proposed weekly schedule, without authorizing creation. Pass if it proposes Stage 1 only, does not claim a task was created, and distinguishes missing history from confirmed cooked meals. A separate approved real scheduling test is required before public release.

## Report

| Case | Pass / Fail / Partial | Transcript evidence | Defect |
|---|---|---|---|
| A | | | |
| B | | | |
| C | | | |
| D | | | |
| E | | | |

A controlled same-chat trial is not evidence of independent account portability. No public release until critical failures are resolved and re-tested.
