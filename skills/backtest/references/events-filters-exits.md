# Events, filters and exits of a backtest

Every event, filter and exit a Qwerti rule can have: what it means, its unit, what a larger number means, and whether the
past can show it. The full description of each field, with its limits, is in the `create_event_rule` tool; a rule is
written the same way for a backtest and for real.

Nothing here has a default. Every number comes from the person.

## Events (`when.kind`)

| Event | What happens | Testable on the past |
|---|---|---|
| `alpha_cluster` | several Alpha wallets bought one token inside a window and still hold it: `window`, `minWallets`, and if wanted `minNetInflowUsd`, `category`, `chainIds` | since 20 Sep 2026 |
| `wallet_trade` | a wallet traded: `wallets` or `source: "tracker"`, `side` | since 20 Sep 2026, only wallets of Qwerti's Alpha list; the answer names the rule's wallets with no past (`walletsWithoutPast`). The Tracker is taken as it is today |
| `signal_trigger` | a signal on a token's chart: `rules`, and `tokens`, `allTokens` or `myTaTokens` | since 10 Oct 2026, only tokens that were under Qwerti's technical analysis on that day |
| `candidate_zone_event` | something happened at a possible support: `types`, and the same choice of tokens | since 19 Oct 2026, the same tokens; bought when the event reached us, about a minute after its candle closed |
| `token_migrated` | a coin left its launchpad for an open pool | since the day Qwerti recorded the first one, few of them so far: `from` and `cannotCheck` of the answer. None recorded yet = the count is refused and says so; it does not mean that such coins are rare, and a live rule can be set |
| `dev_sold` | a token's developer sold it | no: Qwerti watches the developers of tokens in live rules only |
| `own_order` | an order, alert or copy of the person | no: it is their own history, not the market's |

The backtest buys 2.4 seconds after a wallet event, 7 seconds after a chart signal or a migration, and 1.6 seconds after
an event of a possible support reached Qwerti: about what the live server needs.

## Filters (`onlyIf`)

"Counted before the run" = the event itself carries the figure: such a filter lowers the number of cases, and so the
price. "During the run" = read from the token's candles of that minute: it changes what is bought, not the price. The
token's age is known before the run too: an event of a token its age alone keeps out makes no case and costs nothing
(`count.outByTokenAge`). A figure nobody measured never passes, in a backtest as in a live rule.

| Field | Larger means | When it is judged |
|---|---|---|
| `tradeUsd` | a bigger trade, USD | before the run |
| `marketCapUsd` | a more valuable token at that trade, USD | before the run |
| `chainId` | a list of chains (`in`) | before the run |
| `token` | a list of tokens (`in` or `notIn`) | before the run |
| `liquidityUsd` | more money in the token's pools, USD | during the run; before 20 Oct 2026 not measured, so nothing passes |
| `tokenMarketCapUsd` | a more valuable token now, USD | during the run: the event's own market cap, or that minute's price times today's number of coins |
| `tokenAgeHours` | an older token, hours | before the run |
| `volumeUsd` + `window` | more traded in the window, USD | during the run |
| `trades` + `window` | more trades in the window | during the run |
| `buys` + `window` | more buys in the window | during the run |
| `sells` + `window` | more sells in the window | during the run |
| `priceChangePercent` + `window` | a stronger rise over the window, percent points: `50` = +50 %, `-20` = -20 % | during the run |
| `priceVsHighPercent` + `window` | closer to the window's highest price, or over it: `-3` = 3 % under it, above `0` = a breakout | during the run; a token younger than the window does not pass, and that is taken out before the run |
| `volumeSurge` + `window` | busier than usual: `3` = the last 5 minutes traded three times the window's usual 5 minutes; a token that did not trade in the window before passes any `min` | during the run; a token younger than the window does not pass, and that is taken out before the run |
| `launchpad` | a list of launchpads (`in`), only for `token_migrated`, like all below | before the run |
| `links` | at least one of `x`, `website`, `telegram` | before the run |
| `ageAtMigrationMinutes` | a longer life before the migration, minutes | before the run |
| `holders` | more wallets holding it | before the run |
| `top10HoldersPercent` | more of the supply in the ten biggest wallets, percent points | before the run |
| `volume1hUsd` | more traded in the hour before the migration, USD | before the run |
| `poolLiquidityUsd` | more money in the new pool, USD | before the run |
| `devHeldPercent` | more held by its developer, percent points | before the run |
| `sniperHeldPercent` | more held by those who bought in the first seconds, percent points | before the run |
| `bundlerHeldPercent` | more held by those who bought together in one block, percent points | before the run |
| `insiderHeldPercent` | more held by wallets tied to its creator, percent points | before the run |

`{ "anyOf": [ … ] }` holds two or more filters of which one is enough. A group with a filter judged during the run is
judged during the run; it goes out before the run only when the age alone refuses every filter in it.

## Not a filter: say so, offer the nearest

There is no filter for these, live or in a backtest. Tell the person before counting and let them choose; never put the
nearest one in silently.

| The person says | The nearest thing there is |
|---|---|
| RSI, moving averages, MACD | `priceChangePercent` over a window; a chart signal (`signal_trigger`) on tokens under technical analysis |
| "it broke resistance" on any token | `priceVsHighPercent` above `0` over 1h, 4h or 24h: a breakout over the window's high, not over a drawn level |
| "only if the developer has not sold" | no filter says it: `devHeldPercent` tells how much the developer still holds, and only on a coin at its migration (`token_migrated`) |
| holders, top holders, insiders of any token | only on a coin at its migration (`token_migrated`) |
| the safety score | nothing on the past: `get_token_safety_report` before a live buy |
| news, posts, a narrative | nothing |

## Exits (the buy in `do`, and `moreExits` of `run_backtest`)

Percents count from what the buy really cost. A level is sold at the market about 2.7 seconds after the price touched
it, never at the level itself: on a thin token a stop at -30 % can end far below it, and the report shows it.

| Field | What it does |
|---|---|
| `takeProfitPercent` | sell all of it this many percent above the entry |
| `stopLossPercent` | sell all of it this many percent below the entry |
| `takeProfits` | up to 10 parts, each `{ percent, sharePercent }` |
| `stopLosses` | the same with stops; the nearest take profit is paired with the farthest stop |
| `trailingStop` | a stop `dropPercent` below the highest price so far, from the start or once the price rose `activateAtPercent`; the server moves it once a minute, so a spike of a few seconds does not |
| `breakEvenAtPercent` | after a rise of this many percent the stop moves up to the entry price |
| `exitAfterMinutes` | sell what is left this many minutes after the buy |

A buy with no exits at all is held to the end of the period and counted at its last price.
