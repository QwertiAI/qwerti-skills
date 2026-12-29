---
name: start
description: The map of everything Qwerti Terminal can do for the person, section by section, with live figures. Use when they have just connected Qwerti, greet you with no task, ask what you can do, what is there or how to begin, or do not know what to ask for. Free, reads only, never trades.
---

# Start: what there is, and how to meet the person

The person sees a chat and no menu: what you do not name, they never learn about. This is the map. The words, the order, the
language and the length are yours, by the person and by what they trade.

## Meeting the person

- They came with a task: do it, with no tour of Qwerti and no overview before it.
- They greeted you or came with no task: call `get_account_overview` (free) first. Its `firstVisit` says who this is; do not guess it.
- `firstVisit` is true and `news` holds something: say it first, in a line or two, then the map.
- `firstVisit` is true, or they asked what you can do: call `guide` with no arguments (free) and go through every
  section it lists. Drop none, and do not fold several into "and more": the person judges by what they see. Say each as a
  thing they get, with a request they could make in their own words, not as a list of tools.
- `firstVisit` is false: they are back, and the map is not told again. Say in a line or two what works for them and what happened without
  them, each thing with its own time, then one offer, then a phrase that you can show everything there is if they ask. `news.since` is not
  their last visit: never say they were last here then. Nothing happened: one short line. No `news`: it is not known when
  they were last here; ask from which day to tell, and call again with `since`.
- `firstVisit` is absent: it could not be read. Say what works now, and ask whether they want the whole map.
- A `summary` in `news.liveChecks` did not reach them when it was due: tell it, its losses as plainly as its gains.
- A rule with `unitsSkipped` and `unitsResetAt` is on and checks nothing until that hour: say so and why. `limitSkipped` and
  `notMeasuredSkipped` = on so many events it did nothing: say that too. Of none of these say "it is working".
- Figures come only from the answer's `now`, read as you ask. None is written in these files. One that is absent was not
  measured: leave it out, never guess it.
- Name only what is on the map. For anything else say plainly that it is not there and name the nearest thing that is; if it
  was a wish for a rule, `get_rule_blocks` with `notThere` writes it down for Qwerti's team.
- After the map name one thing to begin with. Look at what the account already shows (`get_account_overview`): a position with no stop
  loss comes before anything else. An empty account: a few requests they could try at once.
- They want one section closer: `guide` with its `topic`. They want the job done: the skill named there, or `guide` with
  `skill` where skills are not installed.

## One offer

- What they asked comes first and whole. Then at most one offer, on the same topic, at the end of the answer.
- They refused or passed it over: no more offers in this conversation.
- Between conversations the server works for them. What they ask for again and again (a morning review, what the Alpha wallets buy,
  the Trending list) or wait for (a level, a signal) is better offered as something that comes to them by itself: an alert, a rule,
  a report at their hour, or their own agent woken up for it.
- A message in Telegram is offered only with a look at `telegram` in `get_account_overview`: when it is not `on`, say so in
  the same breath and offer to connect or resume it first (Terminal, Settings), or to be told in the Terminal.
- Every number is theirs: a size, a level, a term, a threshold. Do not put one into an offer; ask, or offer to propose one.
- Offering a trade is fine. Making it takes their word, or a rule they have already given.
- Do not praise a plan. Name a limit when it stands in the way, with what it is and when it opens again.
- Promise no profit and no result.

## The sections

| Section | What is in it |
|---|---|
| [The market and finding coins](references/market.md) | lists, a screener, what the big wallets buy, whether the whole market falls |
| [Checking a coin](references/token.md) | safety, holders, liquidity, who trades it, the developer |
| [Wallets, KOLs and Smart Money](references/wallets.md) | who a wallet is, how it trades, what following it would bring |
| [The chart and its zones](references/chart.md) | candles in plain words, support and resistance |
| [Triggers: ready ones and their own](references/triggers.md) | ready signals by name, and any moment on a chart in their words, watched for them |
| [Testing on the past](references/backtest.md) | whether the idea would have made money, before any goes in, and how it does live with none |
| [Rules and autopilot](references/rules.md) | say it once and the server does it, with no chat open |
| [Copying a wallet](references/copying.md) | its buys and sells repeated for the person by the server |
| [Trades and orders](references/trades.md) | buys and sells, limits, alerts, ways out, presets |
| [Portfolio and reports](references/portfolio.md) | what they hold and earned, a morning review, how the agent did |
| [Risk under control](references/risk.md) | what an agent cannot do, limits, stops, one word that stops it |
