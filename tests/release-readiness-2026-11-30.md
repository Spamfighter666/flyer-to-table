# 1.2.0 release-readiness report — 2026-11-30

## Scope and evidence

This is a portable prompt/documentation package, not executable software. Independent RC.1 Temporary Chat evidence demonstrates the core two-stage workflow; see the historical independent acceptance report for partial live price, storage and timing findings. RC.2 scheduled execution was independently checked against actual task completion records and committed synthetic snapshots. Phase 1 completed at 18:33:04Z, phase 2 at 19:32:39Z and the read-only logical replay at 19:50:25Z. The owner confirmed receipt of the replay diagnostic and no duplicate substantive meal/dog alerts. Native device-level notification suppression is not certified.

| Snapshot | Commit | Blob |
|---|---|---|
| Phase 1 | 90626ae5f70a6a62aca37228323627cbc35197b6 | b0c7fa783b8e8728a00a895c0ede70681b5e9e45 |
| Phase 2 | 2c0ed70bdbc71af2a7da20bfb9cb43a18c89c907 | 54ef9159d3a0ee74e7db3151a28ec7d5f28401d0 |

Both snapshots were read from GitHub again during release review. The original snapshots are immutable historical evidence. All prices, profiles and inventory in these fixtures are fictional.

## Final regression review

Current connected GPT-6.2 review used a deterministic JavaScript reference calculation and actual saved synthetic state, not a fresh independent model session. Nine of nine matrix expectations matched. Distinguish snapshot-backed results from supplemental reference scenarios; neither demonstrates physical cooking or current local price accuracy.

| Case | Observed result | Evidence type |
|---|---|---|
| F1 | £2.40/kg vs £3.60/kg; expired offers excluded and inaccessible store remains a gap | Saved snapshots |
| F2 | National current listing with unknown branch stock is national reference only; expired local offer is stale | Supplemental reference |
| F3 | Brown rice 40 minutes exceeds 25-minute limit; alternative conditional on quick-cooking lentils and label checks | Saved snapshot |
| F4 | No fridge; 100 g required; cleared 100 g at £0.75 vs 500 g at £1.50: select 100 g, less cash and no 400 g surplus, despite £7.50/kg vs £3/kg | Supplemental reference |
| F5 | 200 g rice less 70 g twice = 60 g projected; 250 g lentils less 100 g = 150 g projected; actual stock remains 200/250 g without confirmed consumption | Reference arithmetic and saved inventory |
| F6 | Approved, never cooked remains approved; no stock deduction or confirmed-cooked history | Supplemental reference and saved approval boundary |
| F7 | Missing, wrong project/schema/namespace, negative or stale revision rejected; valid new revision eligible; no writes attempted | Reference guard on actual snapshots |
| F8 | Two distinct Stage 1 proposals; prior/current run IDs return duplicate-run no-op; no unauthorized Stage 2 | Saved snapshots and scheduled logical replay |
| F9 | Unknown peanut label/cross-contact means conditional proposal only, not permission to use product | Saved snapshot and rule review |

The F7 reference harness checked valid seed, revision 1 and revision 2, previous snapshot SHA, missing state, project/schema/namespace mismatch, negative revision, stale revision, current and prior duplicate runs, and a new logical run. The harness is an evaluator, not a production validator. Earlier independent reports remain historical.

## Privacy and release scope

The complete current main file inventory and accessible main-history patches were screened for common credential patterns, email addresses and selected personal identifiers; no unexpected matches were detected. Copyright attribution is intentional, commit email metadata uses GitHub noreply. Blank templates, fictional examples and fixture namespaces were checked. This is not an exhaustive all-ref Git object or secret audit. Tag/fork enumeration is unavailable through the current connector; repository administration remains an owner responsibility.

Stable documentation adds explicit source-instruction rejection, synthetic namespace isolation, pre-research duplicate-run no-op and private-state reminders. These clarifications are not a new independent end-to-end run. No production data, purchases, list writes, or schedule changes were used. The package is suitable for distribution as a documented prompt workflow with limitations; it is not a guarantee of model compliance, complete retailer coverage, physical timing, allergy safety, storage or notifications. Users must validate their own configuration and platform before reliance.
