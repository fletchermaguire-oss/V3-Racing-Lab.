# V5 — Saturday 5 December 2026 main-meetings research archive

**Scope:** Ascot, Ballarat, Rosehill and Doomben only — 40 races.

## Completed source and model work

- Published race-field snapshots archived for all 40 races.
- Structured runner inventory: 531 listed entries, with current scratchings reconciled.
- Full Racing and Sports Enhanced PDFs archived for all four meetings.
- Historical dated form parsed by saddlecloth/emergency profile markers to avoid cross-runner contamination.
- 2,414 dated historical race performances extracted.
- 520 Enhanced PDF runner profiles; 505 with dated starts; 499 with career/course/distance/going statistics; 428 with historical 800m settling evidence.
- Published speed maps archived for all 40 races; AES, AFS and jockey-rating metrics attached to runner records.
- Scratchings and emergency markers reconciled into the separate dated research input.
- Unchanged V5-L5 candidate model run across all 40 races. Every included field distribution passed the 100% whole-field check.

## Race-day state

| Meeting | Track scenario | Listed | Scratchings | Emergency entries excluded | Model included |
|---|---|---:|---:|---:|---:|
| Ascot | Soft 5* | 110 | 2 | 0 | 108 |
| Ballarat | Soft 5 | 146 | 19 | 7 | 120 |
| Rosehill | Soft 5 | 121 | 23 | 1 | 97 |
| Doomben | Soft 5 | 154 | 23 | 12 | 119 |
| **Total** | | **531** | **67** | **20 active emergency entries** | **444** |

*Ascot has a source conflict: the Racing & Sports current 5 Dec page reports Soft 5 while Breednet's 4 Dec 22:23 snapshot reports Good 4. Both are retained in the audit; Soft 5 is the working baseline pending official confirmation.

Counts above are derived from the current Racing and Sports field/scratchings pages and enhanced-form emergency markers. They are not a certification of final starters or emergency promotions.

## Model output

- Model version: `V5-L5-CANDIDATE-20261030`.
- Status: `PROVISIONAL_UNCALIBRATED`.
- Publication remains blocked.
- Model board includes whole-field probabilities, runner ranks, field gap, chaos, completeness, feature contributions, stress-test fields and V5 win-first screen.
- The model is market-blind; no odds were used to order runners.
- No coefficients were changed and no calibration claim is made.
- The machine screen is not the independent human Top 5/10/15.

## Files

- `published-fields.json` — structured 531-runner source inventory, scratchings, speed-map metrics and extracted form.
- `research.json` — date-specific V5 model input.
- `model-board.json` — output from the unchanged V5 model.
- `model-summary.md` — race-by-race model diagnostic.
- `scratchings-current.md` — current Racing and Sports scratchings source.
- `enhanced-pdf-*.md` — full enhanced form PDFs.
- `speedmaps-*.md` — all 40 published speed maps.
- `source-*-race-fields.md` — original published field snapshots.

## Preservation and deployment

No changes were made to `v5/official-latest.json`, `v5/research.json`, `v5/shortlists/current.json`, `v5/model.js`, the historical results ledger or the live dashboard. The date-specific card is an archive and diagnostic, not an activated live card.

No independent human Top 5/10/15 shortlist was frozen. Final official starters, rider confirmations, late scratchings, emergency promotions and track updates still need direct confirmation. Run `npm test`, `npm run check` and `npm run research:audit`, then obtain approval before merging or deploying.

See [model-summary.md](./model-summary.md) for the 40-race model diagnostic.
