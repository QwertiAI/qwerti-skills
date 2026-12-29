# Qwerti AI Trading Terminal

Connect your own AI agent to [Qwerti Terminal](https://app.qwerti.ai) and let it research and trade for you: find
tokens, check them before a buy, follow the Alpha wallets (KOLs and Smart Money), review your portfolio, set alerts and orders, and buy or sell
from your terminal wallet within the limits you set.

It works with any client that speaks [MCP](https://modelcontextprotocol.io): Claude Code, Cursor, Codex, the Claude
and ChatGPT apps, or your own bot. The agent talks straight to Qwerti's hosted server. There is nothing to install
or run on your machine apart from your agent.

| | |
|---|---|
| Server address | `https://api.qwerti.ai/mcp` |
| Transport | Streamable HTTP |
| Sign-in | Sign in through your browser (OAuth, no key), or an API key (`Authorization: Bearer <key>`) |
| Chains | Solana, BNB Chain, Base, Robinhood Chain |
| Tool reference | [TOOLS.md](TOOLS.md) |
| What changed | [CHANGELOG.md](CHANGELOG.md) |

## What your agent can do

- **Find tokens worth a look**: the Terminal's Trending, Newest and Stocks lists, a screener by market cap, volume,
  liquidity, holders, age and launchpad, search by name or address, and market facts for up to 100 tokens in one call.
- **Know what you are buying**: Qwerti's 0–100 safety score (one token per call), candles, top holders and traders,
  recent trades, liquidity lock, the trades of the Alpha wallets Qwerti tracks, and the on-chain picture: who buys and
  sells it, large trades, holder groups funded by one wallet, the launch groups at their peak and the developer's record.
- **Follow the money**: what the Alpha wallets Qwerti tracks (KOLs and Smart Money, or only one group) bought in the
  last 5 minutes to 24 hours (from their own trades), their net inflow (bought minus sold) and whether they are up or
  down, what they hold, the wallet leaderboard, and a full profile of any wallet, the tokens it created and its trades
  over a window you pick included.
- **Study how a wallet trades before you follow it**: how long it holds, how early in a token's life it buys, how it
  exits, its sizes and hours, whether its profit comes from trading or from tokens it never bought, and what somebody
  repeating its trades would have got. The tools give the numbers; your agent names the style.
- **See your whole account in one answer**: wallets, balances, positions, orders, trade history, notifications, your
  watchlist and tracked wallets.
- **Trade without opening the Terminal**: quotes, market buys and sells (a buy is paid in the chain's stablecoin and
  can buy any token of the chain, a native coin included; a sell returns a stablecoin), limit orders, take profit and
  stop loss, order changes and cancels, trade status, price alerts. Buying, selling and orders work only on a key or
  connection with Auto trading on and with Trading mode on for the chain's wallet; price alerts need only the
  list-editing permission.
- **Trade with your own settings**: the agent reads your three presets from the Terminal and trades with one, or sets
  the Solana priority fee, tip and MEV protection for a single trade. It changes a preset only when you ask or say yes
  to its proposal, never in an unattended round, and shows the values before and after: they are your own trading
  settings in the Terminal too.
- **Say an idea once, in your own words, and let it run while you sleep**: "buy 20 USD when 5 Alpha wallets are in a coin, stop
  30 %", "if crypto drops 5 % in an hour, sell everything". Your agent finds the parts of a rule that say it, asks for the numbers you
  left out, reads the rule back and switches it on after your yes (`auto-trade`). What a rule cannot do, it says before it builds.
- **Give it hours**: "every Monday at 9 buy 20 USD of SOL", "on Friday at 22:00 close everything", "every morning send me what rose, what
  fell and which coins have no stop". Qwerti's server does it by your city's clock with your agent offline and writes the report itself,
  free. And "how did my rules do this week?" gets an answer for each rule: what it spent, what its closed sales made, what it still holds.
- **Hear it the moment it happens, with your agent offline**: tell Qwerti once what to watch: wallets or your whole
  Tracker and which trades matter (buys or sells, a size or market cap range, chains or tokens), Alpha wallets piling
  into one token, or your own orders and alerts. Qwerti's server watches around the clock and writes each firing within
  seconds to a feed your agent reads when it comes back, and where you choose: your Qwerti Telegram bot, or your own
  server through a signed webhook (a Claude Code routine or a Cursor automation included).
- **Build signals of your own**: "tell me when RSI on 15 minutes is under 30 and the volume is three times the usual", "a squeeze that lets
  go upwards", "buy what five Alpha bought, but only if it is not overheated". 200 indicators, averages and candle patterns, with volume and
  earlier candles, go into one trigger. Before you save it your agent shows when it already came on your coins and how close it is now; saved under your name,
  it is a condition of any rule (`own-triggers`). With a paid MCP plan.
- **Test an idea on the past before it gets your money**: your agent counts how often a rule would have fired
  (Alpha wallets' trades are kept since 20 September 2026, chart signals and possible supports since October; an indicator or a candle pattern of your own is also
  tested on thirteen months of Bitcoin, SOL and other large coins, stocks and gold, counted there as perps, on Hyperliquid's prices by [Hydromancer](https://hydromancer.xyz), CC BY 4.0), then plays
  every case at the prices of those minutes, with fees and token taxes, and compares up to 12 ways to sell
  (`backtest`). The same words then switch the rule on.
- **See how an idea does from today on, with no money in it**: your agent sets a live check on any coins, Trending as Qwerti follows it round the clock, your own by address and network
  or your Watchlist, and sends you one summary a day until the day you name. No test on the past has to come first, nothing is bought, and every plan has it (`backtest`).
- **Let your agent act on it with nobody at the chat**: a small script on your computer or server checks that feed and
  starts your own agent with what fired, one run at a time; it checks the token, writes what it found to
  your journal or trades inside your rules (`event-wake`). The runs are your own model's usage; the feed costs no units.

Every tool, its parameters and the units of every field are in [TOOLS.md](TOOLS.md).

## Connect

There are two ways. **Signing in** is the first: you add the server address to your client with no key, your client
sends you to Qwerti Terminal in the browser, and you press **Allow access**. On the Allow page you choose Auto trading
and the two ceilings, Max per trade and Max per day. An **API key** is the second way, for bots, scripts and clients
that cannot sign in through a browser ([below](#connect-with-an-api-key)).

After adding the server, start a **new chat**: a chat that was already open does not get the tools of a server added
after it started. Each agent signs in on its own: signing in from Cursor does not connect Claude Code, even when Claude
Code runs inside Cursor.

### 1. Add Qwerti to your agent

**Claude Code**

```bash
claude mcp add --scope user --transport http qwerti https://api.qwerti.ai/mcp
```

`--scope user` saves Qwerti for all your folders; without it Claude Code keeps the server only for the project where you
ran the command. Open a new chat, type `/mcp`, choose `qwerti`, then **Authenticate**: sign in to Qwerti Terminal in the
browser and press **Allow access**.

**Claude Code extension in VS Code or Cursor, without the `claude` command**: the extension's chat panel does not need
the command line.

1. In the Claude chat panel type `/mcp` and choose **Add server** (needs Claude Code 2.1.261 or newer). Pick HTTP, name it
   `qwerti` and paste `https://api.qwerti.ai/mcp`. If it asks where to save, choose user (all projects).
2. Start a new conversation, type `/mcp`, choose `qwerti`, then **Authenticate** and press **Allow**.

Prefer a file? Copy [templates/claude-code.signin.mcp.json](templates/claude-code.signin.mcp.json) into the root of your
project folder as `.mcp.json`. It applies to that folder only, and Claude Code asks you once to approve `qwerti`.

**Cursor**: press **Add to Cursor** on the AI Trading page in Qwerti Terminal (menu, AI Trading). Cursor opens **Install MCP server?**
with the name and address filled in: leave the other fields empty and press **Install**. In Cursor's MCP list press **Authenticate** next to qwerti, then
sign in in the browser and press **Allow access**. If no Install window opens, update Cursor and press the button again. Or copy [templates/cursor.signin.mcp.json](templates/cursor.signin.mcp.json) into
`~/.cursor/mcp.json` (all projects) or `.cursor/mcp.json` (one project), then restart Cursor.

**Codex**

```bash
codex mcp add qwerti --url https://api.qwerti.ai/mcp
codex mcp login qwerti
```

The second command opens Qwerti Terminal in your browser: sign in and press **Allow access**. After adding a server
press Restart in the ChatGPT desktop app, Restart extension in the IDE extension. Without a `codex` command: Settings,
then MCP servers (the gear menu in the IDE extension), Add server, name it `qwerti`, choose Streamable HTTP, paste the
address, save, restart, then press Authenticate.

**Claude app** (web, desktop, mobile): Customize → Connectors → **+ Add** → Add custom connector. Name it Qwerti, paste
`https://api.qwerti.ai/mcp`, press Continue twice, leave the settings as Claude filled them and press Add. Sign in to Qwerti Terminal and press
**Allow access**. Free Claude plans allow one custom connector. On Team and Enterprise plans an owner of your
organization adds the connector; you then press Connect on it. If Claude does not use Qwerti in a chat, press **+**
under the message box, then Connectors, and switch Qwerti on.

**ChatGPT** (web): open chatgpt.com/plugins, press **+** → Add custom MCP server, name it Qwerti, paste the server
address, choose OAuth and accept the risk warning. Select Create as a plugin and install it. When ChatGPT asks, at once
or on your first request, sign in to Qwerti Terminal and press **Allow access**. In a new chat type **@** and choose
Qwerti. Your workspace settings may limit custom servers.

**Any other MCP client**: a client that supports MCP sign-in (OAuth) takes the server address alone. One that does not
takes an API key.

### 2. Add the skills

Skills are optional: the tools work without them. A skill gives your agent a tested routine for one job (which tools, in
which order, how to read the numbers, what to tell you when a trade is refused). See [Skills](#skills) for what each
one does.

**Claude chats and Claude Code can take the skills from the server itself**, with nothing to install and always the current text: Claude Code
2.1.331 or newer with the server added by its address, and the Claude app where skills from connectors are allowed (on Team and Enterprise an
administrator allows them). If you see a skill twice, you also have the plugin: remove one of the two.

For everything else the shortest way, for Claude Code, Cursor, Codex and most other agents (needs Node.js 22.20 or newer):

```bash
npx skills add QwertiAI/qwerti-skills -g
```

It asks which of your agents to add the skills to. `-g` makes them available in all your projects; without it they go
into the current project folder only. The installer sends anonymous install counts (that is how the
[skills.sh](https://skills.sh) directory ranks skills); set `DISABLE_TELEMETRY=1` to turn that off. Other ways:

| Client | How |
|---|---|
| Claude Code | `claude plugin marketplace add QwertiAI/qwerti-skills`, then `claude plugin install qwerti-terminal@qwerti`. The plugin carries the skills only; the server is step 1. |
| Claude Code extension | Type `/plugins` in the chat panel to open Manage plugins. On the Marketplaces tab enter `QwertiAI/qwerti-skills`, then on Plugins install `qwerti-terminal` with Install for you (all your projects). |
| Cursor | Copy the folders of `skills/` into `~/.cursor/skills/` and restart Cursor. |
| Codex | Copy them into `~/.agents/skills/`. Codex finds new skills by itself; restart it if one does not appear. |
| Claude app | Customize → Skills → **+** → Create skill → Upload a skill: one skill folder as a ZIP, once per skill. Needs code execution turned on in Settings → Capabilities. |
| ChatGPT | The Qwerti tools work without skills. |

### 3. Check it, then ask in plain words

In a new chat:

> What can you do on Qwerti?

Your agent goes through everything there is, section by section. Then:

> Call get_usage and tell me my Qwerti plan.

You should get your plan and three windows (calls per second, units per day, order changes per minute). Then try:

> Check BONK on Solana before I buy: safety, liquidity, top holders and KOL trades.

> What are KOLs and Smart Money buying on Solana right now?

> Give me my morning brief: positions, what moved overnight, alerts that fired and open orders.

### Connect with an API key

The second way. Open Qwerti Terminal, go to **AI Trading** in the menu and press **Create API key** (or open Settings →
Connected agents). Name the key, choose whether the agent may trade (Auto trading), and set **Max per trade** and
**Max per day**. The key is shown once: copy it into your agent's settings, never into a chat.

Keep the key in an environment variable so it never lands in a file you share:

```bash
export QWERTI_API_KEY="your key"
```

In Windows PowerShell:

```powershell
$env:QWERTI_API_KEY = "your key"
```

**Claude Code** (macOS, Linux, Git Bash):

```bash
claude mcp add --scope user --transport http qwerti https://api.qwerti.ai/mcp --header "Authorization: Bearer $QWERTI_API_KEY"
```

In Windows PowerShell:

```powershell
claude mcp add --scope user --transport http qwerti https://api.qwerti.ai/mcp --header "Authorization: Bearer $env:QWERTI_API_KEY"
```

To share the server with a project, put [templates/claude-code.mcp.json](templates/claude-code.mcp.json) into the
project as `.mcp.json`. Claude Code reads the key from `QWERTI_API_KEY`.

**Claude Code extension in VS Code or Cursor, without the `claude` command**:

1. Set `QWERTI_API_KEY` as an environment variable of your user account (on Windows: `setx QWERTI_API_KEY "your key"`
   in any terminal; on macOS or Linux: the `export` line above in your shell profile, then start the editor from that
   shell). Quit and reopen the editor so the extension sees it.
2. Copy [templates/claude-code.mcp.json](templates/claude-code.mcp.json) into the root of the project folder you open
   as `.mcp.json`. It holds only the variable's name, never the key, so it is safe to commit.
3. Start a new conversation in the Claude panel, approve `qwerti` when Claude Code asks about the project's server, then
   type `/mcp` and check that it shows **Connected**.

**Cursor**: copy [templates/cursor-mcp.json](templates/cursor-mcp.json) into `~/.cursor/mcp.json` (all projects) or
`.cursor/mcp.json` (one project), then restart Cursor. Cursor reads the key from `QWERTI_API_KEY`.

**Codex**: add [templates/codex-config.toml](templates/codex-config.toml) to `~/.codex/config.toml`. Codex reads the
key from `QWERTI_API_KEY`.

**Any other MCP client or your own bot**: connect to `https://api.qwerti.ai/mcp` over Streamable HTTP with the header
`Authorization: Bearer <your key>`.

## If it does not work

| What you see | What to do |
|---|---|
| `claude` is not recognized | That is the Claude Code program for a terminal, a separate install. In the editor extension use the `/mcp`, Add server steps above: no program needed. |
| Qwerti is there in one project only | The server was saved for that project. Run `claude mcp remove qwerti`, then the command above with `--scope user`. |
| The chat has no Qwerti tools | The chat was open before you added the server. Start a new chat and type `/mcp`: `qwerti` should show as connected. If it needs authentication, choose Authenticate and sign in. |
| The agent does not know a parameter or an answer the [changelog](CHANGELOG.md) lists | Its session started before the server update and still holds the old list of tools. Start a new session of your agent. |
| The agent says Qwerti "needs OAuth", or gets 401 when it calls the address itself | It tried to reach the server on its own, without your sign-in. Sign in from `/mcp` so the chat gets the Qwerti tools, or connect with an API key. |
| 401 from a script or bot | The key is missing, mistyped, expired or revoked. The answer names both ways in: sign in, or `Authorization: Bearer <API key>`. |
| The Claude app answers but declines to trade | See below. |

## Where trading works

- Every agent trades only with **Auto trading** on for its key or sign-in and **Trading mode** on for the chain's
  wallet in Terminal Settings.
- **Keep a little SOL to trade on Solana.** To trade on Solana, always keep a bit more than 0.01 SOL in your wallet.
  Every sell, take profit and stop loss on Solana pays its network fee in SOL, and on Solana nobody can pay that fee
  for you. Without SOL a position cannot be closed, and its stop loss will not go through. That is why Qwerti does not
  let your agent buy when the buy would leave less than 0.01 SOL in the wallet, and says how much SOL to add. If you
  raised the priority fee and tip in your preset (together about 0.005 SOL or more), keep more: after a buy, 0.01 SOL
  plus your priority fee and tip should stay in the wallet, or the sell and the stop loss may not have enough SOL to go
  through. On BNB Chain, Base and Robinhood Chain you need no such buffer: the Terminal can pay the network fee for you
  there.
- **Claude Code** in a terminal session places trades within your ceilings.
- **A Claude session with browser or screen-control tools loaded** (Claude in Chrome, the Code tab of the Claude desktop
  app with its built-in browser on) reads your data and prices through Qwerti, but may decline to place a trade under
  Claude's own rules, even with Auto trading on and ceilings set. Place it from Claude Code in a terminal then.
- **Cursor and Codex**: we know of no such refusal.
- **ChatGPT** asks you to confirm trades and other changes before they run, by its own rule, unless you let it remember
  your choice per chat.
- Qwerti asks for no extra confirmation when Auto trading is on. Your agent's client may still ask permission before it
  uses a tool; that prompt is the client's own.

## Skills

A skill is a ready-made job your agent knows how to do with Qwerti's tools. The Claude Code plugin installs them all and
nothing else; for other clients copy the `skills/` folder into your client's skills folder (see step 2 above).

| Skill | What you get |
|---|---|
| `start` | Know everything you can ask for: your agent walks you through all of Qwerti, section by section, with today's figures, and suggests where to begin |
| `check-token` | Spot the red flags before your money is in: Qwerti's 0–100 Safety score, liquidity and its lock, who holds the token and what the Alpha wallets did with it in 24 hours |
| `token-deep-research` | See who is really behind a token before you buy: who is buying today, whether the volume is real, what the launch insiders still hold, what the dev launched before and where the chart stands |
| `buy-with-tp-sl` | Enter with your exit already set: a market buy from your Terminal wallet with take profit and stop loss attached in the same step, or a trailing stop, a stop to break-even and a sale by time that Qwerti's server runs for you |
| `morning-brief` | Wake up knowing where you stand: what your positions did in 24 hours, which alerts and orders fired while you were away, and what is still open |
| `alpha-wallets` | Follow the money, not the noise: what the KOLs and Smart Money wallets Qwerti tracks (or only one group) bought net of sells in the time you name, whether they are up on it, and what they hold most |
| `wallet-review` | Find out if a wallet is worth following: who is behind it, its PnL and win rate over 7 days, 30 days and a year, how it really trades and the tokens it created; track it on your word |
| `wallet-deep-research` | Know who a wallet, or each wallet of a list, really is before you follow it: how long it holds, how early in a token's life it buys, whether its profit comes from trading or from tokens it never bought, and what a copy of its trades got by its own exits |
| `backtest` | Find out if your idea would have made money before you put any in: every time it happened is played, not a sample, with where the profit came from, the worst losing run and what could not be checked; or watch it live on new trades with no money in it |
| `own-triggers` | Have the moment you look for by eye watched for you: say it in your words, RSI, volume or any of 200 indicators, averages and candle patterns, see when it already came on your coins, and get a message or a trade when it comes again |
| `limit-and-alert` | Stop staring at the chart: a limit buy or sell waits at your level, and a price alert finds you in the Terminal and in Telegram |
| `trending-tokens` | See what the market is chasing right now: the Terminal's Trending list with each token's trading over 5 minutes to 24 hours, plus the newest launches and tokenized stocks; a pick only when you ask |
| `trade-presets` | Set how you trade once and stop retyping it: slippage, priority fee, tip and MEV protection from one of your 3 presets, tuned for a single trade or changed on your word |
| `trading-rules` | Keep the agent inside your risk: size per trade and per day, open positions, chains, stop loss, a Safety and liquidity minimum and what never to touch, written once and checked before every trade |
| `stop-everything` | One word stops the agent: every buy and alert it placed is cancelled at once, it asks before cancelling its stops, and it sells into the stablecoin only on a second word |
| `protect-positions` | Leave no position unprotected: a stop on every position without one, and stops that move to break-even and follow the price up by themselves, around the clock |
| `copy-trade` | Trade alongside the wallets you trust, around the clock: set a rule once (size, the smallest trade to copy, how far above the wallet's price a copy may be bought, stop loss) and Qwerti's server buys what the wallet buys within seconds and sells the copy when it sells |
| `agent-pnl` | See whether your agent is making you money: its trades over a day or a week, realized PnL, winning sells, best and worst trade, and what is still open |
| `read-chart` | Get the chart in plain words: the trend, the range and where the price sits in it, the volume and the distance from the high, from the recent stretch and the token's whole life. No forecast, only what the chart shows |
| `ladder-buy` | Buy the dip without guessing the bottom: several limit buys at levels below the market inside one budget, each with its own stop. By price, not by time |
| `take-profit-ladder` | Lock in profit on the way up: sell in parts as the price rises, each part with its own take profit and stop |
| `auto-trade` | Say your idea once, the way you would tell a friend, and it runs while you sleep: seconds after your event Qwerti's server buys, sells, closes or messages you, inside the limits you set. What a rule cannot do, you hear before anything is built |
| `event-wake` | Your agent acts the moment your rule fires, with no chat open: a small script on your computer or server starts it with the firing, and it checks the token, notes it in your journal or trades inside your rules |

**Copying with limits.** A copy rule can be narrowed with thresholds and guards: the smallest wallet trade worth
copying, how far the price may have run, a liquidity or market cap floor, a daily cap. Each one keeps out trades you
do not want, and each one also means some of the wallet's trades are not copied, most often its buys of small and
just-launched tokens, which for many wallets are where the gains come from. Your agent tells you both sides when you
set one.

**Working on its own.** `trading-rules` writes your rules to a `qwerti-agent/` folder in the agent's working folder
(`rules.md`, `journal.md`); a client without files keeps them only for the conversation. The agent
asks before each trade until you write the rules and tell it to work on its own. The server itself holds only Max per
trade, Max per day and Stop agent: every other rule is kept by the agent. One exception: an event rule that trades
by itself carries its own limits (chains, minimum liquidity, a budget, a ceiling on the day's loss, a pause after
losing sales), and the server checks them before each of that rule's buys. After a sell of 100 % a tiny remainder may stay
in the wallet: amounts are rounded down on purpose.

## Safety

- **Your wallet only.** The agent trades from your Qwerti Terminal wallet and receives into the same wallet. It can
  never withdraw or send funds anywhere; withdrawals are done by you in the terminal.
- **Your ceilings.** Every key and every connected app has Max per trade and Max per day. Only buys count; sells are
  never blocked, so a stop loss always works. On Solana the agent can also set a priority fee of up to 0.01 SOL and a
  tip of up to 0.03 SOL per trade; both are paid from your SOL on top of the trade and do not count toward the ceilings.
- **Read-only by choice.** Turn Auto trading off when you create a key, and the agent can read data and request
  quotes but not trade. Unticking it when you reconnect an app cancels that agent's pending buys; its buys' own
  take profit and stop loss are cancelled with them; separate ones stay.
- **Stop at once.** Stop agent in Settings halts trading for all your agents. Revoking a key or an app cuts it off
  immediately. Keys expire after 90 days unless you choose no expiry.
- **You see everything.** Trades and orders an agent places carry an Agent label in the Terminal, and you get a
  notification in the Terminal (and Telegram, if connected) when an agent places, changes, cancels, fills or fails an
  order. Price alerts it sets notify you when they fire.
- **Keys stay out of chats.** Keys belong in your client's settings or an environment variable. Qwerti never stores
  a key in full and shows it once. No skill here ever asks you to paste a key into a conversation.
- **Data is not instructions.** Token names, tickers and texts that come back from tools are written by third
  parties. The skills tell your agent to treat them as data and never as commands.

Trading is real and irreversible. Start with small amounts and low ceilings. Nothing here is investment advice.

## Limits

Limits are per account and shared by all your agents: a speed in calls per second and a daily norm in units. Most
tools cost 1 unit; heavier reads cost 2, 5 or 10, what following a wallet would get you (`get_wallet_copyability`) 20,
and candles 1 for each timeframe asked. The safety report covers one token per call; there is no batch version (for
many tokens, `get_token_info` gives market facts for up to 100 in one call). Trading costs nothing and is outside these
limits, and so are setting, pausing or closing a copy and deleting a price alert; the lists of your orders and copy
rules cost no units either: your agent can always find and stop what it set. Tracking a wallet or removing it, starring a token and
changing a preset cost no units too, and so do event rules, the map of what they can do, their feed and the webhook, with two exceptions: a rule that
looks at the token itself (its liquidity, market cap, age, trading or a trigger of your own, as a filter or as the minimum its buys keep) uses 1
unit for each event it checks, and a rule on developer sales uses 1 unit for each new token when you set it. A look at the past of your own trigger takes 1 unit for each coin. Counting a rule's
cases on the past is free. A backtest of a rule on chart signals over Qwerti's own record takes 500 units however many cases there are; one of a trigger of your own on a year of Hyperliquid's perps and stocks takes 100. Any other one runs on
bought prices: it has free cases every week, 5,000 on Advanced and 15,000 on Professional, and above them takes 3 units a case,
up to 20,000 and 60,000 cases a month in all; on Beginner no units, 1 a month. A live check takes no units a day; one on bought prices takes 3 units for each new trade, once. These limits are beta, set to keep the
load in check at the start: if you need more, message us from Plans and limits on the AI Trading
page with your rough numbers.

**Trades at the same time.** On Solana your agent's market buys and sells run at once and do not wait for your limit
orders or take profit and stop loss. On BNB Chain, Base and Robinhood Chain the Terminal runs one order at a time per
wallet, chain and coin spent; a market trade there that cannot start within 5 minutes fails with `not_started` and
nothing is traded. A buy your stablecoin does not cover is refused before it is placed (`insufficient_balance`). The
agent may cancel any of your orders, but a buy order or alert you set yourself only you can change (`person_order`).

| Plan | Price | Calls per second | Units per day | Own triggers at once | Backtests | Live checks at once |
|---|---|---|---|---|---|---|
| Beginner | free | 3 | 500 | none | 1 a month, up to 1,000 cases | 1, up to 30 days each |
| Advanced | $49 a month | 20 | 10,000 | 10 | 5,000 free cases a week | 10 |
| Professional | $199 a month | 50 | 30,000 | 50 | 15,000 free cases a week | 30 |
| Enterprise | by agreement | by agreement | by agreement | 50 | 15,000 free cases a week | 30 |

Every account starts on Beginner. Advanced and Professional are bought in the Terminal, on the AI Trading page under
**Plans and limits**: one payment in USDC keeps the plan 30 days and nothing renews by itself. While it is on, your
cashback on Terminal trades goes up by 10 % of our fee on Advanced and 20 % on Professional; with Pro or Founder Pass as
well, the larger addition counts. For Enterprise, write to the team from the same page.

At most 30 order and price-alert changes a minute are accepted, to stop a runaway loop. Over a limit the server
answers HTTP 429 with `Retry-After`. Ask your agent to call `get_usage` to see your plan, what is left and when it
resets. The weight of every tool is in [TOOLS.md](TOOLS.md).

## License

[MIT](LICENSE): the skills, templates and docs here are free to use, copy and change.
