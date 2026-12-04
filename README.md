# Undervisited Radar — Rank the Next Roblox Breakout

Entry for the make.fun bounty
[Undervisited Radar: Rank the Next Roblox Breakout](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)
($500, free to enter).

## What it does

`main.py` (Python 3.13, standard library only) reads one snapshot of
Roblox game records from `/input/<id>.in` and writes a ranked shortlist of
at most 10 eligible game ids (under 25,000 total visits) to
`/output/<id>.out` — the games most likely to pass 100,000 visits within
the following 30 days, likeliest first.

## How it ranks

The snapshots are simulated, so the forecaster was fitted on the 12 public
practice snapshots (with their known outcomes) and validated
leave-one-case-out:

1. **Robust trend, not raw level.** Each game's 14-day history is
   summarised with a Theil–Sen log-linear trend. Smooth, sustained growers
   outrank one-day spikes and fading launches: spikes collapse after the
   snapshot, while steady growers keep compounding. Median pairwise slopes
   barely move for a single huge day; least squares would chase it.
2. **Percentile ranks + fixed weights.** Every feature is ranked within the
   snapshot's eligible games and combined with weights tuned on practice
   data: robust slope and fitted level, trend smoothness (R², residual
   MAD), sustainedness (worst of last 3 days vs their mean), favorites
   share and session length (staying power), age, and visits still needed.
3. **Week kind sets the list length.** The platform's median per-game
   growth (last 7 days vs first 7) separates the week kinds cleanly in
   practice: nothing-broke-out ≈ 0.87, quiet ≈ 0.95, normal ≈ 1.03,
   viral ≈ 1.25. The number of picks follows it,
   `k = round(-37.6 + 41.7 × platform_growth)`, clamped to 0–10 — so a
   dead week yields the empty list (the only passing answer there), a
   quiet week a short list (long lists dilute the DCG-style score when
   only 2–3 games break out), and a viral week the full 10.

## Results on the public examples

All 13 dev cases pass (100/100 points) with the kit's own checker:

| case | score | bar | picks | correct |
|------|-------|-----|-------|---------|
| ex1  | 1.000 | 1.0 | 1 | 1/1 |
| p01  | 0.613 | 0.4 | 2 | 1/2 |
| p02  | 0.531 | 0.4 | 3 | 2/2 |
| p03  | 0.765 | 0.4 | 2 | 2/3 |
| p04  | 0.624 | 0.4 | 6 | 3/5 |
| p05  | 0.553 | 0.4 | 5 | 2/4 |
| p06  | 0.673 | 0.4 | 6 | 4/7 |
| p07  | 0.905 | 0.4 | 10 | 9/15 |
| p08  | 0.931 | 0.4 | 10 | 9/14 |
| p09  | 0.691 | 0.4 | 10 | 6/16 |
| p10  | 1.000 | 0.4 | 0 | 0/0 |
| p11  | 1.000 | 0.4 | 0 | 0/0 |
| p12  | 1.000 | 0.4 | 0 | 0/0 |

Leave-one-case-out estimate of the same procedure: mean score 0.64,
10/12 cases passed — the hidden set is 17 fresh simulated weeks, so the
practice score is an upper bound, not a promise.

Runtime is ~0.1 s per case (cap: 2 s), deterministic: no randomness,
ties broken by game id, so two runs write identical bytes.

## Run locally

```sh
python3 main.py /path/to/snapshot.in   # writes <id>.out next to MAKEFUN_OUTPUT_DIR
```
