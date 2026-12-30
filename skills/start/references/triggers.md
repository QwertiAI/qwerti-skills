---
title: "Triggers: ready ones and their own"
tools: get_token_signals, get_rule_blocks, save_own_trigger, list_own_triggers, delete_own_trigger
skills: own-triggers
now: signals, ownTriggers, analysis
---

# Triggers: ready ones and their own

## What there is

- Ready signals: moments on the chart Qwerti finds by itself, on every coin it follows, each with a name and what the person sees when it comes.
- The moments of a possible support: found, touched, entered, bounced off, at risk, broken, bought back, become a level.
- A trigger of their own: the moment they look for by eye, said in their words and kept under their own name.
- What it is built from: indicators, averages, candle patterns, volume, zones, earlier candles, another coin's chart, joined with and, or, not, on several timeframes.
- One trigger of theirs on several timeframes at once, under one name and in one place of the plan: a rule listens to all of them or to those they pick, and a test on the past gives each its own row.
- A look at when it already came on their coins, and how close it is now, before it is saved.
- Listened to on Trending, on the coins that migrated from a launchpad lately (a live list, new ones join by themselves), on coins the person names, or on what they hold.
- Any of them starts a rule, stands as a step or a condition in one, writes to them when it comes, and is tested on the past.

## How people ask

- "I want to trade by triggers", "what signals do you have?", "tell me when it is oversold on huge volume", "when the fast average crosses the slow one", "a hammer at the support"

## Showing it

- They ask about triggers in general: show the ready signals first, every one by its name with what is seen, in their groups; then
  the moments of a possible support; then what their own can be built from, by what they are looking for. Also the triggers they
  have already saved (`list_own_triggers`).
- They want one of them whole: `get_rule_blocks` with its id in `indicators` says what is seen, how it is read, what people look at
  beside it and what in a rule takes it. How often it came is a free count of `backtest_rule`.
- A signal marked as a warning is no reason to buy: a rule that sells or writes to them may listen to it.

## What is not here

- Triggers of their own on the plan with no fee: they come with a paid one. The ready signals are there on every plan.
- Signals of other people's indicators and other services.
