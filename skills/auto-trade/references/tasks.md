<!-- Written by `npm run gen:rule-blocks`: do not edit by hand -->

# From a person's words to the blocks of a rule

Find the task the person's words are nearest to; two or three may fit at once (an entry, a way out, the limits). Each names the
blocks that say it, what to ask, what to tell before it is switched on and what stands near it but is not there. What each block
means: blocks.md. These are not strategies, and none of them is said to earn: the choice and every number are the person's.

## `follow-wallet`: buy after a named wallet buys, sell when it sells

They say: "Buy $50 of whatever this wallet buys"; "When he sells, I sell"; "Follow him only into coins under 100K"; "Repeat his big buys, not the crumbs".

- Events: `wallet_trade`
- Filters: `tradeUsd`, `marketCapUsd`, `tokenAgeHours`
- Actions: `buy`, `sell`
- Limits: `maxEntryLossPercent`, `quietSec`
- Ask:
  - The wallet's address, and from what size its buy counts.
  - How much to buy each time, and what bounds the rule in all (task strategy-limits).
  - How they get out: when he sells, by their own stop and take profit, or both.
  - How much dearer than his price they still agree to buy.
- Tell them first:
  - It cannot be the person's own Terminal wallet: a rule that trades does not listen to it.
  - To repeat everything a wallet does, its share sold included, a copy rule is simpler: one rule for both sides, skill copy-trade. This task is for a wallet's trade under conditions a copy rule does not have.
  - "He sells, I sell" is a second rule: side sell, sell with scope key_lots.
  - His top-ups of the same coin fire the rule again: quietSec keeps it silent on that coin for a time.
  - The buy comes seconds after his, usually at another price: get_wallet_copyability shows what a follower of this wallet got.
  - If you add them: filters on the coin's state (liquidity, volume, price change, age …) cost 1 unit of the daily norm for each event checked.
- Near it, and not there (the last section says what to offer): `lost-on`, `wallet-habits`, `exit-like-the-wallet`, `transfers`

Example. The numbers are invented: ask the person for theirs, never use these. "Buy $50 after this wallet when it puts in over $1,000 and the coin is under a 100K market cap, no more than 10 % above its price. He sells, I sell. Stop 30 %."

```json
{
  "name": "After my wallet: buy",
  "when": {"kind":"wallet_trade","wallets":["7xKXtg2CW87d97TXJSDpbD5jBkheTqA83TZRuJosgAsU"],"side":"buy"},
  "onlyIf": [{"field":"tradeUsd","min":1000},{"field":"marketCapUsd","max":100000}],
  "do": [{"kind":"buy","amountUsd":"50","stopLossPercent":30}],
  "protection": {"maxEntryLossPercent":10},
  "quietSec": 86400
}
```

```json
{
  "name": "After my wallet: sell",
  "when": {"kind":"wallet_trade","wallets":["7xKXtg2CW87d97TXJSDpbD5jBkheTqA83TZRuJosgAsU"],"side":"sell"},
  "do": [{"kind":"sell","percent":100,"scope":"key_lots","whenLate":"sell"}]
}
```

## `tracker-buys`: any wallet of the person's own Tracker bought or sold

They say: "Ping me when anyone in my Tracker buys"; "Buy what my wallets buy, coins under 1M only"; "Tell me when one of mine sells big".

- Events: `wallet_trade`
- Filters: `tradeUsd`, `marketCapUsd`, `tokenAgeHours`, `chainId`
- Actions: `telegram`, `buy`
- Limits: `quietSec`, `maxFiringsPerHour`
- Ask:
  - Buys, sells or both (a rule that buys or sells takes one side), and from what size.
  - Only to be told, or to buy: then how much and how to get out.
- Tell them first:
  - The Tracker is read live: a wallet they add later counts at once.
  - Their own Terminal wallets in the Tracker are heard only by a rule that tells: one that trades passes them over.
  - The Tracker itself may already send these trades to Telegram: deliveryNotes say when a message would come twice.
  - If you add them: filters on the coin's state (liquidity, volume, price change, age …) cost 1 unit of the daily norm for each event checked.
- Near it, and not there (the last section says what to offer): `own-list-crowd`, `wallet-habits`

Example. The numbers are invented: ask the person for theirs, never use these. "Telegram me when anyone in my Tracker buys for over $5,000."

```json
{
  "name": "Big buys in my Tracker",
  "when": {"kind":"wallet_trade","source":"tracker","side":"buy"},
  "onlyIf": [{"field":"tradeUsd","min":5000}],
  "do": [{"kind":"telegram"}]
}
```

## `alpha-crowd`: several Alpha wallets (KOLs, Smart Money) bought one coin within a time

They say: "Buy $20 when 5 Alpha are in the same coin"; "3 KOLs in 5 minutes on a fresh coin: grab it"; "Only when they put real money in, over 3K net"; "If 5 of them pile in and it breaks out, buy".

- Events: `alpha_cluster`
- Filters: `marketCapUsd`, `tokenAgeHours`, `priceVsHighPercent`, `volumeSurge`, `anyOf`
- Actions: `buy`, `telegram`
- Limits: `quietSec`, `maxEntryLossPercent`
- Ask:
  - How many wallets, within what time; KOLs, Smart Money or both.
  - Which coins: market cap, age, chain.
  - How much to buy each time, and what bounds the rule in all (task strategy-limits).
  - How to get out: a stop, a take profit, a trailing stop, a time (task ways-out). No stop named = ask, and say that nothing sells on a fall without one.
  - Whether the same coin may be bought again: never (oncePerToken), or after how long (quietSec).
- Tell them first:
  - It fires when the count is reached, so the first of them already have a better price: maxEntryLossPercent holds the entry near the price of the buy that fired it.
  - A coin younger than the filter's window has no breakout to measure, one younger than 10 minutes no volume surge: the rule stays silent on it.
  - Filters on the coin's state (liquidity, volume, price change, age …) cost 1 unit of the daily norm for each event checked.
  - It can be counted on the past first, free (task test-first).
- Near it, and not there (the last section says what to offer): `lost-on`, `alpha-average-price`, `alpha-selling`, `own-list-crowd`, `holders-any-coin`

Example. The numbers are invented: ask the person for theirs, never use these. "Buy $20 when 5 Alpha wallets buy a coin within 15 minutes, under a 200K market cap, and only if it breaks its hourly high or the volume triples. Stop 30 %, take 50 %, one time a day per coin."

```json
{
  "name": "5 Alpha in 15 minutes",
  "when": {"kind":"alpha_cluster","window":"15m","minWallets":5},
  "onlyIf": [{"field":"marketCapUsd","max":200000},{"anyOf":[{"field":"priceVsHighPercent","window":"1h","min":0},{"field":"volumeSurge","window":"1h","min":3}]}],
  "do": [{"kind":"buy","amountUsd":"20","stopLossPercent":30,"takeProfitPercent":50}],
  "quietSec": 86400
}
```

## `crowd-already-in`: something happens on a coin, and it matters how many are in it already

They say: "It broke out, but take it only if 2 Alpha bought it within the hour"; "It touched support, and Alpha are buying it: get in"; "He bought: follow only if he is the first of them"; "At least 50 different wallets bought it this hour, not one bot"; "Do not chase: a crowd bought it in the last minutes, skip".

- Events: `wallet_trade`, `signal_trigger`, `candidate_zone_event`
- Filters: `alphaBought`, `alphaHolding`, `tradeUsd`, `uniqueBuyers`, `uniqueSellers`, `marketCapUsd`
- Actions: `buy`, `telegram`
- Limits: `quietSec`
- Ask:
  - Alpha wallets (alphaBought), or any wallets at all (uniqueBuyers).
  - At least how many, or at most: a crowd that confirms, or one that came too early for them.
  - Within what time.
  - How much to buy each time, and what bounds the rule in all (task strategy-limits).
  - How to get out: a stop, a take profit, a trailing stop, a time (task ways-out). No stop named = ask, and say that nothing sells on a fall without one.
- Tell them first:
  - alphaBought counts people and is free. Buys from $20 count, his own that woke the rule too: max 1 beside an Alpha wallet's buy, with tradeUsd min 20, means that he is the first.
  - uniqueBuyers counts wallets, not people: one person may own many. It costs 1 unit an event, and a backtest cannot count it.
  - How many bought and still hold is alphaHolding; to wait until they come in is a step (task alpha-then-breakout for the order Alpha first).
  - A coin that is not under Qwerti's technical analysis is silent until it is put there (update_ta_tokens).
  - It can be counted on the past first, free (task test-first).
- Near it, and not there (the last section says what to offer): `trade-flow`, `holders-any-coin`, `wallet-habits`

Example. The numbers are invented: ask the person for theirs, never use these. "A coin on my technical analysis list breaks out on the 15-minute chart: buy $30, but only if 2 or more Alpha bought it within the hour and at least 50 different wallets did. Stop 15 %, take 40 %."

```json
{
  "name": "Breakout with a crowd",
  "when": {"kind":"signal_trigger","rules":["BREAKOUT_FLOW"],"myTaTokens":true,"timeframes":["15m"]},
  "onlyIf": [{"field":"alphaBought","window":"1h","min":2},{"field":"uniqueBuyers","window":"1h","min":50}],
  "do": [{"kind":"buy","amountUsd":"30","stopLossPercent":15,"takeProfitPercent":40}],
  "quietSec": 86400
}
```

## `calm-coin`: not into a coin that swings too hard, or only into one that does

They say: "Skip it if it already swung 100 % within the hour"; "Calm coins only"; "I want one that moves at least 20 % a day".

- Filters: `priceRangePercent`, `priceChangePercent`, `priceVsHighPercent`, `ownTrigger`
- Actions: `buy`, `telegram`
- Ask:
  - Over how many minutes or hours, and how wide a swing is too much, or too little.
  - The swing itself (priceRangePercent), or which way the price went (priceChangePercent).
- Tell them first:
  - It is the window's highest price against its lowest: 100 = the high was twice the low, whether it went up or down.
  - A long wick on the chart may be one crooked trade: where it alone decides, the rule stays silent and its history shows the swing with the wick and without it.
  - On a coin younger than the window the rule stays silent.
  - "Its usual candle" (atr) and bands are for a trigger of their own (task own-chart-moment); a stop measured in candles is not there.
  - If you add them: filters on the coin's state (liquidity, volume, price change, age …) cost 1 unit of the daily norm for each event checked.
  - It can be counted on the past first, free (task test-first).
- Near it, and not there (the last section says what to offer): `level-exits`, `size-from-risk`

Example. The numbers are invented: ask the person for theirs, never use these. "3 Alpha buy a coin within an hour: buy $25, but not if its price swung over 60 % within the last 4 hours. Stop 20 %."

```json
{
  "name": "3 Alpha, a calm coin",
  "when": {"kind":"alpha_cluster","window":"1h","minWallets":3},
  "onlyIf": [{"field":"priceRangePercent","window":"4h","max":60}],
  "do": [{"kind":"buy","amountUsd":"25","stopLossPercent":20}],
  "quietSec": 86400
}
```

## `one-launchpad`: only coins of chosen launchpads, or only before or after they migrate

They say: "Follow him, but Pump.fun coins only"; "Only coins that have not migrated yet"; "Not the ones still on their curve"; "Never from launchpads where the creator can take the pool out".

- Events: `wallet_trade`, `alpha_cluster`, `token_migrated`
- Filters: `launchpad`, `launchpadStage`, `tokenAgeHours`
- Actions: `buy`, `telegram`
- Limits: `quietSec`
- Ask:
  - Which launchpads: they name those they want, one to leave out cannot be asked.
  - Still on the curve, already migrated, or either.
- Tell them first:
  - Coins with no curve tell no stage: those of Clanker, Zora, Bankr and Long.xyz, and most Pons coins of Robinhood Chain, which are launched straight into a pool. With launchpadStage the rule stays silent on them.
  - Whether a coin on its curve can be bought at all shows get_quote on one such coin: look before the rule spends money.
  - If you add them: filters on the coin's state (liquidity, volume, price change, age …) cost 1 unit of the daily norm for each event checked.
  - It can be counted on the past first, free (task test-first).
- Near it, and not there (the last section says what to offer): `before-migration`, `after-migration`, `safety`, `liquidity-pulled`

Example. The numbers are invented: ask the person for theirs, never use these. "After this wallet, but only coins of Pump.fun that are still on their curve: buy $15, stop 40 %, sell what is left in an hour."

```json
{
  "name": "After my wallet, Pump.fun curve only",
  "when": {"kind":"wallet_trade","wallets":["7xKXtg2CW87d97TXJSDpbD5jBkheTqA83TZRuJosgAsU"],"side":"buy"},
  "onlyIf": [{"field":"launchpad","in":["Pump.fun"]},{"field":"launchpadStage","in":["curve"]}],
  "do": [{"kind":"buy","amountUsd":"15","stopLossPercent":40,"exitAfterMinutes":60}],
  "quietSec": 86400
}
```

## `breakout`: a coin breaks a level or its high

They say: "Buy the breakout"; "Get in when it goes over its high of the day on volume"; "It is pressing under resistance, buy a bit early".

- Events: `signal_trigger`
- Filters: `priceVsHighPercent`, `volumeSurge`, `levelDistancePercent`, `alphaHolding`, `tokenMarketCapUsd`, `liquidityUsd`
- Actions: `buy`, `telegram`
- Limits: `quietSec`, `maxEntryLossPercent`
- Ask:
  - Which coins: named ones, the coins they hold, their own list under technical analysis, coins that migrated lately (migratedTokens), or every coin on Qwerti's lists (both loud).
  - A level drawn on the chart (signal_trigger), or the high of the last hour, 90 minutes, day (priceVsHighPercent beside another event).
  - On which chart, 5 minutes or 4 hours.
  - How much to buy each time, and what bounds the rule in all (task strategy-limits).
  - How to get out: a stop, a take profit, a trailing stop, a time (task ways-out). No stop named = ask, and say that nothing sells on a fall without one.
- Tell them first:
  - One breakout fires up to three times (an attempt, a candle closed above, held above), and one stage cannot be picked: quietSec keeps it to one buy.
  - A breakout may fail: FAILED_BREAKOUT can sell it (task chart-broke-sell).
  - "Only if the next resistance is far enough" is the filter levelDistancePercent with min: task room-to-grow.
  - "And 2 Alpha are in it too" is task crowd-already-in; "first they came in, then it broke out" is task alpha-then-breakout.
  - A coin that is not under Qwerti's technical analysis is silent until it is put there (update_ta_tokens).
  - Filters on the coin's state (liquidity, volume, price change, age …) cost 1 unit of the daily norm for each event checked.
  - It can be counted on the past first, free (task test-first).
- Near it, and not there (the last section says what to offer): `chart-history`, `level-exits`

Example. The numbers are invented: ask the person for theirs, never use these. "BONK breaks out on the hourly chart with double the usual volume: buy $50, stop 10 %, then trail 15 % under the high."

```json
{
  "name": "BONK breakout",
  "when": {"kind":"signal_trigger","rules":["BREAKOUT_FLOW"],"tokens":["792703809:DezXAZ8z7PnrnRJjz3wXBoRgixCa6xjnB7YaB1pPB263"],"timeframes":["1H"]},
  "onlyIf": [{"field":"volumeSurge","window":"4h","min":2}],
  "do": [{"kind":"buy","amountUsd":"50","stopLossPercent":10,"trailingStop":{"dropPercent":15}}],
  "quietSec": 86400
}
```

## `support-bounce`: a coin came to a support and holds

They say: "Buy the bounce off support"; "When it touches the zone and does not break, get in"; "They pierced support and bought it right back: buy".

- Events: `candidate_zone_event`, `signal_trigger`
- Filters: `volumeSurge`, `liquidityUsd`, `market_delta`
- Actions: `buy`, `telegram`
- Limits: `quietSec`
- Ask:
  - Which coins: named ones, the coins they hold, their own list under technical analysis, coins that migrated lately (migratedTokens), or every coin on Qwerti's lists (both loud).
  - What counts as the bounce: the touch itself (more often, less certain) or buyers stepping in (SUPPORT_HOLD, SUPPORT_RECLAIM, SUPPORT_ABSORPTION).
  - How much to buy each time, and what bounds the rule in all (task strategy-limits).
  - How to get out: a stop, a take profit, a trailing stop, a time (task ways-out). No stop named = ask, and say that nothing sells on a fall without one.
- Tell them first:
  - An event of a possible support carries no price of the coin: maxEntryLossPercent then buys nothing, leave it out.
  - The stop is a percent of the price paid, not "under the zone": read the zone with get_token_zones and tell them which percent it means today.
  - A coin that is not under Qwerti's technical analysis is silent until it is put there (update_ta_tokens).
  - If you add them: filters on the coin's state (liquidity, volume, price change, age …) cost 1 unit of the daily norm for each event checked.
- Near it, and not there (the last section says what to offer): `level-exits`, `chart-history`

Example. The numbers are invented: ask the person for theirs, never use these. "When BONK's support holds on the 1H or 4H chart, buy $40, stop 8 %, sell half at +15 % and the rest at +30 %."

```json
{
  "name": "BONK support holds",
  "when": {"kind":"signal_trigger","rules":["SUPPORT_HOLD","SUPPORT_RECLAIM"],"tokens":["792703809:DezXAZ8z7PnrnRJjz3wXBoRgixCa6xjnB7YaB1pPB263"],"timeframes":["1H","4H"]},
  "do": [{"kind":"buy","amountUsd":"40","stopLosses":[{"percent":8,"sharePercent":100}],"takeProfits":[{"percent":15,"sharePercent":50},{"percent":30,"sharePercent":50}]}],
  "quietSec": 86400
}
```

## `room-to-grow`: where the price stands against support and resistance: buy only with room to the next resistance, or only right at a support

They say: "Buy after Alpha only if there is room to grow, 10 % to the next resistance"; "Take the breakout only if nothing hangs right above it"; "RSI is low and it sits on support: tell me"; "Not under a resistance, that is where they sell".

- Events: `alpha_cluster`, `wallet_trade`, `signal_trigger`, `own_trigger`
- Filters: `levelDistancePercent`, `ownTrigger`
- Actions: `buy`, `telegram`
- Limits: `quietSec`, `oncePerToken`
- Ask:
  - Room to the next level (min), or right at a level (max), and how many percent.
  - Which level: a support or a resistance, a zone or a sloping line.
  - On which chart: 5 or 15 minutes for a coin a few hours old, 1 or 4 hours for one that has traded for days.
  - How much to buy each time, and what bounds the rule in all (task strategy-limits).
  - How to get out: a stop, a take profit, a trailing stop, a time (task ways-out). No stop named = ask, and say that nothing sells on a fall without one.
- Tell them first:
  - min = how much road is left to the next level, max = the price is at the level. A resistance the price has just broken is behind it and does not count; a support zone it has just fallen through hangs over it and does.
  - The level is asked about once, at the moment of the event: the rule does not wait for the price to come to it.
  - No resistance above at all counts as room.
  - A coin that trades under $50,000 a day has no zones, one with too few candles has no levels: the rule stays silent on it and list_event_rules says which. Many coins Alpha buys are that young, so offer 5m or 15m for them.
  - A percent, not a price: the stop and the take profit do not move with the level.
  - Each check costs 1 unit of the daily norm.
  - On the past it can be tested too: the zones and sloping lines are drawn anew off the candles closed by the event; beside a signal_trigger event on the level's own timeframe the zones are those Qwerti wrote down with that signal.
- Near it, and not there (the last section says what to offer): `chart-history`, `level-exits`

Example. The numbers are invented: ask the person for theirs, never use these. "Buy $25 when 3 Alpha buy a coin within an hour, only if the next resistance on its 15-minute chart is 10 % away or more, stop 15 %. And message me when SOL on 15 minutes is oversold within 2 % of a support of the hourly chart."

The trigger was saved before: "Oversold on volume" = rsi(14) < 30 and volume > 3 * sma(volume, 20)[1] on 15m.

```json
{
  "name": "3 Alpha, room to grow",
  "when": {"kind":"alpha_cluster","window":"1h","minWallets":3},
  "onlyIf": [{"field":"levelDistancePercent","level":"resistance_zone","timeframe":"15m","min":10}],
  "do": [{"kind":"buy","amountUsd":"25","stopLossPercent":15}],
  "quietSec": 86400
}
```

```json
{
  "name": "SOL oversold at support",
  "when": {"kind":"own_trigger","trigger":"Oversold on volume","tokens":["792703809:11111111111111111111111111111111"]},
  "onlyIf": [{"field":"levelDistancePercent","level":"support_zone","timeframe":"1H","max":2}],
  "do": [{"kind":"telegram"}],
  "quietSec": 3600
}
```

## `wakes-up`: a quiet coin wakes up: its volume jumps

They say: "An old coin came alive, volume 5 times the usual"; "It sat in a tight range and moved on volume"; "Tell me when volume explodes in my coins"; "Over $200K in the last 17 minutes: tell me".

- Events: `signal_trigger`
- Filters: `volumeSurge`, `volumeUsd`, `priceChangePercent`, `tokenAgeHours`
- Actions: `buy`, `telegram`
- Limits: `quietSec`
- Ask:
  - Which coins: named ones, the coins they hold, their own list under technical analysis, coins that migrated lately (migratedTokens), or every coin on Qwerti's lists (both loud).
  - How many times the usual volume, or how much in USD, over how many minutes or hours: any number of minutes will do.
  - Up only, or either way: volume alone does not tell (priceChangePercent does).
  - How much to buy each time, and what bounds the rule in all (task strategy-limits).
  - How to get out: a stop, a take profit, a trailing stop, a time (task ways-out). No stop named = ask, and say that nothing sells on a fall without one.
- Tell them first:
  - No event says "volume jumped" on any coin in the market: it is a filter beside a chart signal (SQUEEZE_WAKEUP, FLOW_SURGE) or another event.
  - A coin that is not under Qwerti's technical analysis is silent until it is put there (update_ta_tokens).
  - Filters on the coin's state (liquidity, volume, price change, age …) cost 1 unit of the daily norm for each event checked.
- Near it, and not there (the last section says what to offer): `trade-flow`, `after-buy-checks`

Example. The numbers are invented: ask the person for theirs, never use these. "Any of the coins on my technical analysis list wakes from a tight range with 3 times the usual volume, over $50K traded in the last 17 minutes, and rises: buy $25, stop 12 %, sell what is left in two days."

```json
{
  "name": "My coins wake up",
  "when": {"kind":"signal_trigger","rules":["SQUEEZE_WAKEUP","FLOW_SURGE"],"myTaTokens":true},
  "onlyIf": [{"field":"volumeSurge","window":"24h","min":3},{"field":"volumeUsd","windowMinutes":17,"min":50000},{"field":"priceChangePercent","window":"1h","min":0}],
  "do": [{"kind":"buy","amountUsd":"25","stopLossPercent":12,"exitAfterMinutes":2880}],
  "quietSec": 86400
}
```

## `pullback-reversal`: a coin fell or pulled back and buyers return

They say: "It crashed and someone is buying it up: catch the bounce"; "It did 3x, gave back 40 %, buy when they start buying again"; "Buy the dip once it turns".

- Events: `signal_trigger`
- Filters: `priceChangePercent`, `priceVsHighPercent`, `liquidityUsd`, `tokenMarketCapUsd`
- Actions: `buy`, `telegram`
- Limits: `quietSec`
- Ask:
  - Which coins: named ones, the coins they hold, their own list under technical analysis, coins that migrated lately (migratedTokens), or every coin on Qwerti's lists (both loud).
  - How deep the fall must be, over which window.
  - How much to buy each time, and what bounds the rule in all (task strategy-limits).
  - How to get out: a stop, a take profit, a trailing stop, a time (task ways-out). No stop named = ask, and say that nothing sells on a fall without one.
- Tell them first:
  - The signals are CAPITULATION_REVERSAL (buyers step in after a sell-off) and PULLBACK_RESUMPTION (buyers back after a pullback). A fall may go on after either: the stop is theirs to name.
  - A coin that is not under Qwerti's technical analysis is silent until it is put there (update_ta_tokens).
  - Filters on the coin's state (liquidity, volume, price change, age …) cost 1 unit of the daily norm for each event checked.
- Near it, and not there (the last section says what to offer): `chart-history`

Example. The numbers are invented: ask the person for theirs, never use these. "On coins from my list with over $30K of liquidity: after a sell-off, 20 % or more under the day's high, buy $30 when buyers step in. Stop 30 %, take 50 %, out in a day."

```json
{
  "name": "Bounce after a sell-off",
  "when": {"kind":"signal_trigger","rules":["CAPITULATION_REVERSAL"],"myTaTokens":true},
  "onlyIf": [{"field":"liquidityUsd","min":30000},{"field":"priceVsHighPercent","window":"24h","max":-20}],
  "do": [{"kind":"buy","amountUsd":"30","stopLossPercent":30,"takeProfitPercent":50,"exitAfterMinutes":1440}],
  "quietSec": 86400
}
```

## `chart-broke-sell`: the chart broke: sell

They say: "The breakout failed, get me out"; "Support broke, sell"; "If it falls through the zone, do not wait for the stop".

- Events: `signal_trigger`, `candidate_zone_event`
- Actions: `sell`, `telegram`
- Ask:
  - Every coin they hold, named ones (up to 100), or their technical analysis list.
  - What share, and only what this key's rules bought or the wallet's whole holding.
  - What to do with a signal that came late.
- Tell them first:
  - The event says which coin; the rule sells that one, whichever of theirs it is (myCoins).
  - A coin they buy is watched from up to a minute after the buy, a coin sold whole is let go; one that came by a transfer is not seen.
  - It sells at the market of that moment, beside the stop loss, not in place of it.
  - The coins they hold go under technical analysis by themselves; deliveryNotes say which are not read yet. A named coin is silent until it is put there (update_ta_tokens).
- Near it, and not there (the last section says what to offer): `level-exits`, `after-buy-checks`

Example. The numbers are invented: ask the person for theirs, never use these. "If a breakout fails on any coin I hold, sell all of it."

```json
{
  "name": "Breakout failed on my coin",
  "when": {"kind":"signal_trigger","rules":["FAILED_BREAKOUT"],"myCoins":true},
  "do": [{"kind":"sell","percent":100,"scope":"wallet","whenLate":"sell"}]
}
```

## `look-again-later`: a crowd bought: do not buy now, look again after a time

They say: "5 KOLs piled in: wait an hour, and if most still hold and it is not lower, buy"; "Do not chase the first pump, check it in 30 minutes".

- Events: `alpha_cluster`, `wallet_trade`
- Filters: `alphaHolding`, `sinceStepPercent`, `priceChangePercent`
- Steps: `then`
- Actions: `buy`, `telegram`
- Limits: `quietSec`, `oncePerToken`
- Ask:
  - After how many minutes to look.
  - How many of them must still hold: "most of 5" is 3.
  - How much lower the price may be by then, or not lower at all.
  - Whether one look is meant, or to wait until the price or the volume gets there (task crowd-then-dip).
  - How much to buy each time, and what bounds the rule in all (task strategy-limits).
  - How to get out: a stop, a take profit, a trailing stop, a time (task ways-out). No stop named = ask, and say that nothing sells on a fall without one.
- Tell them first:
  - It looks once, at that minute: a coin that does not pass then is let go, even if it would pass five minutes later.
  - "Not lower than their buy" is the price of the buy that brought them to the number, not the average they all paid.
  - The filter counts every Alpha wallet that bought from its window before the first event until the look and still holds, KOLs and Smart Money together: those who came in after the five count too.
  - If you add them: filters on the coin's state (liquidity, volume, price change, age …) cost 1 unit of the daily norm for each event checked.
  - The first moment alone says nothing to them; list_event_rules shows which coins wait and why others were let go.
  - It can be counted on the past first, free (task test-first).
- Near it, and not there (the last section says what to offer): `alpha-average-price`, `holders-any-coin`

Example. The numbers are invented: ask the person for theirs, never use these. "5 KOLs in one coin within an hour: do not buy. Look an hour later: if 3 or more still hold and the price is not under what it was, buy $30, stop 25 %, take 60 %."

```json
{
  "name": "KOLs in, checked an hour later",
  "when": {"kind":"alpha_cluster","window":"1h","minWallets":5,"category":"kol"},
  "then": [{"withinMinutes":60,"notBeforeMinutes":60,"onlyIf":[{"field":"alphaHolding","window":"1h","min":3},{"field":"sinceStepPercent","min":0}]}],
  "do": [{"kind":"buy","amountUsd":"30","stopLossPercent":25,"takeProfitPercent":60}],
  "quietSec": 86400
}
```

## `crowd-then-dip`: a crowd bought: wait for the fall, buy once it has come back from its low

They say: "After the crowd it dumps: wait for minus 40 %, and take it only when it is 15 % up from there"; "Do not buy with them, buy the pullback"; "Let it fall first, then catch the turn".

- Events: `alpha_cluster`, `wallet_trade`, `signal_trigger`
- Filters: `sinceStepPercent`, `fromLowPercent`, `tokenMarketCapUsd`, `liquidityUsd`
- Steps: `then`
- Actions: `buy`, `telegram`
- Limits: `quietSec`, `oncePerToken`
- Ask:
  - How far it has to fall, and from what: from the price at the crowd's buy (sinceStepPercent).
  - How far back up from the low says it has turned (fromLowPercent).
  - How long to wait for the fall, and how long after it for the way back: two times.
  - How low is too low: a market cap or liquidity under which they do not want it any more.
  - How much to buy each time, and what bounds the rule in all (task strategy-limits).
  - How to get out: a stop, a take profit, a trailing stop, a time (task ways-out). No stop named = ask, and say that nothing sells on a fall without one.
- Tell them first:
  - It usually acts within a minute of the moment, on a coin that trades rarely later; the coin that does not get there in time is let go, a rise missed included.
  - The low goes on falling while it waits: a coin 40 % down that falls to 80 % down and comes back 15 % from there is bought at 77 % under the crowd's price.
  - One rise from the low is no turn yet: the coin may fall again, and the stop is theirs to name.
  - These two filters cost no units; one on liquidity or market cap beside them costs 1 each time the coin is asked about.
  - The first moment alone says nothing to them; list_event_rules shows which coins wait and why others were let go.
  - It can be counted on the past first, free (task test-first).
- Near it, and not there (the last section says what to offer): `alpha-average-price`, `holders-any-coin`

Example. The numbers are invented: ask the person for theirs, never use these. "5 KOLs in one coin within an hour: do not buy. If within 6 hours it falls 40 % from there, and within 3 hours after that comes back 15 % from its low, buy $30, stop 25 %, take 60 %."

```json
{
  "name": "KOLs in, then the dip and the turn",
  "when": {"kind":"alpha_cluster","window":"1h","minWallets":5,"category":"kol"},
  "then": [{"withinMinutes":360,"onlyIf":[{"field":"sinceStepPercent","max":-40}]},{"withinMinutes":180,"onlyIf":[{"field":"fromLowPercent","min":15}]}],
  "do": [{"kind":"buy","amountUsd":"30","stopLossPercent":25,"takeProfitPercent":60}],
  "quietSec": 86400
}
```

## `buyers-back`: wait some minutes, buy if it fell and people buy it again

They say: "Wait 10 to 30 minutes: if buyers come back after the first dump, get in"; "It migrated: let the snipers out, buy when the volume returns"; "Not in the first minutes; if it still trades after them, take it".

- Events: `token_migrated`, `alpha_cluster`, `wallet_trade`
- Filters: `fromLowPercent`, `sinceStepPercent`, `volumeUsd`, `volumeSurge`, `trades`, `buys`, `sells`
- Steps: `then`
- Actions: `buy`, `telegram`
- Limits: `maxOpenPositions`, `budgetUsd`, `quietSec`
- Ask:
  - From which minute it may buy, and until which (notBeforeMinutes, withinMinutes).
  - What says the buyers are back: USD traded in the last minutes, how far it is over its low, or both.
  - Whether it had to fall first, and how far (sinceStepPercent max).
  - How much to buy each time, and what bounds the rule in all (task strategy-limits).
  - How to get out: a stop, a take profit, a trailing stop, a time (task ways-out). No stop named = ask, and say that nothing sells on a fall without one.
- Tell them first:
  - It usually acts within a minute of the moment, on a coin that trades rarely later; the coin that does not get there in time is let go, a rise missed included.
  - It buys at the first moment within those minutes when all of it holds, at the first of them too: it does not wait for a better one.
  - Volume and trades say that it is traded, not that buyers win: the price over its low says that.
  - On BNB Chain buys and trades may be heard late or not at all: volumeUsd over 5 minutes, or sells, is heard there.
  - If you add them: filters on the coin's state (liquidity, volume, price change, age …) cost 1 unit of the daily norm for each event checked.
  - The first moment alone says nothing to them; list_event_rules shows which coins wait and why others were let go.
  - It can be counted on the past first, free (task test-first).
- Near it, and not there (the last section says what to offer): `trade-flow`, `after-migration`

Example. The numbers are invented: ask the person for theirs, never use these. "A coin with over 1,000 holders migrates: from the 10th to the 30th minute after it buy $15 once it is 20 % over its low since the migration with over $20K traded in the last 5 minutes. Stop 30 %, take 80 %, no more than 3 such coins at once."

```json
{
  "name": "Migrated, buyers came back",
  "when": {"kind":"token_migrated"},
  "onlyIf": [{"field":"holders","min":1000}],
  "then": [{"withinMinutes":30,"notBeforeMinutes":10,"onlyIf":[{"field":"fromLowPercent","min":20},{"field":"volumeUsd","window":"5m","min":20000}]}],
  "do": [{"kind":"buy","amountUsd":"15","stopLossPercent":30,"takeProfitPercent":80}],
  "protection": {"maxOpenPositions":3}
}
```

## `alpha-then-breakout`: first Alpha bought the coin, then it breaks a level

They say: "4 Alpha get in first, then it breaks the level: buy the breakout"; "They are in and the chart confirms"; "Alpha bought and it broke out, either order".

- Events: `alpha_cluster`, `signal_trigger`
- Filters: `tokenMarketCapUsd`, `liquidityUsd`
- Steps: `then`
- Actions: `buy`, `telegram`
- Limits: `quietSec`, `skipHeld`
- Ask:
  - How many wallets, within what time.
  - How long after them the breakout still counts.
  - Only in this order, or in any: any is two rules.
  - How much to buy each time, and what bounds the rule in all (task strategy-limits).
  - How to get out: a stop, a take profit, a trailing stop, a time (task ways-out). No stop named = ask, and say that nothing sells on a fall without one.
- Tell them first:
  - The chart step comes only on a coin under Qwerti's technical analysis; the rule puts none there, so on any other coin it lets the coin go in silence. To have the coins found first, their agent adds them with update_ta_tokens.
  - The buy comes at the breakout, dearer than what they paid.
  - "In any order" is a second rule: BREAKOUT_FLOW as its event, alpha_cluster as its step; skipHeld on both, or both may buy.
  - The first moment alone says nothing to them; list_event_rules shows which coins wait and why others were let go.
  - It can be counted on the past first, free (task test-first).
- Near it, and not there (the last section says what to offer): `chart-history`, `level-exits`

Example. The numbers are invented: ask the person for theirs, never use these. "4 Alpha buy a coin within an hour, and within 6 hours after that it breaks out: buy $40 at the breakout, stop 12 %, then trail 20 % under the high."

```json
{
  "name": "4 Alpha, then the breakout",
  "when": {"kind":"alpha_cluster","window":"1h","minWallets":4},
  "then": [{"withinMinutes":360,"when":{"kind":"signal_trigger","rules":["BREAKOUT_FLOW"]}}],
  "do": [{"kind":"buy","amountUsd":"40","stopLossPercent":12,"trailingStop":{"dropPercent":20}}],
  "protection": {"skipHeld":true},
  "quietSec": 86400
}
```

## `two-wallets-one-coin`: two or three wallets they follow bought one coin, or one of them came back for more

They say: "Two of my wallets took the same coin within an hour"; "One buys, another one follows: tell me"; "He bought twice in 10 minutes".

- Events: `wallet_trade`
- Filters: `tradeUsd`, `marketCapUsd`
- Steps: `then`
- Actions: `telegram`, `buy`
- Limits: `quietSec`, `maxEntryLossPercent`
- Ask:
  - Which wallets: their whole Tracker, or named ones.
  - Two of them or three, within what time.
  - Different wallets (other), or the same one again (same).
  - Only to be told, or to buy: then how much and how to get out.
- Tell them first:
  - Two wallets = one step, three = two steps: with other each must be a new one.
  - The time counts from the first buy to the second, and from the second to the third.
  - If they are all on Qwerti's Alpha list, alpha_cluster counts any number of them (task alpha-crowd).
  - The first moment alone says nothing to them; list_event_rules shows which coins wait and why others were let go.
  - It can be counted on the past first, free (task test-first).
- Near it, and not there (the last section says what to offer): `own-list-crowd`, `wallet-habits`

Example. The numbers are invented: ask the person for theirs, never use these. "When two different wallets of my Tracker buy the same coin within an hour, each for over $500, tell me."

```json
{
  "name": "Two of mine in one coin",
  "when": {"kind":"wallet_trade","source":"tracker","side":"buy"},
  "onlyIf": [{"field":"tradeUsd","min":500}],
  "then": [{"withinMinutes":60,"when":{"kind":"wallet_trade","source":"tracker","side":"buy","wallet":"other"},"onlyIf":[{"field":"tradeUsd","min":500}]}],
  "do": [{"kind":"telegram"}]
}
```

## `bought-not-moved`: they bought by hand and it does not move: sell

They say: "If it is not up 5 % in 30 minutes, sell"; "No move in an hour, get me out"; "Dead money: close it".

- Events: `own_buy`
- Filters: `sinceStepPercent`, `tradeUsd`
- Steps: `then`
- Actions: `sell`, `telegram`
- Ask:
  - After how many minutes, and what rise is enough to stay.
  - What share to sell: the rule sells of all they hold of that coin (scope wallet), older buys included.
- Tell them first:
  - It looks once, at that minute: a coin that jumped and came back by then is sold too, one that rose stays with no exit of this rule.
  - It is not a stop loss: a fall within those minutes is not sold. Exits on the buy itself stand beside it (task bought-by-hand).
  - The count runs from their last buy of that coin: buying more of it begins the minutes anew.
  - It hears what they buy by hand and by their own limit orders. What a rule buys: exitAfterMinutes on that buy sells after a time at any price.
- Near it, and not there (the last section says what to offer): `after-buy-checks`

Example. The numbers are invented: ask the person for theirs, never use these. "I buy a coin, and if 30 minutes later it is not at least 5 % above my price, sell all of it and tell me."

```json
{
  "name": "No move in 30 minutes: out",
  "when": {"kind":"own_buy"},
  "then": [{"withinMinutes":30,"notBeforeMinutes":30,"onlyIf":[{"field":"sinceStepPercent","max":5}]}],
  "do": [{"kind":"sell","percent":100,"scope":"wallet","whenLate":"sell"},{"kind":"telegram"}]
}
```

## `broke-and-stayed`: support broke and the price did not come back in time: sell

They say: "It broke support and did not return in 30 minutes: get me out"; "Give it half an hour to reclaim, then sell"; "Do not sell on a wick under the zone".

- Events: `candidate_zone_event`, `signal_trigger`
- Filters: `sinceStepPercent`
- Steps: `then`
- Actions: `sell`, `telegram`
- Ask:
  - Every coin they hold, or named ones.
  - How long it may take to come back.
  - What share, and only what this key's rules bought or the wallet's whole holding.
  - What to do with a signal that came late.
- Tell them first:
  - It looks once, at that minute, and compares with the price at the break: "came back" means higher than that, not "back above the zone".
  - Until then nothing is sold however deep it falls: a stop loss covers those minutes.
  - A coin they buy is watched from up to a minute after the buy, a coin sold whole is let go; one that came by a transfer is not seen.
  - The coins they hold go under technical analysis by themselves; deliveryNotes say which are not read yet.
- Near it, and not there (the last section says what to offer): `level-exits`

Example. The numbers are invented: ask the person for theirs, never use these. "Support breaks on a coin I hold, and 30 minutes later the price is no higher than at the break: sell all of it and tell me."

```json
{
  "name": "Support lost for 30 minutes",
  "when": {"kind":"candidate_zone_event","types":["broken"],"myCoins":true},
  "then": [{"withinMinutes":30,"notBeforeMinutes":30,"onlyIf":[{"field":"sinceStepPercent","max":0}]}],
  "do": [{"kind":"sell","percent":100,"scope":"wallet","whenLate":"sell"},{"kind":"telegram"}]
}
```

## `new-coin`: a coin left its launchpad (migrated)

They say: "Buy coins the moment they migrate, clean ones only"; "Ping me on every migration with over 1,000 holders"; "Only four.meme, dev holds nothing"; "A lottery: $10 on each, out in 10 minutes".

- Events: `token_migrated`
- Filters: `launchpad`, `chainId`, `holders`, `volume1hUsd`, `poolLiquidityUsd`, `marketCapUsd`, `top10HoldersPercent`, `devHeldPercent`, `bundlerHeldPercent`, `sniperHeldPercent`, `insiderHeldPercent`, `ageAtMigrationMinutes`, `links`
- Actions: `buy`, `telegram`
- Limits: `maxOpenPositions`, `budgetUsd`, `maxEntryLossPercent`
- Ask:
  - What makes a coin good enough: each number is theirs, and a filter they did not ask for is left out.
  - How much to buy each time, and what bounds the rule in all (task strategy-limits).
  - How to get out: a stop, a take profit, a trailing stop, a time (task ways-out). No stop named = ask, and say that nothing sells on a fall without one.
  - How many at once and how much money in them together.
- Tell them first:
  - Thousands of coins migrate a day: without filters the rule is loud and may stop at its hourly limit.
  - The shares are those of the migration: the developer may sell seconds later. On some launchpads the creator can take the pool out in one trade: no stop sells in time.
  - The time exit runs once a minute: "out in 5 minutes" may be 6.
  - To buy such a coin later, by its chart, take a chart event with migratedTokens in place of this one: the live list of coins that migrated lately.
- Near it, and not there (the last section says what to offer): `after-migration`, `before-migration`, `developer-history`, `both-links`, `safety`, `social`, `liquidity-pulled`

Example. The numbers are invented: ask the person for theirs, never use these. "Every coin that migrates on Solana with over 500 holders, the ten biggest under 30 %, the developer at 1 % at most, with X or Telegram: buy $10, take 100 %, stop 40 %, out in 10 minutes. At most 5 at once, no more than $100 in them together."

```json
{
  "name": "Fresh migrations",
  "when": {"kind":"token_migrated"},
  "onlyIf": [{"field":"chainId","in":[792703809]},{"field":"holders","min":500},{"field":"top10HoldersPercent","max":30},{"field":"devHeldPercent","max":1},{"field":"links","in":["x","telegram"]}],
  "do": [{"kind":"buy","amountUsd":"10","takeProfitPercent":100,"stopLossPercent":40,"exitAfterMinutes":10}],
  "protection": {"maxOpenPositions":5,"budgetUsd":"100"}
}
```

## `dev-sells`: a coin's developer sells

They say: "The dev starts selling: dump my position"; "Tell me if the dev of this coin sells"; "Sell when he is out completely".

- Events: `dev_sold`
- Filters: `tradeUsd`
- Actions: `sell`, `telegram`
- Ask:
  - Which coins: every coin they hold, or named ones.
  - Every sale of his, or only the one that leaves him with nothing.
  - What share to sell, of what this key's rules bought or of the whole wallet.
- Tell them first:
  - Finding a named coin's developer takes 1 unit, once a day a coin at most; for the coins they hold (myCoins) it takes none. Where no source names one, the rule hears nothing: list_event_rules shows such coins (myCoins.noDeveloper).
  - A coin they buy is watched from up to a minute after the buy, a coin sold whole is let go; one that came by a transfer is not seen.
  - A transfer to another wallet is not a sale and is not heard. deliveryNotes say what he holds now: nothing = the rule waits until he buys again.
  - It hears his sale and then sells: on a thin pool the price has already fallen by then.
  - Every sale of his fires it, and each firing sells that share of what is left: three sales make "half" sell 50 %, then 25 %, then 12.5 %. To sell once, set quietSec.
- Near it, and not there (the last section says what to offer): `transfers`, `liquidity-pulled`, `developer-history`

Example. The numbers are invented: ask the person for theirs, never use these. "If the developer of BONK sells any of it, sell half of what I hold and message me."

```json
{
  "name": "BONK developer sells",
  "when": {"kind":"dev_sold","tokens":["792703809:DezXAZ8z7PnrnRJjz3wXBoRgixCa6xjnB7YaB1pPB263"]},
  "do": [{"kind":"sell","percent":50,"scope":"wallet","whenLate":"sell"},{"kind":"telegram"}]
}
```

## `coin-moved`: a coin fell or rose by so much within minutes or hours

They say: "Any of my coins drops 15 % in an hour: sell half"; "Tell me if anything I hold moves 20 %"; "If BONK jumps 10 % in 5 minutes, message me"; "It dumps fast, get me out".

- Events: `price_move`
- Filters: `market_delta`, `time`
- Actions: `sell`, `telegram`, `buy`
- Limits: `quietSec`
- Ask:
  - Which coins: every coin they hold, or named ones.
  - What change, up or down, over 5 minutes, 1, 4 or 24 hours. Both ways are two rules.
  - Only to be told, or to sell: what share, and only what this key's rules bought or the wallet's whole holding.
  - How long it keeps silent on that coin after it fired.
- Tell them first:
  - The change is against the price that long ago, not against what they paid: a loss from their entry is a stop loss (task protect-holdings).
  - A coin already past the level does not fire at once: it has to come back and cross again. deliveryNotes name such coins with their figures; to act on them now is a trade now.
  - The same holds for a coin they buy while it is already past the level: bought at -20 % with a rule on -15 %, the rule is silent through the rest of that fall. Such a buy needs a stop loss.
  - A coin they buy is watched from up to a minute after the buy, a coin sold whole is let go; one that came by a transfer is not seen.
  - Each new crossing fires it again, and a price right at the level may cross it twice within a couple of minutes. Each firing sells that share of what is left: two sales of half leave a quarter. To sell once, set quietSec.
  - The price is looked at as the coin trades, every 15 seconds at the latest, and the sale goes at the market: in a fast fall it is lower than the level.
- Near it, and not there (the last section says what to offer): `any-coin-moved`, `price-move-past`

Example. The numbers are invented: ask the person for theirs, never use these. "Any coin I hold falls 15 % within an hour: sell half of it and message me, once a day a coin."

```json
{
  "name": "My coin falls 15 % in an hour",
  "when": {"kind":"price_move","myCoins":true,"window":"1h","crosses":"below","percent":-15},
  "do": [{"kind":"sell","percent":50,"scope":"wallet","whenLate":"sell"},{"kind":"telegram"}],
  "quietSec": 86400
}
```

## `market-no-buy`: do not buy while the market falls

They say: "While SOL is falling, buy nothing"; "Only trade when the market is green"; "No memes if crypto drops".

- Filters: `market_delta`
- Ask:
  - Which market (crypto, stocks, ai or one of their members), over how many minutes, and below what change not to buy.
- Tell them first:
  - It is a filter added to a rule that buys, free, on any event. When the market is not measured, the rule stays silent.
  - It stops new buys only: what is bought keeps its exits (to sell on a crash, task market-crash-close).
- Near it, and not there (the last section says what to offer): `market-breadth`, `rules-over-rules`

Example. The numbers are invented: ask the person for theirs, never use these. "My Alpha rule should buy only while SOL is not down more than 2 % over 4 hours."

```json
{
  "name": "3 Alpha, market holding",
  "when": {"kind":"alpha_cluster","window":"1h","minWallets":3},
  "onlyIf": [{"field":"market_delta","market":"SOL","windowMinutes":240,"min":-2}],
  "do": [{"kind":"buy","amountUsd":"20","stopLossPercent":25}],
  "quietSec": 86400
}
```

## `market-buy`: the market moved: buy a named coin

They say: "If crypto drops 5 % in 4 hours, buy SOL"; "Nvidia and the rest jump: buy my AI coin"; "When the market turns up, get me in".

- Events: `market_delta`
- Actions: `buy`, `telegram`
- Limits: `quietSec`, `budgetUsd`
- Ask:
  - Which market, over how many minutes, what change, and whether most members must move that way.
  - Which coin to buy: the event names none.
  - How much to buy each time, and what bounds the rule in all (task strategy-limits).
  - How to get out: a stop, a take profit, a trailing stop, a time (task ways-out). No stop named = ask, and say that nothing sells on a fall without one.
- Tell them first:
  - It fires once a crossing; a market that shakes around the level crosses it again and again: quietSec.
  - A native coin (SOL, BNB, ETH) is bought without exits: an agent cannot sell it, the person does.
  - Stocks barely move on a weekend, whatever happens: the exchange holds their prices near Friday's close.
- Near it, and not there (the last section says what to offer): `market-breadth`, `perps`, `portfolio`

Example. The numbers are invented: ask the person for theirs, never use these. "When crypto is down 5 % over 4 hours and at least 4 of its coins fell, buy $100 of SOL, at most once a day."

```json
{
  "name": "Crypto dip: SOL",
  "when": {"kind":"market_delta","market":"crypto","windowMinutes":240,"crosses":"below","percent":-5,"minMembers":4},
  "do": [{"kind":"buy","token":"792703809:11111111111111111111111111111111","amountUsd":"100"}],
  "quietSec": 86400
}
```

## `market-crash-close`: the market crashed: sell what is held, cancel limit orders

They say: "If crypto drops 5 % in an hour, sell everything"; "On a crash pull my limit buys"; "Sell half of all my memes when SOL falls 5 %".

- Events: `market_delta`
- Actions: `close_positions`, `cancel_orders`, `telegram`
- Ask:
  - Which market, over how many minutes, what fall.
  - What share of each coin; only what this key's rules bought, or every coin in the wallet, bought by hand included.
  - Whose limit orders to cancel, this agent's or all of theirs, and buys, sells or both.
  - What to do with a signal that came late.
- Tell them first:
  - It sells at the market, coin by coin, with no question asked: read the scope back in plain words before switching it on.
  - SOL, BNB and ETH are never sold, however hard the market falls: the person sells them by hand. USDC, USDT and USDG are the cash it sells into. Any other stablecoin is sold as a coin. With scope wallet WSOL, WBNB, WETH and coins marked as spam or scam stay too, and every other coin goes, not only memes: it can be narrowed to whole chains (chainIds), not to a list of coins.
  - A sale that failed is tried again, 3 tries in all, then the coin stays in the wallet; get_events says which stayed and why. With scope key_lots a coin this key's rules bought is sold also when it is marked as spam or scam.
  - Stop losses stay; a take profit set alone counts as a limit sell and goes with the sells.
  - A backtest does not count it.
- Near it, and not there (the last section says what to offer): `portfolio`, `account-loss-limit`, `perps`, `rules-over-rules`

Example. The numbers are invented: ask the person for theirs, never use these. "Crypto down 5 % in an hour: sell everything my rules bought, cancel this agent's limit buys and tell me."

```json
{
  "name": "Crash: out",
  "when": {"kind":"market_delta","market":"crypto","windowMinutes":60,"crosses":"below","percent":-5},
  "do": [{"kind":"close_positions","percent":100,"scope":"key_lots","whenLate":"skip"},{"kind":"cancel_orders","whose":"this_agent","side":"buy"},{"kind":"telegram"}]
}
```

## `ways-out`: how to get out of a buy: stop, take profits, ladder, trailing, break-even, time

They say: "Stop 30, take 50"; "On 2x take my money out and let the rest ride"; "Trail it 20 % under the top"; "Move the stop to break-even after +40 %"; "Out in 10 minutes whatever happens".

- Exits: `stopLossPercent`, `takeProfitPercent`, `takeProfits`, `stopLosses`, `trailingStop`, `breakEvenAtPercent`, `exitAfterMinutes`
- Ask:
  - At what loss to get out, at what gain, all at once or in parts.
  - Whether the stop should follow the price up, and after what rise.
  - Whether to sell after a time, whatever the price.
- Tell them first:
  - Percents count from the price paid; "at a 1M cap" is a percent they count from the cap at the buy.
  - A stop sells at the market once touched, never at the level itself: on a thin or emptied pool far below it.
  - The trailing stop reads the price about once a minute: on a coin that lives for minutes it sells lower than its percent under the top.
  - run_backtest compares up to 12 ways out of the same buys at no extra price: levels, a time alone, or no level at all.
- Near it, and not there (the last section says what to offer): `exit-by-market-cap`, `level-exits`, `after-buy-checks`, `exit-like-the-wallet`

Example. The numbers are invented: ask the person for theirs, never use these. "Buy $50 on the event, stop 25 %; at +100 % sell half, and let the rest follow the price 30 % under its high."

```json
{
  "name": "Half at 2x, the rest trails",
  "when": {"kind":"alpha_cluster","window":"1h","minWallets":4},
  "do": [{"kind":"buy","amountUsd":"50","stopLosses":[{"percent":25,"sharePercent":100}],"takeProfits":[{"percent":100,"sharePercent":50}],"trailingStop":{"dropPercent":30,"activateAtPercent":100}}],
  "quietSec": 86400
}
```

## `strategy-limits`: bounds of a buying rule: budget, positions at once, loss a day, a pause

They say: "$300 for this strategy, 5 coins at once"; "Down $60 in a day: stop until tomorrow"; "Three losses in a row, take a break"; "Not twice into the same coin".

- Limits: `budgetUsd`, `maxOpenPositions`, `dailyLoss`, `pauseAfterLosingSells`, `losingSellsResume`, `minLiquidityUsd`, `minMarketCapUsd`, `chainIds`, `skipHeld`, `oncePerToken`, `maxBuys`, `quietSec`, `expiresAt`, `maxFiringsPerHour`, `atLimit`
- Ask:
  - How much money in its coins at once, how many coins at once.
  - Whether to buy a coin they already hold, or one this rule bought before. How many buys at most in an hour, in a day.
  - After what loss in a day to stop buying.
  - After how many losing sales in a row to pause, and whether it goes on by itself.
- Tell them first:
  - None is set by itself: without them only this key's own max per trade and per day bound the rule.
  - budgetUsd is the money at work at once: a sale frees it, and the rule buys again. It never means "spend this much and stop".
  - They hold for this one rule, not for the others, the copies or trades by hand.
  - They change at the person's word, both ways: loosen one only when they ask for it, never on your own.
  - "Not twice into one coin" is three things: oncePerToken = never again, skipHeld = not while they hold it, quietSec = not for a time.
  - minLiquidityUsd and minMarketCapUsd cost 1 unit of the daily norm for each event whose coin is checked; the other limits are free.
- Near it, and not there (the last section says what to offer): `lost-on`, `account-loss-limit`, `size-from-risk`, `portfolio`, `rules-over-rules`

Example. The numbers are invented: ask the person for theirs, never use these. "$300 for this rule, 5 coins at once, at most 10 buys a day and never the same coin twice, stop buying after $60 lost in a day, rest 4 hours after 3 losing sales in a row."

```json
{
  "name": "3 Alpha, bounded",
  "when": {"kind":"alpha_cluster","window":"15m","minWallets":3},
  "do": [{"kind":"buy","amountUsd":"20","stopLossPercent":30,"takeProfitPercent":60}],
  "protection": {"budgetUsd":"300","maxOpenPositions":5,"maxBuys":{"perDay":10},"oncePerToken":true,"dailyLoss":{"usd":"60"},"pauseAfterLosingSells":3,"losingSellsResume":{"mode":"after_hours","hours":4}},
  "quietSec": 86400
}
```

## `own-chart-moment`: a moment on the chart in the person's own words: RSI, averages, volume, candle patterns

They say: "Tell me when RSI on 15 minutes is under 30 and the volume is three times the usual"; "RSI on 15m under 30, no more than once in 12 candles"; "Five Alpha bought it, but only if RSI is not over 70 yet"; "Top up once a week, only while SOL is over its 50-day average"; "Show me when a coin that slept wakes up".

- Events: `own_trigger`, `alpha_cluster`
- Filters: `ownTrigger`
- Actions: `telegram`, `buy`
- Limits: `quietSec`
- Ask:
  - What they want to see on the chart, in their words, and on which candles: 5 minutes, 15 minutes, an hour.
  - On which coins: named ones, all they hold, their own list under technical analysis, or every token on Qwerti's lists.
  - Whether it is enough that it came true for a moment inside the candle, or it must still be true at the close.
- Tell them first:
  - First the trigger, then the rule: save_own_trigger with check true shows when it already happened on their coins and what it reads now; saved, it starts a rule by itself (when own_trigger) and is a condition of any other (onlyIf ownTrigger). The same line on several timeframes is one trigger and one place of the plan.
  - As the event it is read live and costs nothing: usually within 10 seconds while the candle forms, or within a minute of its close; deliveryNotes say which, and why. As a condition each check costs 1 unit.
  - One visit is one event: it fires again only after a candle has closed with the line false. A price that trembles at a mark does that often: quietSec keeps the rule silent for a time. The person may name it in candles, "no more than once in 12 candles" on 15m = 10800 seconds, and the check shows how many firings such a pause leaves (withPause): tell them, and ask.
  - Over every token on Qwerti's lists a line on 1m may come true hundreds of times an hour: narrow it with filters, or take 5m.
  - deliveryNotes name the coins it is silent on, with the reason: a young coin has too few candles for the line. rsi(14) needs 56 of them, 14 hours of trading on 15m: beside an Alpha buy or a migration offer 1m or 5m, or the rule is silent on many of those coins.
  - It says that the moment came, never that it pays: a combination is theirs to judge, on its past or by hand.
  - Qwerti's support and resistance stand in the line too, zones and sloping lines: rsi(14) < 30 and at_support(2), at_support_line(1, "rising"), their percent; it starts a rule or stands beside another event like any other. The way out too: breaks_support() on myCoins sells as the price goes under it.
  - backtest_rule tests a rule this trigger starts, over Qwerti's own record of every token under technical analysis; with history hyperliquid over the exchange's large coins, stocks and gold since May 2025, for 100 units. As a condition beside another event it is tested too, on tokens that were under technical analysis then: the count says at how many events it was not measured. Zones and sloping lines in its line are drawn there anew for every past moment, so over all tokens on a small timeframe a run may be longer than the hour there is for it and is refused with no units taken: take a larger timeframe, a shorter period or fewer coins.
- Near it, and not there (the last section says what to offer): `chart-history`, `any-coin-moved`, `level-exits`

Example. The numbers are invented: ask the person for theirs, never use these. "Tell me in Telegram when SOL on 15 minutes is oversold on three times the usual volume, no more than once in 12 candles. And when three Alpha buy a coin within an hour, tell me only if its RSI is not over 70 yet."

The two triggers were saved before: "Oversold on volume" = rsi(14) < 30 and volume > 3 * sma(volume, 20)[1] on 15m, "Not overheated" = rsi(14) < 70 on 1m, for a coin Alpha has just bought is often too young for longer candles.

```json
{
  "name": "SOL oversold on volume",
  "when": {"kind":"own_trigger","trigger":"Oversold on volume","tokens":["792703809:11111111111111111111111111111111"]},
  "do": [{"kind":"telegram"}],
  "quietSec": 10800
}
```

```json
{
  "name": "3 Alpha, not overheated",
  "when": {"kind":"alpha_cluster","window":"1h","minWallets":3},
  "onlyIf": [{"field":"ownTrigger","trigger":"Not overheated"}],
  "do": [{"kind":"telegram"}],
  "quietSec": 86400
}
```

## `by-the-clock`: at an hour, on a day of the week, every so many hours: buy, sell, close, remind

They say: "Every Monday at 9 buy $20 of SOL, ten times"; "Friday at 10 in the evening close everything"; "Put $300 into ETH over a month, a bit every day"; "Every 4 hours wake my agent".

- Events: `schedule`
- Filters: `market_delta`
- Actions: `buy`, `sell`, `close_positions`, `cancel_orders`, `set_exits`, `telegram`, `webhook`
- Limits: `expiresAt`, `budgetUsd`
- Ask:
  - At what hours, by which city's clock and on which days, or every how many minutes.
  - A buy: which coin, how much each time, and how many times or until when (expiresAt).
  - A sale: what share, only what this key's rules bought or the whole wallet, and what to do when the run came late.
- Tell them first:
  - If Qwerti's server was down at the appointed time, the rule runs once when it is back, for the last time it missed. More than 10 minutes late, a buy is skipped that time and the rule says so (trade.reason late_event), sell and close_positions do what their whenLate says, set_exits sets its exits, and a message still goes.
  - "Ten times and stop", "$200 in all" = expiresAt shortly after the last run wanted (15 minutes cover a late one) and before the next. budgetUsd does not do it: a sale frees it, and the buys go on.
  - It buys at the price of that minute, whatever it is: a market_delta filter can skip the days when the market falls.
  - Every buy is a position of its own with its own stop, if it has one. A native coin (SOL, BNB, ETH) is bought without exits, and an agent cannot sell it later: the person does.
  - A backtest counts such buys on the past too.
- Near it, and not there (the last section says what to offer): `limit-orders`, `portfolio`, `rules-over-rules`

Example. The numbers are invented: ask the person for theirs, never use these. "Every Monday at 9 in the morning, Warsaw time, buy $20 of SOL, ten times and stop. On Friday at 10 in the evening sell the coins my other rules bought."

```json
{
  "name": "SOL on Mondays",
  "when": {"kind":"schedule","tz":"Europe/Warsaw","at":["09:00"],"days":["mon"]},
  "do": [{"kind":"buy","token":"792703809:11111111111111111111111111111111","amountUsd":"20"}],
  "expiresAt": "2027-03-01T08:15:00.000Z"
}
```

```json
{
  "name": "Out for the weekend",
  "when": {"kind":"schedule","tz":"Europe/Warsaw","at":["22:00"],"days":["fri"]},
  "do": [{"kind":"close_positions","percent":100,"scope":"key_lots","whenLate":"sell"}]
}
```

## `morning-report`: a message at an hour: what rose, what fell, what has no stop, what the rules did

They say: "Every morning send me what went up and what went down"; "Which of my coins have no stop, every evening"; "Tell me each day what my rules did"; "What is about to fill".

- Events: `schedule`
- Actions: `telegram`
- Ask:
  - At what hour and by which city's clock.
  - What to write: their coins (positions), what the rules did (rules), the waiting orders (orders), or all three.
- Tell them first:
  - Qwerti's server writes it by itself: no model, no units, your agent may be offline.
  - It gives figures, not advice. To think over them every morning, wake their own agent at that hour (do webhook) or run the skill morning-brief.
  - Telegram must be connected in the Terminal's settings: deliveryNotes say when it is not.
- Near it, and not there (the last section says what to offer): `portfolio`, `social`

Example. The numbers are invented: ask the person for theirs, never use these. "Every morning at 8, New York time, tell me what rose and what fell, which coins have no stop, and what my rules did."

```json
{
  "name": "Morning report",
  "when": {"kind":"schedule","tz":"America/New_York","at":["08:00"]},
  "do": [{"kind":"telegram","report":["positions","rules"]}]
}
```

## `working-hours`: the rule works only at certain hours or on certain days

They say: "Buy nothing at night, from 1 to 9 my time"; "Weekdays only, 9 in the morning to 11 in the evening"; "Only while New York trades".

- Filters: `time`
- Ask:
  - From which hour to which, on which days, and by which city's time.
  - Whether the rule that sells keeps hours too, or sells around the clock.
- Tell them first:
  - It is a filter added to a rule on any event, free. Outside the hours the rule is silent: what happens then is not kept for the morning.
  - What it bought keeps its stops and take profits around the clock. A rule that sells or closes positions sells nothing outside its hours: the wallet gets out at night, they stay in.
  - It only narrows a rule that waits for an event. To do something at an hour: task by-the-clock.
- Near it, and not there (the last section says what to offer): `rules-over-rules`

Example. The numbers are invented: ask the person for theirs, never use these. "My Alpha rule should buy only from 9 in the morning to 1 at night, Warsaw time."

```json
{
  "name": "3 Alpha, not at night",
  "when": {"kind":"alpha_cluster","window":"1h","minWallets":3},
  "onlyIf": [{"field":"time","tz":"Europe/Warsaw","from":"09:00","to":"01:00"}],
  "do": [{"kind":"buy","amountUsd":"20","stopLossPercent":25}],
  "quietSec": 86400
}
```

## `thin-pool`: stay out of coins too thin to get out of

They say: "Not into a thin pool"; "I need to be able to sell $500 without a hole"; "Liquidity from 30K".

- Filters: `liquidityUsd`, `poolLiquidityUsd`
- Limits: `minLiquidityUsd`
- Ask:
  - How much money at least in the pools, against the size of their buy.
- Tell them first:
  - As a filter it keeps the rule silent; as protection.minLiquidityUsd the rule still tells of the event and only refuses the buy. Both cost 1 unit a check; poolLiquidityUsd at a migration is free.
  - No filter says what a sale of their size would cost: get_quote does, for one coin.
  - Liquidity can be taken out later: get_token_liquidity_lock tells how much of it is locked.
- Near it, and not there (the last section says what to offer): `liquidity-pulled`, `safety`, `holders-any-coin`

Example. The numbers are invented: ask the person for theirs, never use these. "The same Alpha rule, but only coins with at least $50K in the pools."

```json
{
  "name": "3 Alpha, deep pools",
  "when": {"kind":"alpha_cluster","window":"1h","minWallets":3},
  "do": [{"kind":"buy","amountUsd":"50","stopLossPercent":20}],
  "protection": {"minLiquidityUsd":"50000"},
  "quietSec": 86400
}
```

## `tell-me`: only tell me, buy nothing

They say: "Just ping me"; "Message me in Telegram when it happens"; "I will look myself".

- Actions: `telegram`, `webhook`, `bell`
- Limits: `quietSec`, `maxFiringsPerHour`, `atLimit`
- Ask:
  - About what, and where: Telegram, or an address of theirs (webhook).
  - Whether the same coin may ping again soon.
- Tell them first:
  - Any event may only tell. Every firing is also in get_events, so you can read them when they come back.
  - Telegram must be connected in the Terminal's settings: deliveryNotes say when it is not.
- Near it, and not there (the last section says what to offer): `social`

Example. The numbers are invented: ask the person for theirs, never use these. "Telegram me when 4 KOLs are in one coin within an hour. I will decide myself."

```json
{
  "name": "4 KOLs in an hour",
  "when": {"kind":"alpha_cluster","window":"1h","minWallets":4},
  "do": [{"kind":"telegram"}],
  "quietSec": 3600
}
```

## `agent-decides`: wake the person's own agent, and it decides

They say: "When it fires, check the coin and decide yourself"; "Wake up and look at holders before buying"; "Think first, then buy".

- Actions: `webhook`
- Limits: `maxFiringsPerHour`, `atLimit`
- Ask:
  - What to check and what to do with the answer.
  - Whether the woken agent may trade or only report.
  - How many runs a day at most: each run spends their model's money.
- Tell them first:
  - The skill event-wake sets it up: a small script starts their agent on each firing. Whatever no filter can say (holders, safety, news) is checked there.
  - The buy comes later than a rule's own: a run takes tens of seconds or more.
- Near it, and not there (the last section says what to offer): `holders-any-coin`, `safety`

Example. The numbers are invented: ask the person for theirs, never use these. "When 5 Alpha are in a coin within 15 minutes, wake up, check its holders and safety, and tell me whether to buy."

The wake script reads this rule's firings from the feed, so the rule needs no `do`: skill event-wake.

```json
{
  "name": "5 Alpha: wake my agent",
  "when": {"kind":"alpha_cluster","window":"15m","minWallets":5},
  "quietSec": 86400
}
```

## `own-order`: the person's own order, alert or copy did something

They say: "Tell me when my limit fills"; "My stop fired: explain why"; "Ping me if a sell gets stuck"; "If one of my stops fills, sell everything".

- Events: `own_order`
- Filters: `token`, `chainId`
- Actions: `telegram`, `webhook`, `close_positions`, `cancel_orders`
- Limits: `maxFiringsPerHour`, `atLimit`
- Ask:
  - Which moments: a fill, a cancel, a reached alert, a sell that did not go through.
  - On every coin or on named ones.
  - To sell everything on a stop: once a crash, or again on each stop that fills.
- Tell them first:
  - Such a rule never buys or sells the coin of the order. It can close positions, cancel limit orders and set exits, and then hears only a reached alert and a filled stop loss, take profit or limit.
  - In a crash each stop that fills fires it: "sell half of everything" on five stops sells about 97 %. Once a crash is maxFiringsPerHour 1 with atLimit skip.
  - The Terminal's own notifications already say these things in its bell; the rule brings them to Telegram or to their agent.
- Near it, and not there (the last section says what to offer): `portfolio`

Example. The numbers are invented: ask the person for theirs, never use these. "Telegram me when any of my stops or limits fills, or a sell cannot go through."

```json
{
  "name": "My orders",
  "when": {"kind":"own_order","events":["order_filled","sell_blocked","sell_attempts_exhausted"]},
  "do": [{"kind":"telegram"}]
}
```

## `bought-by-hand`: they buy by hand: a stop and a take profit are set by themselves

They say: "Whenever I buy, put a 20 % stop on it"; "I ape in and forget the stop, do it for me"; "Every buy of mine over $100: message me and protect it".

- Events: `own_buy`
- Filters: `tradeUsd`, `chainId`
- Actions: `set_exits`, `telegram`
- Exits: `stopLossPercent`, `takeProfitPercent`, `takeProfits`, `trailingStop`, `exitAfterMinutes`
- Ask:
  - Every buy, or only from some size.
  - How to get out: a stop, a take profit, a trailing stop, a time (task ways-out). No stop named = ask, and say that nothing sells on a fall without one.
  - What the percent counts from: the average price they paid (entry), or the price at that moment (now).
  - A second buy of the same coin: one pair over all of it, from the new average (replace, this_agent), or exits of its own for what was added (keep). A coin sold whole in the Terminal loses its old exits by itself. Sold in another app, sent away or bought again within seconds, it may keep them: those this key placed give way with keep too, those attached to the old buy itself still count as standing.
- Tell them first:
  - The stop stands up to a minute after the buy filled, not at once: exits put on the buy itself in the Terminal stand from the first second.
  - It hears what they buy by hand and by their own limit orders; what a rule or a copy bought has exits of its own.
  - Exits set by a rule live 7 days (30 with a trailing stop, break-even or a time exit), then end with nothing sold.
  - If the coin falls past the stop within that first minute, no stop is set and nothing is sold: Telegram tells them when it is linked, get_events (trigger_already_met) always.
- Near it, and not there (the last section says what to offer): `level-exits`, `portfolio`

Example. The numbers are invented: ask the person for theirs, never use these. "Whenever I buy anything, stop 20 % under my entry and take profit at +60 %. If I add to it, move both to the new average."

```json
{
  "name": "My buys get a stop",
  "when": {"kind":"own_buy"},
  "do": [{"kind":"set_exits","stopLossPercent":20,"takeProfitPercent":60,"percentFrom":"entry","existing":"replace","whose":"this_agent"},{"kind":"telegram"}]
}
```

## `move-exits`: something happened on a coin they hold, or an hour came: move its take profit or stop

They say: "If volume surges on my coin overnight, lift the take profit"; "The developer sells: tighten my stop"; "When it breaks out, trail it"; "Every morning put the stops of everything I hold 10 % under the price".

- Events: `signal_trigger`, `price_move`, `candidate_zone_event`, `dev_sold`, `market_delta`, `schedule`
- Filters: `time`, `token`
- Actions: `set_exits`, `telegram`
- Exits: `takeProfitPercent`, `stopLossPercent`, `trailingStop`, `breakEvenAtPercent`
- Limits: `quietSec`
- Ask:
  - What wakes it, and on which coins: every coin they hold, or named ones.
  - Which exit moves, the take profit, the stop or both, and by how many percent.
  - What the percent counts from: the average price they paid (entry), or the price at that moment (now).
  - Exits the coin has already: they stay (keep), or are moved to the new level (replace), only this agent's or the person's own too (whose).
- Tell them first:
  - It moves only the exits it sets: a rule with a take profit alone leaves the stop where it stands.
  - From the price now (percentFrom now) each firing counts anew, up or down: after a fall "10 % under the price" puts a stop lower than it stood, and a lower signal the take profit. onlyUp leaves an exit that stands higher where it is; quietSec holds the rule back for a coin.
  - Exits set by a rule live 7 days (30 with a trailing stop, break-even or a time exit), then end with nothing sold. A rule by the clock (schedule, token "mine") renews them on everything held, say every Sunday.
  - A coin that is not under Qwerti's technical analysis is silent until it is put there (update_ta_tokens).
- Near it, and not there (the last section says what to offer): `level-exits`

Example. The numbers are invented: ask the person for theirs, never use these. "Between 23:00 and 8:00, if buying surges on a coin I hold, move my take profit to 30 % above the price then and leave the stop. If its developer sells, tighten my stop to 10 % under the price, never lower than it stands."

```json
{
  "name": "Night surge: higher take profit",
  "when": {"kind":"signal_trigger","rules":["FLOW_SURGE"],"myCoins":true},
  "onlyIf": [{"field":"time","tz":"Europe/Warsaw","from":"23:00","to":"08:00"}],
  "do": [{"kind":"set_exits","takeProfitPercent":30,"percentFrom":"now","existing":"replace","whose":"all_mine"},{"kind":"telegram"}],
  "quietSec": 86400
}
```

```json
{
  "name": "Developer sells: tighter stop",
  "when": {"kind":"dev_sold","myCoins":true},
  "do": [{"kind":"set_exits","stopLossPercent":10,"percentFrom":"now","onlyUp":true,"existing":"replace","whose":"all_mine"},{"kind":"telegram"}]
}
```

## `price-level`: the price reached a level

They say: "Tell me when SOL is at 200"; "Buy if it drops to 0.02"; "Sell when it gets to a 1M cap".

- Events: `own_order`
- Ask:
  - The level, as a price or as a percent from now.
  - Only to be told (create_price_alert), or to trade there (create_limit_order).
  - How long it should stand.
- Tell them first:
  - No rule is needed: an alert or a limit order waits for the price by itself (skill limit-and-alert). "Moved so much within an hour" is another thing: task coin-moved.
  - To wake their agent on a reached alert, a rule on own_order with alert_fired.
- Near it, and not there (the last section says what to offer): `any-coin-moved`, `chart-history`, `level-exits`

Example. The numbers are invented: ask the person for theirs, never use these. "Message me when BONK falls to 0.00001, and buy $50 there."

create_limit_order with side buy, amountUsd 50 and the price; it tells of its fill. For the message alone: create_price_alert.

## `protect-holdings`: put stops and take profits on what is already held

They say: "Put a stop on everything I hold"; "Move my stop to break-even"; "Every position without a stop gets -25 %".

- Events: `price_move`, `dev_sold`, `candidate_zone_event`, `signal_trigger`
- Actions: `sell`, `set_exits`
- Exits: `trailingStop`, `breakEvenAtPercent`, `exitAfterMinutes`
- Ask:
  - Which positions, and at what loss each one sells.
  - Whether to take profit too, at once or in parts.
- Tell them first:
  - What they hold now is done with orders, not with a rule: skills protect-positions and take-profit-ladder, tool set_take_profit_stop_loss. The trailing stop, break-even and time exit work there too.
  - A rule adds what an order cannot, on every coin they hold (myCoins): sell when a coin falls by so much within an hour, its developer sells or its chart breaks (tasks coin-moved, dev-sells, chart-broke-sell), with scope wallet for coins bought by hand. What they buy from now on gets its exits by a rule: task bought-by-hand; exits that move on an event: task move-exits.
- Near it, and not there (the last section says what to offer): `portfolio`

Example. The numbers are invented: ask the person for theirs, never use these. "Everything I hold without a stop: put one 25 % under the price now."

get_positions, then set_take_profit_stop_loss for each position with no stop: skill protect-positions.

## `ladder-in`: buy in parts as the price falls

They say: "Limit buys at -10, -20 and -30 %"; "Build a position in steps"; "Do not buy the top, wait lower".

- Actions: `cancel_orders`
- Ask:
  - How much in all, at which levels, how much at each.
  - One stop for all of it or one for each part.
  - How long the orders stand.
- Tell them first:
  - It is done with limit orders, not with a rule: skill ladder-buy. In parts over time, whatever the price: task by-the-clock.
  - A rule can pull them on a crash: cancel_orders on market_delta (task market-crash-close).
- Near it, and not there (the last section says what to offer): `limit-orders`, `level-exits`

Example. The numbers are invented: ask the person for theirs, never use these. "$90 into BONK: $30 at each of -10, -20 and -30 % from now, stop 15 % under each."

Three create_limit_order buys, each with its own stop: skill ladder-buy.

## `test-first`: check the rule on the past, or watch it live, before money goes in

They say: "Would this have made money?"; "How often does it happen?"; "Which stop works better?"; "Test it live, no money in it".

- Limits: `quietSec`
- Ask:
  - Over which period.
  - Always, with no number in the question: how long at most they are ready to hold a trade. Without it nothing is counted.
  - What else ends a buy: a take profit, a stop loss, a trailing stop, or none of them. Of these and of the time: If they do not know or ask for advice, propose it yourself, say in one line why it suits this signal, its timeframe and these coins, and that it is your own opinion, not checked on the past; without their yes fill nothing in.
  - Which other ways out to compare: up to 11 beside the rule's own.
- Tell them first:
  - Counting is free; the run costs units, and backtest_rule names the price first (skill backtest).
  - What each event and filter has of a past is written in its block. dev_sold, own_order, own_buy, price_move and rules on the coins they hold have none.
  - A buy no level sold in its time is sold at the market as that time ends, and this is in the result; what the highest price of that time would have brought stands beside it and is not. The end of the time they named is an exit of theirs; the price an hour or a day after the event is not, and is never used: a level may have been reached long before. Fees are taken off, slippage is not counted.
  - A live rule sells at the end of a time only with exitAfterMinutes in its buy: say so when they switch on a rule tested with maxHoldMinutes.
  - Live with no money in it, on any coins, with no test on the past first and on every plan: backtest_rule with forLiveCheck, then set_live_check. Nothing is bought, one summary a day comes up to the day they name.
  - The past is not a forecast: tell the result with its number of buys.
- Near it, and not there (the last section says what to offer): `price-move-past`, `dry-run`, `turned-away`

Example. The numbers are invented: ask the person for theirs, never use these. "How often did 5 Alpha get into one coin within 15 minutes this month, and what would $20 on each have made with stop 30 and take 50, held for a day at most?"

backtest_rule with the fields of the rule, then run_backtest after their yes to the price.

## `rule-health`: what the rules are doing, and why one is silent

They say: "What did my rules do today?"; "Why did it not buy?"; "Is this rule alive?"; "Which rules should I switch off?".

- Limits: `maxFiringsPerHour`, `atLimit`, `pauseAfterLosingSells`, `expiresAt`
- Ask:
  - Which rule, and since when.
- Tell them first:
  - list_event_rules with its ruleId says it in numbers (heard): how many events the rule waited for came since its last change, how many its filters turned away and which filter, how many quietSec held back, and the last five turned away with their figures.
  - No events at all: what it waits for did not happen, the key is paused (keyPausedAt), a chart rule's coin is not under technical analysis (get_ta_tokens), or a rule on allTokens waits for a coin that only people put there (inOurLists false in get_ta_tokens): such a coin needs a rule that names it.
  - Filters on the token's state (liquidity, market cap, age, volume) are asked only about events that the event's own figures let through: their count says nothing about the rest. Never say "loosen filter A" as the cure while filter B behind it was not asked about those events.
  - What had no figure stands in byFilter as notMeasured; barelyTraded and tooFewCandles are coins on whose chart no level is drawn. Counted apart: what the units ran out on (unitsSkipped), what its limit skipped (limitSkipped). A paused rule names its stateReason.
  - It fired and did not buy: get_events with its ruleId, trade.reason; figures there = what its filters read of the event.
  - No heard on an active rule: the count could not be read just now, ask again later. backtest_rule shows how many are left after each filter on the past.
- Near it, and not there (the last section says what to offer): `turned-away`

Example. The numbers are invented: ask the person for theirs, never use these. "Why has my breakout rule bought nothing for two days?"

list_event_rules, then get_events with its ruleId; then backtest_rule with the same fields over those days.

## `rule-results`: what each rule made over a day, a week, a month

They say: "How did my rules do this week?"; "Which rule makes money and which loses?"; "How much did the Alpha rule spend yesterday?".

- Limits: `budgetUsd`, `dailyLoss`
- Ask:
  - Over how many days.
  - One rule, or all of them.
- Tell them first:
  - list_event_rules with resultsDays says it for each rule, free: how many times it fired, what it bought and spent, what its closed sales brought, the best and the worst, what it still holds and what that is worth now.
  - The result is that of closed sales only, by the same count as the rule's limits and a backtest. What is still held stands apart: do not add it in silently.
  - Coins of the rule that the person sold by hand have no measured result: they are counted, never added up.
  - A few sales say little about a rule: name their number beside the result.
- Near it, and not there (the last section says what to offer): `turned-away`

Example. The numbers are invented: ask the person for theirs, never use these. "How did my rules do over the week?"

list_event_rules with resultsDays 7; for a rule that ended, add state ended. To get it every morning by itself: task morning-report.

## `stop-all`: stop everything

They say: "Stop all my rules"; "Stop buying, keep the stops"; "Turn it all off, I am going away".

- Actions: `close_positions`, `cancel_orders`
- Ask:
  - Only the rules, or the open orders and positions too: each is a word of its own.
- Tell them first:
  - update_event_rule with state paused stops a rule and its trades not sent yet; it can be resumed. delete_event_rule ends it.
  - Paused rules leave the stops and take profits of what they bought in place.
  - Stop agent in the Terminal (Settings, Connected agents) stops every agent of the account at once. Only the person lets that button go, and while it is pressed no rule can be switched on; after that you resume the rules they name. The skill stop-everything goes through all of it.
- Near it, and not there (the last section says what to offer): `rules-over-rules`, `account-loss-limit`

Example. The numbers are invented: ask the person for theirs, never use these. "Stop all rules, but leave my stop losses."

list_event_rules, then update_event_rule with state paused for each active one; say what still stands.

## Not there: say so, offer the nearest

No block does these. Tell the person before you build anything, let them choose, and never put the nearest one in silently.

- `any-coin-moved`: "moved N % in M minutes" on any coin of the market. Instead: price_move hears the coins they hold and up to 100 named ones; FLOW_SURGE with priceChangePercent hears every coin under technical analysis; an own trigger such as change(close, 4) > 10 stands beside any event.
- `price-move-past`: a price_move rule tested on the past, or a rule on the coins they held on a past day. Instead: the rule works from the moment it is set: set it with telegram first; get_token_candles shows how one coin moved. A chart rule is tested on the coins they hold now (myCoins), unless it sells.
- `newest-list`: a chart rule on the Newest tab of the Markets page. Instead: its coins are minutes old, and a minute later the tab holds others: a list read once would name coins gone from it. token_migrated hears every coin as it leaves its launchpad; young coins that stay are the live list migratedTokens, a list by filters (filteredTokens with ageMaxSeconds), or allTokens with tokenAgeHours in onlyIf.
- `lost-on`: not the coin they lost on. Instead: oncePerToken keeps the rule off every coin it bought, won or lost; notIn keeps named coins out.
- `own-list-crowd`: four or more of their own wallets in one coin. Instead: up to 3 of them, one after another: task two-wallets-one-coin; alpha_cluster counts any number, of Qwerti's Alpha list.
- `alpha-selling`: Alpha wallets start to sell. Instead: wallet_trade with side sell on named wallets; get_token_alpha_trades when asked.
- `alpha-average-price`: the price against what Alpha paid on average. Instead: maxEntryLossPercent (against the price at the event); get_alpha_buys gives their average buy price of the last 15 minutes to 24 hours when asked.
- `wallet-habits`: a wallet's habits: bigger than its usual, its first buy of a coin, how long it holds. Instead: tradeUsd with their number; a copy rule copies the first buy only; get_wallet_trading_profile before the rule.
- `size-from-risk`: a size from the risk: from the stop, a share of the budget, how jumpy the coin is. Instead: one fixed amountUsd: count it with them (risk ÷ stop share).
- `account-loss-limit`: one loss limit over all rules, copies and hand trades. Instead: dailyLoss and budgetUsd of each rule; the key's max per day.
- `level-exits`: a stop under a support, a take profit at a resistance, a stop on a candle's close. Instead: how near a level is, or how much room there is to it, is the filter levelDistancePercent (task room-to-grow); exits are percents of a price, the one paid or the one now: read get_token_zones, say which percent it means now; it will not follow the zone. A sale as a support breaks is a rule that starts on an own trigger with breaks_support().
- `chart-history`: an all-time high, the second touch of a level, one breakout stage only. Instead: zones and sloping lines stand in the line of an own trigger (rsi(14) < 30 and at_support(2)), each touch is one event; the high of up to 500 candles in an own trigger, such as close > highest(high, 20)[1] on 1D; the chart signals as they are; read-chart before a buy of yours.
- `holders-any-coin`: holders, top holders, bundles, fresh wallets of any coin, and how they change. Instead: only at a migration; get_token_holders and get_token_onchain when asked.
- `trade-flow`: USD bought against sold, trade size, wash trading. Instead: buys against sells, uniqueBuyers against uniqueSellers, volumeUsd, volumeSurge: how many trades, how many different wallets, how much in all.
- `safety`: safety score, taxes, honeypot, locked liquidity. Instead: minLiquidityUsd; get_token_safety_report and get_token_liquidity_lock before a buy of yours.
- `liquidity-pulled`: sell the moment liquidity leaves the pool. Instead: nothing sells in time; before the buy: minLiquidityUsd, get_token_liquidity_lock, a small size.
- `after-buy-checks`: sell when it stops passing the filters: volume died, holders leave. Instead: after a buy by hand: one look a set time later (task bought-not-moved), or a step that waits up to 7 days for a volume (own_buy, then volumeUsd max); for the rest its exits, dev_sold and chart events on that coin.
- `whale-trade`: a big trade by anyone in a coin. Instead: tradeUsd on named wallets, Alpha and the developer; get_token_trades when asked.
- `transfers`: a wallet or developer moved coins to another wallet. Instead: wallet_trade and dev_sold hear trades, never a transfer; get_token_onchain shows what the developer holds now, not where coins went.
- `developer-history`: a developer's earlier coins, his rugs, his next launch. Instead: get_token_onchain of one coin when asked; dev_sold on named coins.
- `before-migration`: a coin at its birth, or the moment its curve is 90 % full. Instead: token_migrated is a coin's first event; beside a wallet's or Alpha's buy launchpadStage says that it is still on its curve; ageAtMigrationMinutes says how fast it got there.
- `after-migration`: minutes since a migration, the price against the migration price. Instead: tokenAgeHours counts from when the market data first saw the token, and a rule on the migration itself does not take it; maxEntryLossPercent holds the buy near the migration price.
- `exit-by-market-cap`: sell at a market cap. Instead: a percent from the cap at the buy: ×3 of it = takeProfitPercent 200.
- `exit-like-the-wallet`: sell the share the wallet sold. Instead: a copy rule does (copy-trade); a rule sells a fixed percent.
- `limit-orders`: a rule that places limit buys. Instead: a rule trades at once at the market; you place limit buys (ladder-buy).
- `rules-over-rules`: a rule that pauses, resumes or resizes rules, or forbids them a coin. Instead: atLimit, pauseAfterLosingSells, expiresAt stop the rule itself; update_event_rule for the rest.
- `portfolio`: the whole wallet: its value, its fall in a day, a coin's or a chain's share. Instead: get_positions when asked; a report by the clock (task morning-report); close_positions on market_delta.
- `market-breadth`: strength against SOL, coins that move together, how many of a list rise. Instead: market_delta as a filter; filter_tokens and get_markets when asked.
- `perps`: short, leverage, funding, open interest, liquidations. Instead: spot only; market_delta hears the fall, close_positions gets out.
- `social`: news, posts in X, paid promotion, a reused name. Instead: links at a migration say only that a link was given.
- `ai-signals`: Qwerti's AI signals as an event. Instead: signal_trigger and get_token_signals are the chart engine's own, neither is an AI signal.
- `dry-run`: run the rule without money first. Instead: backtest_rule on the past; or the same rule with telegram in place of buy.
- `both-links`: both X and a website. Instead: links passes with any one of those listed.
- `turned-away`: what became of the coins a rule turned away. Instead: list_event_rules counts what each filter turned away and shows the last five; get_token_candles for each when asked.
