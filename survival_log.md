## 2026-09-21

```
2 snapshot(s), 2026-09-20 .. 2026-09-21; newest has 81 live IDs
No baseline is 60+ days old yet (earliest is 1d). First survival number readable on 2026-11-19.
```

Bonus diagnostic (NOT the official metric — 1-day overlap vs 2026-09-20 baseline, mostly reflects the newest-first result window, not true churn):
```
2 snapshot(s), 2026-09-20 .. 2026-09-21; newest has 81 live IDs
SURVIVAL (live 1+ days, baseline vs newest snapshot): 27/74 overall (36%)
  baseline 2026-09-20  n=74   alive=27   36%

BY HOOK (tagged at baseline only):
  direct_offer     n=44   43%
  curiosity_claim  n=18   44%
  (untagged)       n=12   0%

BY OFFER (tagged at baseline only):
  other_product    n=53   51%
  (untagged)       n=12   0%
  saas_subscription n=9    0%
```

Scans: keyword 50 (est 5785) / comfrt 25 (est 2941) / goodell 3 / neyoa 2 / lucas 1. Snapshot: 81 unique IDs (prev 74, delta +7).
## 2026-09-28

```
3 snapshot(s), 2026-09-20 .. 2026-09-28; newest has 80 live IDs
No baseline is 60+ days old yet (earliest is 8d). First survival number readable on 2026-11-19.
```

7-day window diagnostic (NOT official — newest-first window effect dominates; page-scoped scans are where true survivors surface: NEYOA's two 09-21 ads are both still live a week later):
```
3 snapshot(s), 2026-09-20 .. 2026-09-28; newest has 80 live IDs
SURVIVAL (live 7+ days, baseline vs newest snapshot): 3/155 overall (2%)
  baseline 2026-09-20  n=74   alive=1    1%
  baseline 2026-09-21  n=81   alive=2    2%

BY HOOK (tagged at baseline only):
  direct_offer     n=44   2%
  curiosity_claim  n=18   0%
  (untagged)       n=12   0%

BY OFFER (tagged at baseline only):
  other_product    n=53   2%
  (untagged)       n=12   0%
  saas_subscription n=9    0%
```

Scans: keyword 50 (est 5921) / comfrt 25 (est 4006) / goodell 1 / neyoa 4 / lucas 0. Snapshot: 80 unique IDs (prev week 81, delta -1).
## 2026-10-05

```
4 snapshot(s), 2026-09-20 .. 2026-10-05; newest has 78 live IDs
No baseline is 60+ days old yet (earliest is 15d). First survival number readable on 2026-11-19.
```

Diagnostics (window churn, NOT official): 14d=0/184, 7d=3/264. Real page-set signal: NEYOA 09-28 pair survived a week (2 of today's 3 7d-hits), but the 09-21 NEYOA veterans that survived week 1 died in week 2; Goodell's Nike re-post now 2 weeks live.
```
4 snapshot(s), 2026-09-20 .. 2026-10-05; newest has 78 live IDs
SURVIVAL (live 7+ days, baseline vs newest snapshot): 3/264 overall (1%)
  baseline 2026-09-20  n=103  alive=0    0%
  baseline 2026-09-21  n=81   alive=0    0%
  baseline 2026-09-28  n=80   alive=3    4%

BY HOOK (tagged at baseline only):
  direct_offer     n=44   0%
  curiosity_claim  n=18   0%
  (untagged)       n=12   0%

BY OFFER (tagged at baseline only):
  other_product    n=53   0%
  (untagged)       n=12   0%
  saas_subscription n=9    0%
```

Scans: keyword 50 (est 6484) / comfrt 25 (est 2336, full creative swap: Dreamer Blanket + Airplane Mode Travel Hoodie) / goodell 1 / neyoa 2 / lucas 0. Snapshot: 78 unique IDs (prev 80, delta -2).
## 2026-10-12

```
5 snapshot(s), 2026-09-20 .. 2026-10-12; newest has 79 live IDs
No baseline is 60+ days old yet (earliest is 22d). First survival number readable on 2026-11-19.
```

**METHODOLOGY CORRECTION + FINDING:** NEYOA's Sep-21 pair (2367876897085532, 1740385033840426) reappeared this week after being absent on 10-05 — they FLAPPED (pause/resume or Library visibility), they did not die. Last week's 'died in week 2' note was wrong. Implication: snapshot absence != death; the survival metric should eventually count an ad alive if seen in ANY snapshot within its window (survival.py refinement TODO), and the 60-day baseline remains the right denoiser.

```
5 snapshot(s), 2026-09-20 .. 2026-10-12; newest has 79 live IDs
SURVIVAL (live 21+ days, baseline vs newest snapshot): 3/184 overall (2%)
  baseline 2026-09-20  n=103  alive=1    1%
  baseline 2026-09-21  n=81   alive=2    2%

BY HOOK (tagged at baseline only):
  direct_offer     n=44   2%
  curiosity_claim  n=18   0%
  (untagged)       n=12   0%

BY OFFER (tagged at baseline only):
  other_product    n=53   2%
  (untagged)       n=12   0%
  saas_subscription n=9    0%
```

Scans: keyword 50 (est 5994) / comfrt 25 (est 4540; 'Cozy With Something to Fidget' wave + Dreamer Blanket/hoodie carryover) / goodell 0 (Nike re-post died wk3) / neyoa 4 / lucas 0. Snapshot: 79 unique IDs (prev 78, delta +1).
## 2026-10-26

NOTE: 2026-10-19 scan MISSED (cron did not run that Monday) — one week gap in snapshot continuity.

```
6 snapshot(s), 2026-09-20 .. 2026-10-26; newest has 75 live IDs
No baseline is 60+ days old yet (earliest is 36d). First survival number readable on 2026-11-19.
```

Diagnostics (window churn, NOT official): 28d=0/264. NEYOA fully empty this week (all 4 from 10-12 gone — death or flap; flapping precedent says wait before calling it). Comfrt rotated creative AGAIN (all 25 created within ~2h of scan: Teddy Softness / Stay-In Season / Snak Hoodie / One More Look).
```
6 snapshot(s), 2026-09-20 .. 2026-10-26; newest has 75 live IDs
SURVIVAL (live 28+ days, baseline vs newest snapshot): 0/264 overall (0%)
  baseline 2026-09-20  n=103  alive=0    0%
  baseline 2026-09-21  n=81   alive=0    0%
  baseline 2026-09-28  n=80   alive=0    0%

BY HOOK (tagged at baseline only):
  direct_offer     n=44   0%
  curiosity_claim  n=18   0%
  (untagged)       n=12   0%

BY OFFER (tagged at baseline only):
  other_product    n=53   0%
  (untagged)       n=12   0%
  saas_subscription n=9    0%
```

Scans: keyword 50 (est 6277) / comfrt 25 (est 6443) / goodell 0 / neyoa 0 / lucas 0. Snapshot: 75 unique IDs (prev 79, delta -4).
## 2026-11-02

```
7 snapshot(s), 2026-09-20 .. 2026-11-02; newest has 75 live IDs
No baseline is 60+ days old yet (earliest is 43d). First survival number readable on 2026-11-19.
```

Notes: NEYOA empty a 2nd straight week (death increasingly likely vs flap — 3rd week will settle it). Goodell dormant 3rd week, Lucas 7th. Keyword window now dominated by an InstantTranslator-US cluster (~17 ad IDs, one creative, many dupes) — the same translate-via-AirPods category we tagged in Sep; Comfrt rotated all 25 again within one hour, now offer-led ('Shop Dreamer, Get $20 Credit' x7).

Scans: keyword 50 (est 6464) / comfrt 25 (est 5311) / goodell 0 / neyoa 0 / lucas 0. Snapshot: 75 unique IDs (prev 75, delta 0).
## 2026-11-16

```
8 snapshot(s), 2026-09-20 .. 2026-11-16; newest has 75 live IDs
No baseline is 60+ days old yet (earliest is 57d). First survival number readable on 2026-11-19.
```

Notes: baseline is 57d — 3 days from the 60d threshold; FIRST VERDICT lands with the 2026-11-23 run. Keyword window hit est. 7,101 (new high) with the Black Friday wave visible (Journey-JRNY 'MEGA Black Friday' x10, Fatal Embrace novel-funnel x7, translation-app cluster continues, Ceretone hearing aids). Comfrt rotated all 25 again within ~15 minutes (Cloud Lounge / Texture / Soft on Both Sides / Sweater Knit — blanket-texture hook wave). NEYOA dark 3rd straight week (dead, flap window closed). Goodell 4th, Lucas 9th.

Scans: keyword 50 (est 7101) / comfrt 25 (est 6873) / goodell 0 / neyoa 0 / lucas 0. Snapshot: 75 unique IDs (prev 75, delta 0).
## 2026-11-23

**SCAN FAILED — no snapshot taken.** Agent-side tool-dispatch malfunction: ads_library_search could not be invoked this run (not a Meta auth error). Baseline 2026-09-20 is 64d old — the 60d verdict is NOT lost; it only requires a new scan any day from 2026-11-19 onward. Retry: manual re-run or the 2026-11-30 cron.
## 2026-12-14

**SCAN FAILED — no snapshot taken.** Same agent-side tool-dispatch malfunction as 2026-11-23: ads_library_search unreachable from the session (all other tools fine; not a Meta auth error). Run-gap now: 11-23 failed, 11-30 + 12-07 never fired, 12-14 failed — 4 consecutive missed scans. Baseline 2026-09-20 is 85d old and SAFE on disk + GitHub; verdict still deliverable on the first successful scan (any day). ACTION NEEDED: meta-ads MCP server appears disconnected from the agent environment since mid-Nov — check /mcp config or restart the session so it reconnects.
## 2026-12-21

**SCAN FAILED — 3rd consecutive miss.** meta-ads MCP still unreachable from the session (dispatch probe emitted wrong tool 3x). Browser-fallback (ego-browser) evaluated: CLI not installed; installing new tooling + possible Facebook login mid-cron is not an autonomous action — needs Jay's go. Baseline + 8 snapshots remain SAFE on disk + GitHub (last good: 2026-11-16). Verdict deliverable on first successful scan any day. UNBLOCK OPTIONS: (a) reconnect meta-ads MCP (check /mcp), (b) say 'go browser' and I install ego-lite + scan via the public Ad Library UI (may need your Facebook login once — your hands, per standing rule).

## 2026-12-28 — INTERIM VERDICT from stored data (no new scan possible)

```
8 snapshot(s), 2026-09-20 .. 2026-11-16; newest has 75 live IDs
SURVIVAL (live 57+ days, baseline vs newest snapshot): 0/496 overall (0%)
  baseline 2026-09-20  n=103  alive=0    0%
  baseline 2026-09-21  n=81   alive=0    0%
  baseline 2026-09-28  n=80   alive=0    0%
  baseline 2026-10-05  n=78   alive=0    0%
  baseline 2026-10-12  n=79   alive=0    0%
  baseline 2026-10-26  n=75   alive=0    0%

BY HOOK (tagged at baseline only):
  direct_offer     n=44   0%
  curiosity_claim  n=18   0%
  (untagged)       n=12   0%

BY OFFER (tagged at baseline only):
  other_product    n=53   0%
  (untagged)       n=12   0%
  saas_subscription n=9    0%
```

**INTERIM READ (57d): 0/496 — not one ad ID from any Sep-Oct baseline appears in the newest (Nov 16) snapshot.** CAVEAT: this is an UPPER-BOUND-flavored number, not clean survival — the newest-first capture window is churn-dominated (1-day overlap was only ~36%; est. totals grew 5.8k→7.1k), so 0% conflates true death with window eviction. **METHODOLOGY FINDING: the newest-first capture method saturates at long horizons and cannot answer the 60-day survival question it was built for.** The clean fix (already flagged as TODO in October): survival.py v2 should RECHECK each baseline ad ID individually via its ads/library/?id= snapshot URL (read-only, no tokens) instead of relying on the keyword window. That fix — and the verdict itself — still requires reconnecting the meta-ads MCP server.
