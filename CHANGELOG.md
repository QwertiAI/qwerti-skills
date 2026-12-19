# Qwerti Terminal for AI agents — changelog

What changed for people who connect their own AI agent (Claude Code, Cursor, Codex, the Claude and ChatGPT apps, a custom
bot) to Qwerti Terminal over MCP. Newest first. Each line is written in the same change that ships it.

## 2026-12-19

- **Wallet Deep Research no longer gives the price at one moment after a wallet's buy.** The prices 1 minute, 5 minutes,
  1 hour and 24 hours after an entry are gone from `get_wallet_copyability` for every wallet: one moment says nothing
  about how high the price went in between. How high it went (the traded highs over 5 minutes, 1 hour and 24 hours) and
  the follower with take profits are measured only for the wallets Qwerti's feed tracks (the KOL and Smart Money lists
  and the wallet base); for any other wallet the agent says so. A first look at a wallet now takes about half the reads
  and answers in about 6 to 8 seconds instead of 10 to 11. Server 0.5.58, plugin 0.4.38 (`wallet-deep-research`).

- **Wallet Deep Research: how high the price went after a copy's entry, and a follower with take profits.** For a
  wallet Qwerti's trade feed hears (the KOL and Smart Money lists and the wallet base), `get_wallet_copyability` builds
  its 7- and 30-day history in the background from the trades the feed kept, so the call no longer waits on price reads
  for it. Each window adds the highest price that traded with at least 1,000 USD within 5 minutes, 1 hour and 24 hours
  after a follower's entry (a thin wick does not count), how often the 24-hour high reached +10, +50 and +100 %, and
  what a follower selling in thirds at +10 %, +50 % and +100 % got, beside selling with the wallet on the same trades.
  The single prices 1 minute to 24 hours after the entry are no longer asked for such a wallet. Server 0.5.57, plugin 0.4.37 (`wallet-deep-research`).

## 2026-12-17

- **Wallet Deep Research counts a follower 0.8 seconds behind the wallet on Solana and 1.5 seconds on EVM chains.**
  That is about how soon Copy Trading sends a copy after it hears the wallet's trade: about 0.7 s on Solana, about
  1.5 s on BNB Chain and Robinhood Chain. `get_wallet_copyability` prices a Solana follower's entry and each of its
  sales at the end of the wallet's own second (was the next one, at 1.5 s); on BNB Chain, Base and Robinhood Chain
  nothing changes. Kept Solana rounds get the new moments on the wallet's next call. Server 0.5.55, plugin 0.4.36
  (`wallet-deep-research`).

- **Copy Trading: an EVM copy's first sale no longer waits for an approval.** Right after a market buy fills on BNB
  Chain, Base or Robinhood Chain (a copy's or one your agent made), the server approves the bought token for its sale
  in the background, so the sale goes out without that step (it took a median 1.2 s on Robinhood Chain sales on 17.12).
  A wallet's trade paid in the chain's own coin through a Uniswap v4 pool is now read straight from the chain, so its
  copy no longer waits for the backup feed. The `copy-trade` skill says how soon a copy goes out after the server
  hears the wallet's trade (about 0.7 s on Solana, about 1.5 s on BNB Chain and Robinhood Chain), and why to keep a
  little of the chain's coin in the copying wallet on BNB Chain, Base and Robinhood Chain: without it Qwerti pays the
  gas, and the copy goes out several seconds later, pays 0.03–0.40 USD more a trade (at most 2 % of it), and a trade
  under 2 USD on Base, 5 USD on BNB Chain or 20 USD on Robinhood Chain does not go out. Server 0.5.55, plugin 0.4.36
  (`copy-trade`).

- **Trading mode off reaches your agent's market trades within an hour.** A `buy_token` or `sell_token` placed up to
  an hour after you turn Trading mode off (was 10 minutes) ends `failed` with `trading_mode_off` before anything is
  signed; limit orders, stops and take profits read it every time, as before. Server 0.5.55.

- **Copy Trading on BNB Chain, Base and Robinhood Chain: the same price rule as on Solana, and copies about half a second
  sooner.** A copy's buy there no longer stops over slippage either: its only price limit is the rule's
  `maxPriceAbovePercent` over the wallet's own price, checked on the Terminal's quote right before signing. The server
  now hears these wallets' trades about 0.55 s before it did. Server 0.5.54, plugin 0.4.35.

- **Copy Trading buys only what really happened on chain.** The server hears many wallet trades a fraction of a second
  before the network confirms them; on Solana a copy's buy is now signed only once the wallet's own trade is
  confirmed. A wallet trade not confirmed within about 1 s is journaled `wallet_trade_dropped` and nothing is bought. Server
  0.5.53, plugin 0.4.34.

- **Copy Trading on Solana no longer skips a wallet's buy over slippage.** The only price limit of a copy's buy is the
  rule's `maxPriceAbovePercent` over the wallet's own price, checked on the Terminal's quote right before signing;
  above it the buy is `price_above_limit` with our price as `referencePriceUsd`. The preset's slippage still protects
  the transaction itself. EVM copies are checked as before.

## 2026-12-16

- **Wallet Deep Research counts a follower 1.5 seconds behind the wallet, about when a copy lands now.**
  `get_wallet_copyability` prices a follower's entry and each of its sales 1.5 seconds after the wallet's trade, not 3
  seconds: `copyEntry`, `copyRounds` and `history` now describe what a Copy Trading copy meets today. A wallet whose
  rounds were kept before gets the new moments on its next call, and a round no longer drops out of `history` when
  another round of the same token already held its price moment. Server 0.5.52, plugin 0.4.33 (`wallet-deep-research`).

- **Copy Trading costs the server per copy, and `trade_too_old` now says both of its causes.** A wallet that buys
  many tokens at once no longer slows its copies down: a refusal over the person's wallet or key is asked once per
  batch and the rule's other buys of that batch get the same code, a token the rule already holds is `already_open`
  without a new check. `trade_too_old` is a buy that reached the server more than 2 minutes late, or one the server
  could not place in time (it begins a copy no later than 58 seconds after the wallet's trades reach it, or the
  Terminal kept failing to take the buy). A buy whose check fails is asked once more at once; if that fails too, the
  server goes over the rule's undecided trades of that batch again (up to six times, seconds to a minute apart) and
  journals the buy `trade_too_old` only if the Terminal has not taken it while it was fresh. Server 0.5.51, plugin 0.4.32.

- **Copy Trading pauses a rule when Trading mode is off.** A copy the Terminal refuses because Trading mode is off for
  that chain's wallet now pauses the rule (`stateReason: trading_mode_off`) instead of refusing every next trade of
  the wallet; turn Trading mode on and resume the rule. A burn or null address (`0x…dEaD`, `0x000…0`) can no longer
  be copied: it takes in tokens every minute and trades nothing. Server 0.5.50, plugin 0.4.31.

- **The answer about following a wallet is now about Copy Trading only, and rests on what a copy got.** In
  `wallet-deep-research` the part about following no longer names "by hand" beside Copy Trading: it is built on what a
  copy got by the wallet's own exits (in 3 seconds after its first buy, out 3 seconds after each of its sales), over
  the last 30 and 7 days and on its latest 100 rounds. The prices 1 minute, 5 minutes and 1 hour after a buy are no
  longer given as a reason against a copy of a wallet that leaves sooner than that, and the price ceiling is set from
  the price 3 seconds after its buys, not a minute after. Tools unchanged. Plugin 0.4.30.
- **Advanced and Professional add cashback.** While a package is on, your cashback on Terminal trades goes up by 10 %
  of our fee on Advanced and 20 % on Professional. With Pro or Founder Pass as well, the larger addition counts.
- **Removing a wallet from the Tracker is free.** `untrack_wallet` costs no units (it still counts in the calls a second).
- **Tracking a wallet, starring a token and changing a preset are free.** `track_wallet`, `update_watchlist` and
  `update_trade_preset` cost no units (each still counts in the calls a second): they only change your own lists and
  settings.
- **Setting a copy rule and finding what to stop cost nothing.** `set_copy_rule` is free and outside the limits, as
  every trade is, and the lists of your orders and copy rules (`list_orders`, `list_copy_rules`) cost no units: with the
  day's units used up your agent still finds and stops every order, alert and copy rule it set. The skills that read the
  orders list cost 1 or 2 units less a run. The limits are beta, set to keep the load in check at the start: if you need
  more, message us on Telegram with your rough numbers.
- **See what your agents used, by the day.** AI Trading has a new Usage tab, right after Plans and limits, with your
  usage beside the rules of the limits: today's units against your plan's day and when it resets, or the units of the last 7 or 30 days, split by tool
  group, each in its own colour (Market, Token, Wallet, Tracking, Account, Trading), a bar for each of the last 30 days with the average, and what
  is left today. Professional and Enterprise share one card with a Standard / Enterprise switch, and What a call costs,
  under the plans across the page, lists each tool's and each skill's cost in a table per category.
- **Find a tool faster: six categories.** On AI Trading's Tools tab, Onchain analytics is split into Market (lists,
  the screener, what the Alpha wallets hold and buy), Token and Wallet, and your trade presets and copy rules now sit in
  Account, beside your wallets and orders.
- **Plans in the Terminal's own cards.** Plans and limits shows Beginner, Advanced and Professional in the same cards
  as the Terminal's purchase window, the price, the limits and the button on one line across the three.

- **Plans of your own for the MCP: start free, pay only for more speed and a bigger day.** Every account starts on
  Beginner, free: 3 calls a second and 500 units a day, every tool and every skill. Advanced ($49 a month) gives 20
  calls a second and 10,000 units a day, for going pro in autonomous DeFi trading; Professional ($199 a month) 50 and 30,000,
  for multi-agent workflows of autonomous trading and research strategies; Enterprise has its own numbers by agreement. Buy on the AI
  Trading page, Plans and limits: one payment in USDC keeps the plan 30 days, nothing renews by itself, and an upgrade keeps the lower plan's days for after the higher one ends. The Terminal
  agent's Pro and Founder Pass no longer raise these limits. The speed limit now counts calls per second, not per
  minute: `get_usage` gives `speed` in place of `burst`, the plan's name (`beginner`, `advanced`, `professional`,
  `enterprise`) and `validUntil`, the end of a paid plan.
- **Stopping costs nothing.** Pausing, resuming or deleting a copy rule, closing a copy and deleting a price alert
  cost nothing and are outside both limits, as trades are. Finding what to stop is a list of 1 unit (orders, copy
  rules): with the day used up an agent still cancels its buys, and Stop agent in the Terminal cancels the agents'
  buys and pauses copying without the MCP (price alerts stay, they only notify); the `stop-everything` skill says so.
- **What changed in price.** A token's on-chain picture (`get_token_onchain`) and how a wallet trades
  (`get_wallet_trading_profile`) cost 10 units, a token's top traders 2. Free of units, still counted in the calls a
  second: your watchlist, your trade presets, wallet names and the Alpha wallets' trades of a token. The skills' cost
  lines say the new totals: `check-token` about 10 units, `token-deep-research` about 21, `wallet-deep-research` 25 a
  wallet (15 a wallet in a list). Server 0.5.49, plugin 0.4.29.
- **A wallet that sells seconds after it bought no longer leaves your copy waiting.** When the wallet's sell arrived
  while your copy's buy was still executing, the sale of the copy waited 5 to 60 seconds for that sell to come round
  again, in a token the wallet had already left. Now the server waits for your buy to fill and sells the copy right
  after it. Server 0.5.48.
- **A copy that fails to sell is tried again in a second, with a wider slippage, not half a minute later with the same
  one.** Before, a failed sale of a copy waited 30 seconds, then 60, and went with the same slippage each time while
  the token kept falling. Now the next try goes a second later, the second with a slippage of at least 10 % and the
  third with at least 20 % (your preset's higher slippage stays), so a copy can sell up to that much below the quote
  rather than stay in a falling token. A copy's buy still gets one try, and now ends the moment that try fails instead
  of waiting out its 30 seconds. The `copy-trade` skill tells your agent to say so before the first rule and to warn
  you off a low slippage in the preset you copy with. Server 0.5.47, plugin 0.4.28.

## 2026-12-13

- **Research a whole list of wallets, not only one.** The `wallet-deep-research` skill now takes a list (pasted, in a
  file, from a leaderboard): the names of all of them in one call, then for each wallet its results and how it trades
  (about 10 units a wallet), and the answer gives one row per wallet with what kind of wallet it is and the numbers
  that say so, wallets funded by one address named together, and the count of each kind over the list. What a
  follower gets is read only for the wallets the answer singles out. Plugin 0.4.27.

## 2026-12-11

- **See what following a wallet brought over the last 7 and 30 days, not only on its latest 100 trades.**
  `get_wallet_copyability` now keeps the wallet's rounds between calls, for 90 days, and gives `history`: over the last
  7 and the last 30 days, how much above the wallet's price a follower 3 seconds behind it bought, where the price went
  1 minute, 5 minutes, 1 hour and 24 hours after that entry, and on the closed rounds what the follower ended with at
  the same stake on every round (the total, the deepest fall of it, the longest run of losing rounds, how much of the
  profit three rounds carried), beside what the wallet itself made on the same rounds. The first call of a busy wallet
  covers as far back as its trades read reach, often a day or two: the answer says so. A later call adds on only when it
  comes before the wallet has made more trades than one read holds (about 1,000 on Solana, about 200 per chain
  elsewhere): for a busy wallet that is about a day; after a longer pause the record starts again from that call.
  Past prices of our data source, no fee and no slippage counted. A buy under 1 USD (a token credit, dust) no longer
  counts as one of the wallet's trades, in both wallet tools. Server 0.5.46, plugin 0.4.26.

- **Read how a wallet trades for 5 units, and pay for the follower's figures only when the answer covers following it.**
  Wallet Deep Research is now two tools. `get_wallet_trading_profile` (5 units) keeps how the wallet trades itself: its
  holds, entries, exits, sizes, hours and rounds. What a follower gets moved to the new `get_wallet_copyability`
  (20 units): `follow` (how the price moved after its latest buys), `copyEntry` (the price 3 seconds behind it) and
  `copyRounds` (repeating it to its exit, beside what it made itself). An agent that read these three blocks from
  `get_wallet_trading_profile` now calls `get_wallet_copyability`. The figures are the same as before. Server 0.5.45,
  plugin 0.4.25.

- **See what repeating a wallet to its exit would have brought you, beside what it made itself.** `get_wallet_trading_profile`
  now gives `copyRounds`: on up to 100 of the wallet's latest closed rounds, a follower 3 seconds behind it that buys
  its first buy and sells as it sells, by the same share, with its median result and how often it was in profit, and
  the wallet's own two figures on the same rounds. Also `exitedResult` (of the positions it sold out of: the share closed
  in profit, the average win and the average loss in dollars and percent) and `rounds` (how often it tops up before its
  first sale, how much goes into its first buy, how many rounds it leaves within 10 seconds). Historical prices of our
  data source, no fee and no slippage counted. Server 0.5.44, plugin 0.4.24.
- **See the price you would get following a wallet, not the price it got.** `get_wallet_trading_profile` now gives
  `copyEntry`: on the wallet's latest first buys of up to 100 tokens, the price 3 seconds after each buy (about when a
  follower's buy can land) against the price the wallet paid, as a median, a 90th percentile and how often it was more
  than 30 % and 100 % higher, and where the price went 1 and 5 minutes after the buy against that 3-second price (median,
  how often higher). Historical prices of our data source, no fee and no slippage counted. Server 0.5.43, plugin 0.4.23.

## 2026-12-10

- **Copy Trading's trades have their own fee; every other trade pays 0.25 %.** From server 0.5.42 every trade Copy
  Trading makes for you pays Qwerti 0.5 % of the trade on Solana and 0.35 % on BNB Chain, Base and Robinhood Chain:
  the copy's buy, its stop loss and take profit, its sales after the wallet's and `close_copy`. A copy bought and
  sold so pays 1 % of its size on Solana. On the other chains the route's own fee comes on top (Relay's is up to
  about 0.15 %, depending on the chain; LiFi's about 0.25 %), and so does the charge for gas when your wallet has too
  little of the chain's coin and Qwerti pays it (about 0.03 USD on Base, 0.10 USD on BNB Chain, 0.40 USD on Robinhood
  Chain per trade, never more than 2 % of the trade): up to about 1 % for a copy bought and sold through Relay with
  the chain's coin in the wallet, more for a small copy without it. Every other trade in the Terminal, your agent's
  `buy_token`, `sell_token` and orders included, pays 0.25 % (was 0.2 %). A stop loss or take profit placed before
  this version keeps the ordinary fee. The fee is inside the trade, as before: `spentUsd` and `receivedUsd` already
  count it. The `copy-trade` skill says both rates. Server 0.5.42, plugin 0.4.22.
- **`set_copy_rule` names the copy's fee.** Its description now tells the agent what each trade of a copy costs (0.5 %
  on Solana; 0.35 % plus the route's fee and, when Qwerti pays the gas, the gas charge on the other chains; 0.25 % for
  an ordinary Terminal trade) and to say it to you before the rule is turned on, so an agent without the `copy-trade`
  skill says it too. Server 0.5.42.

## 2026-12-08

- **Pausing a copied wallet no longer strands your copies.** A pause stops new copies only: the copies you hold still
  exit with the wallet, the same share it sells, and the hourly balance check still catches a sale the feed missed.
  Before, a paused rule left its open copies with only their stop loss and sold them an hour after you resumed. Stop
  agent still stops everything, sells too; a rule you had paused stays paused by you, and its copies follow the wallet
  out again once you lift Stop: the hourly check tries a sale the wallet made meanwhile within the hour, however long
  Stop lasted (a refusal of Stop is not one of its tries), and it sells unless that try fails for another reason. If a
  sale of a part does not go through, the copy keeps its stop loss and take profit (at the copy's amount when the sale
  died after the step that placed it). Server 0.5.41, plugin 0.4.21.
- **See what each copy brought, also when it sold in parts.** Since copies follow the wallet's partial sales, a copy
  often exits in two or three sales. `get_copy_trades` now gives every sell row the dollars its sale got
  (`receivedUsd`), and a closed copy the total of all its sales (`totalReceivedUsd`): the copy's result is that minus
  `spentUsd`. When part of the copy left another way (your own sale of the coin, dust, coins not in the wallet, or a
  sale whose swap took fewer tokens than it asked and left them in your wallet), there is no total, and the journal says how many tokens are not counted (`soldOtherwiseAmount`) instead of a wrong sum. A
  sale the server is placing at this second now reads "selling right now", not "tried at the wallet's next trade".
  Server 0.5.41, plugin 0.4.21.

## 2026-12-07

- **Many calls at once come back whole, from any read tool.** The data reads of every agent connected to Qwerti
  Terminal, and of the Terminal's own agent, now wait their turn in one queue: up to 40 reads a second together, and
  people take turns, so someone else's thirty wallets do not hold your single question. Answers sent together take a
  little longer instead of coming back with parts missing: 20 wallets of `get_wallet_trading_profile` in one step in
  about 15 seconds, 30 wallet summaries of `get_wallet_profile` in about 3. `queue_busy` now comes from any read tool,
  and only when a call would not start within 60 seconds: at once, with `retryAfterSec`, nothing read and no units
  spent. `get_wallet_profile` explains `topTokensFailedChainIds`. Server 0.5.40, plugin 0.4.20.
- **Your copy exits the way the wallet does.** When a copied wallet sells part of a token, your copy now sells the same
  share of its own: the wallet sells 30 % of what it held, your copy sells 30 % and keeps the rest with its stop loss
  and take profit cut to it. When the wallet sells out, the copy is sold whole; when it keeps 1 %, your copy keeps 1 %.
  The share is read on chain (what the wallet held right before its sale and what it holds now), not from the trade's
  dollar figure, which is approximate and showed a wallet's full exit as 96 to 99 % on BNB Chain, Base and Robinhood
  Chain. A wallet that sells several times within seconds gives your copy one sale of all of it. A part worth under
  10 cents waits for the next part. If no node has the sale after three tries a second apart, the whole copy is sold,
  as before. The hourly balance check that catches sells the feed missed sells the share too. In `get_copy_trades` a
  sell row carries `walletSoldPercent` (the wallet's share) and, for a part, `soldAmount`; the copy's own row stays
  `open` with what is left. Until now any sale of the wallet, even a part, sold the whole copy. Server 0.5.39, plugin
  0.4.19.

- **The `wallet-deep-research` and `alpha-wallets` skills are back to their text of 2026-12-06.** The advice added on
  2026-12-07 to narrow a long list of wallets by the leaderboard's own numbers is withdrawn; how a skill picks a few
  wallets out of many will come with its own skill. Plugin 0.4.18.

- **Several wallets at once come back whole.** Ask `get_wallet_trading_profile` for up to 15 wallets in one step and
  every answer is complete unless `unchecked` says otherwise: the wallets are read in turn, two at a time, about 4
  seconds a turn (9 wallets in about 16 seconds, 15 in about 28). Before, six or more at once came back half empty,
  with hold times, entry ages and the price after the buys missing as `timeout`. When more wallets wait than the queue
  takes, for example while others are reading many wallets too, the extra ones answer `queue_busy` at once with
  `retryAfterSec`, counted from the queue: nothing was read and no units were spent, ask them again then. The tool
  reference gains a short section on many tokens or wallets in one task: which tools take a list in one call, which
  answer in turn, and how not to pay twice for the same answer. Server 0.5.38, plugin 0.4.17.

## 2026-12-06

- **One liquidity number, the one on the token page.** A token's liquidity is now the money on the other side of its
  pools (usually SOL, BNB, ETH or stablecoins, sometimes BTC, a tokenized stock or a large token; the token's own side
  is not counted), the same number on the Terminal's token page, in Markets and in `get_token_info`, `get_markets`,
  `filter_tokens`, `search_tokens` and `get_token_liquidity_lock`. Before, the token page could show a figure many times
  larger that also counted the token's own side and market makers' pools. Two places still read another figure:
  `get_token_context` takes the Terminal's market list row first, and the safety report falls back to a second source
  when the first has no usable number. **Copy Trading's liquidity floor uses this number now too**: a floor you set
  before is compared with a figure usually 1.7 to 26 times smaller than the one used until now, so a rule with a
  liquidity floor copies fewer tokens. Look at your floor again (`list_copy_rules`, then `set_copy_rule`). The
  journal's `tokenLiquidityUsd` holds this number from now on. `get_token_onchain` gives that liquidity in `market`;
  its pools and the largest pool's share come only when the pools it counts add up to that liquidity (then the share
  times the liquidity is the largest pool), and are left out as not measured when they do not (pools against BTC or a
  tokenized stock count too). The `copy-trade` skill says what each threshold of a rule keeps out and what it costs.
  The `token-deep-research` skill now reads a holder row's `addressKind` as `check-token` does: the largest holder is
  the first wallet, a pool or burned supply above it is a separate fact. Server 0.5.37, plugin 0.4.16.
- **See how a wallet trades before you follow it.** A new tool, `get_wallet_trading_profile`, and a new skill,
  `wallet-deep-research`, lay out how a wallet trades in one read: how long it holds its positions (and the median), how
  old the token was and its market cap when the wallet bought, how often it builds and exits in parts, the open
  positions it keeps below −50 %, its average buy and the token it bought the most of, how much of its profit the 3 best tokens carry,
  trades a day over 7 and 30 days and in how many hours of the day it trades, the price 1 minute, 5 minutes and an hour
  after its latest buys measured from the price it paid, and the tokens it sold without ever buying them. Every number
  comes with the sample it was counted on; the agent names the trading style from the numbers, the tool gives no score
  or label. 5 units for the tool, 21 for the skill's run (26 with the tokens the wallet created). Server 0.5.36,
  plugin 0.4.15.
- **Pools are no longer the largest holder.** Every row of `get_token_holders` now says what its address is, read from
  the chain when the list is asked for: `addressKind` `wallet` (a key signs for it), `pool` (a DEX pool or a
  launchpad's bonding curve, with `poolDex` such as PumpSwap, Pump.fun, Meteora DLMM, PancakeSwap v2, Uniswap v4,
  Four.meme), `burn` (a dead address) or `contract` (any other contract). In 60 lists checked on 05.12 (Trending,
  Newest, coins still on a launch curve) the first row was not a wallet in 42. The `check-token` skill names the first
  wallet as the largest holder and a pool as a separate fact. No `addressKind` means the chain did not answer in time,
  never a wallet. The `topHolders*` figures still cover every row as the list gives it. Server 0.5.35, plugin 0.4.14,
  no new tools.
- **A token's on-chain picture in one call: `get_token_onchain`.** Who bought and sold it and for how much from 5
  minutes to a week (each window next to the one before it), the day's biggest buyers and sellers, wallets that trade
  it in circles, large trades of the last hour (the bar is the token's own: the larger of 0.5 % of its liquidity and 5
  average trades of the hour), holders now and back to 7 days, groups of holders funded by one wallet, the snipers,
  bundlers, insiders and developer now and at their peak, and the developer's record (tokens created, migrated and
  rugged, its trades in this token today, how many of its other tokens are alive). Measured facts with units and no
  score: your agent draws the conclusions. 5 units. `get_token_info` now names the token's creator
  (`creatorAddress`). The new `token-deep-research` skill reads it with the safety report, the largest holders, the
  Alpha trades and the chart. Server 0.5.34, plugin 0.4.13.

## 2026-12-05

- **A sell the feed missed no longer leaves the copy open.** The server hears the copied wallet's trades from a feed
  that loses a few sells (about 2 % of them in a day). Now, once an hour, it also reads the wallet's balance of each
  copied token on chain: below the balance it remembered right after the copy's buy means the wallet sold, even a
  part, or sent coins to another wallet, and the whole copy is sold the same way as after the wallet's sell. Such a copy
  closes `wallet_balance_fell`, and `get_copy_trades` shows the sell with `seenOnChain` (no transaction hash or price).
  A sale that does not go through is tried again every hour while the rule is active, for a day from its first try
  (then the copy stays with its stop loss and `retriesEnded` says so), and a sale the wallet made while the rule was
  paused is caught within an hour after resume. A balance that could not be read is never taken for zero.
  Server 0.5.33, plugin 0.4.12.
- **There is no setting to keep a copy when the wallet sells.** `followSells` is gone: a copy always follows the wallet's
  sells, and `set_copy_rule` refuses `followSells: false`.

## 2026-12-04

- **A copy is sold when the wallet sells, at whatever price.** The server's sale of a copy (after the copied wallet's
  sale, by `close_copy`, or of what is left of it) goes at the market, as a stop loss does: it is no longer refused
  because the price moved past the slippage (`price_moved`). Before, a wallet whose own sale dropped the price 40 % in a
  second left the copy unsold. Copy buys still check the price. Server 0.5.32, plugin 0.4.11.
- **A stop loss on copies comes with a warning.** The `copy-trade` skill and `set_copy_rule` now say, when a stop loss
  is offered, that it goes a little against copying: the wallet may risk a whole trade (say 1 % of its deposit) and sit through
  a −99 % fall, and a stop can sell your copy before the wallet sells.
- **A copy's stop loss comes back as soon as its sale fails.** When the server's sale of a copy (after the copied
  wallet sold, or by `close_copy`) ends without selling, the copy's stop loss is put back at the same level right then,
  also on a paused rule; when the Terminal's own check before a try ended the sale, it
  comes back within an hour. Before, it came back only at the copied wallet's next trade, and a wallet that went quiet
  left the copy without a stop. If the price is already below the stop's level, the key may no longer place orders, or Trading mode is off for the wallet (no order until it is back on, and the server does not retry then),
  it cannot be put back: the journal says `stopRestored: false` and the agent tells you. Reading the journal still
  changes no order. Server 0.5.31, plugin 0.4.10.
- **What a copy costs on Solana, measured again.** About 0.003 SOL a copy, not 0.002: besides the fees (about 0.0004)
  and the new coin's deposit (about 0.0015), the trade's route often leaves an empty account of a coin it passed
  through, with a deposit of its own (5 copies of 7 in a test on 03.12). The `copy-trade` skill counts copies left on
  your SOL with the new figure.
- **One top-10 share everywhere.** `top10Percent` of `get_token_holders` is now the share the safety report scores:
  the ten largest holders with pools and burned tokens left out. When that figure is missing for a token, a second
  source's stands in, and there a pool can be one of the ten. The `check-token` skill quotes this one figure. Server
  0.5.30, plugin 0.4.9, no new tools or fields.

## 2026-12-03

- **A copy rule that cannot buy is marked.** When the Terminal keeps refusing a rule's buys for the wallet or the key
  (not enough SOL above the reserve, not enough of the stablecoin, the key's daily or per-trade limit, Trading mode off,
  automatic trading paused), `list_copy_rules` shows `buyBlocked` on that rule while it is active: the reason, the
  first and the newest refusal and how many buys were refused. A buy refused for SOL now says in words that SOL was
  short at that moment. The `copy-trade` skill checks your SOL against the reserve when it sets a rule and when it
  reads the journal: if you have topped up since, it says so instead of asking again, otherwise it says how much is
  needed and how many copies it covers.
- **The network cost of a copy, said right.** On Solana a trade costs about 0.015 USD in fees, about 0.03 USD a copy
  bought and sold. The first buy of a coin also leaves a deposit of about 0.11 USD (0.0015 SOL) in that coin's account:
  it is not spent, but the Terminal does not close empty coin accounts yet, so the SOL on your wallet goes down by it.
  The skill used to say 0.15 USD a copy, which mixed the two.
- **The wallet's sell after a closed copy says how the copy ended.** When the copy was already closed by its stop
  loss, by your own sale or by `close_copy`, the wallet's next sell of that token now says so instead of "no copy was
  held"; once, not on every later sell.
- **A copy shows what it bought and what is left.** `get_copy_trades` adds `boughtAmount` next to `copyAmount` (what
  is left: after your own sales, or less found in the wallet), `exitAt` (when the closing sale filled; `closedAt` is when the journal closed the
  copy) and `closingOrderId` while Copy Trading's own sale is closing the copy, so the agent no longer warns about a
  missing stop loss then.
- **`close_copy` again on a copy it already sold** answers how that sale ended with `alreadyClosed: true`, makes no new
  sale and costs no unit: after a `selling` answer that is the sale's result, after a `sold` one it is not counted
  twice. On a closed copy it answers also while Stop agent is on.
- **`get_trade_status` keeps the reason of the last try** of a market order that ended `not_started`, the reason the
  copy journal names, and says in words when a buy was held because its quote's price was far from the measured one.
- **`list_orders` pages.** It gives at most 100 orders a page (it promised 200 and gave 100): pass `page` for the older
  ones. The skills read the next page when `total` is larger. Server 0.5.29, plugin 0.4.8.

## 2026-12-02

- **Your own sale of a copied coin now cuts the copy's stop loss at once.** When you sell a token you hold a copy of
  in the Terminal (by hand, with an agent's `sell_token`, or by a limit order, take profit or stop loss), the copy's
  stop loss and take profit are cut to what is left of it, or taken off when nothing is left, right after that trade
  instead of within an hour; the hourly check stays as the backup. Your trades are not slowed by it: the check runs
  after the trade has already answered. Server 0.5.28, plugin 0.4.7.
- **Close a copy with `close_copy`.** A new tool closes one copy of a copy rule now: the server takes the copy's
  stop loss and take profit off first, then sells what is left of the copy, the way it does when the copied wallet
  sells. The `copy-trade` skill closes copies this way, and so does `stop-everything` when you ask it to sell
  everything.
- **Your own sale of a coin after a copy bought it counts as a sale of the copy.** Selling that token yourself, in
  the Terminal, with an agent's `sell_token`, or by a limit order, take profit or stop loss, is taken from the copy
  first (the oldest copy of the token when there are several). Sold it all: the copy's stop loss and take profit come
  off and the copy closes (`sold_by_hand`) with nothing sold. Sold part: the copy keeps what is left, and within an
  hour its stop loss and take profit are cut to it at the same levels. Each sale counts once, also when two rules hold
  copies of one token. A sale outside the Terminal (another wallet app) is not seen. Before, a copy sold by hand kept
  its stop loss on the whole amount, and that stop could later sell coins you bought yourself (the stop on BUFFETT in
  tester run 6).
- **Stop agent pauses your copy rules at once.** Every active copy rule is paused the moment you press Stop agent
  (before, each paused at its wallet's next trade); lifting Stop agent resumes none of them.
- **A copy's buy lives 30 seconds.** A copy whose buy has not filled 30 seconds after it was placed is given up
  instead of retrying for up to 5 minutes while the copied wallet may already be out. Its journal row names why its
  try failed (`price_moved`, `execution_failed`, …); `not_started` means it got no try at all.
- **A clearer journal of copies.** `get_copy_trades` takes `decision`, `ruleId` and `state: "open"` (every copy held
  now), starts with a `summary` by reason of everything those filters match, not one page, an open copy says whether a
  stop loss guards it (`stopActive`), and each row now says the rule's minimum and price ceiling at the moment of that decision, our
  price next to the wallet's when a copy was refused for price, and, for a closed copy, which order sold it, the USD
  it got and the price. A sell that found the copy already gone reads "skipped, position_gone" instead of
  "refused", and a waiting sell says whether the copy's coins are in the wallet or its buy still runs.
- **Moved stops read right.** After you move a take profit or stop loss in the Terminal, `list_orders` and
  `get_trade_status` no longer show the percent it was first set with. On a take profit or stop loss that Copy Trading
  took off, `get_trade_status` says so instead of "an agent cancelled it" (`list_orders` keeps the general words).
- Server 0.5.27, plugin 0.4.6, 48 tools.
- **`get_token_context`: what the Alpha traders did in the last 5 and 15 minutes.** Beside the last hour and 24 hours,
  the token report now shows the last 5 minutes and the last 15 minutes: how many of the KOLs and Smart Money wallets
  Qwerti tracks bought and sold the token, for how much, and the net flow. A short window shows big wallets coming in,
  or leaving, right now, when the hour still looks calm. The windows overlap (the last 5 minutes are part of the hour),
  so they are never added up. A window Qwerti's trade records did not fully cover reads as not measured, never as zero.
  In every window the price now that the buyers' average entry is compared with is the fresher of two: Qwerti's latest
  market reading of the token (taken every 5 minutes) and the price of the last Alpha trade in the token, so on a fast
  coin the comparison is no longer minutes behind. Server 0.5.26.

## 2026-12-01

- **`get_token_context` says Alpha traders too.** Its block of buys and sells in the last hour and 24 hours counts the
  Alpha wallets Qwerti tracks (KOLs and Smart Money), the same wallets as `get_alpha_buys`, and now says so; the
  numbers and fields stay the same.
- **The agent says which time it took, and offers another.** When you name no time, `alpha-wallets` (the last 15
  minutes and the last 24 hours), `agent-pnl` (the last 24 hours), `morning-brief` (the last 24 hours) and
  `wallet-review` (its trades over the last 30 days) say which time they used and end with one short question about
  another one. `read-chart` reads the timeframe you name; with none it picks two by the token's age, says which and
  offers another. The same note is on the time parameter of `get_alpha_buys`, `get_token_alpha_trades`,
  `get_wallet_leaderboard` and `get_wallet_profile`.
- **What the Alpha wallets bought in the last 5 minutes, and a fresher answer with no time named.** `get_alpha_buys`
  takes `window: "5m"` next to `15m`, `1h`, `4h` and `24h`. In 5 minutes the list holds more tokens the buyers have
  not sold yet, and more tokens only one trader bought. `alpha-wallets` with no time named now answers for the last 15
  minutes and the last 24 hours (was the last hour and 24 hours); name the last 5 minutes, or any other time, to get
  it. Same 7 units.
- **`alpha-wallets`: full lists for every time, net inflow in plain words.** Every time span gets the same lists,
  whether you name one, several (up to all four) or none (then the last hour and the last 24 hours): 10 tokens with
  the biggest net inflow (bought minus sold) and 10 the most Alpha traders bought and still hold at least 10 % of; the
  holdings come once, 10 by the USD held and 10 by how many hold them. The list of what the most of them bought,
  however much they sold since, is no longer in the answer. For a shorter answer, name one time span or one chain.
  5 units for one time span and 2 more for each other one: 7 when you name no time.
- **Alpha wallets: one name for the wallets Qwerti tracks, renamed tools and skill.** The KOLs and Smart Money wallets
  Qwerti tracks are now the Alpha wallets, since the list holds more than KOLs. Three tools have new names and the old
  ones are gone, so an agent reads the tool list again: `get_kol_buys` is now `get_alpha_buys`, `get_kol_holdings` is
  `get_alpha_holdings` and `get_token_kol_trades` is `get_token_alpha_trades` (error codes `alpha_buys_failed` and
  `alpha_holdings_failed`, were `kol_buys_failed` and `kol_holdings_failed`). The first two take `category`: every Alpha
  wallet (the default), only KOLs (`kol`) or only Smart Money (`smart_money`), each top picked from that group's own
  tokens; when Qwerti tracks no wallets of the group asked, the answer says so (`noWalletsInCategory`) instead of an
  empty list. The skill `smart-money` is now `alpha-wallets`: it asks for one group only when you name KOLs or Smart
  Money, and its lines say "Alpha traders" otherwise.
- **KOL holdings: where their money sits, or what the most KOLs have.** `get_kol_holdings` takes `sortBy`: the most
  USD held first (now the default) or the most KOLs holding it first (the order until now). Each order ranks every
  token the KOLs hold, so a token a few KOLs hold for millions is no longer missed; give both numbers in every line.
- **`smart-money`: the last hour and the last 24 hours when you name no time.** A short answer for both: for each, 5
  tokens with the most money in and 3 the most KOLs still hold; for the 24 hours also 3 the most KOLs bought, however
  much they sold since; then the holdings, 5 by the USD held and 3 by how many KOLs hold them. Name a time for one
  window and the full lists: 10 by the money in, 5 the most KOLs still hold, for 4 hours and 24 hours also 5 the most
  KOLs bought, and the holdings, 10 by USD and 5 by KOLs. 5 to 8 units.
- **KOL buys: what they made on what they sold, and what they still hold.** `get_kol_buys` splits the buyers' result
  into the part they sold (`realizedPnlUsd`) and the part they still hold at the price now (`unrealizedPnlUsd`);
  `pnlUsd` is the two together. A choice of order, `sortBy`: the most money in after sells (as before), the most KOLs
  who bought, or the most KOLs who bought and still hold at least 10 % of it (`buyersHolding`), which finds a token many
  KOLs bought with small sums.
- **KOL holdings: only tokens someone trades.** `get_kol_holdings` leaves out tokens nobody traded in the last 24 hours
  or with liquidity under 5,000 USD: a holder cannot sell them.
- **`smart-money` adds a second list and names no one.** After the 10 tokens with the most money in, 5 tokens the most
  KOLs bought and still hold at least 10 % of; the result is said in its two parts, realized and unrealized; people are named
  only when you ask who bought or who holds. 4 units.
- **The MCP page is now called AI Trading.** The Terminal's menu names it AI Trading; the address, the tools,
  skills and limits on it stay the same. Your agent now points you to the AI Trading page for the ready-made skills
  (server 0.5.22).

## 2026-11-30

- **A reserve of SOL for every agent buy on Solana.** After its priority fee and tip an agent's buy must leave 0.01 SOL,
  so the position can still be sold and its stop loss run. Short of it, `buy_token` is refused with
  `insufficient_native_reserve` and a text that says how much SOL to top up; a limit buy is placed with a warning and
  cancelled if it fires still short. Sells, take profits and stop losses never check it; the other chains have no
  reserve, since the Terminal pays their gas. `get_my_balances` lists the reserve. The trading skills no longer read the
  coin themselves before a buy. The README says it in plain words under Where trading works: to
  trade on Solana, keep a bit more than 0.01 SOL in the wallet. Server 0.5.23, plugin 0.4.4.
- **Keep more SOL with a dear preset.** The 0.01 SOL reserve is enough with the default priority fee and no tip. If your
  preset raises the priority fee and tip (together about 0.005 SOL or more), keep more: after a buy, 0.01 SOL plus your
  priority fee and tip, or the sell and the stop loss may not have enough SOL to go through. The README, the connection
  guide and the `trade-presets` skill say so; `buy-with-tp-sl` says the SOL check is the server's on Solana only. A buy
  both over the key's daily limit and short of SOL is refused for the limit, and a limit buy repeated with the same
  `idempotencyKey` carries `nativeReserveWarning` again.

## 2026-11-29

- **`get_token_context`: what KOLs did with the token, from Qwerti's own records.** The attention block no longer
  counts KOL posts on X; it shows how many KOLs Qwerti tracks bought and sold the token in the last hour and 24 hours,
  for how much, the net flow (bought minus sold: net inflow or net outflow), their average entry price against the
  price now, and the first KOL buy in Qwerti's records. A window
  Qwerti's trade records did not fully cover reads as not measured, never as zero. Server 0.5.25.
- **Copy trading runs on Qwerti's server.** Your agent sets a rule once and the server copies the wallet by itself,
  within seconds, around the clock, with your computer off: when the wallet buys a token, a copy is bought from your
  Terminal wallet; when it sells that token, even in part, your whole copy is sold. You name the size of a copy (a
  fixed sum, or a share of the wallet's buy with a ceiling), the smallest wallet buy worth copying and a price check:
  no copy when the token is already more than your percent above the price the wallet bought at. That check looks at
  a price up to 10 seconds old and the buy then goes at the market with your slippage, so it is not a cap on the price
  paid. There are no defaults. A stop loss and take profit on every copy if you
  want them. Only the wallet's first buy of a token is copied, and a buy that reached the server more than 2 minutes
  late is not. Every copy is a trade of your key, inside its max per trade and max per day. Your own Terminal
  wallets cannot be copied. Stop agent, and a key that loses Auto trading, pause the rules; a revoked or expired key
  ends them. None of these sells anything: open copies keep their stop loss and take profit.
- **Filters on what gets copied, if you want them.** A rule can skip tokens under your own liquidity floor or market
  cap floor, and use another size for smaller tokens: for example 5 USD a copy under a 100k market cap, 10 USD under
  1M, your usual size above. Nothing is set unless you ask. The numbers are the liquidity and market cap the
  Terminal's token page shows; a token whose number is not measured is not copied by a rule that needs it.
- **Four new tools.** `set_copy_rule` (create or change a rule), `list_copy_rules` (your rules and what each did in 24
  hours), `update_copy_rule` (pause, resume, delete; open copies stay with their stop loss and take profit),
  `get_copy_trades` (what was copied, what was skipped or refused and why, the wallet's price next to yours). 1 unit a
  call; the server's own copies cost nothing.
- **`copy-trade` rewritten for them.** It no longer runs rounds or reads the Tracker feed every minute: it asks your
  values, sets the rule, shows it and then reads the journal. `stop-everything` now also pauses your copy rules.
  Server 0.5.24, plugin 0.4.5, 47 tools.
- **The MCP page in the Terminal's new look.** The page opens with its title and the live demo sliding in, and while
  the tool list loads it shows the page's own shape instead of grey lines. Category tags and plan chips are soft pills
  without a frame. Nothing changed in the tools, skills or limits.

## 2026-11-27

- **What KOLs bought, from Qwerti's own records.** New tool `get_kol_buys`: what the KOLs Qwerti tracks bought in the
  last 15 minutes, hour, 4 hours or 24 hours, on one, several or all chains, counted from their trades, which Qwerti
  records around the clock: per token their net inflow, bought minus sold (`netInflowUsd`, the list starts
  with the most), how many KOLs bought (one person's several wallets count once), for how much, at what average entry
  price (USD spent divided by tokens bought), how many of them sold some or all of it after buying, and how much they
  are up or down on those buys now (`pnlUsd`, `pnlPercent`; network and platform fees not included). Trades from 20 USD up by default, buys and sells alike: they are 97 % of the
  USD the KOLs bought and 99 % of what they sold. When Qwerti's trade feed is down or behind, the answer says so (`paused`) instead of an empty
  "nobody bought". 1 unit.
- **One list of KOL wallets.** `get_smart_money_signals` is removed: what KOLs and Smart Money buy now comes only from
  the wallets Qwerti tracks (`get_kol_buys`). `get_kol_holdings` takes `chainIds` (one, several or all chains) in place
  of `chainId`.
- **`smart-money` answers in plain words.** Where the KOLs Qwerti tracks put money in the time you name, after their
  sells, how many of them bought and sold and whether they are up or down, then what KOLs hold most: 10 tokens of each,
  one line per token, every chain at once unless you name some, without internal words. 3 units.
- **Tables instead of picks.** `trending-tokens` shows the list as a table in its own order (10 rows unless you ask for
  more) with a few counted facts about it. It chooses tokens only when you ask, and says it is its reading of the
  numbers, not a Qwerti rating.
- **Fewer skills in this release.** `autopilot`, `paper-trading` and `screen-new-tokens` are out (the screener tool
  `filter_tokens` stays); no other skill points at them any more. 16 skills.
- `wallet-review` lists a developer's tokens even when the count of created tokens does not come. Server 0.5.22, plugin
  0.4.3, 43 tools.

## 2026-11-26

- **No more data-source risk label.** `get_token_info` no longer carries the market data's own risk label (`risk`, its
  verdict, score, coverage, reasons and taxes): Qwerti's Safety score is the one risk rating an agent gives.
  `check-token` takes the taxes from the safety report; `smart-money`, `screen-new-tokens` and `trending-tokens` offer
  the Safety score on the 1 to 3 tokens you pick (5 units each).
- **Your agent can change a preset, on your word.** The new tool `update_trade_preset` changes one of your three
  presets (slippage, price protection, Solana priority fee, tip, MEV protection, which one is active) only when you ask
  or say yes to its proposal, never in an unattended round, and shows the values before and after: they are your own
  trading settings in the Terminal too. Only the fields named change. It needs Auto trading on the key and costs 1 unit; while you have Stop agent on it changes nothing.
- **A wallet's created tokens and trades over a window.** `get_wallet_profile` lists the tokens a wallet created that
  still trade (as the wallet page's DEV tab) beside how many it created in all, and its trades over a window you pick,
  up to 179 days back. `wallet-review` names how many tokens a wallet created and reads the list when you ask.
- **Blue chips is out of MCP** while the Terminal has no tab for it: `get_markets` reads Trending, Newest and Stocks,
  the tabs of the Terminal's Markets page.
- **Taxes on Solana.** `check-token` reads the buy tax on Solana as the transfer fee the safety report gives (the one in
  force now when a higher one is scheduled), as the Terminal's token page does.
- **No search for a token already known.** `check-token` skips `search_tokens` when it already has the token's chain and
  address: 1 unit less there and in the skills that resolve a token the same way. Server 0.5.21, plugin 0.4.2, 43 tools.

- **Copies stay protected.** `copy-trade` now extends the take profit and stop of every open copy by your rules'
  `Protection lives` line, as `protect-positions` does (they expire 7 days after the buy filled otherwise), and tells
  you when one has expired so the copy gets a stop again. A sell of the copied wallet closes the whole copy, even when
  the wallet sold only part: the live feed shows its sale, not its share. A copy comes after the wallet by up to one
  round plus 30 seconds; how far the price moved since the wallet bought is written in percent. A round costs 1 unit
  quiet, 2 with copies open, 5 with a new token to buy (10 with the Safety score your rules ask for).
- **Every trading skill checks your rules.** `buy-with-tp-sl` and `limit-and-alert` (and through them
  `trade-presets`) now check a trade against `qwerti-agent/rules.md` whenever it exists, as the other trading skills
  do, and name the rule a request breaks: a buy costs 3 units without rules, 6 with them, 11 when they set a minimum
  Safety score. `stop-everything` names apart the tokens of your do-not-touch list before it sells; a sell is checked for chain and that list only. `protect-positions` and `take-profit-ladder` place
  their orders with your `Protection lives` days.
- **Answers to a trader's questions:** Auto slippage is 2 % to 10 % by the pool's liquidity and the worst fill about
  twice the slippage plus the fee; take profit and stop loss count from the all-in entry (stablecoin paid ÷ tokens
  received); a fall through several ladder levels buys at every one it reached; Trending is the market data's own
  score and, without a chain, ranks the four chains together; a signal's USD is the sum of the buys that made it, not an average per wallet, and its "sold percentage" does not show
  whether those wallets are out;
  a wallet's `1y` is the last 365 days and a window without trades comes with zeros and no win rate; "per day" in
  your rules is the rolling 24 hours and "open positions" are this agent's own. Plugin 0.4.1.

## 2026-11-25

- **A wallet's PnL over every window at once.** `get_wallet_profile` with `section: "summary"` now also returns
  `windows`: realized PnL, win rate, wins, losses, trades and volume for 1 day, 7 days, 30 days and a year, from the
  same read and at the same 5 units. The `wallet-review` skill, now called Wallet analysis, shows 7 days, 30 days and a
  year side by side and counts from the wallet's first 20 positions: median holding time, average buy, best and worst
  result, the share of profit made by the 3 best tokens, what is still open (11 units a run).
- **New skill: Trending tokens (`trending-tokens`).** The Terminal's Trending list as the Markets page shows it (also
  Newest, Blue chips and Stocks), every token's trading over 5 minutes to 24 hours in one more call, and 3 to 5 picks
  explained by their numbers (2 units, plus 5 for each Safety score you ask for).
- **The Safety score before a buy only when you want it.** `buy-with-tp-sl`, `ladder-buy`, `copy-trade`, `autopilot`
  and `paper-trading` read Qwerti's Safety score only when your rules set a minimum Safety score or you ask for a check:
  a buy of a token you picked costs 3 units instead of 8. The Terminal still cancels a buy of a token its own risk check
  rates high (`token_high_risk`).
- **Clearer words for the numbers.** Smart Money signals are "the last 20 buy signals of one chain, up to 100", each with
  its own time; KOL holdings are "up to 50 tokens held by the most KOLs, a snapshot at most 15 minutes old";
  `get_token_info`'s risk is a quick risk label, not Qwerti's Safety score; Smart Money is written with capitals.
  Eight skills have new titles: What KOLs and Smart Money buy, Wallet analysis, New token screener, Copy trading,
  Ladder buy (DCA on dips), Take-profit ladder (scale out), Agent PnL report, Kill switch: stop everything (plugin
  0.4.0).
- **Skills keep their amounts when called with words after the name.** Claude Code puts the words of a call in place of
  "$" and a digit in a skill file, so "under $0.50" reached the agent as "under Read.50". Every amount in the skills is
  now written as "0.50 USD"; your agent still writes amounts to you with the $ sign.
- **`cancel_orders` explains a buy's take profit and stop loss in three cases**: the buy waits for its price (they go
  with it; `side: "sell"` keeps them), the buy is executing now (they stay and arm when it fills), the buy has filled
  (they are ordinary live sells: `side: "sell"` or no `side` cancels them and the position is left unprotected).
- **Skills say what the agent had to guess.** Trading rules are asked once in one list, and `rules.md` holds the
  candidate source, the copy settings and how long protection lives; every trading skill checks the rules whenever
  they exist, and names the waiting limit buys that hold the free positions instead of buying nothing in silence;
  autopilot buys one token a round. `read-chart` says when the chart starts later than the token and when the last
  candle is old; `paper-trading` picks the deepest pool and records a paper trade the network fee would have stopped;
  `agent-pnl` warns that sells of positions bought earlier count in what was received; `protect-positions` keeps to the
  rules' chains and asks before protecting positions you opened; `take-profit-ladder` explains a stop at break-even;
  `copy-trade` reads 30 rows a round and tells tokens apart by address. Before a buy the skills read the network fee
  coin, and when a sell or a stop is refused for the fee they say plainly that the position cannot be closed until you
  top it up.
- **Renamed: `get_wallet_balances` is now `get_my_balances`**, beside `get_my_wallets`: the `get_wallet_*` tools read
  any wallet, this one only yours. `get_wallet_leaderboard` takes `list` as `smart_money`, `kol`, `sniper` or `dev`
  (was `smart-money`, `kols`, `snipers`, `devs`), spelled as `get_smart_money_signals` spells `walletType`. Restart an
  agent session started before this update: it still knows the old names.
- **The skill `daily-pnl` is now `agent-pnl`.** Install the skills again to get the new name (plugin 0.3.0).
- **A take profit and stop loss can live longer.** `set_take_profit_stop_loss` takes `expiryDays`, 1 to 30 (7 by
  default), as limit orders do. The take profit and stop loss of a buy still live 7 days after the buy fills; extend
  one with `update_order` `expiryAt`, at most 30 days ahead. The tool texts and skills now say how long protection
  lives.
- **Trade history says who placed each trade.** `get_trade_history` rows carry `placedBy` (`agent` or `user`, as in
  `list_orders`) and the agent's `agentName`; the history holds completed trades only. The `agent-pnl` skill counts its
  trades by them.
- **A quote can leave out `fromToken`.** `get_quote` then spends the chain's stablecoin, the one `buy_token` pays with,
  and each side of the answer carries its `tokenAddress`. The `paper-trading` skill no longer needs to look up the
  stablecoin's address.
- **Clearer words for your agent.** `get_trade_status` says it needs Auto trading and points at `list_orders`
  otherwise; `delete_price_alert` says it removes the person's alerts too and sends order ids to `cancel_order`;
  search results name chains as "BNB Chain" and "Robinhood Chain"; the safety report's unchecked reason reads
  `source_silent` (was `provider_silent`) and drops a line about how the data was asked; the server's instructions name
  Trading mode on the chain's wallet as the second switch for trading. Shorter descriptions for token search, token
  facts, request limits and wallet profiles, and person-friendly titles ("My balances", "My orders and alerts", "Token
  facts (up to 100)", "Place a limit order", "Set a price alert"). Take profit and stop loss are written without a
  hyphen, except before "order".
- **Skills checked again.** `buy-with-tp-sl` checks your balance and the network fee coin before the paid safety
  report; `limit-and-alert` checks your active orders before it places anything (4 units for an alert, 5 with a limit
  buy); `wallet-review` costs 18 units for a full review (19 with tracking); `agent-pnl` 3; `morning-brief` reads the
  last 24 hours of notifications; `take-profit-ladder` sizes parts on the position when the wallet holds more;
  `trading-rules` can keep how long protection lives; `check-token` quotes one top-10 share. Which agents trade is said
  from what is known: Claude Code in a terminal session trades; a Claude session with browser or screen tools may
  decline under Claude's own rules; no such refusal is known in Cursor or Codex.
- **The MCP page has a Skills tab.** The Skills market tab is now called **Tools** and works as before; the ready-made
  skills moved from one window into a tab of their own, **Skills**, laid out like Tools: search, four categories (Research, Trading,
  Automation, Other), a card per skill that says whether it is read-only or trades and what one run costs in units,
  and a window per skill with its steps, what to say, how many runs a day fit your plan, and whether it needs Auto
  trading. A tool's window links to the skills it serves in, and a skill's window to its tools. The cost of a run is
  counted from each tool's units, as `get_usage` counts them.
- **Skill costs corrected (plugin 0.2.1).** `buy-with-tp-sl` (8 units), `limit-and-alert` (6 for an alert and a limit
  buy), `trade-presets` (1 to read the presets) and `trading-rules` (free to set; its check before a trade costs 8,
  counted in the round of the skill that trades) now say what they cost. `read-chart` costs 4, not 3: finding the
  token is a call too. `copy-trade` reads your positions for the rules check: 9 units with a new token on up to 5 live
  wallets, not 8. `stop-everything` reads your orders once more before selling: 3 to 5 units.
- **Moving an order never turns it around.** When your agent moves a stop loss, take profit or limit order with
  `update_order`, the order keeps the side it waits on: a stop loss moves only to a level below the current price, a
  take profit only above it. A level on the wrong side is refused, with the price, and the order stays as it was. Before,
  a stop pulled up past a falling price became an order to sell on a rise and did not sell on the fall. Your own edits in
  the Terminal and price alerts work as before.
- **Candles: several timeframes and a period in one call, with volume in dollars.** `get_token_candles` now takes
  `sets`: 1 to 3 sets, each with its own timeframe and either a number of the newest candles or a period from one time
  to another (for example the newest 192 fifteen-minute candles and the last 600 hours together). Up to 600 candles a
  set and 1,000 a call; a period wider than its set gives its newest candles and says so, with the time to continue
  from. Each candle is a short row under one header, its time to the second and its numbers rounded to 8 significant
  digits, and carries a new `volumeUsd`: the dollars traded in it. A period includes the candle its start falls in, so a token's whole life read from its launch time keeps
  the launch candle. The cost is 1 unit per set, whatever its size, and each set counts as one call of the per-minute
  limit (it was 1 unit and 1 call for up to 200 candles).
  The old `timeframe`, `count` and `before` parameters moved into the sets: an agent session started before this
  update should be restarted.
- **Ten new skills for an agent that works on its own.** `trading-rules` writes your rules once (size per trade and per
  day, positions at once, chains, minimum Safety and liquidity, stop loss, what never to touch) and checks every trade
  against them; `autopilot` runs a round on a schedule inside those rules and says how to schedule it in Claude Code,
  Cursor and Codex; `paper-trading` tests the rules with quotes instead of trades; `stop-everything` cancels your agent's buys
  and alerts at once, asks before taking away its stops and sells only on a second word; `protect-positions` puts stops where there are none and moves them
  up; `copy-trade` follows wallets of your Tracker at your size; `daily-pnl` reports the agent's day or week;
  `read-chart` describes a chart; `ladder-buy` and `take-profit-ladder` buy and sell in steps, each step with its own
  stop. The agent keeps its rules and journal in a `qwerti-agent/` folder and asks before each trade until you tell it to
  work on its own. Only Max per trade, Max per day and Stop agent are held by the server; the other rules are kept by
  the agent.

## 2026-11-23

- **Market buys and sells answer sooner again.** `buy_token` and `sell_token` prepare the trade while their checks run
  and look for the outcome more often in its first second. Nothing changes in what is traded, the limits, or how a
  failed trade retries. One refusal comes later: for up to 10 minutes after the person turns Trading mode off, a market
  buy or sell may be placed and then end `failed` with `failCode: trading_mode_off` before anything is signed, nothing
  traded, instead of being refused at once. That failed signature erases what was remembered, and the next market
  calls are refused at once; until then one more trade may be placed and fail the same way, nothing traded. Limit
  orders and take profit / stop loss are refused at once, as before.
- **`list_orders` shows how orders belong together.** A take profit or stop loss carries `parentOrderId` (the buy it
  belongs to), and a take profit and stop loss that form a pair share `ocoGroupId`, as in the `buy_token` answer.
- **A repeated buy tells the day's room too.** Calling `buy_token` again with the same `idempotencyKey` returns the
  first buy (`replayed: true`) and now also `remainingDailyUsd`, as the first answer did.
- **A buy with take profit and stop loss shows them armed.** When `buy_token` answers after the fill, its take profit
  and stop loss read as they are: active, with their levels counted from your actual entry and their 7-day expiry.
  Before, the answer showed them still waiting for the buy, with no level and a 5-minute expiry, although they were
  already armed.
- **"Not on the chain you named" reads the same way every time.** When the token you mean lives on another chain, token
  search names it in one place with its name, ticker, holders and liquidity, whichever of the two answers it gives, so
  your agent can show it to you without another lookup.
- **A token whose home chain the Terminal does not trade is said so.** Searching ARB, MKR or LDO (their homes are
  Arbitrum and Ethereum) no longer reads like "nothing found": the answer says the best-known token with this
  name lives on a chain the Terminal does not trade and that the tokens listed are its copies and namesakes, and your
  agent shows them to you and asks.
- **Very small prices in token search are written out in full** (`0.00000000171788114749`, not `1.71788114749e-9`).
- **After a server update, start a new agent session.** Your agent's client reads the list of Qwerti tools once, when a
  session starts; an older session does not know the new fields and answers. When token search gives an answer your agent
  does not know, it is told to show you the tokens found and ask, not to pick one.

## 2026-11-22

- **Market buys and sells answer sooner.** `buy_token` and `sell_token` start executing right after the checks, learn the
  outcome as soon as the chain has it, and answer within 15 s of the call as before, usually in a few seconds. On BNB
  Chain, Base and Robinhood Chain, on the routes that allow it, the first trade of a token approves it once for later
  trades (other routes, and a token that does not allow that, are approved for each trade's own amount, as before), and
  the wait for that approval is shorter. Nothing changes in what is traded, the limits, or how a failed trade retries.
- **A token named on the wrong chain is not bought by mistake.** When you name a chain and the token you mean lives on
  another one ("TRUMP on BNB"), token search no longer answers with that other chain's token as the one clear match: it
  says where the token lives, also when several tokens share the name, and your agent tells you and asks, showing the
  tokens with that ticker on the chain you named as other tokens.
- **"The same token on another chain" is checked against where the token really lives.** A copy on Solana, BNB Chain,
  Base or Robinhood Chain is compared with the token on every chain, Ethereum included, so a token with millions of
  airdropped holders and little trading (BasedPepe on Base) is no longer offered as the same PEPE.
- **Limit orders keep the side your agent meant.** Your agent can say whether a limit order waits for the price to rise
  to the level (a breakout) or to fall to it. If the Terminal's price has already passed the level on that side, the
  order is refused with that price, instead of being placed on the other side. Every new or moved level also comes back
  with the Terminal's price it was compared with and the time of the call (the price can be up to 10 seconds older).
- **"Cancel my sell orders" keeps the stop loss of a buy that has not filled yet.** The take profit and stop loss of a
  limit buy now go only together with that buy, and your agent is told how to remove them.
- **A stop loss set in percent no longer shows a level of 0 before its buy fills.** The level is empty until the buy
  fills, with the percent next to it.
- **The daily limit left reads the same after a buy and in `get_usage`.** Both now count a filled buy by the dollar
  value of what it spent.
- **Your agent can tell which version of the server it talks to:** `get_usage` names it.
- **Signing in from one agent does not connect another.** The Connect tab says so under step 2: signing in from Cursor
  does not connect Claude Code, even when Claude Code runs inside Cursor.
- **The connection steps say what each agent's own window asks for.** Cursor: its Install window comes with the name
  and address filled in, leave the other fields empty and press Install, then press Authenticate next to qwerti in Cursor's MCP list; if the
  window does not open, update Cursor.
  Codex: how to add the server without a terminal. Claude app: leave the settings as Claude filled them, and switch
  Qwerti on for a chat under + and Connectors. ChatGPT: accept the risk warning, call Qwerti with @ in a new chat, and
  expect the sign-in at once or on your first request. Under the steps the page now says they need no API key, and
  that connecting with a key replaces steps 1 and 2.
- **From a new key straight to the connection steps.** The screen that shows your new API key has one button, Connect
  your agent: it opens the Connect tab of the MCP page, where your agent connects without a key, by signing in through
  your browser. Done is gone: close the screen as any window; until the key is copied, it asks first.

## 2026-11-21

- **Your agent checks the chain you named.** When you name the chain of a token that lives on several, your agent
  takes that chain's token without asking only when it carries the same name as the top match and a pool of a similar
  size; otherwise it shows you the token's name, address and figures and asks, since it may be a different token
  under the same ticker. Token search also asks which token you mean when a second token with that ticker lives on
  the same chain as the most trusted match, even when that second token is not among the five matches shown.
- **Your agent's trades show up in the Terminal at once.** When your agent buys or sells, Positions, History and your
  balances update as soon as the trade fills, and the Orders list as soon as it places, changes or cancels an order,
  instead of up to 30 seconds later. The same goes for your own limit orders when they fill. With agent notifications
  switched off in Settings, a placed, changed or cancelled order still shows within 30 seconds.
- **One notice when your agent cancels many orders.** When `cancel_orders` cancels two or more orders, you get one line
  in the Terminal and one Telegram message, "Claude cancelled 12 orders", instead of one per order. A single cancelled
  order is still named with its token, as before.
- **A refused signing no longer tells you to re-activate trading.** The order's reason now says the signing service
  refused it on our side, that signing for this wallet can stay paused for up to an hour, and that Trading mode is fine
  as it is: switching it off would cancel your orders.
- **Your agent can read older candles.** `get_token_candles` still gives up to 200 candles per call, and now pages back
  with `before`, as far as the token's history goes, on every timeframe down to one minute: enough for levels on the
  4-hour or daily chart.
- **Your agent can ask only for new notifications.** `get_notifications` takes `since`, so a check for fills and fired
  alerts returns only what happened after the last one it read, instead of the whole list each time.
- **Your agent knows how your orders fire.** The tool texts now say it: a limit order, take profit or stop loss fires on
  the Terminal's live price of the token across all its pools, with a backup check every hour; it then trades at the
  market price of that moment with its slippage; a stop loss has no floor in a fast fall; a buy retries for up to
  3 minutes and a sell keeps retrying every hour, up to 12 tries. Nothing in how orders work has changed.
- **Your agent can see what it is allowed to do.** `get_usage` now also answers for the connection the agent uses:
  its name and expiry, the permissions you gave it, whether Auto trading is on, whether you pressed Stop agent, its
  Max per trade and Max per day, how much it bought in the last 24 hours and what is left. Still free.
- **Every order shows the settings it was placed with.** Slippage, price protection and, on Solana, the priority fee,
  the tip and MEV protection, read from the order itself. These are the settings asked for, not the fees paid.
- **New: `cancel_orders`.** Your agent cancels everything it placed in one call, or only one token's orders, or only
  its buys or only its sells. Your own orders and those of your other agents are never touched by it. Cancelling a
  buy takes its waiting take profit and stop loss with it; an order already executing is reported as not cancelled, and
  so are the take profit and stop loss of a buy already executing: they stay to protect the position it opens.
- **Your agent no longer sends you to Trading mode when signing is paused.** When Qwerti's signing rules refuse a
  wallet's trades several times in a row, signing for that wallet pauses for up to an hour. Your agent now hears exactly
  that (`signing_paused`): switching Trading mode off and on does not help, and turning it off would cancel your
  orders. A trade the signing rules refused (`route_refused`) also tells the agent not to repeat it and to tell you.
- **An agent cannot sell your SOL, BNB or ETH.** The native coin pays your network fees, so an agent's sell of it, at
  the market, by a limit order, take profit or stop loss, is refused with `native_coin_sell`, and so is moving an order
  of yours that sells one (it can still cancel it). Buying it still works.
- **One ticker, two tokens: your agent asks you.** When two different tokens share a ticker on one chain (MONKE and
  "monke"), token search no longer picks one of them: your agent asks which you mean. Copies of one coin on other
  chains still get the question of which chain, not which token. When you already named the chain
  of a token that lives on several, the agent takes that chain instead of asking again.
- **Clearer answers for your agent.** An address with no price says a retry will not help; a take profit given both as
  a price and as a percent is named as such; a take profit or stop loss still waiting for its buy says it can be changed
  after the buy fills; moving a limit buy above the price says it becomes a buy on the way up, not a buy now. Repeating a
  trade call with the same key now shows its fills.
- **The safety report names no data source in "creator's earlier honeypots" either.** The finding now reads
  "N earlier honeypot(s) by this creator (may include this token)".

## 2026-11-20

- **The MCP page: Plans and limits comes alive.** When you open the Plans and limits tab, the plans' limits count up to
  their values and the bars of what a call costs fill one after another, in about two seconds.
- **The MCP page: new words at the top.** The top of the page now says what the feature gives you: everything you do
  in the Terminal, your AI agent can do for you. Three lines under it: automate your own trading strategies, research
  more tokens than you ever could alone, trade your plan, not your emotions.
- **The MCP page, eleventh round: more room around Safe by design.** More space between the Safe by design title and
  its points and around the block under the tools, wider side margins at the top of the page, and a looser two-line
  title.
- **The MCP page, tenth round: more air in Safe by design, a larger title.** Safe by design's four columns are
  narrower, with wider gaps between them. The top of the page has a larger title on two lines, Trading Terminal and
  for AI Agents, with larger words, benefits and buttons under it.
- **The MCP page, ninth round: Safe by design on a row of its own.** Safe by design now stands under the top of the
  page, across its whole width, with a fourth point: Stop agent, one switch in Settings that halts trading for all
  your agents at once. The top of the page is calmer again: the title, the buttons and the example chat side by side.
- **The MCP page, eighth round: Safe by design as a part of the hero.** The hero ends with Safe by design under a
  larger white and green title: three columns, Keys stay yours, No withdrawals and Your ceilings, each with its number
  and a few words on what it means; on a phone they stand one under another. On Plans and limits the Enterprise plan
  is marked in green, so the three plans differ at a glance.
- **The MCP page, eighth round: steps that show your progress.** On Connect the three steps light up one after another,
  with a line filling from step 1 down to step 3 when they come into view, and again when you pick another agent. With
  reduced motion they are shown lit at once. The connection lines for an API key are back under step 3. In the Limit
  and Alert example the alert's icon is now orange, like its line on the chart.
- **Connection steps checked against each app's own documentation.** The connection guide and this repository's README
  now name the same buttons as the MCP page: after you sign in, press Allow access; in the Claude app press Continue
  twice, then Add; in ChatGPT select Create as a plugin and install it; Cursor wants a restart after you edit its
  file; in the ChatGPT desktop app or the IDE extension press Restart for Codex. Without the user scope Claude Code
  keeps Qwerti for the project, not the folder. ChatGPT may let you remember your choice per chat instead of asking
  each time. Trading is free and outside the request limits, and Qwerti never stores a key in full.
- **The MCP page, seventh round: a lighter Connect and a safety line in the hero.** Connect lists five agents: Claude
  Code, Cursor, Codex, the Claude app and ChatGPT. If you run Claude Code as the extension in VS Code or Cursor, one of
  its questions shows how to add Qwerti there. Every agent has ten questions, and the steps and answers were checked
  against each app's own docs: the button to press is Allow access, Cursor wants a restart after you edit its file,
  the Claude app and ChatGPT steps name their real buttons, and Stop agent also cancels your agents' waiting buys.
  The hero now ends with Safe by design:
  Keys stay yours, No withdrawals and Your ceilings, each explained when you point at it, move to it with the keyboard
  or tap it; the "Your money stays yours" section under the tabs is gone. Every other tool card has a slightly
  different background, like the rows of the Markets table. In the ready-made skills window the icons are grey, the
  note about installing is gone and the steps have more room.
- **The MCP page, sixth round: tidier tool cards and Connect.** Tool cards stand three in a row: the icon on its own
  on the left, and the name, category, description and cost ("Cost 1 unit", "Cost 5 units" or "Free") all start at
  one edge right of it. The command a tool runs now shows only in its window, and the search still finds it. The search
  sits right after the Tools title. Ready-made skills show plain icons in green, orange and pink. On Connect, the
  connection lines for an API key come first, then the three steps, and the Connected example reads "Qwerti AI Trading
  Terminal". Create API key at the top of Connect stands out in the accent colour.
- **The MCP page, fifth round: the example chat.** The three example requests (Smart money, Check a token, Limit and
  Alert) now sit in the head of the chat window; the request bar under the field and the trade example are gone. While
  your agent works it says "Cooking…". Tokens show their real pictures, and the smart money list reads like the
  Terminal's token lists: name, network and the amount bought beside the wallets. The limit and alert example plays to
  the end: the price falls through your alert, which fires, and stops above your limit order, which keeps waiting.
- **The MCP page, fifth round: Connect like a docs page.** Connect is now two halves. On the left, three numbered
  steps down one line (add Qwerti, sign in and press Allow, ask your agent), each with one line of text and one box to
  copy or check, then the connection lines for an API key; on the right, the frequently asked questions, including the
  ones only your agent needs. The tabs stand above the panel, with a GitHub button beside the server address. Under the
  title buttons a quiet line says the page works with Claude, ChatGPT and more. Tool cards show a plain icon, the
  tool's category under its name and the command in the corner, without coloured tags. The search comes before the
  categories, and "Your money stays yours" sits at the bottom of the tabs' panel with plain pink icons.
- **The MCP page, fourth round: the example chat.** The window beside the promise now plays like a chat with your
  agent: the request is typed and sent, the Qwerti tools it calls tick one by one, and the answer arrives as a Terminal
  card: the filled trade with its exits, the wallets buying each token with its Safety score, the token check with its
  24-hour line, your alert and limit order dropping onto the chart. Pick a request under the field to watch it; the
  button beside the request copies it for your own agent. The numbers are an example.
- **The MCP page, fourth round: a simpler layout.** The server address sits at the right end of the tab row on every
  tab, with a robot icon; click the address to copy it. The promise lists its three benefits before the buttons, and
  its title is painted in a gradient. Skills market and Connect open with a head of their own: categories, search and
  Ready-made skills over the tools; the agent picker and Create API key over Connect. Connect is three steps for your
  agent (add Qwerti, sign in and press Allow, ask your agent) on one line across the block, then the connection lines
  for an API key and a list of frequently asked questions in place of the API key, troubleshooting and where trading
  works sections. Code boxes and plates are grey instead of black.

## 2026-11-19

- **The MCP page, third round.** The page opens with the promise alone, and "Your money stays yours" is back at the
  bottom, under every tab. Connect your agent is green like the Buy button. The example chat switches its examples from
  its head (the first one is now called Trade), and its results read in plain text. Tool cards and windows show the
  tool's name first and the command your agent calls under it.
- **The MCP page, second round.** Safety comes right under the promise, and the tabs open a panel of their own. The
  Skills market groups tools in four categories: Onchain analytics, Tracking, Account and Trading; the categories and
  the search sit in the tab row, as does the agent picker on Connect. Every tool and skill has its own icon. A tool's
  window lists what you get and things to say to your agent, including the request of each ready-made skill it is part
  of. The ready-made skills moved off the page into one window behind the "Ready-made skills" button: each skill's steps,
  the tools every step calls and three requests to copy. The three Connect steps read as one block, and the skills step
  names all eight skills. The server address sits under the promises with a copy button. The API key forms and the Allow page keep
  each field at the right edge, one width for all.
- **Solana fees and your ceilings, said up front.** The Auto trading hint, the Allow page and the guide now say that on
  Solana your agent can set a priority fee of up to 0.01 SOL and a tip of up to 0.03 SOL per trade, paid from your SOL
  on top of the trade and not counted in Max per trade or Max per day. The tool texts no longer say "ignored on other
  chains": the fee and the tip apply on Solana only, but a value outside its range is refused on any chain.
  `get_trade_presets` no longer asks to try again when a retry cannot help.
- **A refused fee names its own parameter.** A priority fee or tip out of range is refused naming only
  `priorityFeeSol` or `bribeSol` and its range; the presets have their own card in the tool reference.
- **The MCP page fits every screen.** Every category of the Skills market, every agent on Connect and every example in
  the chat window can be reached on any screen, by mouse and by touch; picking an example shows it at once. The skills
  step no longer offers an install command before the skills repository is published: the tools work without skills.
  A phone reaches Stop agent, Revoke and Edit limits from its menu (Connected agents). The screen that shows a new API
  key stays open until you press Done and asks first if the key was not copied. The Claude Code extension adds the
  skills through `/plugins`; ChatGPT asks you to confirm each trade (its own rule).
- **A hint never leads to another unit.** The "did you mean" hint on a refused parameter names only an evident
  misspelling of one accepted name (`slipagePercent` → `slippagePercent`). A shorter name, a part of one or a name with
  another unit (`sl`, `amountUsd`, `tokenAmount`) gets the list of accepted names instead: a hint no longer points a
  dollar amount at a token amount or a stop at the slippage.
- **Cursor's habits accepted.** A `random_string` parameter added to a tool without parameters is ignored, and an object
  or list parameter sent as JSON text (`stopLoss`, `takeProfit`) is read as that object, then checked as strictly as before.
- **The safety report's scam check** is `scam_flag`, titled "Flagged as a scam", as in the Terminal.
- **A full tool reference.** Every tool has a card in the tool reference (`TOOLS.md`): what it is for and what to take
  instead, its parameters exactly as the server names them, a real call and answer, every field with its unit and what
  an empty value means, and its errors with what to do next. Shared sections explain the life of an order (every
  status, `done`, `next`, how often to check), every refusal and failure code, chains, units, times, paging, limits and
  safe retries.
- **One name per price level.** `set_take_profit_stop_loss` takes `takeProfit: { "priceUsd": "…" }` and
  `stopLoss: { "priceUsd": "…" }`, the same objects as `buy_token` (it took `takeProfitPriceUsd` / `stopLossPriceUsd`);
  `create_price_alert` takes `triggerPriceUsd`, like every order (it took `priceUsd`). An old name is refused with a hint
  to the new one.
- **Every order status explained.** `get_trade_status` lists all of them, `waiting_parent`, `cancel_pending` and `fired`
  included, and says that `fills[].status` is the state of a transaction, not of the order. Notifications name their
  order `orderId` (it was `triggerOrderId`), and `get_wallet_identity` says its keys are lowercase for EVM addresses.
- **A misspelled parameter is refused by name.** Every tool now rejects a parameter it does not know instead of
  silently ignoring it: `invalid_argument`, the message names it, lists the accepted ones and suggests an evident
  misspelling (`slippage_percent` → `slippagePercent`). A wrong value or a missing parameter answers the same way and no longer spends a
  unit of your daily norm or an order-change slot.
- **One code per meaning.** A wrong argument is `invalid_argument` in every tool, trading included (it was
  `invalid_params` there); `account_not_found` = no Qwerti account behind the connection, while `not_found` only means
  the item you named does not exist; a chain outside Solana, BNB Chain, Base and Robinhood Chain is `unsupported_chain`.
- **Chain and address must match.** A token address that does not belong to the chain you named is refused
  (`invalid_argument`) instead of answering "empty", and the watchlist no longer accepts such a pair.
- **Paging no longer skips rows.** `get_wallet_leaderboard` and `get_wallet_profile` (positions, activity) continue
  right after the last row you got; the leaderboard returns at most 50 rows per call.
- **Every time is ISO 8601 (UTC).** Fields that were unix seconds or milliseconds are ISO strings now. Renamed with it:
  leaderboard `lastActiveMs` → `lastActiveAt`; profile positions `lastActiveMs` / `holdingMs` / `sellOffMs` →
  `lastActiveAt` / `heldSince` / `lastSellAt`, activity `timeMs` → `time` and `fromMs` / `toMs` → `from` / `to`.
- **One name per thing.** Leaderboard periods are `30d` and `90d` like the profile's (`1m` is only a one-minute
  candle); `list_orders` names fields as the trading tools do (`orderId`, `immediate`, `tokenAddress`, `payToken`,
  `triggerPriceUsd`, `fillsCount`); `get_trade_history` gives `orderId`.
- **Search covers the Terminal's chains only.** `search_tokens` returns tokens on Solana, BNB Chain, Base and
  Robinhood Chain, the chains every other tool works on.
- **Leaner answers.** Picture links are gone from every answer, `get_quote` errors carry only a type and a message, and
  a call to a tool the server does not serve costs nothing.
- **Buys sent together count together.** The wallet's ceiling of $100 000 in automatic buys per 24 hours now counts buys
  that are still running, so several market buys sent at the same moment cannot pass it together: the ones placed first
  go through while they fit, the rest are refused (`limit_daily`). A market sale whose tokens were already sold by
  another order, such as your stop loss, ends with `no_position`, not `insufficient_balance`.
- **You hear about your own orders.** When an agent cancels one of your orders, the Terminal's notification names the
  agent; deleting a price alert you set notifies you too. Telegram messages about agent trades give the reason in the
  Terminal's words.
- **Trade links go to the chain's explorer.** A trade's `explorerUrl` always opens the transaction on the chain's own
  explorer (Solscan, BscScan, BaseScan, the Robinhood Chain explorer). While the transaction has no on-chain hash yet, the
  field is left out instead of being empty.
- **Market trades on Solana run at once.** Several market buys and sells of one wallet on Solana no longer wait for each
  other or for your limit orders and take profit / stop loss. On BNB Chain, Base and Robinhood Chain a market trade still
  waits while another order of the wallet spending the same coin is executing.
- **Not enough money is said at once.** A buy your wallet's stablecoin balance does not cover is refused before anything is
  placed (`insufficient_balance`, with both amounts). If the money is spent by another trade while a market trade runs, it
  ends at once with the same reason instead of retrying for a minute and a half.
- **Your own buy orders are yours to change.** An agent can still cancel any of your orders, but it can change only orders
  placed through an agent and your sells (take profit, stop loss, limit sells). A buy order or a price alert you set
  yourself is refused (`person_order`).
- **Clearer reasons.** The agent now gets the same reasons you see in the Terminal: cancelled, cannot be sold right now, no
  route for this amount, a market trade that never started, the signing policy refused the route — each with its own code
  and words, in `list_orders` too. While a trade is still retrying, the agent sees why the last try failed; a failed
  transaction carries its reason. A trade confirmed on-chain reads `filled` at once, and every order says what the agent
  should do next (`next`).
- **A new MCP page in the Terminal.** A chat window on top plays four example requests (a protected buy, what smart
  money buys, a token check, a limit order with an alert) and shows which tools your agent calls. Below: the numbers at
  a glance, then three tabs. **Skills market** lists the ready-made skills and every tool by category, with search, a
  colour for what a tool may do (Read, Account, Trading) and its cost; a tool opens with an example request. **Connect**
  walks you through three steps for your agent and ticks a step off when you copy its line. **Plans and limits** shows
  the request limits and what a call costs.
- **Settings, Connected agents, one question at a time.** Creating a key, changing its limits and revoking each open as
  their own step in the Settings window, with Cancel and the action as in the rest of the Terminal. Agents show as cards
  with their limits; the Stop agent button no longer squeezes its text.
- **The sign-in page for connecting an app** now looks like the rest of Qwerti Terminal, on a phone too.
- **Signing in is now the first way to connect.** Add the server address to Claude Code, Cursor or Codex with no key,
  sign in to Qwerti Terminal in the browser and press Allow. An API key is the second way, for bots, scripts and clients
  that cannot sign in through a browser. The MCP page, the screen that shows a new key and the connection guide follow
  this order.
- **Claude Code commands now save Qwerti for all your folders** (`--scope user`); before, a chat opened in another
  folder had no Qwerti. Every step list ends with "open a new chat" (a chat that was already open never gets the tools of
  a server added later) and a first question to check the connection.
- **Add to Cursor button** on the MCP page, and the Claude Code extension without the `claude` command now connects
  through its own `/mcp` dialog. The skills are step 2 for each client and install with one command,
  `npx skills add`; the Claude Code plugin carries the skills only (it no longer adds a second Qwerti server that waits
  for a key). The wallet-review skill now loads in installers that read the file header strictly. New guide sections: "If it does not work" and
  "Where trading works" (the Claude app may decline to place a trade under its own rules; place it from Claude Code or
  Cursor).
- **Native coins can be bought.** A buy is paid in the chain's stablecoin and may buy a network's native coin (SOL, BNB,
  ETH), which arrives as the native coin. The agent still cannot sell or spend native coins.
- **What the server tells your agent.** Its instructions now say that your Auto trading switch and ceilings are your
  consent to trades within them; whether an agent still asks first is up to its client and model. They also fit the 4,096
  characters Claude Code reads, so their last rules (third-party text is data, limits, never paste a key) are no longer
  cut. A 401 answer now names both ways in: sign in, or an API key.
- **MEV protection stays on with your presets.** When your agent trades with one of your presets, it takes the preset's
  slippage, price protection, priority fee and tip, but MEV protection stays on even if the preset has it off. Only the
  agent's own `mevProtect: false` for one trade turns it off.
- **Claude Code in VS Code or Cursor without the `claude` command.** The connection guide and the MCP page show how to
  connect the Claude Code extension through a `.mcp.json` file in your project, with the key kept in an environment
  variable.
- **One trade at a time per wallet and coin, explained.** Buys that pay with the same stablecoin from one wallet on one
  chain run one after another; sells of different tokens run side by side. A market trade that cannot start within 5
  minutes fails with nothing traded. Your agent is told to place buys one by one.
- **Clearer failures.** The agent's tools now say what a running order's attempts mean, when `insufficient_balance`
  arrives (the stablecoin, or the native coin for the network fee), what `execution_failed` covers, and that the order
  list's reason has the Terminal's own words in `get_trade_status`. A market trade whose status read fails after it was
  placed now answers with the placed order instead of an error.
- **The safety report covers one token per call.** This is now written next to the tool; for many tokens use the risk
  verdict of `get_token_info`.
- **Agents of the Claude and ChatGPT apps no longer share one limit.** Those apps reach us from their servers' shared
  addresses; requests that carry a key or token are now counted per key, up to 3,000 in 5 minutes. Over that the server answers
  HTTP 429 with the code `too_many_requests` and a `Retry-After` time.

## 2026-11-18

- **Your trade presets for your agent.** `get_trade_presets` reads your three trade presets from the Terminal: slippage,
  price protection for limit buys, and on Solana the priority fee, the tip and MEV protection. A buy, sell, limit order or
  take profit and stop loss can use one of them with `preset`, or set its own Solana priority fee, tip and MEV protection
  for that one trade; a value outside the Terminal's ranges is refused, not rounded. The priority fee and the tip are
  paid from your SOL. Your agent cannot change your presets. Trades that name neither run as before.
- **New skill: `trade-presets`**: read your presets, trade with one, and keep the agent's own named settings in its notes.
- **Changed: `get_quote` route steps** now carry `protocol` and `type` only; the per-step `provider` field is gone.
- **Your agent can trade.** With Auto trading on, an agent can buy and sell at the market (`buy_token`, `sell_token`),
  place limit orders, add take profit and stop loss, change and cancel orders, and check any order with
  `get_trade_status`. It pays and receives stablecoins only (USDC, USDT, USDG), on Solana, BNB Chain, Base and Robinhood
  Chain, from your Terminal wallet. A market trade waits up to 15 seconds for its result.
- **Price check on market trades.** Before each try, the route's price without Qwerti's fee (and without the network-fee
  charge when Qwerti pays the gas for you) is compared with the price the agent was given: a buy goes ahead only if it is at most the slippage higher, a sell only if it is at most the slippage
  lower; otherwise, after up to three tries, nothing is traded (`price_moved`). Pool fees and price impact count as price
  movement. The swap itself then carries the same slippage, so the final fill can land up to about twice the slippage
  plus the fee away from that price (with 2 % slippage, about 4.3 %).
- **Limits apply to every buy.** One buy above your Max per trade, or buys above your Max per day in the last 24 hours, are
  refused with what is left for the day. A limit buy checks both limits again when it executes, so a lower Max per trade
  also holds for limit buys placed before you changed it. Sells are never limited.
- **Safe retries.** Each trade carries a key from the agent; repeating a call with the same key returns the first order
  instead of trading twice. The same key on a different tool or a different trade is refused, so an agent never mistakes
  another order for its own.
- **"Result not confirmed" is not "failed".** When a trade was sent but its result could not be confirmed, the agent gets
  `outcome_unknown` and is told not to repeat it: its status may never update by itself, so the agent checks your
  positions and history and tells you that you can recheck the trade in the Terminal's History. Your notification says
  the trade was sent and its result is not confirmed — check the wallet — instead of "did not execute".
- **You see and stop everything.** Trades and orders your agent placed are marked Agent in the Terminal, with the key's name.
  You get a notification in the Terminal — and in Telegram if it is connected — when an agent places, changes, cancels,
  fills or fails an order; turn it off in Settings. Revoking a key or an expired key cancels its pending buys; Stop agent
  cancels the pending buys of every agent and blocks new trades. Turning Auto trading off on a connected app cancels its
  pending buys too. A cancelled buy takes its own take profit and stop loss with it; separate take profit and
  stop loss orders stay active.
- **Price alerts from your agent** (`create_price_alert`, `delete_price_alert`), with an optional Telegram copy.
- **New: seven ready-made skills** for your agent: check a token before buying, buy with take-profit and stop-loss,
  a morning portfolio brief, what KOLs and smart money buy, study a wallet and follow it, limit orders and price alerts,
  and find new tokens by filters. Each skill says which tools to call in which order, how to read the numbers, and what to
  tell you when a trade is refused.
- **New: a step-by-step connection guide**: create a key, connect Claude Code, Cursor, Codex, the Claude and ChatGPT apps,
  check the connection, make a first small trade, set ceilings, stop or revoke an agent.
- **New: the MCP page in Qwerti Terminal** (menu → MCP). Every tool your agent can use, grouped, with the permission it
  needs and what it costs; ready-made scenarios with prompts to copy; the server address and the connection lines for
  Claude Code, Cursor and Codex; steps for the Claude and ChatGPT apps; the limits of each plan. Create API key on the page
  opens Settings → Connected agents with the key form ready.
- **More generous limits, counted by weight.** Free: 60 calls a minute and 2,000 units a day. Premium: 300 calls a minute
  and 10,000 units a day. Most tools cost 1 unit; the Safety report and a wallet profile cost 5; top holders, token
  context and a wallet's activity in one token cost 2. The hourly limit is gone, and the Safety report no longer has a
  separate daily allowance.
- **Trading never counts against limits.** Buying, selling and managing orders cost nothing and are not slowed by
  the per-minute limit. To stop a runaway agent, at most 30 order and price-alert changes a minute are accepted.
- **Errors are free.** If a tool fails (for example, a data provider does not answer), its units come back. A refused
  order or alert change does not use up the 30 changes a minute.
- **Clear answer when retrying will not help.** A missing account or item answers `not_found`, a refusal for the account
  answers `access_denied`; only passing failures say to try again.
- **New: `get_usage`** shows the plan, what is left for the minute and the day, and when each resets. It costs nothing.
- **Clear answer at the limit.** The server replies with HTTP 429, a `Retry-After` time and the code `rate_limited`,
  `daily_limit_reached` or `order_changes_limited`, with what is left and when it resets.
- **New: your agent can edit your lists** with the `account:write` permission: `track_wallet` and `untrack_wallet` for
  the Tracker, `update_watchlist` to star or unstar a token. They move no money.
- The tracked-wallets trade feed costs 1 unit per 5 watched wallets and is refreshed at most every 30 seconds for agents.
- Agents can now read 16 more parts of the terminal: a token screener, candles, top holders and traders, recent trades,
  liquidity lock, KOL trades, token context, any wallet's profile and who is
  behind it, the wallet leaderboard, a wallet's trades in one token, and your own tracked wallets, watchlist,
  notifications and trade history.
- New: `get_token_info` reads market facts, a risk verdict and taxes for up to 100 tokens in one call.
- New: `get_kol_holdings` shows what well-known traders hold right now (updated at most every 15 minutes);
  `get_smart_money_signals` shows what tracked smart money, KOLs and whales are buying.
- Removed: `get_token_onchain_report`. Use `get_token_info` for many tokens and `get_token_safety_report` for a deep
  check of one.
- **A missing account is said plainly.** If no Qwerti Terminal account is behind the connection, a trading or alert tool
  answers `not_found` and tells the agent not to retry, instead of "try again".
- **API keys.** Create a key in Terminal → Settings → Connected agents and put it in your agent's MCP configuration as
  `Authorization: Bearer <key>`. The key is shown once; Qwerti stores only a hash of it. Up to 5 active keys per account.
  A key lasts 90 days, or has no expiry if you choose so. Revoke it any time from the same list.
- **Ready-made connection lines** for Claude Code, Cursor and Codex appear right after you create a key.
- **Auto trading switch.** On by default for a new key and on the connect page of the Claude and ChatGPT apps. With it on,
  the agent may buy and sell on its own within your limits; with it off, it can read data and request quotes only. An agent
  can never withdraw funds.
- **Two spending limits per agent.** Max per trade ($1,000 by default, up to $10,000) and Max per day ($100,000 by default,
  or Unlimited). Change them in the list at any time; the new limits apply immediately, and a lower Max per trade also
  holds for limit buys placed before. Only buys count; sells are not limited.
- **Unlimited means no daily ceiling.** An agent with Max per day set to Unlimited is not held by any 24-hour ceiling, and
  its buys do not use up the daily ceiling of your own orders. Max per trade still caps each buy.
- **Turning Auto trading off cancels the agent's pending buys.** Reconnect an app with Auto trading unticked and its buy
  orders that have not executed yet are cancelled with their own take profit and stop loss; its separate take profit and
  stop loss orders stay. One notification tells you how many.
- **Stop agent.** One switch for your whole account that bars every connected agent from trading while reading keeps
  working, and a switch for notifications about agent trades.
- **New permissions:** `trade:execute`, `orders:manage` (only with Auto trading) and `account:write` (watchlist, tracked
  wallets and price alerts, moves no money).
- **Stop agent works even if the list fails to load,** and saving one limit no longer resets the other one changed
  elsewhere. The connect page asks you to load your current access again instead of offering Allow with default values.
- **A key is never a login.** A Qwerti API key or agent token works only with the MCP server, never with the Terminal's own
  API.
