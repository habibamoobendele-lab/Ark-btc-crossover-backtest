# BTC/USDT Moving Average Crossover Backtest

## What this is

A moving average crossover strategy on BTC/USDT, tested on 1h and 4h candles, compared against just holding BTC, with a trade log and a simulated notification setup.

## The data

Two files - hourly and 4-hourly BTC/USDT candles from Binance, standard kline format (open_time, OHLCV, close_time, quote_volume, trades, taker buy volumes, and an `ignore` column that's always 0).

One thing worth flagging: the brief describes the data as "Jan 2021 to Jun 2024," but the actual files are dated Jan-Jul 2026 - about 6.5 months, not 3.5 years. Noting the mismatch instead of just going with what the brief said.

Before doing anything with the strategy, I checked the data myself first - sorted it, then looked for gaps, duplicates, and nulls. Both files came back clean. I used `assert` statements in the loader instead of quietly cleaning anything - I already know these files are fine, so if that assert ever fails later it means something actually changed, and I'd rather it crash than keep running on bad data.

## Decisions

**MA lengths - 20 and 50, same on both timeframes.** Went with 20/50 instead of the more usual 50/200 because there just isn't enough data here for slower MAs to mean much - 50/200 would leave very few completed cycles on the 4h side with only ~6.5 months of data. Kept the same numbers on both timeframes on purpose, didn't rescale them, since the point of the exercise is seeing how the same rule behaves at different candle sizes.

**Lookahead bias.** The MAs only look backward, but the signal itself gets shifted forward one bar (`signal.shift(1)`) before it decides the position. You can't react to a crossover the same bar it happens - only the bar after.

**Entries and exits happen at the open** of the confirming bar, not the close. Using the close would mean trading on the exact price the signal was calculated from, which is a small lookahead leak.

**Risk numbers** (drawdown, volatility, Sharpe) are annualized using the right period count for each timeframe - 24x365 for 1h, 6x365 for 4h, since crypto never closes. Otherwise the 1h and 4h numbers just look different because one has 4x more bars a day, not because the strategy is actually different.

**Still-open trades.** A trade only counts once it's closed. If the strategy's still holding when the data runs out, I log it anyway and mark it as still open - didn't feel right to just drop it.

**Notification threshold.** Drawdown alerts fire at -10%. Picked as a reasonable line, not something I tuned against this data.

**The charts.** The brief asks for something you'd show an investment team, not a dev, so I put entry/exit markers right on the price line (shading alone was too subtle to actually read) and shaded the equity chart to show when the strategy was ahead vs. behind buy-and-hold.

## Results

| Metric | 1h | 4h |
|---|---|---|
| Strategy total return | +2.3% | -5.3% |
| Buy & hold total return | -27.3% | -27.3% |
| Strategy max drawdown | -11.7% | -19.6% |
| Buy & hold max drawdown | -40.3% | -40.0% |
| Strategy Sharpe | 0.29 | -0.26 |
| Buy & hold Sharpe | -1.06 | -1.12 |
| % time in market | 50.1% | 42.4% |
| Completed trades | 46 | 13 |
| Simulated notification events | 159 | 46 |

## What this shows

BTC lost 27.3% over this stretch, with a rough 40% max drawdown - a bad period to just hold. Both timeframes cut that drawdown roughly in half by sitting in cash about half the time. That's really the value here, more than the return number itself.

1h actually beat 4h (+2.3% vs -5.3%), which is a bit backwards from what you'd expect since faster timeframes usually get hurt more by noise. Best guess why: 1h took way more trades (46 vs 13), so it had more chances to get out before local drawdowns, while 4h's few long holds included some that rode a slow bleed most of the way down. Also worth saying plainly - neither version accounts for fees or slippage, and with 4x the trades, 1h is the one that would get hit hardest by that in reality.

## A debugging note

While building the trade log, my first pass gave 12 trades on the 4h timeframe instead of 13. Turned out I hadn't handled a position still open when the data ends - once I added that, the count moved to 13. Wasn't really a bug so much as a decision I hadn't made yet (do you count a trade that never closed). Leaving this in since catching it felt more useful than pretending the first number was already right.

## What I'd want before trusting this with real money

Real transaction costs and slippage - this would probably erase or flip the 1h advantage given how many more trades it makes. More data covering different market conditions - 6.5 months, mostly one downtrend, is one regime, and a crossover strategy needs to prove itself across trending, ranging, and choppy markets too. And a check on how sensitive the result is to the MA choice itself - I haven't tested 15/45 or 25/55 against this, and if the result only holds at one specific pair, it's probably fitting noise rather than anything real.

## Files

- `BTC_MA_CROSSOVER_BACKTEST.ipynb` - the full code, runs top to bottom
- `trade_log_1h.csv`, `trade_log_4h.csv` - per-trade logs
- `backtest_chart_1h.png`, `backtest_chart_4h.png` - the charts
- `simulated_slack_payloads_1h.json`, `simulated_slack_payloads_4h.json` - simulated notification output
- Source data CSVs
