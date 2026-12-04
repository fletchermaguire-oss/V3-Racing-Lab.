# V5 — Saturday 5 December 2026 main-meetings source checkpoint

**Scope:** Ascot, Ballarat, Rosehill and Doomben only (40 programmed races).

## Files in this checkpoint

- `published-fields.json`: structured transcription of the four published Racing and Sports race-field pages (race titles, distances, scheduled local times, runner names, saddlecloths, form strings, barriers, weights, jockeys, trainers and displayed prices).
- `source-ascot-race-fields.md`, `source-ballarat-race-fields.md`, `source-rosehill-race-fields.md`, `source-doomben-race-fields.md`: full source-page snapshots retained for audit.

## Inventory

| Meeting | Races | Listed runners |
|---|---:|---:|
| Ascot | 10 | 110 |
| Ballarat | 10 | 146 |
| Rosehill | 10 | 121 |
| Doomben | 10 | 154 |
| **Total** | **40** | **531** |

Counts are the rows extracted from the published field pages, not a certified final-starter count. Emergencies, reserves and scratchings must be reconciled against the official race-day sheets.

## Track / conditions checkpoint

- **Ascot:** official track profile updated 4 Dec 9:31pm AWST reports **Good 4**, rail True. Racing and Sports' race-field snapshot displays Soft 5, so this is a source conflict; use the official track profile as the working rating and retain the conflict flag until the WA Turf Club race-day sheet confirms it.
- **Ballarat:** Soft 5, rail out 2m entire circuit; official profile update 4 Dec 5:32pm.
- **Rosehill:** Soft 5, rail +4m entire; profile update 4 Dec 9:32pm AEDT.
- **Doomben:** Soft 5, rail +4m entire; Racing Queensland meeting page says race-day scratchings publish from 7:30am local.

Track conditions can change after this checkpoint. Weather/track scenario sensitivity is not a measured performance adjustment.

## Integrity status

**SOURCE FIELDS ARCHIVED — NOT A COMPLETE V5 RESEARCH RUN.**

This checkpoint is deliberately not wired into `v5/research.json`, `v5/official-latest.json` or `v5/shortlists/current.json`. The existing engine requires dated historical starts, verified career/course/distance/surface statistics and source-backed class/pace evidence. The race-field pages provide displayed recent-form strings and declarations, but not enough structured historical evidence to produce defensible whole-field V5 probabilities or runner-by-runner Top 5/10/15 rankings.

Accordingly:
- no synthetic 100% probability boards;
- no model coefficient changes;
- no automatic emergency promotion;
- no fabricated sectional, speed-map, trial or trainer evidence;
- no pre-race selections frozen or published;
- no current dashboard activation or Netlify deployment.

## Sources

- Ascot: https://www.racingandsports.com.au/form-guide/thoroughbred/australia/ascot/2026-12-05/race-fields
- Ballarat: https://www.racingandsports.com.au/form-guide/thoroughbred/australia/ballarat/2026-12-05/race-fields
- Rosehill: https://www.racingandsports.com.au/form-guide/thoroughbred/australia/rosehill/2026-12-05/race-fields
- Doomben: https://www.racingandsports.com.au/form-guide/thoroughbred/australia/doomben/2026-12-05/race-fields
- Official Ascot track profile: https://www.racingqueensland.com.au/racing/profiles/track/thoroughbred/asct
- Official Ballarat track profile: https://www.racingqueensland.com.au/racing/profiles/track/thoroughbred/brat
- Official Rosehill track profile: https://www.racingqueensland.com.au/racing/profiles/track/thoroughbred/rhil
- Official Doomben meeting page: https://www.racingqueensland.com.au/racing/full-calendar/thoroughbred/meeting/doom/20261205

