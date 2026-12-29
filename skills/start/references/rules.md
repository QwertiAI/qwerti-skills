---
title: Rules and autopilot
tools: get_account_overview, get_rule_blocks, create_event_rule, list_event_rules, update_event_rule, delete_event_rule, get_events, set_event_webhook, delete_event_webhook, get_market_delta
skills: auto-trade, event-wake
events: wallet_trade, alpha_cluster, own_order, signal_trigger, candidate_zone_event, dev_sold, token_migrated, market_delta, price_move, schedule, own_buy, own_trigger
now: rules
---

# Rules and autopilot

## What there is

- An idea said once, in their words, that Qwerti's server then watches and carries out with no chat open: it buys, sells, closes positions, sets stops, cancels orders or sends a message.
- What it can wait for: a trade of chosen wallets, several Alpha wallets in one coin, a signal or a zone on the chart, a trigger of their own, a coin or the whole market moving, a developer selling, a new coin leaving its launchpad, their own orders and buys, an hour or a day of the week.
- Conditions on top: size, liquidity, market cap, age, volume, who holds, distance from a zone or a sloping line, a trigger of their own holding at that moment, one event after another.
- Limits of its own: a budget, a ceiling on the day's loss, a rest after losses, hours it sleeps.
- Reports by themselves: what rose, what fell, which coins stand without a stop, how the rules did.
- Messages in Telegram, in the Terminal, to their own server, or their own agent woken up to act.
- Their word decides: any agent of theirs sees all the rules, whoever set them, and pauses or deletes one. With Auto trading on it also changes and resumes one that trades as they ask, a bigger buy or a wider stop included, within that agent's own limits, and what was changed, and by whom, stays written down. A rule that touches the wallet lives as long as the connection it runs as: that one disconnected or expired, the rule ends. An agent woken by a rule with nobody at the computer sets new rules and changes none, unless the person allows it.
- A buying rule need not begin with money: its idea is tested on the past first, and then live, with no money, for as long as they say.

## How people ask

- "Buy when a few KOLs are in", "if the market drops, sell everything", "every Monday buy some SOL", "send me a report every morning", "wake my agent when he buys"

## What is not here

- What no rule can do yet: `get_rule_blocks` lists it with the nearest thing there is, and writes down a wish that is not on its list.
