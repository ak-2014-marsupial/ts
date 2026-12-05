## Task

You are a quant analyst. Help calibrate the SpectraTrade crypto screener (Bybit USDT perpetuals, 5m) for preset "Імпульс / Пробій" using a local backtest of the Paper session "Імпульс / Пробій · Імпульс v3 (Intraday ≥ 40) · 12/04, 03:02 PM" (2026-12-04 13:02 – 16:02 UTC, 180 min).
The data is in the attached file `spectra_lab_impulse_2026-12-04-13-02.csv` (one CSV with `# …` sections). If the file is not attached, ask for it — do not invent data.

Session selection filters (the snapshot coin pool; cannot be changed in the backtest): Turnover 5M – ∞ $, |24h change| 6–25 %, price: < $0.1, $0.1 – $1, $1 – $10, $10 – $50.
All results are in R (1R risk per trade, fees included). Three variants: "Paper journal" — the actual live session; "session params run" — backtest with the original parameters; "new params run" — backtest with the current Lab parameters (differ from the session parameters — see `# params`).
Text columns `reason` and `note` are in Ukrainian; rely on the `code` / `status` columns.

## Session strategy: Імпульс v3 (Intraday ≥ 40)

### "Impulse" entry logic family (5m EMA20 Pullback) — Імпульс v3 (Intraday ≥ 40) (`impulse-v3`)

The strategy evaluates every candidate (a coin in Top N and inside the Score range) on every 5-minute snapshot.
Indicators use the last 60 closed 5m candles before the signal time:
EMA20 (SMA seed), RSI14 (Wilder), ATR14 (Wilder). Price = close of the last closed candle.

**Step 1. Session and strategy warnings** (each one, when enabled, cancels the entry; Lab can disable them one by one):
- `scoreRange` — Score outside the run range 40–100.
- `noOi` — no 5m OI data.
- `weakOi` — 5m OI delta < 0.25 %.
- `spread` — spread > threshold; threshold = max(criticalSpread 0.035 %, 2 price ticks in %). Spread is the median of 3 snapshots.
- `turnover` — 24h turnover < session filter minimum 5M $.
- `weakIntraday` — Intraday < 40 or no Intraday. Intraday 0–100 scores the last closed 5m candle: body vs ATR14, volume vs median, position in the local range and OI growth.
- `extremeChange` — |24h change| > 40 %.

**Step 2. Direction** (blocking reasons, cannot be disabled):
- `noHistory` — not enough history for EMA20 / RSI14 / ATR14.
- `noDirection` — price = EMA20.
- Price > EMA20 → LONG, price < EMA20 → SHORT.

**Step 3. Direction confirmation and overheating** (warnings):
- SHORT, `rangeEma` — requires 24h Range ≤ 15 % and 24h change ≤ -3.5 %.
- SHORT, `oversold` — RSI14 < 32 (oversold, wait for a pullback).
- SHORT, `parabolicRsi` — RSI14 > 72.
- SHORT, `oiSpike` — 5m OI delta > 1.5 % (climax).
- LONG, `rangeEma` — requires 24h Range ≥ 85 % or ≤ 15 %.
- LONG, `overbought` — RSI14 > 68.

**Step 4. Levels** (rounded to the price step `tick`):
- Stop buffer: `slBuffer = max(1.5 × ATR14, 0.65 % of price)`.
- SHORT: `entry = max(min(EMA20, price + 2·tick), price + tick)`; `SL = max(EMA20 + 0.8 × ATR14, entry + slBuffer)`; `TP = entry − 1.5 × (SL − entry)`.
- LONG: `entry = min(max(EMA20, price − 2·tick), price − tick)`; `SL = min(EMA20 − 0.8 × ATR14, entry − slBuffer)`; `TP = entry + 1.5 × (entry − SL)`.
- `zeroRisk` (entry = SL after rounding) and `badTp` (TP ≤ 0) are blocking.
- A limit order lives for 3 closed candles.

**Version Імпульс v3 (Intraday ≥ 40).** v1 plus a "fresh move" filter Intraday ≥ 40. Rationale (12/03 session): Score barely predicted the next-hour move, while Intraday ≥ 40 doubled the share of ≥ 4 ATR moves. A sweep over three 12/04 sessions did not confirm it: the 40 threshold hurt on average, only Intraday ≥ 60 helped.

Disabled warnings: rangeEma.

## "New params" run strategy: Імпульс v4 (без OI / Intraday, стоп 1.2 ATR)

### "Impulse" entry logic family (5m EMA20 Pullback) — Імпульс v4 (без OI / Intraday, стоп 1.2 ATR) (`impulse-v4`)

The strategy evaluates every candidate (a coin in Top N and inside the Score range) on every 5-minute snapshot.
Indicators use the last 60 closed 5m candles before the signal time:
EMA20 (SMA seed), RSI14 (Wilder), ATR14 (Wilder). Price = close of the last closed candle.

**Step 1. Session and strategy warnings** (each one, when enabled, cancels the entry; Lab can disable them one by one):
- `scoreRange` — Score outside the run range 40–100.
- `noOi` — no 5m OI data.
- No minimum 5m OI filter (only `noOi` when data is missing).
- `spread` — spread > threshold; threshold = max(criticalSpread 0.035 %, 2 price ticks in %). Spread is the median of 3 snapshots.
- `turnover` — 24h turnover < session filter minimum 5M $.
- `extremeChange` — |24h change| > 40 %.

**Step 2. Direction** (blocking reasons, cannot be disabled):
- `noHistory` — not enough history for EMA20 / RSI14 / ATR14.
- `noDirection` — price = EMA20.
- Price > EMA20 → LONG, price < EMA20 → SHORT.

**Step 3. Direction confirmation and overheating** (warnings):
- SHORT, `rangeEma` — requires 24h Range ≤ 15 % and 24h change ≤ -3.5 %.
- SHORT, `oversold` — RSI14 < 32 (oversold, wait for a pullback).
- SHORT, `parabolicRsi` — RSI14 > 72.
- SHORT, `oiSpike` — 5m OI delta > 1.5 % (climax).
- LONG, `rangeEma` — requires 24h Range ≥ 85 % or ≤ 15 %.
- LONG, `overbought` — RSI14 > 68.

**Step 4. Levels** (rounded to the price step `tick`):
- Stop buffer: `slBuffer = max(1 × ATR14, 0.65 % of price)`.
- SHORT: `entry = max(min(EMA20, price + 2·tick), price + tick)`; `SL = max(EMA20 + 1.2 × ATR14, entry + slBuffer)`; `TP = entry − 1.5 × (SL − entry)`.
- LONG: `entry = min(max(EMA20, price − 2·tick), price − tick)`; `SL = min(EMA20 − 1.2 × ATR14, entry − slBuffer)`; `TP = entry + 1.5 × (entry − SL)`.
- `zeroRisk` (entry = SL after rounding) and `badTp` (TP ≤ 0) are blocking.
- A limit order lives for 3 closed candles.

**Version Імпульс v4 (без OI / Intraday, стоп 1.2 ATR).** v1 without the 5m OI and Intraday filters, with a wider stop (1.2·ATR, 1·ATR buffer). Rationale — a sweep of ≈ 6k variants over three 12/04 sessions: `weakOi` and `weakIntraday` filtered out profitable entries, `rangeEma` helps (twice worse without it), this stop was the only one positive in every session. Caveat: all sessions are from the same day and the morning session did not improve — needs confirmation on other days.

Disabled warnings: oversold.

### Score and Setup ("new params" run weights)

Score (0–100) is computed for every coin in the snapshot pool from 24h ticker metrics and 5m OI:
1. Liquidity: `sLiq = turnover ≥ 20M $ ? 20 : turnover / 20M × 20`.
2. Spread: threshold `crit = max(criticalSpread 0.035 %, 2 price ticks in %)`, full-score zone `full = min(crit, 0.03 + (crit − criticalSpread))`.
   `spread ≤ full → 25`; `full < spread ≤ crit → 25 × (1 − (spread − full) / (crit − full))`; `spread > crit → max(−40, −(spread − crit) / crit × 40)`. Spread is the median of 3 snapshots.
3. 5m OI (mode `positive_only`, saturation 0.5 %):
   `sOi = oiDelta > 0 ? min(25, oiDelta / 0.5 × 25) : 0`; × 1.25 (capped at 25) when OI sign = 24h change sign.
4. Funding: `sFund = min(15, |funding| / 0.10 × 15)`.
5. Range: `sRange = |range24h − 50| / 50 × 15` (price near the edge of the daily range scores more).
6. `Score = round(clamp(0, 100, 1.5·sSpread + 0.9·sLiq + 2.6·sOi + 0.25·sFund + 1.15·sRange))`.

Setup: `SPR` — spread > crit; without OI: `SQZ` (|funding| ≥ 0.08), `WATCH` (range ≥ 80 or ≤ 20 and |change| ≥ 6 %), else `FLT`;
with OI: `REV` (|change| ≥ 8 %, range > 88, OI ≤ −0.35 %), `IMP` (OI ≥ 0.25 %, range ≤ 15 or ≥ 85), `SQZ` (|funding| ≥ 0.08), else `FLT`.
Top N — the first N pool coins by Score; strategy candidates — Top N coins inside the Score range.

### Virtual broker (same code in Paper and Lab)

- Signal → limit order; filled when a closed 5m candle touches the entry price.
- Only SL is checked in the fill candle (intra-candle price path is unknown); SL and TP in the same candle → SL.
- A limit is cancelled after 3 candles without a fill.
- At most one open position per coin: signals are ignored while a position is open. A new signal while a limit is pending follows policy `KEEP` (the new signal is ignored while a limit is pending).
- Result in R including fees: `(price move − entry fee − exit fee) / |entry − SL|`. Fees: entry maker 0.02 %, TP maker 0.02 %, SL taker 0.055 %. A tight stop costs more in R.
- Session end: pending limits are cancelled. In Paper open positions stay `OPEN_AT_END` (marked at the last close, excluded from PnL); Lab runs close them with candles after the session end when available.

## CSV sections

- `# session` — session: time (UTC), filters, risk parameters, fees.
- `# params` — Lab parameters "session → new": Score weights, Score range, Top N, strategy, disabled warnings, excluded price groups.
- `# strategy params` — numeric parameters of the session strategy and the new-run strategy (empty = check disabled).
- `# metrics` — PnL, trades, WinRate, Profit Factor, drawdown, fees for the three variants.
- `# strategy decisions summary` — number of candidate evaluations per reason (`code`). An evaluation = one candidate on one snapshot; `outsideTopN` — coins in the Score range but outside Top N.
- `# orders (paper, actual)` and `# orders (new params)` — trade journals. `mfeR` / `maeR` — max favourable / adverse move from fill to close, R without fees; `postMfeR` / `postMaeR` — the same until the end of a 12-candle 5m window after exit; `stopPct` — entry → SL in % of price; `feeR` — fees in R. CANCELLED without `filled` — the limit was not filled.
- `# candidate evaluations (new params)` — every evaluation with indicators: `distEmaPct` — distance from EMA20, %; `atrPct` — ATR14 in % of price; `code` — reason (`placed` — limit placed, `broker` — rejected by the broker, otherwise the warning code).
- `# snapshots (topN, new params)` — Top N of each snapshot: rank, score, setup, range24h (%), chg24h (%), turnoverM (million $), funding / spread / oi5m (%; empty oi5m — OI not available).

## What to do

1. Compare the metrics of the three variants and explain which trades / coins changed the result.
2. Find the warnings that rejected the most candidates and judge from the evaluations whether they rejected profitable entries.
3. Use mfeR / maeR and postMfeR / postMaeR to assess SL and TP distance: did trades go ≥ 1R in profit and still hit SL, did price run past TP, did it come back after SL. Take feeR into account.
4. Find patterns of winning and losing trades (Score, Setup, OI, spread, Range, RSI, ATR, direction, time).
5. Warn if the sample is too small (one session — overfitting risk) and say what to check in the next session.
6. Name 3–5 trades or coins whose 5m charts are worth reviewing manually.
7. Propose the next parameter iteration in the format below.

## Parameter answer format

End your answer with exactly one ```json block with the fields below. Lab applies it with the "Apply from JSON" button. Any field may be omitted — the current value is kept.
- `strategyId` — one of: `impulse-v1`, `impulse-v2`, `impulse-v3`, `impulse-v4`.
- `weights` — Score weights (numbers ≥ 0; `criticalSpread` and `oiSaturationThreshold` > 0, in %; `oiMode`: `positive_only` or `divergence_or_outflow`).
- `scoreRange` — `{ "min": 0–100, "max": 0–100 }`, min ≤ max.
- `topN` — integer 5–50 (the snapshot pool holds up to 25 coins).
- `disabledGuards` — the full list of disabled warnings for `strategyId`; allowed codes: `scoreRange`, `noOi`, `spread`, `turnover`, `extremeChange`, `rangeEma`, `oversold`, `parabolicRsi`, `oiSpike`, `overbought`. Blocking reasons cannot be disabled.
- `excludedPriceGroups` — price groups removed from the pool: `lt_0.1` (< $0.1), `0.1_1` ($0.1 – $1), `1_10` ($1 – $10), `10_50` ($10 – $50), `gt_50` (> $50).
- `strategyParamSuggestions` — proposed strategy thresholds (keys as in `# strategy params`). Lab does NOT apply them — they are a hint for a new strategy version.
- `notes` — briefly: what changed and why.

Current "new params" run parameters (template):
```json
{
  "spectraLab": 1,
  "strategyId": "impulse-v4",
  "weights": {
    "weightSpread": 1.5,
    "weightTurnover": 0.9,
    "weightOi": 2.6,
    "weightFund": 0.25,
    "weightRange": 1.15,
    "criticalSpread": 0.035,
    "oiMode": "positive_only",
    "oiSaturationThreshold": 0.5
  },
  "scoreRange": {
    "min": 40,
    "max": 100
  },
  "topN": 15,
  "disabledGuards": [
    "oversold"
  ],
  "excludedPriceGroups": [],
  "strategyParamSuggestions": {},
  "notes": ""
}
```