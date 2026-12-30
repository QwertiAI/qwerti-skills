---
title: Testing on the past
tools: backtest_rule, run_backtest, get_backtest, set_live_check, list_live_checks
skills: backtest
now: backtest, markets, history
---

# Testing on the past

## What there is

- An idea played on the past before any money goes in: every time it happened, at the prices of those minutes, with the fees taken off.
- First a free count: how often it came and what is left after each condition.
- Their choice of market, DeFi coins or Hyperliquid's futures or both side by side in one table, and of the coins on each: Trending as Qwerti follows it round the clock (new coins come in by themselves, nobody edits it), every coin that has migrated, coins of their own by contract address and network, their Watchlist, a list by filters of theirs, stocks, what they hold and more. The whole list, with how many coins each list of theirs has now, is in `now.markets`, and `backtest_rule` with no market and no coins gives the same for one rule, free. Since when each goes back is in `now.history`.
- Every signal on every timeframe they are choosing between counted in one run, each as a strategy of its own with its own row, and beside it several take profits, stop losses and terms. How many ways out one run takes is in `now.backtest`.
- Several runs of one question shown as one table.
- A condition on the coin's chart beside another event, tested on the past too: the signal came, but only while the price is no further from its support than they say, or only while an indicator is where they want it.
- A trigger of theirs that stands on zones or sloping lines, tested the same way: the levels are drawn as they stood at that moment, on DeFi coins and on futures, as far back as the history of each goes.
- What came of it: how many trades reached the take profit, how many the stop, what the rest brought at the end of the person's own term, and beside it how high and how deep the price went.
- A strategy watched live with no money in it: from the minute it is set the same rule is counted over the trades that come, once a day, with one summary at the hour they name, in Telegram or kept for their agent. It needs no test on the past first and takes any coins: Trending, every coin that has migrated, their own by contract address and network, their Watchlist, a list by filters of theirs. On their word any agent they let change things on the account (`account:write`) stops it, and so does the button under the summary in Telegram. Every plan has it, the free one too: how many go at once and for how many days is in `now.backtest`.
- On DeFi coins the same words then switch the rule on.

## How people ask

- "Would this have made money?", "test my strategy", "which stop works better here?", "on which timeframe does this signal do best?", "only if it has not run far from the support yet: does that help?", "how often does it even happen?", "test it on my watchlist", "on DeFi coins and on futures, which is better?", "test it live, with no money, and write to me every morning"

## Choosing the market and the coins

- Both are the person's to choose: ask, together with the term, before anything is counted. Show every row of that list with its note and leave none out; a row with `cannot` is shown too, with its reason.
- They do not know: propose it yourself and say it is your proposal. Count after their yes.

## What is not here

- A futures trade opened by a rule or by the agent: that is not there yet. On futures only triggers of the person's own are tested, and those come with a paid plan.
- A promise about the future: it says what was.
- A result with no term: how long the person would hold a trade is theirs to say, or the agent proposes it when asked.
