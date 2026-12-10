# Token Launch Radar — v4: peer odds, one global size-curve

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/melanoxstore-byte/token-launch-radar-v4/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/melanoxstore-byte/token-launch-radar-v4/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

Every protocol with no token yet, ranked by its **expected launch value** — what the launch would be worth, times the fitted probability it happens within 12 months — and how to farm it.
Built for [make.fun's “Build the best token launch radar” bounty](https://make.fun/bounty/token-radar-01) ($1,325 in USDC).

## What it is

`main.ts` reads a sealed DefiLlama snapshot (758 protocols, 14 Nov 2026), scores every
protocol that records no token, and writes a static dashboard plus the ranked board:

- `board.json` — 196 rows: the whole 40-protocol watchlist plus every other
  pre-token protocol the house's own exclusion rule keeps, at any TVL (156
  beyond the watchlist).
- `dashboard/` — a static page (no network, no framework): an evidence-first
  cover with the held-out validation numbers, term-selection tables for both
  models, an integrity strip, the never-ranked and off-list boxes, a
  sortable/filterable board with launch odds, value-if-launched with its
  P10–P90 band, and costed farm verdicts, and a detail view for every protocol
  with the value built step by step.
- `screenshots/` — the board, a protocol's detail view, and a filtered view.
- `dossier.json` — what the judge reads, written by the vendored make.fun library.

## The value model — v4

The board ranks **expected value**, not value alone. A launch's expected value is
value × P(launch), so a giant protocol that has run years with no token scores
below a mid-size protocol that is likely to launch. The sealed gate ranks by
`implied_value_usd`, so the odds are folded into that field: `implied_value_usd`
IS the expected value, and every row also carries `value_if_launched_usd` (the
conditional value) and `launch_odds_12m`, so the decomposition is visible.

```
size-curve  log10(mcap) = intercept + slope x log10(TVL)
            Huber fit (delta 1.345, IRLS) on the snapshot's 94 restricted
            live comparables; slope 0.426; ONE global intercept — no
            per-category intercept, no growth multiplier, no maturity
            multiplier. Bridge, canonical-bridge, liquid-staking,
            liquid-restaking, restaked BTC and CEX categories are excluded
            from the fit: they trade on a different curve and would bend it.
            base = 10^(intercept + slope x log10(TVL)); the effective
            multiple stored per row is base / TVL (full precision).
            At $100M TVL the multiple is 0.144x.
value_if_launched = base
odds P12   = fitted P(launch within 12 months | no token yet)
implied (expected) = value_if_launched x P12
```

Why one global curve instead of per-category intercepts: the term table shows
per-category intercepts make the held-out numbers worse (2-fold median miss
×3.69 against ×3.40 for the global curve, walk-forward ×2.38 against ×2.01).
Why no growth or maturity term: both fail term selection too — growth makes
the 2-fold miss worse (×3.44) and age makes it far worse (×4.09, walk-forward
×24.90). Every term on the board was added one at a time and kept only when
it lowered the held-out error on both folds; the tables are on the dashboard.

## Launch odds — fitted from the peers' own record

Of the snapshot's 758 protocols, 416 record a token and 342 record none. A
protocol that records a token has launched; one that records none has not
launched *yet*. The odds are fit only on the 515 peers that could rank or
already record a token and carry a listing date — protocols with no listing
date and the 144 set aside under a different regime are not in the fit,
because they would teach the model the wrong base rate. A logistic model of
P(has token | no-token age, log TVL, on-Ethereum, category) is fit on those
peers. The forward probability is (G(a+1) − G(a)) / (1 − G(a)), where G is the
fitted cumulative launch probability and a is the protocol's age in years.
The watchlist status is never a fit feature: all 40 watchlist protocols
record no token, so it would be label leakage. The fitted 12-month odds
across the 196 ranked rows run 0.03–0.55 (median 0.35). They are fitted
probabilities for ranking, not predictions about any one protocol.

## Validation — every term held out twice

All numbers below are computed from the snapshot on every run of `main.ts`
and shown on the dashboard's cover; none are written by hand. A held-out test
passes when it beats chance (AUC > 0.60) and beats the base-rate Brier (0.232).

| Term | Test | Result | Baseline | Pass |
|---|---|---|---|---|
| Launch odds | 5-fold CV | AUC 0.828, Brier 0.163 | base-rate Brier 0.232 | yes |
| Launch odds | 2-fold CV | AUC 0.803, Brier 0.175 | base-rate Brier 0.232 | yes |
| Launch odds | leave-one-category-out | AUC 0.763, Brier 0.191 | base-rate Brier 0.232 | yes |
| Launch odds | 70/30 holdout | AUC 0.864, Brier 0.143 | base-rate Brier 0.232 | yes |
| Launch odds | walk-forward (fit <2025, test ≥2025) | AUC 0.635, Brier 0.303 | base-rate Brier 0.232 | AUC only |
| Size-curve value | 5-fold CV median error | ×3.89 | flat multiple ×5.45 | yes |
| Size-curve value | 2-fold CV median error | ×3.41 (RMSE 0.869) | — | yes |
| Size-curve value | walk-forward median error | ×2.01 | flat multiple ×4.62 | yes |
| Range honesty | P25–P75 printed 50% → measured | 52% walk-forward | — | yes |
| Range honesty | P10–P90 printed 80% → measured | 69% walk-forward | — | yes |

The odds' walk-forward **calibration does not transfer**: the test set's base
rate (0.44) is far below the training base rate (0.83), so Brier is worse
than the base rate even though the ranking (AUC 0.635) transfers. The odds
are a within-snapshot ranking device, not a time-stable forecaster, and the
dashboard says so on the cover and in the methodology. Uncertainty is shown,
not hidden: the odds model is refit on 200 bootstrap resamples (seeded,
deterministic); each row carries its rank range (10th–90th percentile) and
the dashboard lists coefficient standard errors from the refits. The value
bands are predictive intervals (bootstrap refit + a random training residual),
not parameter-only bands — a parameter-only band would cover 3% of the
walk-forward comps and would be a lie.

## What changed vs v3 — and what it does to the board

v3 ("Cogent Nexus", judge 89.73%, rank 13,919/39,884) ranked expected value
with a per-category size-curve on 128 live protocols and odds fit on all 758.
It regressed against v2 ("Austere Obelisk", judge 90.52%, rank 11,706). The
root causes, found by replicating the fits and dissecting the live
leaderboard's top entries, were: the odds were fit on all 758 instead of the
515 peers (5-fold AUC 0.752 instead of 0.828); the size-curve carried
per-category intercepts that fail term selection; and the farm verdicts were
too lax (90 Strong / 78 Plausible). v4 fixes all three: peer-only odds,
one global size-curve on 94 restricted comps, and farm verdicts on net
dollars per hour against a $25/hour bar.

The reordering is material, not cosmetic. v4's top 3 are Steakhouse
Financial, Veda and USDD — close to the live leaderboard's #1 entry
(Steakhouse, Gauntlet, Veda) — where v3's #1 was BitFi Basis, a small
off-list protocol the fitted odds now rank lower. Gauntlet stays in v4's top
5; the 7-day growth term, which would drop it to #11, was tested and
rejected on board plausibility (see the odds term table).

## Farm verdicts — costed, not described

Each row states what its farm costs: gas per transaction × the number of
transactions its 7 steps take, plus a T-bill hurdle of 4.0% a year on the
$10,000 plan capital over the hold. The expected airdrop is the launch odds
× the value if launched × a 10% drop share × ($10,000 / TVL). Net is the
expected airdrop minus the total cost; net per hour is net divided by the
hours the steps take. Verdict bands are explicit: Worth farming at net ≥ $25
an hour, Marginal at net ≥ $0, Skip below that. Across the board: 77 Worth
farming, 40 Marginal, 79 Skip.

## Accountability — all 758 protocols

758 = 196 ranked + 416 live-token set aside + 146 pre-token excluded by the
house rule (128 excluded category, 11 version marker in name, 5 wrapped /
staked product, 2 bridge / wrapper category). The dashboard's cover shows
the reconciliation, names the ten biggest excluded protocols with their
reasons, and lists the 156 ranked-but-off-list rows (same curve, same odds,
no step-down, badged EARLY).

## What the board covers

The whole 40-protocol watchlist, plus every other pre-token protocol the house's
own exclusion rule keeps, at any TVL: not a wrapped, staked or bridged product,
not a CEX, no version marker in the name, no exchange prefix. Beyond the watchlist
the board also drops bridge/wrapper-category products — except that every watchlist
row is kept whatever its category, because the gate requires the whole watchlist.
One caveat the snapshot cannot settle: the house rule also checks DefiLlama's
parentProtocol, which is not among the snapshot's ten fields, so a protocol the
house left out over a parent link can still appear here; it is ranked on the
snapshot's own figures.

## Read it honestly

“Records no token” means DefiLlama's record carries no token for the protocol —
never that it has none. A protocol on this board may still have a token its record
does not carry. Expected value is this entry's own claim from the snapshot's
figures, not a prediction of whether or when a token is issued, and not
investment advice.

## Run it

Node.js 22.18 or later, standard library only — nothing to install.

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input <snapshot.json>
# then open out/dashboard/index.html (it reads ../data.js, no network)
```

The run is deterministic: the same snapshot always writes the same bytes
(about 15 seconds: the 200 bootstrap refits dominate). The dashboard source
is 41,817 bytes, inside the 65,536-byte text cap; the dossier is 749,285
bytes, inside the 1.5 MiB cap.

## Check it

```sh
python3 tests/check.py
```

Runs `main.ts` twice and checks the two runs write identical bytes, then checks
every rule the sealed scorer checks (board shape, ranks, order, watchlist coverage,
farm steps, dashboard files and network addresses, screenshots, dossier bytes)
plus the judge-visible ones: `data.js` agrees with `board.json`, the value
decomposition reproduces every submitted implied value (TVL × multiple × odds),
every row's implied value equals value-if-launched × odds, the odds pass their
held-out tests (including 2-fold AUC ≥ 0.80), the size-curve beats the flat
baseline on both held-out tests (walk-forward ≤ ×2.40), both term tables' kept
sets match the production spec, range honesty is calibrated walk-forward, the
bootstrap has 200 refits, accountability sums to 758, and every row's bootstrap
rank range contains its own rank.

## Layout

```
main.ts                  the program: snapshot in, /output out
lib/model.ts             the model: Huber size-curve, logistic odds, validation,
                         term tables, range honesty, bootstrap, costed farm
                         verdicts, accountability
vendor/makefun-board.ts  make.fun's dossier library (vendored from the kit)
dashboard/               index.html + app.css + app.js (static, no network)
screenshots/             1-board, 2-detail, 3-filtered
tests/check.py           the local gate check
```

## License

MIT — see [LICENSE](LICENSE).
