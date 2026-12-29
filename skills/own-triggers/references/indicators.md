<!-- Written by `npm run gen:rule-blocks`: do not edit by hand -->

# What a trigger's line can be built from

Every indicator, candle pattern, level and chart signal by what it finds and by its kind, one example each. What one shows, its numbers,
its usual marks and where it misleads: `get_rule_blocks` with `indicators` and its name. None of them is said to earn.

## How a combination is put together

Take bricks of different roles:

| Role | What it answers | What you look for |
|---|---|---|
| **Where** | The price is at an edge or at a level | oversold, overbought, pullback in a trend, new high or low, price at a level |
| **What happened** | It turned, or it broke out | the move loses steam, the trend starts or turns, breakout, turn on a candle |
| **Who stands behind it** | Volume and money | volume burst, money comes in or leaves |
| **Against what background** | A trend, a flat market, a squeeze, wild candles | strong trend, squeeze before a move, flat market, candles larger than usual |

RSI, the stochastic and Williams %R together say one thing three times: the price is at its edge. An edge, a turn and the volume behind it say three
different things.

An edge often stands a little before the turn: by the time a candle turns up, the indicator is back over its mark. So ask for the edge on one of the last
candles: `lowest(mfi(14), 3) < 25` is true when MFI was under 25 on this candle or on one of the two before it, `highest(rsi(14), 3) > 70` is the same for the top.

An example of what the second brick does, on 60 lively coins, 15-minute candles, 4.5 days of December 2026:

| Line | On one coin, about once in |
|---|---|
| `cdlengulfing() > 0` | 2 hours |
| `cdlengulfing() > 0 and lowest(mfi(14), 3) < 30` | 10 hours |
| `cdlengulfing() > 0 and lowest(mfi(14), 3) < 25` | 15 hours |
| `cdlengulfing() > 0 and lowest(mfi(14), 3) < 20` | 25 hours |
| `cdlengulfing() > 0 and mfi(14) < 25`, the edge on the very same candle | 26 hours |

The mark changes how often you see the moment. Whether the moment is worth anything is for you to find out.

Names in capitals and `possible_support.*` are events: take one as the event of a rule, not inside a line.

## How a line is written

A line is one condition, true or false: `rsi(14) < 30 and volume > 3 * sma(volume, 20)[1]`. It has the columns `open`, `high`, `low`, `close`, `volume` (USD),
numbers, the tools below by their names with their parameters in order, `+ - * /`, `< <= > >=`, `and`, `or`, `not`, parentheses, and:

- `crosses_above(a, b)`: a went over b on this candle: on the one before it was at b or under it
- `crosses_below(a, b)`: the same downwards
- `abs(a)`: its size: abs(close - open) is the body of the candle
- `count(condition, candles)`: on how many of the last candles, this one included, it was true
- `bars_since(condition)`: how many candles ago it was last true, 0 = on this one; > 100 = not once in the last 100, and a coin with fewer is not measured
- `on("1H", expression)`: the expression on the last closed candle of a larger timeframe
- `highest(series, candles), lowest(series, candles)`: over the last candles, this one included; [1] after it leaves it out
- `change(series, candles)`: its change over so many candles, in percent
- `max(a, b), min(a, b)`: of two values on one candle: max(open, close) is the top of the body
- `a[n]`: the value n candles ago, of a name or of (anything)

With the support and resistance zones Qwerti draws on the chart. Each is read on the line's own timeframe, against the price of now, by the map of the last closed candle; `on("1H", at_support(2))` takes the zones of the 1H chart and still the price of now. None on 1D, and none on a coin that trades under $50,000 a day: there the line has no answer.

- `support(), support().low, support().high`: a price of the nearest Qwerti support zone the last candle closed over, USD: its upper edge, or the one named. While the price moves sideways, the bottom of that range counts where there is a zone, a zone inside the range does not
- `resistance(), resistance().low, resistance().high`: the same of the nearest resistance zone it closed under: its lower edge, or the one named. The top of a sideways range counts where there is a zone, a zone inside the range does not; no zone at the top = no resistance there
- `at_support(percent)`: the price is in a support zone or that near to one: at_support(2) = within 2 %. How near is the person's to say
- `at_resistance(percent)`: the same for a resistance zone
- `room_up()`: percent from the price up to the next resistance zone, 0 = in it; with none above it is more than any number: room_up() > 3 * room_down()
- `room_down()`: percent down to the next support zone
- `breaks_resistance()`: the price has gone out over the top of the resistance zone the last candle closed under: true until this candle closes, by then the zones are drawn anew
- `breaks_support()`: the same downwards, out under the bottom of the support zone it closed over
- `signal_zone().low, signal_zone().high`: an edge of the zone the event itself is about, USD, only in a condition beside one of Qwerti's signals or an event of a possible support: beside SUPPORT_HOLD the support the price held, so close - signal_zone().high is how far over it the price stands; beside PRE_BREAKOUT_PRESSURE the resistance still ahead; beside FAILED_BREAKOUT the resistance the price did not stay over; beside a possible support that support. Such a distance is to be weighed against atr(14) or against a percent of the price, the number being the person's. support() is the nearest support of the chart, which may be another zone

With the sloping lines, the ones through the lows of a rise and the highs of a fall, and the other side of a channel: a support line may fall too, and a resistance line rise. A line moves with every candle, so its price is that of the candle in question. The same map, charts and coins as with the zones. The Levels button also keeps a line it has shown until the price breaks it, a trigger does not: now and then the two name different lines.

- `support_line(), support_line("rising")`: the price the support line runs at on this candle, USD: of several the one nearest to the last close. It may fall too, as the lower side of a falling channel does: "rising" or "falling" takes the nearest of those that go that way. Going down through it: crosses_below(close, support_line())
- `resistance_line(), resistance_line("falling")`: the same of the resistance line, which may rise too. Going up through it: crosses_above(close, resistance_line())
- `at_support_line(percent), at_support_line(percent, "rising")`: the price is that near to a support line, on either side of it: at_support_line(2) = within 2 %. How near and which way it goes is the person's to say
- `at_resistance_line(percent), at_resistance_line(percent, "falling")`: the same for a resistance line

No such zone or line on that side is an answer: being at it, a break, a cross and a comparison with its price are false there.

## Where the numbers come from

The usual marks (RSI 30 and 70, WaveTrend ±53) are a habit of traders or the setting the author of the indicator left, named beside them, not a law: the further a mark is from the middle, the rarer it is reached. The numbers in the examples are examples: put your own.

A coin nobody trades gives false edges: while the price stands still some indicators read 0 or 100, others keep their last value. The notes say which;
a condition on the volume beside them keeps such coins out.

## What are you looking for

| On the chart | Role | What it looks like | What finds it |
|---|---|---|---|
| **Oversold** | where | The price fell fast and far, and the sellers may be running out | `rsi`, `stoch`, `stochrsi`, `mfi`, `bbands`, `cci`; also `rsi_divergence`, `kdj`, `smi`, `willr`, `crsi`, `macdv`, `cmo`, `coppock`, `ultosc`, `wavetrend`, `fisher`, `pso`, `imi`, `psy`, `percentb`, `kc`, `maenv`, `percentrank`, `CAPITULATION_REVERSAL` |
| **Overbought** | where | The price rose fast and far, and the buyers may be running out | `rsi`, `stoch`, `stochrsi`, `mfi`, `bbands`, `cci`; also `kdj`, `smi`, `willr`, `crsi`, `macdv`, `cmo`, `ultosc`, `wavetrend`, `fisher`, `pso`, `imi`, `psy`, `percentb`, `kc`, `maenv`, `percentrank`, `resistance_zone` |
| **The move loses steam** | what happened | The price still makes new highs or lows, but with less and less push | `macd`, `rsi`, `rsi_divergence`, `obv`, `ao`, `cdldoji`; also `qqe`, `kdj`, `roc`, `mom`, `ppo`, `ac`, `cmo`, `tsi`, `dosc`, `ultosc`, `wavetrend`, `fisher`, `stc`, `pso`, `fosc`, `cg`, `wad`, `ad`, `cmf`, `kvo`, `marketfi`, `pvt`, `pvo`, `cdlharami`, `cdlharamicross`, `cdladvanceblock`, `cdlstalledpattern`, `cdllongleggeddoji`, `cdlrickshawman`, `cdlspinningtop`, `cdlhighwave`, `linearreg_slope`, `tsf`, `correl`, `FAILED_BREAKOUT` |
| **The trend starts or turns** | what happened | The price goes over to the other side of its line, or a fast line crosses a slow one | `ema`, `sma`, `macd`, `supertrend`, `sar`, `vwap`; also `qqe`, `smi`, `mom`, `apo`, `ppo`, `ao`, `ac`, `tsi`, `trix`, `kst`, `coppock`, `dosc`, `stc`, `qstick`, `cg`, `asi`, `wma`, `dema`, `tema`, `trima`, `hma`, `kama`, `t3`, `alma`, `zlema`, `rma`, `vidya`, `frama`, `mcgd`, `ssf`, `mama`, `mavp`, `alphatrend`, `utbot`, `ichimoku`, `alligator`, `plus_di`, `minus_di`, `aroon`, `aroonosc`, `vortex`, `cti`, `ce`, `cksp`, `ha`, `ht_trendline`, `swak_butter`, `swak_gauss`, `midprice`, `massi`, `rvi`, `vwma`, `adosc`, `efi`, `emv`, `kvo`, `three_black_crows`, `linearreg`, `linearreg_slope`, `tsf`, `median`, `ht_dcphase`, `ht_sine`, `swak_bp`, `possible_support.broken`, `trendline` |
| **Strong trend** | against what background | The price keeps going one way, and the pullbacks are short | `adx`, `ema`, `supertrend`, `ichimoku`, `macd`, `aroon`; also `roc`, `macdv`, `apo`, `ppo`, `tsi`, `trix`, `kst`, `psy`, `eri`, `sma`, `wma`, `dema`, `tema`, `trima`, `hma`, `t3`, `alma`, `zlema`, `rma`, `ssf`, `mama`, `mavp`, `alphatrend`, `utbot`, `sar`, `alligator`, `gator`, `plus_di`, `minus_di`, `aroonosc`, `vortex`, `er`, `vhf`, `chop`, `cti`, `ce`, `cksp`, `ha`, `ht_trendline`, `swak_butter`, `swak_gauss`, `kc`, `accbands`, `ulcer`, `nvi`, `pvi`, `cdlidentical3crows`, `cdl3whitesoldiers`, `cdlmarubozu`, `cdlclosingmarubozu`, `cdlbelthold`, `cdllongline`, `linearreg`, `linearreg_slope`, `linearreg_intercept`, `sharpe`, `sortino`, `ht_trendmode`, `possible_support.flip_confirmed`, `trendline`, `PULLBACK_RESUMPTION` |
| **Pullback in a trend** | where | The price steps back for a while against a trend that still stands | `ema`, `vwap`, `stochrsi`, `support_zone`, `trendline`, `possible_support.touch`; also `crsi`, `eri`, `ha`, `midprice`, `ulcer`, `linearreg`, `swak_hp`, `possible_support.appear`, `possible_support.entry`, `possible_support.flip_confirmed`, `PULLBACK_RESUMPTION`, `SUPPORT_HOLD` |
| **Squeeze before a move** | against what background | The candles get small and the borders close in, as they often do before a large move | `bbw`, `sqzmom`, `bbands`, `atr`, `SQUEEZE_WAKEUP`; also `chop`, `cpr`, `natr`, `stddev`, `avgdev`, `cvi`, `cdlshortline`, `percentrank` |
| **Breakout** | what happened | The price leaves the range or the level that held it | `donchian`, `bbands`, `kc`, `rvol`, `BREAKOUT_FLOW`; also `cci`, `fosc`, `asi`, `kama`, `vidya`, `ichimoku`, `percentb`, `accbands`, `maenv`, `sqzmom`, `obv`, `cdlhikkake`, `cdlhikkakemod`, `cdlmarubozu`, `cdlclosingmarubozu`, `percentile`, `possible_support.at_risk`, `possible_support.broken`, `BREAKOUT_FLOW.attempt`, `BREAKOUT_FLOW.detected`, `BREAKOUT_FLOW.accepted`, `PRE_BREAKOUT_PRESSURE`, `FAILED_BREAKOUT` |
| **New high or low** | where | The price is the highest or the lowest of the last candles, or close to it | `donchian`, `stoch`, `willr`, `aroon`, `BREAKOUT_FLOW`; also `fractal`, `percentile`, `percentrank` |
| **Volume burst** | who stands behind it | Far more is traded than this coin usually trades | `rvol`, `FLOW_SURGE`; also `efi`, `pvo` |
| **Money comes in or leaves** | who stands behind it | The volume goes with the rising candles, or with the falling ones | `obv`, `mfi`, `cmf`, `ad`, `vwma`, `FLOW_SURGE`; also `adosc`, `efi`, `emv`, `kvo`, `nvi`, `pvi`, `pvt`, `SUPPORT_RECLAIM`, `SUPPORT_ABSORPTION`, `PRE_BREAKOUT_PRESSURE`, `CAPITULATION_REVERSAL` |
| **Turn on a candle** | what happened | One to three candles show that the other side took over | `cdlengulfing`, `cdlhammer`, `shooting_star`, `morning_star`, `evening_star`, `cdlharami`; also `bop`, `ibs`, `si`, `inverted_hammer`, `piercing_line`, `cdlharamicross`, `three_inside`, `three_outside`, `cdltakuri`, `cdldragonflydoji`, `cdlmatchinglow`, `cdlhangingman`, `cdlgravestonedoji`, `dark_cloud_cover`, `three_black_crows`, `cdlidentical3crows`, `cdl3whitesoldiers`, `cdladvanceblock`, `cdlstalledpattern`, `cdlhikkake`, `cdlhikkakemod`, `cdlbelthold`, `possible_support.no_fill`, `possible_support.returned`, `SUPPORT_RECLAIM`, `CAPITULATION_REVERSAL` |
| **Price at a level** | where | The price came to a place where it turned before, or to a line many traders watch | `support_zone`, `resistance_zone`, `vwap`, `ema`, `trendline`, `possible_support.touch`; also `sma`, `mcgd`, `ichimoku`, `fractal`, `bbands`, `donchian`, `cpr`, `midprice`, `cdlmatchinglow`, `median`, `percentile`, `possible_support.appear`, `possible_support.entry`, `possible_support.no_fill`, `possible_support.at_risk`, `possible_support.returned`, `possible_support.map_confirmed`, `possible_support.flip_confirmed`, `SUPPORT_RECLAIM`, `SUPPORT_ABSORPTION`, `PRE_BREAKOUT_PRESSURE`, `PULLBACK_RESUMPTION`, `SUPPORT_HOLD` |
| **Flat market** | against what background | The price stands still or swings inside a range, with no direction | `adx`, `chop`, `bbw`, `natr`, `alligator`, `cdldoji`; also `macdv`, `dpo`, `kama`, `vidya`, `frama`, `alphatrend`, `gator`, `aroon`, `aroonosc`, `er`, `vhf`, `cti`, `cdlshortline`, `cdllongleggeddoji`, `cdlrickshawman`, `cdlspinningtop`, `ht_dcperiod`, `ht_dcphase`, `ht_phasor`, `ht_sine`, `ht_trendmode`, `swak_hp`, `swak_bp` |
| **Candles larger than usual** | against what background | The price swings much wider than it did before, whichever way | `atr`, `natr`, `bbw`, `stddev`, `adr`; also `roc`, `si`, `trange`, `avgdev`, `cvi`, `massi`, `rogerssatchell`, `marketfi`, `cdllongline`, `cdlhighwave`, `skew`, `kurtosis`, `SQUEEZE_WAKEUP` |

## Momentum

How hard the price is being pushed, and whether the push gets weaker.

- `rsi` Relative Strength Index. `rsi(14) < 30`: RSI over 14 candles is under 30: oversold.
- `rsi_divergence` RSI divergence at a bottom. `rsi_divergence() > 0`: the price has just turned up from a lower low that RSI did not confirm.
- `qqe` Quantitative Qualitative Estimation. `crosses_above(qqe().rsi, qqe().line)`: the smoothed RSI has just gone over its line.
- `stoch` Stochastic. `crosses_above(stoch(14, 3, 3).k, 20)`: the stochastic over 14 candles has just come back over 20: out of oversold.
- `stochrsi` Stochastic RSI. `crosses_above(stochrsi(14, 14, 3, 3).k, stochrsi(14, 14, 3, 3).d) and stochrsi(14, 14, 3, 3).k < 20`: the two lines cross upwards while RSI is near the lowest it has been over 14 candles.
- `kdj` KDJ Stochastic. `crosses_above(kdj().j, 0)`: the J line comes back from under 0: the sharp fall lets go.
- `smi` Stochastic Momentum Index. `crosses_above(smi().smi, smi().signal) and smi().smi < -40`: the index turns up while it is still stretched downwards.
- `willr` Williams' %R. `willr(14) < -80`: the close is in the lowest fifth of the 14-candle range: oversold.
- `cci` Commodity Channel Index. `cci(20) > 100`: the price is unusually far above its 20-candle average.
- `crsi` Connors Relative Strength Index. `crsi() < 10 and close > sma(close, 200)`: a sharp short dip while the price is above its 200-candle average.
- `roc` Rate of Change. `roc(close, 12) > 10`: the price is over 10 % higher than 12 candles ago.
- `mom` Momentum. `crosses_above(mom(10), 0)`: the price has just become higher than it was 10 candles ago.
- `macd` Moving Average Convergence/Divergence. `crosses_above(macd(12, 26, 9).hist, 0)`: MACD has just crossed its signal line upwards.
- `macdv` MACD-V, Volatility Normalised Momentum. `macdv().macdv > 50 and macdv().hist > 0`: the push up is strong and still growing.
- `apo` Absolute Price Oscillator. `crosses_above(apo(12, 26), 0)`: the fast average has just gone over the slow one.
- `ppo` Percentage Price Oscillator. `ppo(12, 26) > 2`: the fast average is over 2 % above the slow one.
- `ao` Awesome Oscillator. `crosses_above(ao(), 0)`: the short average of the candles has just gone over the long one.
- `ac` Accelerator/Decelerator Oscillator. `ac() > ac()[1] and ac()[1] > ac()[2]`: the push has been growing for two candles.
- `cmo` Chande Momentum Oscillator. `cmo(14) < -50`: three quarters of the last movement went down.
- `tsi` True Strength Index. `crosses_above(tsi(), 0)`: the smoothed push has just turned from down to up.
- `trix` TRIX, change of a triple smoothed average. `crosses_above(trix(15), 0)`: the smooth line has just started to rise.
- `kst` Know Sure Thing. `crosses_above(kst().kst, kst().signal)`: the summed push has just crossed its signal line upwards.
- `coppock` Coppock Curve. `coppock() < 0 and coppock() > coppock()[1]`: the curve turns up while it is still under 0.
- `dosc` Derivative Oscillator. `crosses_above(dosc(), 0)`: the smoothed RSI has just gone over its average.
- `ultosc` Ultimate Oscillator. `ultosc() < 30`: little of the movement was buying on all three lengths.
- `wavetrend` WaveTrend Oscillator. `crosses_above(wavetrend().wt1, wavetrend().wt2) and wavetrend().wt1 < -53`: the oscillator turns up from deep below.
- `fisher` Fisher Transform. `crosses_above(fisher().fisher, fisher().trigger) and fisher().fisher < -1.5`: a sharp turn up from the lower edge of the range.
- `stc` Schaff Trend Cycle. `crosses_above(stc(), 25)`: the cycle has just come up from its bottom.
- `pso` Premier Stochastic Oscillator. `crosses_below(pso(), 0.9)`: the oscillator leaves its upper edge: where its author bought.
- `bop` Balance Of Power. `sma(bop(), 14) > 0.2`: buyers have held the candles on average over the last 14.
- `ibs` Internal Bar Strength. `ibs() > 0.8 and rvol(20) > 2`: the candle closed near its high on twice the usual volume.
- `imi` Intraday Momentum Index. `imi(14) < 30`: red bodies made over 70 % of the movement.
- `psy` Psychological Line. `psy(12) < 25`: fewer than a quarter of the last 12 candles closed higher.
- `qstick` Qstick. `crosses_above(qstick(10), 0)`: the last ten candles have just become green on balance.
- `fosc` Forecast Oscillator. `fosc(14) > 5`: the close is over 5 % above where the last 14 candles pointed.
- `dpo` Detrended Price Oscillator. `crosses_above(dpo(20), 0)`: the price of about ten candles ago has crossed the average.
- `cg` Center of Gravity Oscillator. `crosses_above(cg(10), cg(10)[1])`: the weight of the last prices has just turned to the newest ones.
- `si` Wilder Swing Index. `crosses_above(si(), 0)`: the swing turned from down to up on this candle.
- `asi` Wilder Accumulative Swing Index. `asi() > highest(asi(), 20)[1]`: the swing line is over its high of the 20 candles before.
- `eri` Elder Ray Index (Bull Power / Bear Power). `eri(13).bear < 0 and eri(13).bear > eri(13).bear[1] and ema(close, 13) > ema(close, 13)[1]`: a dip under a rising average that already turns up.
- `wad` Williams' Accumulation/Distribution. `wad() > highest(wad(), 20)[1] and close < highest(close, 20)[1]`: the line is at a new high while the price is not.

## Trend and averages

Which way the price goes once the noise is taken out.

- `sma` Simple Moving Average. `crosses_above(sma(close, 50), sma(close, 200))`: the 50-candle average goes over the 200-candle one: a golden cross.
- `ema` Exponential Moving Average. `close > ema(close, 200) and crosses_above(close, ema(close, 21))`: above the long average the price comes back over the short one.
- `wma` Weighted Moving Average. `crosses_above(close, wma(close, 20))`: the price has just closed over its weighted 20-candle average.
- `dema` Double Exponential Moving Average. `crosses_above(close, dema(close, 21))`: the price has just closed over its quick average.
- `tema` Triple Exponential Moving Average. `crosses_above(tema(close, 9), tema(close, 21))`: the quick average has just gone over the slower one.
- `trima` Triangular Moving Average. `trima(close, 30) > trima(close, 30)[1]`: the calm average is rising.
- `hma` Hull Moving Average. `hma(close, 55) > hma(close, 55)[1] and hma(close, 55)[1] < hma(close, 55)[2]`: the Hull average has just turned up.
- `kama` Kaufman Adaptive Moving Average. `crosses_above(close, kama(close, 10))`: the price has just closed over its adaptive average.
- `t3` Triple Exponential Moving Average (T3). `crosses_above(close, t3(close, 8, 0.7))`: the price has just closed over the T3 line.
- `alma` Arnaud Legoux Moving Average. `crosses_above(close, alma(close, 21))`: the price has just closed over the bell-weighted average.
- `zlema` Zero-Lag Exponential Moving Average. `crosses_above(close, zlema(close, 21))`: the price has just closed over the average without delay.
- `rma` Wilder's Smoothed Moving Average. `close > rma(close, 50)`: the price is over its slow average.
- `vidya` Variable Index Dynamic Average. `crosses_above(close, vidya(close, 12, 9))`: the price has just closed over its adaptive average.
- `frama` Fractal Adaptive Moving Average. `crosses_above(close, frama(16))`: the price has just closed over the fractal average.
- `mcgd` McGinley Dynamic. `crosses_above(close, mcgd(close, 14))`: the price has just closed over the McGinley line.
- `ssf` Ehlers SuperSmoother Filter. `crosses_above(ssf(close, 10), ssf(close, 30))`: the short cleaned line goes over the long one.
- `mama` MESA Adaptive Moving Average. `crosses_above(mama().mama, mama().fama)`: the quick line has just gone over its follower.
- `mavp` Moving average with variable period. `crosses_above(close, mavp(close, ht_dcperiod(close), 5, 50))`: the price closes over an average as long as its own swing.
- `supertrend` SuperTrend. `supertrend(10, 3).trend > supertrend(10, 3).trend[1]`: SuperTrend has just flipped up.
- `alphatrend` AlphaTrend. `alphatrend(1, 14).side > alphatrend(1, 14).side[1]`: AlphaTrend has just turned up.
- `utbot` UT Bot trailing stop. `utbot(2, 10).side > utbot(2, 10).side[1]`: the price has just closed over its trailing stop.
- `sar` Parabolic SAR. `crosses_above(close, sar())`: the dots have just jumped under the price.
- `ichimoku` Ichimoku Kinko Hyo. `crosses_above(close, ichimoku().span_a) and close > ichimoku().span_b`: the price has just closed over the cloud that stands on this candle.
- `alligator` Williams Alligator. `alligator().lips > alligator().teeth and alligator().teeth > alligator().jaw and close > alligator().lips`: the lines are open upwards, and the price is over them.
- `gator` Gator Oscillator. `gator().upper > gator().upper[1] and gator().lower < gator().lower[1]`: both gaps are growing: the trend is gaining.
- `adx` Average Directional Movement Index. `adx(14) > 25 and plus_di(14) > minus_di(14)`: there is a trend, and it goes up.
- `plus_di` Plus Directional Indicator. `crosses_above(plus_di(14), minus_di(14))`: the rising side has just taken over.
- `minus_di` Minus Directional Indicator. `crosses_above(minus_di(14), plus_di(14))`: the falling side has just taken over.
- `aroon` Aroon. `aroon(25).up > 70 and aroon(25).down < 30`: the high is fresh and the low is old: an uptrend.
- `aroonosc` Aroon Oscillator. `crosses_above(aroonosc(25), 0)`: the high has just become fresher than the low.
- `vortex` Vortex Indicator. `crosses_above(vortex(14).plus, vortex(14).minus)`: the rising reach has just become the larger one.
- `er` Kaufman Efficiency Ratio. `er(close, 20) > 0.6 and roc(close, 20) > 0`: the price climbed almost in a straight line.
- `vhf` Vertical Horizontal Filter. `vhf(28) > highest(vhf(28), 50)[1]`: the market is more one-sided than at any time in the last 50 candles.
- `chop` Choppiness Index. `chop(14) > 61.8`: the market is swinging sideways.
- `cti` Correlation Trend Indicator. `cti(close, 20) > 0.9`: the last 20 closes climb almost in a straight line.
- `ce` Chandelier Exit. `crosses_below(close, ce(22, 3).long)`: the price fell more than three usual candles from its high: the rise is over.
- `cksp` Chande Kroll Stop. `close > cksp().high and close > cksp().low`: the price is over both stop lines.
- `fractal` Williams Fractal. `fractal().low > 0`: the low of two candles ago has just been confirmed as a swing low.
- `ha` Heikin-Ashi Candles. `ha().close > ha().open and ha().close[1] < ha().open[1]`: the redrawn candles have just changed from red to green.
- `ht_trendline` Hilbert Transform - Instantaneous Trendline. `crosses_above(close, ht_trendline(close))`: the price has just closed over its own trend line.
- `swak_butter` Swiss Army Knife - Butterworth Filter. `swak_butter(close, 20) > swak_butter(close, 20)[1]`: the cleaned price is rising.
- `swak_gauss` Swiss Army Knife - Gaussian Filter. `crosses_above(close, swak_gauss(close, 20))`: the price has just closed over its cleaned line.

## Bands and channels

The borders the price usually moves between.

- `bbands` Bollinger Bands. `crosses_above(close, bbands(20, 2).upper)`: the price has just closed over the upper border.
- `percentb` Bollinger Bands %B. `percentb(close, 20, 2) < 0`: the price closed under the lower border.
- `bbw` Bollinger BandWidth. `bbw(close, 20, 2) <= lowest(bbw(close, 20, 2), 100)`: the borders are the narrowest of the last 100 candles.
- `kc` Keltner Channels. `close > kc(20, 2, 10).upper`: the price closed over the channel.
- `donchian` Donchian Channels. `close > donchian(20).upper[1]`: the price closed over the high of the 20 candles before.
- `accbands` Acceleration Bands. `close > accbands(20).upper and close[1] > accbands(20).upper[1]`: two closes in a row over the upper border.
- `maenv` Moving Average Envelope. `close < maenv(close, 50, 20).lower`: the price is over 20 % under its 50-candle average.
- `sqzmom` Squeeze Momentum and Level. `sqzmom().squeeze[1] >= 2 and sqzmom().squeeze < 2 and sqzmom().momentum > 0`: the squeeze has just let go, with the push upwards.
- `cpr` Central Pivot Range. `close > cpr().upper`: the price is over the pivot range of the candle before.
- `midprice` Middle of the range. `low < midprice(20) and close > midprice(20)`: the candle dipped under the middle of the range and closed over it.

## Volatility

How large the candles are, whichever way they go.

- `atr` Average True Range. `high - low > 3 * atr(14)[1]`: the candle is over three times larger than usual.
- `natr` Normalized Average True Range. `natr(14) > 3`: a usual candle of this coin covers over 3 % of the price.
- `trange` True Range. `trange() > 2 * atr(14)[1] and ibs() > 0.8`: a candle twice as large as usual that closed near its high.
- `adr` Average Day Range. `high - low > adr(14)[1]`: this candle has already gone further than a usual one.
- `stddev` Standard Deviation. `stddev(close, 20) < 0.5 * sma(stddev(close, 20), 100)`: the closes are twice as crowded as they usually are.
- `avgdev` Average Deviation. `close - sma(close, 14) > 2 * avgdev(close, 14)`: the price is over its average by twice the usual distance.
- `cvi` Chaikin's Volatility. `cvi(10, 10) > 100`: the candles are twice as large as ten candles ago.
- `massi` Mass Index. `highest(massi(), 10) > 27 and crosses_below(massi(), 26.5)`: the hump of wide candles has just closed.
- `rogerssatchell` Rogers-Satchell Volatility. `rogerssatchell(20, 1) > 2 * rogerssatchell(20, 1)[20]`: the swings inside the candles are twice as large as 20 candles ago.
- `rvi` Relative Volatility Index. `crosses_above(rvi(close, 10, 14), 50)`: the large swings have just gone over to the rising side.
- `ulcer` Ulcer Index. `ulcer(close, 50) < 3 and roc(close, 50) > 20`: the price rose over 20 % and hardly dipped on the way.

## Volume and money flow

How much was traded, and whether on rising or on falling candles.

- `rvol` Relative Volume. `rvol(20) > 3 and close > open`: a green candle on over three times the usual volume.
- `vwap` Volume Weighted Average Price. `crosses_above(close, vwap())`: the price has just come back over the average price of the day.
- `vwma` Volume Weighted Moving Average. `vwma(close, 20) > sma(close, 20)`: the higher closes of the last 20 candles were traded more.
- `obv` On Balance Volume. `obv() > highest(obv(), 50)[1] and close < highest(close, 50)[1]`: the volume line is at a new high while the price is not.
- `ad` Chaikin A/D Line. `ad() > sma(ad(), 20) and close < sma(close, 20)`: the line is over its average while the price is under its own.
- `adosc` Chaikin A/D Oscillator. `crosses_above(adosc(3, 10), 0)`: the money flow has just turned in.
- `cmf` Chaikin Money Flow. `cmf(20) > 0.1`: money has been coming in over the last 20 candles.
- `mfi` Money Flow Index. `mfi(14) < 20`: almost all the money of the last 14 candles went with the falls.
- `efi` Elder's Force Index. `crosses_above(efi(13), 0)`: the weight of the volume has just gone over to the rising side.
- `emv` Arms Ease of Movement. `crosses_above(emv(14), 0)`: the price has begun to rise more easily than it falls.
- `kvo` Klinger Volume Oscillator. `crosses_above(kvo().kvo, kvo().signal)`: the flow of volume has just turned up.
- `marketfi` Market Facilitation Index. `marketfi() > marketfi()[1] and volume > volume[1]`: the candle went further per dollar, and more was traded: the move is accepted.
- `nvi` Negative Volume Index. `nvi() > ema(nvi(), 100)`: the price gains on quiet candles.
- `pvi` Positive Volume Index. `pvi() > ema(pvi(), 100)`: the price gains on busy candles.
- `pvt` Price Volume Trend. `pvt() > highest(pvt(), 20)[1]`: the volume line is at its highest of the last 20 candles.
- `pvo` Percentage Volume Oscillator. `pvo(12, 26) > 50`: the recent volume is over half as large again as the longer average.

## Candle patterns

The shape of the last one to five candles, read when a candle closes. On a coin with few trades one order draws the same shapes, so look at the volume too. The textbook patterns that ask for a gap between candles are left out, or counted without it: this market trades round the clock, and a candle opens where the last one closed.

- `cdlengulfing` Engulfing Pattern. `cdlengulfing() > 0 and lowest(mfi(14), 3) < 25`: a bullish engulfing right after the money had been leaving.
- `cdlhammer` Hammer. `cdlhammer() > 0 and rsi(14)[1] < 30`: a hammer when the price was already oversold.
- `inverted_hammer` Inverted Hammer. `inverted_hammer()[1] > 0 and close > high[1]`: the candle after an inverted hammer closed over its high.
- `morning_star` Morning Star. `morning_star() > 0 and mfi(14)[2] < 25`: a morning star that began while the money was leaving.
- `piercing_line` Piercing Line. `piercing_line() > 0 and rvol(20) > 2`: a piercing line on twice the usual volume.
- `cdlharami` Harami Pattern. `cdlharami()[1] > 0 and close > high[1]`: after a pause inside a long red candle the price closed higher.
- `cdlharamicross` Harami Cross Pattern. `cdlharamicross() > 0 and rsi(14) < 30`: a long red candle and a full stop after it, in the oversold area.
- `three_inside` Three Inside Up/Down. `three_inside() > 0`: a fall, a pause and an answer over the start of the fall.
- `three_outside` Three Outside Up/Down. `three_outside() > 0 and lowest(rsi(14), 5) < 30`: an engulfing that went on, soon after the oversold area.
- `cdltakuri` Takuri Line. `cdltakuri() > 0 and low < lowest(low, 20)[1]`: the candle went under the last 20 lows and was bought back whole.
- `cdldragonflydoji` Dragonfly Doji. `cdldragonflydoji() > 0 and rsi(14) < 30`: a dragonfly in the oversold area.
- `cdlmatchinglow` Matching Low. `cdlmatchinglow()[1] > 0 and close > open`: two equal closes and a green candle after them.
- `shooting_star` Shooting Star. `shooting_star() < 0 and rsi(14)[1] > 70`: a shooting star when the price was already overbought.
- `cdlhangingman` Hanging Man. `cdlhangingman()[1] < 0 and close < low[1]`: the candle after a hanging man closed under its low.
- `cdlgravestonedoji` Gravestone Doji. `cdlgravestonedoji() > 0 and rsi(14) > 70`: a gravestone in the overbought area.
- `evening_star` Evening Star. `evening_star() < 0 and rsi(14)[2] > 70`: an evening star that began in the overbought area.
- `dark_cloud_cover` Dark Cloud Cover. `dark_cloud_cover() < 0 and rvol(20) > 2`: a dark cloud on twice the usual volume.
- `three_black_crows` Three Black Crows. `three_black_crows() < 0`: three red candles in a row, each closing near its low.
- `cdlidentical3crows` Identical Three Crows. `cdlidentical3crows()[1] < 0 and close > high[1]`: after three red candles the price closed over the last of them.
- `cdl3whitesoldiers` Three White Soldiers. `cdl3whitesoldiers() > 0 and close[3] < ema(close, 50)[3]`: three strong green candles that began under the average.
- `cdladvanceblock` Advance Block. `cdladvanceblock() < 0 and rsi(14) > 70`: the rise gets weaker in the overbought area.
- `cdlstalledpattern` Stalled Pattern. `cdlstalledpattern()[1] < 0 and close < low[1]`: the rise stopped, and the next candle closed under it.
- `cdlhikkake` Hikkake Pattern. `cdlhikkake() > 100`: a false step down has just been proved false.
- `cdlhikkakemod` Modified Hikkake Pattern. `cdlhikkakemod() > 0`: a false step down out of a very tight range, just made or already proved false.
- `cdlmarubozu` Marubozu. `cdlmarubozu() > 0 and close > highest(high, 20)[1]`: a full green candle that closed over the last 20 highs.
- `cdlclosingmarubozu` Closing Marubozu. `cdlclosingmarubozu() > 0 and rvol(20) > 2`: a long green candle closed at its high on twice the usual volume.
- `cdlbelthold` Belt-hold. `cdlbelthold() > 0 and low < lowest(low, 20)[1]`: from a new low the price only went up.
- `cdllongline` Long Line Candle. `cdllongline() > 0 and cdllongline()[1] > 0`: two long green candles in a row.
- `cdlshortline` Short Line Candle. `cdlshortline()[1] > 0 and close > high[1]`: a small green candle, then a close over its high.
- `cdldoji` Doji. `cdldoji() > 0 and rsi(14) > 70`: a doubt in the overbought area.
- `cdllongleggeddoji` Long Legged Doji. `cdllongleggeddoji() > 0 and rvol(20) > 3`: a fight without a winner on three times the usual volume.
- `cdlrickshawman` Rickshaw Man. `cdlrickshawman() > 0 and natr(14) > 3`: a wide candle of a lively coin that ended in its middle.
- `cdlspinningtop` Spinning Top. `cdlspinningtop() > 0 and roc(close, 5)[1] > 10`: a doubt after a rise of over 10 % in five candles.
- `cdlhighwave` High-Wave Candle. `cdlhighwave() < 0 or cdlhighwave() > 0`: a candle with very long wicks on both sides, of either colour.

## Statistics and cycles

Slopes, medians, ranks, correlation and the rhythm of the price.

- `linearreg` Linear Regression. `crosses_above(close, linearreg(close, 50))`: the price has just gone over its 50-candle regression line.
- `linearreg_slope` Linear Regression Slope. `linearreg_slope(close, 20) > 0.1 * atr(14)`: the price climbs by over a tenth of a usual candle every candle.
- `linearreg_intercept` Linear Regression Intercept. `linearreg(close, 50) > 1.2 * linearreg_intercept(close, 50)`: the line through the last 50 closes climbed over 20 % from end to end.
- `tsf` Time Series Forecast. `close < tsf(close, 14)[1]`: the price came in under where the last candles pointed.
- `median` Rolling Median. `volume > 5 * median(volume, 50)[1]`: five times the middle volume of the last 50 candles.
- `percentile` Percentile (nearest rank). `close > percentile(close, 100, 95)[1]`: the close is over a level that only 5 of the last 100 closes were above.
- `percentrank` Percent Rank. `percentrank(bbw(close, 20, 2), 100) < 5`: the bands are narrower than on 95 % of the last 100 candles.
- `skew` Rolling Skewness. `skew(roc(close, 1), 50) > 1`: among the last 50 moves the largest ones were rises.
- `kurtosis` Rolling Excess Kurtosis. `kurtosis(roc(close, 1), 50) > 3`: the last 50 moves had far more jumps than the bell curve expects.
- `sharpe` Rolling Sharpe Ratio. `sharpe(close, 50, 0, 1) > 0.3`: the last 50 candles climbed steadily.
- `sortino` Rolling Sortino Ratio. `sortino(close, 50, 0, 1) > 0.5`: the last 50 candles climbed with small falls.
- `correl` Correlation. `correl(close, volume, 30) > 0.7`: the higher the price went, the more was traded.
- `beta` Beta. `beta(ema(close, 50), close, 30) > 2`: the price moves over twice as much as its slow average.
- `ht_dcperiod` Hilbert Transform - Dominant Cycle Period. `ht_dcperiod(close) < 15`: the price swings quickly, a full swing in under 15 candles.
- `ht_dcphase` Hilbert Transform - Dominant Cycle Phase. `crosses_above(ht_dcphase(close), 270)`: the swing is passing its low.
- `ht_phasor` Hilbert Transform - Phasor Components. `crosses_above(ht_phasor(close).in_phase, 0)`: the swing has just gone over its middle.
- `ht_sine` Hilbert Transform - SineWave. `crosses_above(ht_sine(close).lead, ht_sine(close).sine) and ht_trendmode(close) < 1`: in a swinging market the swing turns up.
- `ht_trendmode` Hilbert Transform - Trend vs Cycle Mode. `ht_trendmode(close) > ht_trendmode(close)[1]`: a swinging market has just gone over to a trend.
- `swak_hp` Swiss Army Knife - High-Pass Filter. `swak_hp(close, 40) + atr(14) < 0`: the price is over a usual candle under its trend.
- `swak_bp` Swiss Army Knife - Band-Pass Filter. `swak_bp(close, 20) > swak_bp(close, 20)[1] and swak_bp(close, 20)[1] < swak_bp(close, 20)[2]`: the 20-candle swing has just turned up.
- `typprice` Typical Price. `ema(typprice(), 20) > ema(typprice(), 20)[1]`: the average of whole candles is rising.
- `avgprice` Average Price. `close > avgprice() and close[1] < avgprice()[1]`: the candle closed in its upper part after one that closed in its lower part.
- `medprice` Median Price. `close > medprice()`: the candle closed in its upper half.
- `wclprice` Weighted Close Price. `crosses_above(ema(wclprice(), 9), ema(wclprice(), 21))`: the fast average of whole candles goes over the slow one.

## Support and resistance (Qwerti)

The levels Qwerti draws on the chart by itself, and what happens at them.

- `support_zone` Support zone. `{ "field": "levelDistancePercent", "level": "support_zone", "timeframe": "1H", "max": 2 }`: act only when the price is within 2 % of a support of the hourly chart.
- `resistance_zone` Resistance zone. `{ "field": "levelDistancePercent", "level": "resistance_zone", "timeframe": "1H", "min": 10 }`: act only when the next resistance of the hourly chart is 10 % away or more.
- `possible_support.appear` Possible support found. `{ "kind": "candidate_zone_event", "types": ["appear"], "myCoins": true }`: wake my rule when this happens on a coin I hold: possible support found.
- `possible_support.touch` Price touched a possible support. `{ "kind": "candidate_zone_event", "types": ["touch"], "myCoins": true }`: wake my rule when this happens on a coin I hold: price touched a possible support.
- `possible_support.entry` Price entered a possible support. `{ "kind": "candidate_zone_event", "types": ["entry"], "myCoins": true }`: wake my rule when this happens on a coin I hold: price entered a possible support.
- `possible_support.no_fill` Price bounced off the edge of a possible support. `{ "kind": "candidate_zone_event", "types": ["no_fill"], "myCoins": true }`: wake my rule when this happens on a coin I hold: price bounced off the edge of a possible support.
- `possible_support.at_risk` Possible support at risk. `{ "kind": "candidate_zone_event", "types": ["at_risk"], "myCoins": true }`: wake my rule when this happens on a coin I hold: possible support at risk.
- `possible_support.broken` Possible support broken. `{ "kind": "candidate_zone_event", "types": ["broken"], "myCoins": true }`: wake my rule when this happens on a coin I hold: possible support broken.
- `possible_support.returned` Price back above a possible support. `{ "kind": "candidate_zone_event", "types": ["returned"], "myCoins": true }`: wake my rule when this happens on a coin I hold: price back above a possible support.
- `possible_support.map_confirmed` Possible support became a zone. `{ "kind": "candidate_zone_event", "types": ["map_confirmed"], "myCoins": true }`: wake my rule when this happens on a coin I hold: possible support became a zone.
- `possible_support.flip_confirmed` Old resistance turned support. `{ "kind": "candidate_zone_event", "types": ["flip_confirmed"], "myCoins": true }`: wake my rule when this happens on a coin I hold: old resistance turned support.
- `possible_support.gone` Possible support no longer watched. `{ "kind": "candidate_zone_event", "types": ["gone"], "myCoins": true }`: wake my rule when this happens on a coin I hold: possible support no longer watched.

## Trendlines (Qwerti)

The sloping lines Qwerti draws on the chart by itself.

- `trendline` Trendline. `{ "field": "levelDistancePercent", "level": "support_line", "timeframe": "1H", "max": 2 }`: act only when the price is within 2 % of the sloping line under it on the hourly chart.

## Chart signals (Qwerti)

Ready events Qwerti sees on the chart as they happen.

- `FLOW_SURGE` Buying surge. `{ "kind": "signal_trigger", "rules": ["FLOW_SURGE"], "myCoins": true }`: wake my rule when this happens on a coin I hold: buying surge.
- `BREAKOUT_FLOW` Breakout above resistance. `{ "kind": "signal_trigger", "rules": ["BREAKOUT_FLOW"], "myCoins": true }`: wake my rule when this happens on a coin I hold: breakout above resistance.
- `BREAKOUT_FLOW.attempt` Breakout attempt on buying. `{ "kind": "signal_trigger", "rules": ["BREAKOUT_FLOW"], "myCoins": true }`: wake my rule when this happens on a coin I hold: breakout above resistance.
- `BREAKOUT_FLOW.detected` Candle closed above resistance. `{ "kind": "signal_trigger", "rules": ["BREAKOUT_FLOW"], "myCoins": true }`: wake my rule when this happens on a coin I hold: breakout above resistance.
- `BREAKOUT_FLOW.accepted` Breakout held above resistance. `{ "kind": "signal_trigger", "rules": ["BREAKOUT_FLOW"], "myCoins": true }`: wake my rule when this happens on a coin I hold: breakout above resistance.
- `SUPPORT_RECLAIM` Dip bought back at support. `{ "kind": "signal_trigger", "rules": ["SUPPORT_RECLAIM"], "myCoins": true }`: wake my rule when this happens on a coin I hold: dip bought back at support.
- `SUPPORT_ABSORPTION` Selling absorbed at support. `{ "kind": "signal_trigger", "rules": ["SUPPORT_ABSORPTION"], "myCoins": true }`: wake my rule when this happens on a coin I hold: selling absorbed at support.
- `PRE_BREAKOUT_PRESSURE` Buyers pressing under resistance. `{ "kind": "signal_trigger", "rules": ["PRE_BREAKOUT_PRESSURE"], "myCoins": true }`: wake my rule when this happens on a coin I hold: buyers pressing under resistance.
- `SQUEEZE_WAKEUP` Tight range waking up. `{ "kind": "signal_trigger", "rules": ["SQUEEZE_WAKEUP"], "myCoins": true }`: wake my rule when this happens on a coin I hold: tight range waking up.
- `CAPITULATION_REVERSAL` Buyers step in after a sell-off. `{ "kind": "signal_trigger", "rules": ["CAPITULATION_REVERSAL"], "myCoins": true }`: wake my rule when this happens on a coin I hold: buyers step in after a sell-off.
- `PULLBACK_RESUMPTION` Buyers back after a pullback. `{ "kind": "signal_trigger", "rules": ["PULLBACK_RESUMPTION"], "myCoins": true }`: wake my rule when this happens on a coin I hold: buyers back after a pullback.
- `SUPPORT_HOLD` Support holding. `{ "kind": "signal_trigger", "rules": ["SUPPORT_HOLD"], "myCoins": true }`: wake my rule when this happens on a coin I hold: support holding.
- `FAILED_BREAKOUT` Breakout failed. `{ "kind": "signal_trigger", "rules": ["FAILED_BREAKOUT"], "myCoins": true }`: wake my rule when this happens on a coin I hold: breakout failed.

## Arithmetic

Highest, lowest, sum, logarithm: the glue between the rest, not indicators.

- `max` Highest of the last candles. `close > highest(high, 20)[1]`: the price is over the high of the 20 candles before this one.
- `min` Lowest of the last candles. `low < lowest(low, 20)[1]`: the price is under the low of the 20 candles before this one.
- `sum` Sum of the last candles. `sum(volume, 12) > 3 * sum(volume, 12)[12]`: the last 12 candles traded three times more than the 12 before them.
- `cumsum` Running sum. `cumsum(roc(close, 1)) > ema(cumsum(roc(close, 1)), 50)`: the summed moves are over their own average.
- `add` Plus. `add(high, low) / 2 > ema(close, 20)`: the middle of the candle is over the average.
- `sub` Minus. `sub(ema(close, 9), ema(close, 21)) > 0`: the fast average is over the slow one.
- `mult` Times. `close > mult(sma(close, 50), 1.2)`: the price is over 20 % above its average.
- `div` Divided by. `div(close, sma(close, 200)) > 1.5`: the price is one and a half times its long average.
- `ln` Natural logarithm. `linearreg_slope(ln(close), 20) > 0.01`: the price climbs by over 1 % per candle, along its straight line.
- `exp` Exponent. `exp(linearreg_slope(ln(close), 20)) > 1.01`: the price climbs by over 1 % per candle, along its straight line.
- `sqrt` Square root. `sqrt(var(close, 20)) > atr(14)`: the closes are scattered wider than a usual candle.
- `floor` Round down. `floor(close / 10) > floor(close[1] / 10)`: the price has just gone over a round ten.
- `ceil` Round up. `ceil(close / 10) < ceil(close[1] / 10)`: the price has just fallen under a round ten.
- `tanh` Hyperbolic tangent. `tanh(cci(20) / 100) > 0.9`: the price is far above its average, on a scale from −1 to 1.
- `atan` Arctangent. `atan(linearreg_slope(close, 20) / atr(14)) > 0.1`: the trend climbs at a clear angle, counted in usual candles.
- `sin` Sine. `sin(ht_dcphase(close) * 0.01745) > 0.9`: the swing of the price is near its top.
- `cos` Cosine. `cos(ht_dcphase(close) * 0.01745) > 0`: the swing of the price is on its way up.
- `tan` Tangent. `tan(ht_dcphase(close) * 0.01745) > 1`: the swing of the price is in the second half of a climb or of a fall.
- `asin` Arcsine. `asin(cti(close, 20)) > 1`: the closes fit a straight climb closely.
- `acos` Arccosine. `acos(correl(close, volume, 30)) < 0.8`: the price and the volume go the same way.
- `sinh` Hyperbolic sine. `sinh(cci(20) / 100) > 2`: the price is far above its average, with the far values stretched.
- `cosh` Hyperbolic cosine. `cosh(cci(20) / 100) > 3`: the price is far from its average, on either side.
