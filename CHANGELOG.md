# Qwerti Terminal for AI agents — changelog

What changed for people who connect their own AI agent (Claude Code, Cursor, Codex, the Claude and ChatGPT apps, a custom
bot) to Qwerti Terminal over MCP. Newest first. Each line is written in the same change that ships it.

## 2026-11-19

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
