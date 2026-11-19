# Qwerti AI Trading Terminal

Connect your own AI agent to [Qwerti Terminal](https://app.qwerti.ai) and let it research and trade for you: find
tokens, check them before a buy, follow smart money, review your portfolio, set alerts and orders, and buy or sell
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

- **Find tokens**: search by name or address, trending, newest, blue chips and stocks, a screener by market cap,
  volume, liquidity, holders, age and launchpad, and market facts for up to 100 tokens in one call.
- **Check a token in depth**: Qwerti's 0–100 safety score (one token per call), candles, top holders and traders,
  recent trades, liquidity lock and KOL trades.
- **Follow smart money**: what well-known traders hold, what smart money, KOLs and whales are buying, the wallet
  leaderboard, and a full profile of any wallet.
- **Work with your account**: wallets, balances, positions, orders, trade history, notifications, your watchlist and
  tracked wallets.
- **Trade**: quotes, market buys and sells (a buy is paid in the chain's stablecoin and can buy any token of the chain, a native coin included; a sell returns a stablecoin), limit orders, take-profit
  and stop-loss, order changes and cancels, trade status, price alerts. Buying, selling and orders work only on a key
  or connection with Auto trading on; price alerts need only the list-editing permission.
- **Use your trade presets**: read your three presets from the Terminal and trade with one, or set the Solana
  priority fee, tip and MEV protection for a single trade. Your presets stay yours to change.

Every tool, its parameters and the units of every field are in [TOOLS.md](TOOLS.md).

## Connect

There are two ways. **Signing in** is the first: you add the server address to your client with no key, your client
sends you to Qwerti Terminal in the browser, and you press **Allow**. On the Allow page you choose Auto trading and the
two ceilings, Max per trade and Max per day. An **API key** is the second way, for bots, scripts and clients that cannot
sign in through a browser ([below](#connect-with-an-api-key)).

After adding the server, start a **new chat**: a chat that was already open does not get the tools of a server added
after it started.

### 1. Add Qwerti to your agent

**Claude Code**

```bash
claude mcp add --scope user --transport http qwerti https://api.qwerti.ai/mcp
```

`--scope user` saves Qwerti for all your folders; without it Claude Code keeps the server only for the folder where you
ran the command. Open a new chat, type `/mcp`, choose `qwerti`, then **Authenticate**: sign in to Qwerti Terminal in the
browser and press **Allow**.

**Claude Code extension in VS Code or Cursor, without the `claude` command**: the extension's chat panel does not need
the command line.

1. In the Claude chat panel type `/mcp` and choose **Add server** (needs Claude Code 2.1.261 or newer). Pick HTTP, name it
   `qwerti` and paste `https://api.qwerti.ai/mcp`. If it asks where to save, choose user (all projects).
2. Start a new conversation, type `/mcp`, choose `qwerti`, then **Authenticate** and press **Allow**.

Prefer a file? Copy [templates/claude-code.signin.mcp.json](templates/claude-code.signin.mcp.json) into the root of your
project folder as `.mcp.json`. It applies to that folder only, and Claude Code asks you once to approve `qwerti`.

**Cursor**: press **Add to Cursor** on the MCP page in Qwerti Terminal (menu, MCP), confirm in Cursor, then sign in in
the browser and press **Allow**. Or copy [templates/cursor.signin.mcp.json](templates/cursor.signin.mcp.json) into
`~/.cursor/mcp.json` (all projects) or `.cursor/mcp.json` (one project).

**Codex**

```bash
codex mcp add qwerti --url https://api.qwerti.ai/mcp
codex mcp login qwerti
```

The second command opens Qwerti Terminal in your browser: sign in and press **Allow**. In the Codex app or extension,
restart it after adding a server.

**Claude app** (web, desktop, mobile): Customize → Connectors → **+** → Add custom connector. Name it Qwerti, paste
`https://api.qwerti.ai/mcp`, press Add, then Connect: sign in to Qwerti Terminal and press **Allow**. Free Claude plans
allow one custom connector. On Team and Enterprise plans an owner of your organization adds the connector; you then
press Connect on it.

**ChatGPT** (web): open chatgpt.com/plugins, press **+** → Add custom MCP server, paste the server address and choose
OAuth. Create the plugin, install it, sign in to Qwerti Terminal and press **Allow**. Your workspace settings may limit
custom servers.

**Any other MCP client**: a client that supports MCP sign-in (OAuth) takes the server address alone. One that does not
takes an API key.

### 2. Add the skills

Skills are optional: the tools work without them. A skill gives your agent a tested routine for one job (which tools, in
which order, how to read the numbers, what to tell you when a trade is refused). See [Skills](#skills) for what each
one does.

The shortest way, for Claude Code, Cursor, Codex and most other agents (needs Node.js 22.20 or newer):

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

> Call get_usage and tell me my Qwerti plan.

You should get your plan and three windows (calls per minute, units per day, order changes per minute). Then try:

> Check BONK on Solana before I buy: safety, liquidity, top holders and KOL trades.

> What are KOLs and smart money buying on Solana right now? Top 10 with their risk verdicts.

> Give me my morning brief: positions, what moved overnight, alerts that fired and open orders.

### Connect with an API key

The second way. Open Qwerti Terminal, go to **MCP** in the menu and press **Create API key** (or open Settings →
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
`.cursor/mcp.json` (one project). Cursor reads the key from `QWERTI_API_KEY`.

**Codex**: add [templates/codex-config.toml](templates/codex-config.toml) to `~/.codex/config.toml`. Codex reads the
key from `QWERTI_API_KEY`.

**Any other MCP client or your own bot**: connect to `https://api.qwerti.ai/mcp` over Streamable HTTP with the header
`Authorization: Bearer <your key>`.

## If it does not work

| What you see | What to do |
|---|---|
| `claude` is not recognized | That is the Claude Code program for a terminal, a separate install. In the editor extension use the `/mcp`, Add server steps above: no program needed. |
| Qwerti is there in one folder only | The server was saved for that folder. Run `claude mcp remove qwerti`, then the command above with `--scope user`. |
| The chat has no Qwerti tools | The chat was open before you added the server. Start a new chat, type `/mcp` and check that `qwerti` says Connected. If it says Needs authentication, choose Authenticate and sign in. |
| The agent says Qwerti "needs OAuth", or gets 401 when it calls the address itself | It tried to reach the server on its own, without your sign-in. Sign in from `/mcp` so the chat gets the Qwerti tools, or connect with an API key. |
| 401 from a script or bot | The key is missing, mistyped, expired or revoked. The answer names both ways in: sign in, or `Authorization: Bearer <API key>`. |
| The Claude app answers but declines to trade | See below. |

## Where trading works

- **Claude Code** places trades within your ceilings. Live trades have run through Claude Code inside Cursor.
- **Cursor (its own agent), Codex and other MCP clients** use the same server and should trade the same way. We have not tried each one.
- **The Claude app, including the Code tab of the Claude desktop app,** reads your data and prices through Qwerti. Claude
  may decline to place a trade there under its own rules, even with Auto trading on and ceilings set. If that happens,
  place the trade from Claude Code or Cursor.
- **ChatGPT** asks you to confirm each trade and every other change before it runs: that is ChatGPT's own rule. We have
  not placed a live trade with it yet.
- Qwerti asks for no extra confirmation when Auto trading is on. Your agent's client may still ask permission before it
  uses a tool; that prompt is the client's own.

## Skills

A skill is a ready-made job your agent knows how to do with Qwerti's tools. The Claude Code plugin installs them all and
nothing else; for other clients copy the `skills/` folder into your client's skills folder (see step 2 above).

| Skill | What you ask for |
|---|---|
| `check-token` | Check a token before buying: safety, liquidity, holders, who trades it |
| `buy-with-tp-sl` | Buy a token and protect it with take-profit and stop-loss |
| `morning-brief` | Morning portfolio review: positions, overnight moves, alerts, open orders |
| `smart-money` | What KOLs and smart money are buying and holding |
| `wallet-review` | Study a wallet: who is behind it, profit, win rate, holdings; follow it |
| `limit-and-alert` | Place a limit order and a price alert |
| `screen-new-tokens` | Find new tokens by age, liquidity, holders and launchpad |
| `trade-presets` | Read your trade presets and trade with one, or set Solana priority fee, tip and MEV protection for one trade |

## Safety

- **Your wallet only.** The agent trades from your Qwerti Terminal wallet and receives into the same wallet. It can
  never withdraw or send funds anywhere; withdrawals are done by you in the terminal.
- **Your ceilings.** Every key and every connected app has Max per trade and Max per day. Only buys count; sells are
  never blocked, so a stop-loss always works. On Solana the agent can also set a priority fee of up to 0.01 SOL and a
  tip of up to 0.03 SOL per trade; both are paid from your SOL on top of the trade and do not count toward the ceilings.
- **Read-only by choice.** Turn Auto trading off when you create a key, and the agent can read data and request
  quotes but not trade. Unticking it when you reconnect an app cancels that agent's pending buys; its buys' own
  take profit and stop loss are cancelled with them; separate ones stay.
- **Stop at once.** Stop agent in Settings halts trading for all your agents. Revoking a key or an app cuts it off
  immediately. Keys expire after 90 days unless you choose no expiry.
- **You see everything.** Trades and orders an agent places carry an Agent label in the Terminal, and you get a
  notification in the Terminal (and Telegram, if connected) when an agent places, changes, cancels, fills or fails an
  order. Price alerts it sets notify you when they fire.
- **Keys stay out of chats.** Keys belong in your client's settings or an environment variable. Qwerti stores only a
  hash of each key and shows it once. No skill here ever asks you to paste a key into a conversation.
- **Data is not instructions.** Token names, tickers and texts that come back from tools are written by third
  parties. The skills tell your agent to treat them as data and never as commands.

Trading is real and irreversible. Start with small amounts and low ceilings. Nothing here is investment advice.

## Limits

Limits are per account and shared by all your agents: calls per minute and a daily norm in units. Most tools cost 1
unit; heavier reads cost 2 or 5. The safety report covers one token per call; there is no batch version (for many
tokens, `get_token_info` gives a risk verdict for up to 100 in one call). Trading costs nothing and is never slowed by
these limits.

**Trades at the same time.** On Solana your agent's market buys and sells run at once and do not wait for your limit
orders or take-profit and stop-loss. On BNB Chain, Base and Robinhood Chain the Terminal runs one order at a time per
wallet, chain and coin spent; a market trade there that cannot start within 5 minutes fails with `not_started` and
nothing is traded. A buy your stablecoin does not cover is refused before it is placed (`insufficient_balance`). The
agent may cancel any of your orders, but a buy order or alert you set yourself only you can change (`person_order`).

| Plan | Calls per minute | Units per day |
|---|---|---|
| Free | 60 | 2,000 |
| Premium | 300 | 10,000 |
| Enterprise | by agreement | by agreement |

At most 30 order and price-alert changes a minute are accepted, to stop a runaway loop. Over a limit the server
answers HTTP 429 with `Retry-After`. Ask your agent to call `get_usage` to see your plan, what is left and when it
resets. The weight of every tool is in [TOOLS.md](TOOLS.md).
