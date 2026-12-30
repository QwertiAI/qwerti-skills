# Qwerti Terminal for AI agents — changelog

What changed for people who connect their own AI agent (Claude Code, Cursor, Codex, the Claude and ChatGPT apps, a custom
bot) to Qwerti Terminal over MCP. Newest first. Each line is written in the same change that ships it.

## 2026-12-30

- **See if your trigger would have lived through the crash of 10 October 2025.** A backtest on futures now begins on 26 May 2025, almost six months earlier than before: a whole summer, the day of the most liquidations in our record and the weeks after it stand beside the months you already had. Ask for two stretches apart, before and after the crash, and see whether your idea holds in both. At once for the large coins; stocks and gold begin on the day the exchange listed them.
  Before 18 November 2025 there are only the markets that are still traded, and your agent says so when you test all of them together. Tools `backtest_rule` and `run_backtest`, still 100 units a run. Skill `backtest`.
- **Trade fresh coins on their charts, minutes after they migrate.** "Buy when a coin that has just left its launchpad breaks out": your rule now listens to every such coin on Solana and BNB Chain at once, and new ones join by themselves, so you name no address and miss no newcomer. Your agent tells you how many there are right now.
  A coin comes with $3,000 of liquidity or more and goes once it is hardly traded or two weeks have passed. Watch the same strategy live with no money in it first, or test it on the past, from the day this list began. Skills `own-triggers`, `auto-trade` and `backtest`.
- **Run your strategy on exactly the coins you have in mind.** "Solana coins over a million in market cap, with a thousand holders and at least two days old": your agent takes that list for a backtest, a live check or a rule, up to 200 of the most traded coins that fit, without stablecoins, coins nobody trades and SOL, BNB or ETH themselves. Try another stop loss on it the same day, and both are counted on the same coins. Or name every coin that has migrated from its launchpad, contract addresses of your own, or your Watchlist. Trending stays apart: it is Qwerti's list and changes by itself around the clock.
  Skills `backtest` and `own-triggers`.
- **No more waiting for a signal on SOL, BNB or ETH that cannot come.** Qwerti's technical analysis does not cover these three on the networks: in their pools tiny trades at false prices tear the candles. Your agent now tells you at once, in place of setting a rule that stays silent, and tests your own triggers on them on Hyperliquid, where the candles are clean. Live rules on your own triggers work with them as before.
- **Trending in a test is the same Trending your rule trades.** A backtest and a live check on Trending hear only the coins of Qwerti's own list, as the rule itself does. A coin somebody asked us to follow for themselves is not in it, so a test never shows you a gain your rule could not have had.

## 2026-12-29

- **Tell a real top from a wick.** Ask how far a coin is from its high: your agent now also gets the highest and the lowest price by where candles opened and closed, and can tell them from a wick that one small trade drew.
  Tool `get_token_candles`, at the same cost.
- **See how your strategy does from today on, before any money goes in.** Tell your agent "test it live" and it starts the same minute: no test on the past has to come first, and a coin that has no past with us is fine too. Take Trending as Qwerti follows it round the clock, where new coins come in by themselves, your own coins by address and network, or your Watchlist. Nothing is bought, and one summary a day comes to your Telegram until the day you name.
  Every plan has it now: one at a time on the free one, up to 30 days, and then you may set another; 10 at once on Advanced and 30 on Professional. A day that could not be counted is told at its hour with the reason, and the next summary covers it. Skill `backtest`.
- **A rule on Trending buys only coins of Qwerti's own lists.** A coin somebody else asked us to follow never sets your rule off. To hear such a coin, make the rule on that very coin, on your Watchlist or on the coins you hold.
- **Every backtest now says what it made or lost in percent of your money.** Name a sum the whole strategy has to fit in, and the return is of that sum. Name none, and you see how much money its buys would have taken. Under the table stands what was around those trades: how many days, what size of tokens, how SOL, BNB and BTC went. Your agent puts the result in its place by it and offers to watch the same strategy live from today, with no money in it. Skill `backtest`.
- **A short backtest no longer waits behind a long one.** On Qwerti's own record and on Hyperliquid several backtests are now worked on at once, each with an equal share of the time. A second one of yours begins beside the first whenever there is room.

## 2026-12-28

- **See everything your agents keep running, and what it made you.** The AI Trading page has a new tab, Running now: your rules with profit, win rate and coins still held, live checks, backtests with their tables, your own triggers. Pause, resume or delete it right there, no agent needed.
- **Test your own trigger on every coin, zones and sloping lines too.** A long test is no longer turned away after an hour: Qwerti works on it for up to three. While it counts, your agent tells you about how many minutes are left.
- **A finished backtest can go on by itself.** "Keep checking it for two weeks and tell me every morning": your agent asks up to what day, at what hour and in which city, and from that minute Qwerti counts the same strategy over what comes. Once a day one message comes to your Telegram: the trades that are finished, with their total, and apart from them those whose time still goes on, in numbers without money, because the quick wins close first. Nothing is bought, and no message comes for a single trade. Say "stop it" to any of your agents that may change your account, or press the button under the message. A summary that could not reach you waits, and your agent tells it when you come back. On the paid plans, up to 3 at once on Advanced and 10 on Professional.
- **Ask your agent "what can you do?" and get the whole answer.** It now has a map of everything Qwerti does: finding and checking coins, charts and signals, wallets and KOLs, trades and stops, copying, rules that work while you sleep, triggers of your own, tests on the past. It walks you through all of it, with the figures of this very moment: how many coins are under technical analysis, which signals are ready, how far back the history goes, how many units you have left today.
  Come with a task and it does the task first, then offers one next step on the same topic. Say no, and it stops offering. Works in every client, skills installed or not; new skill `start`, free tool `guide`.
- **"What is running for me?" and "what happened while I was away?" in one free answer.** Every rule with who set it, when it last fired, what it brought and why it stands still; backtests that run or are ready; wallets you copy; orders that wait; coins with no stop loss. Come back after a day and your agent opens with what happened without you, counted from the day you were last here; tell it "I was away for a week" and it counts from there. A rule that is on but checks nothing, for the day's units ran out, is told as such, with the hour it starts again.
  It also looks whether your Telegram is connected before it offers to write to you there. New free tool `get_account_overview`.
- **Skills come with the connection.** In Claude Code 2.1.331 or newer, and in Claude chats that allow skills from connectors, your agent gets all of Qwerti's skills from the server you connected, with nothing to install and nothing to update. Other clients work as before.
- **Your agent knows what comes next.** It bought with no stop loss: it says so and offers one. A wallet looks good: it offers to copy it or only to watch it. You ask for the same report every day: it offers to have it sent to you. One offer at the end, never a list, and every number in it is yours to name.
- **"Which signals are there?" is answered at once**, by name and in plain words, without a second question.
- **Any of your agents can stop or change any of your rules.** Set a rule from Claude Code, then tell Cursor "pause it" or "make it buy $20 instead of $50": it works, and so it does for a rule you set in the Terminal. Ask "what rules do I have?" and every agent lists them all and says which agent set each one.
  An agent that changes or resumes a rule that trades answers for it from then on: the rule buys inside that agent's limits per trade and per day, and ends if you disconnect it. A rule that only tells you things stays with the agent that set it, whoever changes it. An agent without Auto trading can stop or delete a buying rule, but cannot change it or start it again.
  "Sell what my rules bought" still means the rules of the agent that set the selling rule: if another agent's rule buys the coin, you are told right away that this sale will not touch it.
- **What you ask for is what happens to your rule.** "Raise that rule to $100", "take the stop off", "let it run until March", "it stopped after three losses, start it again": an agent with Auto trading does it. Before, it answered that only you could, and there was no screen to do it on.
  One bound holds: the limits you gave that agent. Ask for a bigger buy than it may make, and it names both sums and where to raise the limit. While Stop agent is pressed, no agent can switch a rule on. Ask "who changed this rule?" and you hear which agent changed what, with the old and the new value.
- **Disconnecting an agent says what ends with it.** Press Revoke in Settings, Connected agents, and you read how many of your rules run as this agent and end too. An agent whose key has a term tells you the date when it sets or takes over a rule.
- **An agent woken by a rule leaves your rules alone.** The script of the `event-wake` skill starts your agent with nobody at the chat. Such a run can no longer change or delete your rules and triggers: it writes to you what it would change and why. Say "let it change my rules by itself" and your agent switches that on.
- **Your own trigger works the same way with every agent.** Any of them can give it a new line, and tells you which rules listen to it now and whose they are.
- **"Only if" can be tested on the past now.** "Buy when it holds its support, but only if the price has not run more than 1.5 ATR from that support yet." "Three Alpha wallets in, but only if RSI is not over 70." Such a condition beside another event used to be refused in a backtest. Now your agent
  counts for free how many trades are left with it, and at how many the chart had no answer: the coin was not under Qwerti's technical analysis then, or too young. Those are named, never counted as a "no". You can try a condition in a backtest without saving it as a trigger first. It works with support and resistance zones and with sloping lines too, on every timeframe from 1 minute to 4 hours.
- **The zone a signal came from has a word of its own in your triggers.** `signal_zone()` beside a signal of a level is the very support or resistance that signal stands on, not just the nearest one; beside an event of a possible support it is that support. Works live and in a backtest. Every other question about zones beside such a signal is answered by the zones it fired on too, so a live rule makes the choice you tested. Skills `own-triggers` and `backtest`.
- **Zones and sloping lines on the past.** "Buy when it comes to its rising support on 1 hour with RSI under 35": a trigger of yours that stands on a support or resistance zone, or on a sloping line, can be tested now, on DeFi coins and on Hyperliquid futures. Your agent draws the levels as they stood at that very moment,
  only from candles that were closed by then, so nothing is known ahead of time. If for a part of the time there were fewer candles than your live chart had, it says for how much of it. Skills `own-triggers` and `backtest`.
- **On Hyperliquid a take profit, a stop loss and a trailing stop sell at their own price now.** There they are orders on the exchange. Before, a backtest sold at the first trade of the next minute. If a minute opened beyond your level, the sale stands at that opening price. And on every market each part of a take profit in steps is sold at its own price, even when one minute touched two of them.
- **A trade your agent cannot know the end of is told as "still going".** The coin left Qwerti's technical analysis before your time was over, and no level was touched: such a trade is in no total any more, where it used to be sold at an old price. If the liquidity was pulled while your trade was open, it is a full loss at once, as before.
- **One trigger, several timeframes.** "My false breakout, on 5 and 15 minutes, an hour and four hours": your agent saves it once, under one name, and it takes one place of your plan, not four. Qwerti watches each chart by itself, and the message says on which one it came. Change the line, and it changes everywhere.
  A rule can listen to all of them or to those you pick. "On which chart does it do better?" is one backtest with a row for each, and the line need not be saved for it. Triggers you already have stay as they are. Skills `own-triggers` and `backtest`.
- **You choose where your trigger is tested, and you see every choice.** DeFi coins, Hyperliquid futures, or both in one table. On DeFi: coins you name, your Watchlist (the Tokens tab of the Tracker page), Trending, tokenized stocks, the coins you put under analysis, those you hold now, or all of them. On Hyperliquid: markets you name, the 29 large coins, every stock, those coins of your lists that trade there, or every market. Your agent gets this list from Qwerti whole and shows all of it, then proposes one if you do not know. A market your rule cannot be tested on stands there with the reason, before you choose it. The table of the result names the list and how many of its coins trade on that market. Nothing is counted before you choose. Coins Qwerti has no record of on those days are named before you pay for a run. Skills `backtest` and `own-triggers`. Server 0.5.130.
- **A list of up to 1,000 coins of your own.** In a rule on a chart and in its backtest, before 100. Say "my Watchlist", "Trending on Solana" or "stocks", and your agent takes the list itself: the rule keeps the coins of that moment and tells you so. A list of today has lost the coins that died since, so its past looks better than it was: your agent says this beside the result. Skills `backtest` and `auto-trade`.
- **One question, one table.** "This signal on 1, 5, 15 minutes and an hour, take profit 30, 50 or 100 %, with a stop and without": your agent waits for all the runs and shows a single table. Every row is one way to trade it: how many trades it bought, how many ended by the take profit, by the stop loss and at the end of your time, and one total. Under it, in short lines: when the budget ran out, whether one token made all the plus,
  what could not be checked. Ask about any row by its number. Skill `backtest`.
- **Every timeframe in one backtest.** "The same signal on 1, 5, 15 minutes and an hour, take profit 30, 50 or 100 %": this is one run at one price now, not four. Each signal on each timeframe is counted as a strategy of its own, with its own pause, limits and budget, and each gets its rows in the table. One run compares up to 12 ways out; it used to be 5. "Not more than once in 12 candles" is twelve candles of each timeframe: twelve minutes on one, twelve hours on another. A table longer than 100 rows comes page by page, every row of it. Skill `backtest`.
- **A backtest sells when your time is over, as a live order would.** "Buy when it holds its support, take profit 30 %, hold for a week at most": a trade that reached no level is now sold at the market at the end of that week, and this goes into the result. What the highest price of the week would have brought stands beside it as one
  separate figure: nobody sells at the very top. Trades whose time is not over yet are in no figure, and you hear how many there are. In reports made before today such trades stand at their highest price, so they look better than they should: run those rules again.
- **Ask your agent for the numbers if you do not have them.** It still asks first: how long you would hold a trade, a take profit, a stop loss. Say "I don't know, what would you take?" and it proposes them, with the reason in one line, and tells you that it is its own opinion and not checked on the past. Nothing is filled in without your yes.
- **On Hyperliquid every trade is now counted as a perp.** A long with no leverage, with the exchange's fee, Qwerti's and the funding of every hour it was held taken off, and you see how much the funding came to. Rules do not open perps now: a live rule on the same coins works on DeFi and buys the coin itself, so such a result is not about it. Skill `backtest`, server 0.5.124, plugin 0.4.101.

## 2026-12-27

- **A backtest holds a trade for as long as you would, and shows how high the price went and how deep it fell.** "Buy it when it is oversold: how far did it go?" Your agent asks how long at most you are ready to hold a trade and follows every one to the end of that time. A take profit and a stop loss are up to you: both, one of them, or neither.
  Where the price touched none of your levels in that time, your agent now counts the highest price of it and names the deepest fall beside it, so you can choose your own take profit and stop loss by what the coins really did. Both go by the body of the candle, never by a wick. Fees are taken off, slippage is not counted. And if somebody pulled the token's liquidity while your trade was open, all of it counts as lost.
  When one candle touched both your levels, it counts as the take profit, on a line of its own, so you see how many there were. And you hear how much of the result stands at such a top, for live nobody sells at the very top. Reports made before today hold the price of one
  moment there, which says nothing of a rule: run those rules again. Skill `backtest`, server 0.5.123, plugin 0.4.100.

## 2026-12-26

- **A rule that buys for more than your agent may spend says so right away.** "Buy $50 of it when Alpha wallets come in", while your agent's limit is $20 a buy or $40 a day? Every buy of that rule would be refused, and you would hear of it only after the first event.
  Now your agent tells you as the rule is set, with both sums: raise the limit in the Terminal, or name a smaller buy. Server 0.5.121.
- **Your trigger over every token since October: one run.** "Oversold and a bullish engulfing candle on 15 minutes, on everything Qwerti has listened to: what would it have made?" Such a backtest was refused as too long: the minutes of
  its free count were added to the run, and half an hour was the most. The count's minutes are no longer added, a run may take up to an hour, and the minutes you hear beforehand come from real runs. Server 0.5.121.
- **A backtest on Qwerti's record rarely sells on a stray trade now, and says which sales it knows only to the hour.** "When exactly did that stop loss go off?" While a token was outside Qwerti's technical analysis, its prices come from one-hour candles. Your agent now
  names the hour there instead of a made-up minute, and a lone small trade far from the market rarely counts as your stop loss or take profit in such an hour. Reports made before today are not compared with new ones: run the same rule again. Server 0.5.120.
- **A rule that would have to sell SOL tells you so when you set it.** An agent can buy a chain's own coin (SOL, ETH, BNB) and never sells it. A rule on SOL with a stop loss or a take profit used to be saved and then did nothing at every event;
  now it is refused at once, with what does work: the same rule without them. Server 0.5.120.
- **Your trigger, tested on thirteen months of Bitcoin, SOL, 27 more large coins, stocks and gold.** "Money flow index under 25 and a bullish engulfing candle on 15 minutes: how did it do on the majors since last November? And on NVDA?" Your agent
  now plays a rule on a trigger of your own over Hyperliquid's perps and stocks, minute by minute since 18 November 2025: the coins you name, "majors" (29 large ones) or every market there is. The count is free, a run takes 100 units
  however many cases and markets there are. The answer says what this history cannot show: your live rule works on DeFi and fires at other moments, and filters on the pool, the market cap, holders or Alpha wallets
  have no figures there. Skill `backtest`, server 0.5.119, plugin 0.4.99. Prices by [Hydromancer](https://hydromancer.xyz), CC BY 4.0.
- **Alpha wallets beside your own trigger, on the past.** "Oversold on 15 minutes, and at least two Alpha wallets bought the coin within the last day: how often did it happen, and what would it have made?" Your agent now
  counts how many Alpha wallets had bought the coin, or still held it, at every moment your trigger came true since October. Two things it will tell you: the list of Alpha wallets is today's, picked by how well they
  traded, so the past looks better than the future will; and before 24 December a token sent to a wallet counts as bought. Inside a later step of the rule the Alpha count cannot be tested yet.
  Skill `backtest`, server 0.5.118, plugin 0.4.98.
- **A rule on a trigger of your own, tested over the whole record.** "Money flow index under 25 and a bullish engulfing candle on 15 minutes, stop 10 %, take profit 20 %: how often did it happen since
  October, and what would it have made?" Your agent now counts it over every token under technical analysis, or over the ones you name, and plays it at 500 units a run however many cases there are. The count is free
  and takes minutes, for your line is read anew on every candle of every token. The answer says for what share of the time your trigger could not have known yet, for want of older candles. A trigger with zones or sloping lines, or one that stands as a
  condition beside another event, cannot be tested yet. Skills `backtest` and `own-triggers`, server 0.5.117, plugin 0.4.97.
- **A backtest on Qwerti's own record now shows what your wallet would have got.** It was too kind: on the same 163 buys it came out 3.4 points a buy better than on bought prices, because the tax some tokens take on every trade was not
  counted the first time, pools looked twice as deep, and a buy was made at the price of a few seconds earlier. All three are fixed. A trade of a few cents in a small pool on the side no longer counts as the price either: a take profit or a stop loss could be "hit" there while the coin itself had not moved. If a token's tax could not be measured, your agent says so in the same sentence as the result. Reports
  made before today look better than they should: run them again. And asking for the other price history of a finished backtest no longer brings back the first one's report. Server 0.5.116, plugin 0.4.96.
- **Your trigger can now stand on a sloping line.** "Message me when a coin I hold comes to its rising support on 1 hour", "buy $20 when it breaks out over its falling resistance on double volume", "sell when it falls through its
  support line on 4 hours". Say it in your words: the agent shows when it already happened on your coins, and the rule waits for the next time, live and free. The line is the nearest one the Levels button would draw at that close;
  the button also keeps an older line until the price breaks it, so now and then your chart shows another one. A coin that trades under $50,000 a day has none. A support line may fall too, as the lower side of a
  falling channel does: say "rising" and only such a line counts. Over all coins at once an event may come a few minutes late, longer when several such rules stand, and lines of the 1-minute chart are not taken there: name the
  coins or use 5 minutes. Skill `own-triggers`, server 0.5.114, plugin 0.4.95.
- **A trigger with "or" is no longer silent on a coin with no zone on that side.** "Tell me when it goes out over the top of its resistance zone, or closes over EMA 50" said nothing where no resistance stood above the price: now the
  second half is heard there. It goes for the triggers you have already saved, nothing to do. Server 0.5.114.
- **"Nobody from Alpha has bought it yet" no longer passes on SOL, BNB and ETH.** Charts know these coins by their wrapped names, and there the count always said zero, so a rule could buy them on a chart signal. Now it stays silent
  on them, as on stablecoins. And when you ask for a group of wallets Qwerti does not track yet, your agent says at once that such a rule waits for nobody, and that a longer backtest will not help. For the price's swing it also says why
  the wicks on the chart look longer than the rule's figure. And a rule on a developer's sales can be changed as it was read: before, the server refused its own list of the developer's wallets. Server 0.5.113, plugin 0.4.94.
- **A rule on chart signals, tested over the whole record for one price.** "Buy every money surge on Qwerti's lists, stop 10 %, take profit 20 %: what would it have made
  since October?" A rule started by a chart signal or a possible support can now be played on Qwerti's own record of the chart: every token under technical analysis, every ten
  seconds since 10 October. It costs 500 units a run however many cases there are, thousands included, and takes nothing from
  your free cases of the week. Your agent shows both ways with their prices and what
  each one cannot show, and you choose. And ask "what did I test last week?": your last 20 backtests are listed with their rules, and any report opens again. Skill `backtest`,
  server 0.5.112, plugin 0.4.93.
- **A rule is never quietly different from what you asked for.** "Pump.fun, but not Bonk" used to be saved as "Pump.fun", and nobody said that the second half was lost. Now your agent is told at once which part
  a rule cannot take and what to use instead. And if you ask for coins still on their curve from a launchpad that has no curve, it tells you that such a rule would stay silent. Server 0.5.111, plugin 0.4.92.
- **A rule can now start right at a support or a resistance.** "Message me when a coin I hold comes to its support on 1 hour with RSI under 30", "sell half when it breaks its support on 4 hours", "buy $20 when it breaks the
  resistance on double volume with three times more road up than down". Every coin of the rule is followed live on the same zones the chart shows, and only the price sets the rule off, never a zone
  that was drawn anew. It costs nothing, needs no technical analysis of the coin, and works as the first moment of a rule or as a later one. A coin that trades under $50,000 a day has no zones, so the rule
  is silent on it. Over all coins at once, zones alone on 1 minute may skip a part of the candles: take 5 minutes, name the coins, or put RSI or volume beside them. Skill `own-triggers`, server 0.5.110, plugin 0.4.91.
- **"Is there room to rise" now sees the top of a sideways range.** While a price moves sideways, the chart leaves out the zones of that range, and a rule that asked for 10 % of road could buy right under its top. The top and
  the bottom of the range now count as resistance and support where Qwerti has a zone there, in the filter `levelDistancePercent` and in the zones of an own trigger; many ranges have no zone at the top, and there the rule still
  sees nothing in the way. The chart itself looks the same. Server 0.5.110.
- **Your rules now ask how many are in the coin already.** "It broke out, buy it, but only if at least two Alpha wallets bought it within the hour", "he bought: follow only if he is the first of them",
  "at least 50 different wallets bought it this hour, not one bot trading with itself". Alpha wallets are counted as people, by their buys from $20, and cost nothing; any other wallets take the usual 1 unit an event.
- **Skip the coins that swing too hard.** "Not if the price swung over 60 % in the last 4 hours", or the other way round, only the ones that move. Any stretch from 5 minutes to a day.
  When one long wick decides it, nobody can tell a crooked trade from a crowd: the rule stays silent on that coin, and your agent shows you both numbers.
- **A coin that went quiet no longer passes on yesterday's numbers.** "Over $50K traded in the last hour" used to read what the hour before its last trade held. Now a coin nobody has traded for an hour has 0 in it.
- **Only Pump.fun, only those still on their curve, or only those already migrated**, beside any event about a coin: a wallet you follow, an Alpha buy, a breakout. It used to work at the migration alone. On
  coins that never had a curve (those of Clanker, Zora, Bankr and Long.xyz, and most Pons coins of Robinhood Chain, which are launched straight into a pool) the rule on the stage stays silent, and your agent says why.
- **More of your rule can be tested on the past**: how many Alpha wallets bought the coin and how many still held it at that minute, the swing, the launchpad and its stage. Only the count of different wallets has no past.
  Skills `auto-trade` and `backtest`, server 0.5.109, plugin 0.4.90.

## 2026-12-25

- **The plan cards now say how many triggers of your own and how many backtests you get.** AI Trading, Plans and limits: 10 triggers and 5,000 free backtest cases a week on Advanced, 50 and 15,000 on
  Professional, one backtest a month on Beginner. Triggers of your own come with a paid plan, and Beginner's card says so. The limits are the same as before. Server 0.5.107, plugin 0.4.88.
- **Most backtests on paid plans now cost no units.** Every week 5,000 cases on Advanced and 15,000 on Professional are free; only what goes above them takes 3 units a case.
  Comparing stops and take profits on the same event and period that day still takes nothing more. A month holds up to 20,000 and 60,000 cases, the free ones and those for units
  together. Your agent names the price before it starts: how many cases go from the free ones, how many are left this week and this month.
  Server 0.5.106, plugin 0.4.87.
- **One message instead of thirty when the price trembles at your level.** "RSI on 15 minutes under 30, no more than once in 12 candles": say the pause in candles, and your agent sets it. Before you
  switch a rule on, it now tells you how many of the past firings were repeats: "it came 150 times, with a pause of 12 candles 31 would be left, set one?" It counts this for your own signals on
  up to 10 of your coins and, in a test on the past, for breakouts, supports and the other chart events. The pause, and whether there is one, is yours to say. It costs nothing more than the look itself. Skills `own-triggers`, `auto-trade` and `backtest`,
  server 0.5.105, plugin 0.4.86.
- **Support and resistance now stand inside your own signals.** "RSI under 30 at a support", "it breaks the resistance on double volume, and there is three times more road up than down",
  "the squeeze lets go within 2 % of a support of the hourly chart". Your agent writes it as one condition with the indicators, shows when it already happened on your coins and over which days it
  looked, and puts it beside any event of a rule: five Alpha wallets bought it, it fell 5 % in an hour, your own signal without zones fired. How near is near is yours to say. A rule cannot start on such a signal by itself yet; your
  agent says so and offers what works now. Skill `own-triggers`, server 0.5.104, plugin 0.4.85.
- **Your rules now see support and resistance.** "Buy $50 after five Alpha wallets, but only if there is at least 10 % of room to the next resistance", "message me when a coin I
  hold falls 5 % in an hour and stands at its support". Your agent sets how close or how much room, a zone or a sloping line, and the chart, from a minute to 4 hours. They are the
  levels of the Levels button, on any coin, and the zones between the ones it draws count too. A level the price has just broken no longer counts as in the way, so a breakout with clear road
  above still buys. The level is asked about once, at the moment of the rule's event: the rule does not wait for the price to come to it. When a rule stays silent, your agent says why: a coin that trades under $50,000 a day has no zones, and one too young has no levels yet. Server 0.5.103, plugin 0.4.84.
- **The crypto market delta now reads BTC, SOL, ETH, HYPE and BNB at their Hyperliquid prices**, the exchange where stocks and AI companies are already read; your rules on it
  stay as they are. Server 0.5.102, plugin 0.4.83.
- **Backtests on Beginner: one a calendar month, up to 1,000 cases.** Counting how often your rule would have fired stays free on every plan, as often as you like, and so does
  trying other filters and exits on the same event and period that day: it is still the same backtest. On paid plans nothing changed: 3 units a case. Server 0.5.101,
  plugin 0.4.82.
- **Your own signals now start a rule by themselves.** "Message me the second RSI on 15 minutes is under 30 on triple volume, on any coin I hold", "buy $20 of any coin on
  Qwerti's lists where the squeeze lets go upwards, if at least 3 Alpha wallets hold it", "sell when the price closes under its trailing line". The chart of every coin the rule
  names is followed live: the message or the trade comes usually within 10 seconds of the moment, or within a minute of the candle's close, whichever your signal needs, and your agent
  says which. One odd trade does not set it off. It costs nothing, and a coin needs no technical analysis for it. Your agent also names the coins that are too young
  for your signal, so silence is never a riddle. Loud signals on 1 minute over every coin can fire hundreds of times an hour: narrow them. Skill `own-triggers`, server 0.5.100, plugin 0.4.81.
- **"My coin fell 5 % in 5 minutes: sell" now catches a sharp fall within seconds.** A rule on a price move used to look at your coins every 15 seconds. Now it
  hears them trade: a sharp move usually fires about 10 seconds after its trade, now and then half a minute, a slow slide in about a minute, as before. It still looks twice, 6 seconds apart, so
  that one odd trade seldom sells your coin. A short dip of several trades counts even if the price came straight back; "stay quiet for a while after a sale" keeps
  a price trembling at your level from selling twice. Your rules stay as they are, and it costs no units. Server 0.5.99, plugin 0.4.80.
- **Test a rule of two or three moments on the past before you switch it on.** "After 5 KOLs pile in, wait for 40 % down, then buy 15 % up from the low": a
  backtest now walks every coin from the crowd to the buy, second by second where it matters, and sells it by your stop and take profit. Your agent
  sees where the plan loses its coins: how many waited, how many fell far enough, how many came back, and how many never did. A coin that was let go is
  counted as neither a win nor a loss, no money was in it. Counting the cases first is free, and the price of a run stays as it was. And a rule that waits for a price within your trading hours no longer
  misses a coin that got there early: if it is still 40 % down when your hours begin, the rule acts then. Server 0.5.98, plugin 0.4.79.
- **Your own signals: one dip is one case.** RSI that trembled at 35 for ten candles was counted almost candle by candle. Now it is one
  case from the first touch until a candle closes above, and your agent names apart how many of them stood when the candle closed: exactly the ones you count on the chart
  yourself; the rest are touches inside a candle. A coin too young for your signal is no longer called "it never happened". And SOL's own chart can be read by your agent
  again: it came back empty. Server 0.5.97, plugin 0.4.78.
- **Your own signals: say any moment on a chart, and Qwerti watches it.** "Tell me when RSI on 15 minutes is under 30 and the volume is three times the usual", "a
  squeeze that lets go upwards", "a bullish engulfing after the money left", "five Alpha bought it, but only if it is not overheated", "top up once a week, only while
  SOL is over its 50-day average". 200 indicators, averages and candle patterns, with volume and earlier candles, go into one trigger, on candles from a minute to a day. Before
  you save it, your agent shows on your coins how often it came, the last five moments with their prices, and how close it is right now. Saved under your name, seen
  by nobody else, it becomes a condition of any rule: a message to Telegram or a trade. Ask your agent what any indicator reads, too. Paid MCP plans: 10 triggers at once on
  Advanced, 50 on Professional. A backtest does not read it yet. Skill `own-triggers`, server 0.5.96, plugin 0.4.77.
- **Buy the dip after the crowd, not the crowd.** "5 KOLs piled in: wait until it is 40 % down from there, and buy once it is 15 % up from its low", "10 to 30 minutes
  after the crowd, when the buyers are back: up 20 % from the low on $20K in 5 minutes". A rule now follows the coin's own trades while it waits and acts when the
  price or the volume you named is there, usually within a minute, on a coin that trades rarely later. Name both sides of it: how far down, how far back up, and by
  when. New is the figure "from the low since then". If a coin does not fire though the price is there, your agent can say what holds it back. Waiting is free, and
  so are the two figures "down from there" and "up from the low"; with volume or liquidity in the step a coin takes 1 to 3 units as a rule,
  more where the price keeps crossing your number while the liquidity is not there. Server 0.5.95, plugin 0.4.76.
- **A rule can now wait for the second moment instead of buying the crowd.** "5 KOLs piled in: do not buy yet. Look in an hour, and if at least 3 of them
  still hold and it is no lower than then, buy $20", "first 4 Alpha get in, then it breaks the level: buy the breakout", "two of my wallets took the
  same coin within an hour", "I bought it and in 30 minutes it has not risen 5 %: sell". You name what comes first, what has to come next on the same coin
  and within what time, up to two steps; the rule buys or sells only at the last one, at the price of that moment. A coin whose moment did not come is
  let go and costs you nothing. Telegram tells the whole story, what came first and what came then, and your agent can say which coins the rule is
  waiting for now and why the others were let go. Waiting is free.
- **"Only if at least 3 Alpha wallets are still in it."** Any rule about a coin can now check how many of the KOLs and Smart Money that bought it in the last 5
  minutes to 24 hours still hold it: beside a breakout, a wallet's buy or your own. Free. Server 0.5.94, plugin 0.4.75.
- **Name any window in a rule: 17 minutes, 40 minutes, 5 hours.** "Three Alpha wallets bought a coin and over $200K traded in it in the last 17 minutes: buy
  $20 of it", "only if it rose 5 % in 2 minutes", "only near the high of the last 90 minutes": volume, trades, buys, sells, price change, the distance from the
  high and a volume surge take any number of minutes, up to a day. Before, you picked from 5 minutes, 1, 4, 12 and 24 hours. A backtest counts your window the
  same way, so you see what it would have done before you switch the rule on. A check still costs 1 unit. Server 0.5.93, plugin 0.4.74.
- **A volume surge now shows on young coins too.** "3 times the usual volume of the hour" never passed on a coin younger than an hour. Now a coin from 10
  minutes old is held to its own life: its last 5 minutes against its usual 5 minutes so far.
- **Crumbs of a sold coin are no position.** When at most 1 % of what was bought is left, and that rest cost under $0.50, the coin no longer gets, or
  keeps, a rule's stop and take profit. Nor does it take a place in the rule: "one coin at a time" now buys the next one. Before, such a rule bought
  nothing more until you sold the crumbs yourself.
- **Your agent tells you more when it sets or deletes a rule.** That a stop you placed yourself is not touched; that "cancel all my orders" takes your single
  sells above the price too; and that a sale the deleted rule had not finished goes no further.
- **Your agent's spending limits take exactly the number you type.** Press Max per trade or Max per day and type: the new number replaces the old
  one. Before, if you pressed in the middle of 100 and typed 5, the limit became $5,100. And `1,5` is now refused instead of becoming $15;
  `1,000` is still $1,000. If you typed a limit lately, look at it once in Settings, Connected agents. Nothing to update.

## 2026-12-24

- **One stop loss now guards the whole coin, whatever you sell on the way.** Bought 100, put a stop on all of it, sold half at a profit: the
  stop sells the 50 that are left when its level comes. Before, it found fewer coins than it was placed for, sold nothing and left you without
  a stop. The same for a take profit, a limit sell and a trailing stop, set by you, your agent or a rule; the order then shows how much it sold.
- **A rule sets take profits in steps beside the stop you placed yourself.** It used to refuse. And your stop for 100 coins counts for the 50 you
  still hold: a rule told to keep your exits puts no second stop over them.
- **Sold the whole coin? Its old stop loss and take profit go by themselves.** They used to stay and could sell the same coin when you bought it
  again. Now a sale of everything in the Terminal, by hand or by your agent, takes them off, and the bell tells you. Limit buys and price alerts
  stay. Server 0.5.91, plugin 0.4.72.
- **The Terminal says why an order did not go through.** A limit order, a stop, a copy or a sale that failed on the chain now names
  its reason ("the price moved past the slippage tolerance") in the bell, in Telegram, in the list of orders and in Copy Trading's
  Activity, where it used to say only that the transaction could not be completed. Your agent reads the same reason in
  `get_notifications` (`stepFailReason`). Nothing to update. Server 0.5.90.
- **Stops and take profits that set themselves on what you hold.** "Whenever I buy by hand, put a stop 15 % under my entry and a take profit at +50 %":
  a rule now hears your own buys in the Terminal and sets the exits up to a minute later, for every coin, so you set it once. "Volume jumped on a
  coin of mine: move my take profit to +30 % from now, leave the stop alone", "crypto fell 3 % in an hour: put a 10 % stop under everything I
  hold": a rule can also move the exits a coin has already. You choose whether they count from what you paid or from the price now, whether exits that
  stand already stay or move, whether your own may be touched at all, and whether a stop may ever go down. No coin ends with less under a stop than it had, and
  when one could not be set (the price is under it already), Telegram tells you which coin. For the first
  minute after a buy the coin has no stop of the rule, and the exits end after 7 days (30 with a trailing stop): your agent tells you both. Server
  0.5.89, plugin 0.4.70.
- **A price rule no longer fires on a single odd trade.**
- **Your rules can now run by the clock.** "Every Monday at 9 in the morning buy 20 USD of SOL", "on Friday at 22:00 close
  everything", "every 4 hours wake my agent": name the hours, the days and the city whose clock they are by, and Qwerti does it at
  that time the whole year, clock changes included, with your agent offline. If our server was down at the hour, the rule runs once when
  it is back; more than 10 minutes late it does not buy, and the message tells you so.
- **A report every morning, in Telegram, with no agent and no units.** Name the hour and what to write: your coins (what rose, what fell,
  the result since you bought, which have no stop or a stop on a part only), what your rules did since the last report, and the orders nearest to their price.
  Qwerti's server writes it by itself. A price it could not read says so and is never counted as zero.
- **A rule that fired and did not trade tells you why in Telegram.** "Nothing was bought: the rule already held as many coins as it
  may", "Nothing was sold: Trading mode is off for the wallet. The rule is paused", "2 coins were not sold: WIF (the price moved too
  fast), ...": no money, a limit of your agent, a pause, each in plain words, so you need not ask your agent.
- **"How did my rules do this week?" now has an answer in dollars.** For every rule and any number of days: how often it fired, what it
  bought and spent, what its closed sales made, the best and the worst, and what it still holds at the price of this minute. Free. Coins
  you sold by hand are counted apart, never added up. Server 0.5.88, plugin 0.4.69.
- **Your rules now watch the coins you hold, without a list.** "Any coin of mine falls 15 % within an hour: tell me", "sell half of it", "the
  developer of a coin of mine sells: get me out", "its chart broke: warn me". The rule follows your trades by itself: a coin you buy in the Terminal is watched
  within a minute, one you sell whole leaves. It works the other way round too: "buy what 5 KOLs buy, but never a coin I already hold", or "only the coins I
  hold". A coin sent to your wallet from outside is not seen. Free, and the coins do not take places on your own technical-analysis list.
- **A rule can fire on a coin's price move.** Up or down by the percent you name, over 5 minutes, 1, 4 or 24 hours, on the coins you hold or on up to 100
  you name, with the price looked at every 15 seconds. It fires once each time the level is crossed, and as the rule is set your agent tells you how
  each coin stands now, so a coin already past the level is no surprise. It cannot be tested on the past yet. Server 0.5.87, plugin 0.4.68.
- **More coins that can be bought but never sold are caught before your money goes in.** On BNB Chain, Base and Robinhood Chain
  every buy Qwerti makes for you (your agent's, a rule's, a copy's, a limit order's) now gets a second check for such coins
  (honeypots). The buy is cancelled before anything is spent, with the reason `token_high_risk`, and your trades stay as fast as they
  were. Your agent tells you why, also when the coin's Safety shows nothing. No check catches all of them, so still look at Safety
  before a large buy. Your sells are never stopped by it. Nothing to update.
- **Ask your agent why a rule is silent, and it answers with figures.** "It heard 214 buys since this morning; the liquidity filter
  turned 171 away, the last one had $38K against your $50K." For every active rule your agent now sees how many events came, how many the
  silence after a firing held back, which filter stopped the rest, and the last five of them with their numbers. When a rule does
  fire, the figures that let it through are in the feed too.
- **Your rules can keep hours.** "Only from 9 in the morning to 11 in the evening, Warsaw time, not on weekends": the rule listens
  then and is silent the rest of the time. Stop losses and take profits of what it bought work around the clock.
- **Your rules can stop buying the same coin twice, and buying too often.** "Not if I already hold it", "each coin once", "at most 3 buys
  an hour and 10 a day": three new limits, all yours to set, none set for you. Your agent may tighten them, only you loosen them. A
  backtest counts them in.
- **A rule that trades no longer hears your own wallets.** Before, a rule on all your tracked wallets with your own Terminal wallet
  among them could take its own buy for a signal. Your agent also has to say which side of a wallet's trades it acts on, buys or sells, and
  cannot save a budget smaller than one buy. A rule you set before today does not get this by itself: it goes on hearing your own
  wallets until its `when` or `do` is changed, and that change asks for the side. To switch it on now, ask your agent to save the
  rule's `do` again. Server 0.5.86, plugin 0.4.67.
- **Say it in your own words: your agent now knows what a rule can do.** "Buy 20 USD when 5 Alpha are in a coin", "if the market
  crashes get me out", "he sells, I sell": your agent finds the parts of a rule that do exactly that, asks in one message for
  the numbers you left out, says the rule back with the money and the way out, offers to count on the past how often it
  happened, and switches it on after your yes. What a rule cannot do (RSI, a clock, the holders of any coin) you hear
  before anything is built, with the nearest thing it can; a wish nothing comes near is written down for us. Every number stays yours. New
  skill `auto-trade` and new tool `get_rule_blocks`, free. The rule and backtest tools also describe themselves much shorter,
  so your agent spends less of every conversation on reading them. Server 0.5.85, plugin 0.4.66.
- **Your rules can now get you out of everything at once.** Tell your agent "if crypto falls 3 % within an hour, sell everything
  you bought and cancel your limit buys", and Qwerti does it by itself, around the clock, also with your agent offline. It works for any
  event a rule can watch, not only the market: a whale's sell, a developer's dump, a stop of yours that filled. You say whose coins (only
  what this agent's rules bought, or the whole wallet), what share of each, and whether to sell on a signal that came late; and which
  limit orders to cancel: this agent's or all of yours, buys, sells or both, and if you want only those close to the price. Orders are
  cancelled before the sales, so nothing buys back what is being sold. Your stop losses stay, and so do the take profits paired with them; a take profit set alone
  is a limit sell and goes with the limit sells. A coin that
  could not be sold holds none of the others, and your agent tells you which one and why. SOL, BNB, ETH, USDC, USDT and USDG are never
  sold; coins marked as spam or scam stay only when you name the whole wallet. Needs Auto trading on for the key.
  Server 0.5.84, plugin 0.4.65.
- **Your rules can now watch the whole market.** Tell your agent "if crypto falls 3 % within an hour, buy 50 USD of SOL" or
  "buy what Whale 1 buys, but only while the market is not falling". Qwerti counts the market delta: the average price change of
  crypto (BTC, SOL, ETH, HYPE, BNB), of the stock market (S&P 500 and NASDAQ-100) or of 10 AI companies (Anthropic, Nvidia, AMD,
  Broadcom, TSMC, Cerebras, Micron, CoreWeave, Nebius, Palantir) over any window from 5 minutes to 24 hours, from prices read
  every 15 seconds. Beside it stands how many of them fell, so two falling companies do not pass for a falling market. A rule can
  fire when the delta crosses your level, once a crossing, and buy or sell the coin you name; any other rule can take it as a
  condition. It costs no units, and both can be backtested. `get_market_delta` tells the figure now. Mind the hours: stocks and AI
  trade around the clock, but over a weekend the exchange holds the S&P 500 within about 4 % of Friday's close and the NASDAQ-100
  within about 7 %. Server 0.5.83, plugin 0.4.64.
- **Some stock tokens can't be bought from some countries.** The companies that issue tokenized stocks (xStocks, Ondo,
  PreStocks, Robinhood) close them to people in certain countries, the United States among them. If you last signed in from
  such a country, your agent's buy, limit buy or copy of such a token is refused with a clear reason
  (`country_restricted`) and nothing is spent. Selling one you already hold works, and no other token is affected.
  Nothing to update.

## 2026-12-23

- **Your agent now hears when a trade rolled back because of slippage.** On Base, BNB Chain and Robinhood Chain a trade
  that was sent and came back because the price had moved past your slippage used to say only that it failed. Now it says
  so, in words to pass on and as `failReason: slippage-exceeded`, and your agent can offer you a repeat with a larger
  slippage instead of guessing. `onchain-reverted` now means another reason, or a route that gave none. Nothing to update.
- **A long backtest is not lost to a restart.** If our server restarts or its database is busy while a backtest counts its
  cases or runs, it goes on by itself from what it had saved, and your agent can say how many days of the period are counted.
  On Beginner, trying another stop on the same event and dates the same day is still the same one of your 3 free backtests.
  Three figures got more honest: a buy nobody could have made (from an emptied pool, or one too small for the sum, by the same
  slippage a live order has) is not counted, and the list of trades shows the very buys the report counts. And what a
  trade loses to the size of the pool now matches real quotes (before, it came out about twice as much), and a coin still on its
  launchpad's curve pays that launchpad's own fee. Reports of version 3 are not compared with earlier ones.
  Server 0.5.82, plugin 0.4.63.
- **Backtest a rule before it gets your money.** Tell your agent an idea ("buy 20 USD when 5 Alpha wallets buy one token
  within 15 minutes and it breaks its high, stop 30 %, take profit 50 %") and it plays the rule on the past: every time
  it happened since 20 September 2026, not a sample. First it counts, for free: how often it happened, what is left after
  each filter, and what the full test costs. On your yes every case is bought a few seconds after its event and sold by
  your exits, at the prices of those minutes, with slippage by the size of the pool, fees and the token's own tax. The
  report says what it made or lost, whether one lucky token did it all, the worst losing run, how much money you would
  have needed at once, and what could not be checked; up to five ways to sell stand side by side. What you tested is set
  as a live rule with the same words. Price: 3 units a case; on Beginner no units, 3 backtests a month. A token too old or
  too young for your filters makes no case and costs nothing. Three new tools
  (`backtest_rule`, `run_backtest`, `get_backtest`) and the skill `backtest`. The past is not a promise. Server 0.5.81,
  plugin 0.4.62.
- **Two new filters for event rules, and "any one of these".** A rule can now ask how the token trades at that very
  moment: how far its price is from the highest price of the last hour, 4 hours or day (0 and above = a breakout), and
  how many times the last 5 minutes beat its usual volume. And filters can stand in a group where one is enough:
  "liquidity from 50 000 USD, and a breakout or a volume three times the usual". The numbers are yours, the agent asks. A
  check costs 1 unit, as before. On a token younger than the window you name the two are not measured and the rule stays
  silent. Also: when no migrated coins reach us, your agent now says so as it sets a rule on them. And a
  misspelled setting inside a rule's filters or its buy is now refused with the right names. Before, it was dropped
  without a word: a buy sent with `stopLoss` instead of `stopLossPercent` was saved with no stop. Server 0.5.80,
  plugin 0.4.61.
- **New event: a coin migrated off its launchpad.** Your agent can set a rule on coins the moment they leave Pump.fun,
  Bonk, Four.Meme and other launchpads for an open pool, and tell you or buy by itself. Filters, each optional, with your
  own numbers: chain, launchpad, age, market cap, volume, liquidity, holders, the top 10, the developer, snipers,
  bundlers and insiders, whether the coin has X, a website or Telegram. They cost no units. A coin whose
  figure was not measured is passed over, and `list_event_rules` shows how many were. Good to know: these figures are true at the migration only, and on some
  launchpads the creator can empty the pool at any moment, faster than a stop loss sells. Checked live on Solana and on
  one BNB Chain coin; Base and Robinhood Chain are connected and not yet seen live. Server 0.5.79, plugin 0.4.60.
- **A stop loss that moves by itself.** Until now a stop stayed where it was put unless your agent woke up and moved it.
  Now Qwerti's server does it around the clock, with your computer off:
  - trailing stop: it follows the price up and sells once the price falls your percent from its high; you may have it
    start only after a rise you name;
  - break-even: after your rise over the entry the stop moves to the entry price;
  - exit by time: what is left is sold after your number of minutes, up to 30 days, also when you sold a part by hand
    before.
  They go with a buy, a limit buy, a position you already hold and the buy of an event rule, a ladder of take profits
  included. Every number is yours: the agent asks and fills in nothing. Such orders live 30 days instead of 7. Good to
  know: the server reads the price about once a minute and wants two trades to confirm a high, so on a coin that lives
  for minutes the high is caught late and the sale comes lower. A trailing stop does not save you from a creator who
  pulls the liquidity: the price then falls between two trades. Your agent sees them as `trailingStop`,
  `breakEvenAtPercent` and `exitAfterMinutes`, and their state as `smartExits` in `list_orders`. Server 0.5.78, plugin
  0.4.59.
- **A rule that cannot buy anyway no longer uses your units.** With its budget used up, its day's loss or open positions
  reached or its losing sells in a row, a rule with a minimum liquidity or market cap used to check the token and use a
  unit for every event. Now it uses none until it can buy again. A rule that also
  filters by the token itself (liquidity, market cap, age or trading) still uses 1 unit for every event it checks, budget
  used up or not: the filter decides whether the rule fires at all. The AI Trading page says "From 0 units" for setting and
  changing a rule, what uses units, and what happens when none are left. The wake script's log now calls a run's cost
  Claude Code's estimate: on a subscription it is not money charged. Server 0.5.77, plugin 0.4.58.
- **Event rules: what uses your daily units, all of it.** Until now only filters on the token itself used units. Two more
  things do now:
  - a minimum liquidity or market cap in a rule's protection: 1 unit for each event whose token is checked, and still 1
    when the rule has filters on the token too;
  - a rule on a developer's sales: 1 unit for each new token when you set the rule or add tokens to it. A developer
    Qwerti found in the last 24 hours is free, and so is every firing.
  Everything else about rules stays free. When the day's units run out, a rule whose only check is the
  minimum keeps telling you about events but buys nothing until the norm starts over (`daily_units_used_up`); a rule on
  developers that needs more units than you have left is not saved and takes none. `create_event_rule` and
  `update_event_rule` say how many units they took. Server 0.5.76, plugin 0.4.57.

## 2026-12-22

- **A rule that sells everything now sells everything.** On coins with 18 decimals (BNB Chain, Base, Robinhood Chain)
  a sale of all a rule had bought could be refused with `insufficient_balance` over a rounding difference far below a
  cent, and the coin stayed in the wallet. The same went for `sell_token` with the exact amount a buy received. Both
  now sell it the way a 100 % sale does (a crumb far below a cent stays in the wallet); an amount the wallet really
  does not hold is still refused. A copy you sold yourself down to such a difference now closes, with its stop, and a
  rule's take profit or stop left with no more than that is taken off. Server 0.5.75.
- **A token you just put under technical analysis is said to wait its turn.** The answer used to say that the analysis
  takes no new token, even when there was room. Waiting tokens are taken every 5 minutes, in the order they were added,
  while there is room. Server 0.5.75.
- **The wake script no longer loads your other MCP servers into a run.** Of the servers set up in your Claude Code a
  run connects only Qwerti, and it tells Claude Code not to load your claude.ai connectors. The key comes from
  `QWERTI_API_KEY`: it is not on the command line, in a file or in the log, and a key with a space or a line break
  inside is refused at the start. A run also loads a Qwerti tool's full text only when it needs the tool, so its first
  request is about 6 to 11 times smaller. `model` in `wake.json` sets the model of the runs; without it they use your
  Claude Code's default. If you already use the script, copy the new `qwerti-wake.mjs` over the old one. Plugin
  0.4.56.
- **The wake script no longer asks for a limit in dollars.** `maxBudgetUsd` in `wake.json` is optional now: the runs
  use the model set in your Claude Code and spend your subscription limits or your API money, and `runsPer24h` is what
  holds that down. If you pay by the API you can still set it; Claude Code checks it after an answer arrives, so a run
  can end above it (a live run on 22 December 2026 with "0.20" cost 1.02 USD). Plugin 0.4.56.
- **One rule can place a whole ladder of take profits and stops.** "After the buy, four take profits in equal parts every
  10 %, and the same with stops": give the rule's `buy` up to 10 take profits and up to 10 stop losses, each with its own
  share of the position. The nearest take profit is paired with the farthest stop, so after each take profit the coins
  left keep their nearer stops. From the moment of the buy the whole position stands under your nearest stop, and the
  ladder takes its place usually within seconds. Every number is yours. The stops of one position now count as one losing
  sale, so a ladder does not pause a rule that stops after two. Server 0.5.74, plugin 0.4.55.
- **A rule on many tokens' developers says when it needs one more try.** Setting a "the developer sold" rule on many tokens
  Qwerti has not seen before can take longer than one call: your agent is then told to send the same call again, and only
  the developers not found yet are looked up. A known token's developer is found at once. Server 0.5.73, plugin 0.4.54.
- **Checking a token inside an event rule now costs 1 unit.** A rule that looks at the token itself before it fires (its
  liquidity, market cap, age, volume, trades or price change) uses 1 unit of your daily norm for each event it checks,
  the same as asking for the token's info. Every other rule stays free. If the day's units run out, such a rule waits,
  your agent's paid tools stop too, and both go on when your day starts over; your agent sees how many events it missed. `get_usage`
  shows what your rules spent. A rule on every signal can use the free plan's 500 units in under
  half an hour, one on all Alpha wallets in about an hour and a half: narrow it to chosen tokens or wallets. Server 0.5.71, plugin 0.4.52.
- **You set how many times a day the wake script may start your agent.** `runsPer24h` in `wake.json` is now required
  (1 to 1000), like `trading`: the script has no number of its own and does not start without it. Each run spends your
  model subscription or API money, and your agent says so before saving it. Plugin 0.4.51.
- **Your agent can read a token's chart levels and put any token under Qwerti's technical analysis.** `get_token_zones`
  gives a token's zone map and possible supports, `get_token_signals` its signals and support moments over a window
  (both 0 units). `update_ta_tokens` puts any token of the four chains under the analysis (1 unit a call plus 5 for each
  new token; while the analysis takes no new token it waits in a queue; a token unused for 7 days leaves the list), and
  `get_ta_tokens` shows the list. A chart rule with `myTaTokens: true` follows the tokens on that list, and a chart rule
  on a token nobody analyses says so when you set it. Server 0.5.70, plugin 0.4.50.
- **Your agent can act on a rule with nobody at the chat.** The new `event-wake` skill gives you a small script for
  your computer or server: it checks your rules' feed (no units) and starts your own agent with what fired, one run at
  a time. You choose what the agent does and whether it may trade (`trading` "on" or "off", no default). A run works
  in `qwerti-agent/` only, uses the Qwerti tools its `trading` allows, writes only your journal and cannot change your
  webhook, as long as your own Claude Code settings allow nothing more. Its timings and caps are listed in the skill
  and may change. Plugin 0.4.49.
- **An event rule can check the token itself before it fires.** `onlyIf` now takes the token's liquidity, its market cap
  now, its age, and over the last 5 minutes to 24 hours its volume, trades, buys, sells and price change: "wake me when
  3 Alpha wallets bought a token, but only if its liquidity is at least $50,000 and it is older than a day". Every
  number is yours; nothing is filled in. A figure we could not measure never passes, so the rule stays silent rather
  than wake you on a token nobody measured. An event turned away stays turned away, even if the token changes a minute
  later, and uses up neither the rule's hourly limit nor its quiet time. Server 0.5.69, plugin 0.4.48.
- **An event rule can buy and sell by itself.** `create_event_rule` and `update_event_rule` take a trade in `do`:
  `buy` (USD for each buy, optional take profit and stop loss) or `sell` (the share to sell). The rule trades at the
  market the moment its event comes, around the clock, as your key: inside its max per trade and max per day, with
  Auto trading on. Nothing is filled in for you. For a sale you choose what it sells (only what the agent's rules
  bought, or the whole holding of that coin in the wallet) and what to do with a sell signal that reached us more than
  2 minutes late (sell anyway, or skip and tell you); your agent asks, never picks. A late event never buys, and a
  warning signal never buys.
- **A rule's own limits now hold its buys.** Chains, minimum liquidity and market cap, a budget for open positions, the
  most you accept to lose on closed sales in 24 hours, open positions at once, a ceiling on the entry price above the
  event's price: each is checked before every buy, and a buy that fails one is not made and says why in `get_events`.
  A figure we could not measure counts as a refusal, never as "fine". Sells are never held back.
- **Pause after losing sales in a row, with your choice of how it ends.** Set the count and choose: the rule waits for
  you to resume it, or rests the hours you name (1 to 168) and goes on by itself. The agent's key never lifts this
  pause. There is no rules screen in the Terminal yet, so "waits for you" is lifted through the Terminal's API for now.
- **Coins you sell by hand are taken off the rule's count within about a minute,** and their cost returns to the
  rule's budget.
- **A rule's sale never reaches past what the agent bought.** With "only what the agent's rules bought", two sell
  signals seconds apart share those coins: the second sells its share of what the first left, never your own coins.
  Just before each such sale the rule looks at those coins again: what their stop loss, their take profit or you sold
  in the meantime is not sold a second time.
- **Pausing or deleting a rule stops its trades at once.** A trade already queued for that rule is not sent, and
  `get_events` says why. That holds for a rule already paused at its hourly limit too: your pause takes over, and a
  rule resting after losing sales no longer goes on by itself once paused.
- **A stop loss never disappears silently.** When every coin of a rule's buy is sold, its leftover take profit and stop
  loss are taken off; you get the same notice as for any cancel by your agent, also when the agent's key was revoked
  or Stop agent is on.
- **Rule trades start switched off.** Until they are switched on for the server, a trading rule does everything but
  the trade: `get_events` shows `would_buy` or `would_sell` with the figures it decided on, and no order is placed.
  Switched off again, a trade already queued is not sent either (`rule_trades_off`).
  Server 0.5.68, plugin 0.4.47.
- **A developer who sells what he kept after "sold all" sends one more "sold all".** With `only: "all"` the rule fires
  on each sell that leaves 1 % or less of what he held just before it, so selling that remainder later fires it again;
  a sell of a holding worth under $0.50 never does. The texts promised one; now they say it.
- **Re-sending a rule's limit no longer resets its skip count.** When your agent adds a coin to a rule and sends the same
  hourly limit again, `limitSkipped` keeps counting and the "rule at its limit" bell does not ring again.
- **One coin the data source fails on no longer costs the others.** In a `dev_sold` rule of many coins, a failure on one
  coin's developer lookup affects that coin only.
- **A `skip` rule never pauses, and a skipped event never arrives late.** With `atLimit: skip` the rule keeps going at
  its own limit and at 300 alike; each event over the limit is skipped once, counted once, and never sent later, while an
  event that fits the hour always goes out. `list_event_rules` shows `limitSkipped` as one number.
- **"The developer sold everything" = 1 % or less left.** The extra "what is left is worth under $0.50" condition is gone,
  so a developer who sold 99.5 % of a large holding is caught; a rule now takes up to 100 tokens.
- **One more coin or wallet goes into an existing rule.** With 20 rules a key, the agent adds a token or wallet to the
  list of a rule you already have instead of setting a new one.
- **Zone prices in the bell and Telegram read in full.** The two bounds of a narrow zone no longer print as one number,
  and a cheap coin's price no longer prints as an exponent.
- **A webhook name that points inside counts toward switching the address off,** as any event that never arrived.
  Server 0.5.65, plugin 0.4.45.
- **Event rules: your own cap on events an hour, if you want one.** `create_event_rule` and `update_event_rule` take two
  optional fields. `maxFiringsPerHour` is your limit, 1 to 300 in any hour; `atLimit` is what happens at it: `pause` (the
  rule stops until you resume it) or `skip` (the rule keeps going, the events over the limit in the last hour are not
  sent, and sending picks up by itself as the hour moves on; `list_event_rules` shows how many were skipped). Leave both
  out and nothing changes: 300 events within an hour pause the rule. The agent sets them only when you ask to limit a rule.
- **A loud chart rule: the agent offers to narrow it first.** A support-zone rule on every token got 300 events in
  48 minutes in a test and paused itself. Before setting a chart rule on every token, the agent now offers to narrow it
  to your own tokens, and asks whether you want an hourly limit.
- **Support-zone events say which zone.** A token can have several possible supports at once. Every
  `candidate_zone_event` now carries the zone's id, its scale (local, long, global) and its price band, so two touches on
  one candle no longer read as twins.
- **One chart moment, one event.** A dip bought back at support used to fire twice at the same second when the price sat
  on both a map support and a possible support. It fires once now.
- **A developer's holding when the rule is set: with the time it was read.** The `dev_sold` answer says the minute it read
  the chain, and that `get_token_info`'s developer share comes from a data source and can lag by minutes; when the chain
  did not answer in time it says "not measured" instead of saying nothing.
- **Webhook addresses on your own computer: said up front.** Qwerti sends from the internet and cannot reach your
  computer. `set_event_webhook` now tells the agent so before it tries: no `localhost`, private IP address or name inside a
  private network; a public https address works (for a test from your computer, a tunnel service gives one). A name that
  points into a private network is refused when it is set, with the same explanation, not at the first event. Server
  0.5.64, plugin 0.4.44.

## 2026-12-21

- **Possible supports no longer fire on old news after a token comes back.** A `candidate_zone_event` rule used to hear
  `touch`, `entry` or `at_risk` on the first candles of a token the chart engine took back after a break, for a support the
  price already sat in. Qwerti now keeps what it knew about the token's supports while it is away and reads the candles it
  missed when it comes back, so the rule hears only what happens from then on. Only a token seen for the first time, a new timeframe of its chart as the token ages, or
  back after a break longer than its chart's window (8 hours on 1m up to 60 days on 4H), may still do it. Server 0.5.63,
  plugin 0.4.43.
- **Event rules: hear the moment a token's developer sells it.** A new kind for `create_event_rule`: `dev_sold`
  with up to 10 tokens. Each sell of a token by its developer fires seconds after it reaches Qwerti, with how much he sold
  and what he still holds right after that sell, read on chain in the token's smallest units (and as a share of supply);
  with `only: "all"` only the sell after which he holds next to nothing (1 % of what he held or less, worth under $0.50),
  not again on the leftover dust, plus any sell whose holding could not be read, saying so. His wallets are looked up when the rule is set and shown in the rule; a token whose developer is
  not known is refused, and the answer says when he holds none now (the rule then waits for him to buy again). Tokens he
  moves to another wallet without selling are not seen. Server 0.5.62, plugin 0.4.42.
- **Rules on the chart: a signal or a possible support, the moment it happens.** `create_event_rule` takes two more
  kinds. `signal_trigger` fires on a signal of Qwerti's chart engine on the tokens you name, or on every token it
  follows: a buying surge, a breakout (up to three firings, from the first attempt to the breakout that held), a dip
  bought back at support, a failed breakout as a warning, and more; `timeframes` keeps only the charts you want.
  `candidate_zone_event` fires on the moments of a possible support: found, touched, entered, at risk, broken, became
  a zone. Each signal comes with the words to tell you and, once Qwerti's chart engine has named the token, its
  ticker; the feed, Telegram and your webhook say the same words.
  A token the chart engine does not follow fires nothing, and a rule on every token with a frequent signal is paused
  within the hour: name your tokens. A filter by trade size or market cap on these kinds, or on your own orders, is now
  refused instead of keeping the rule silent. Server 0.5.61, plugin 0.4.41.
- **Limits a rule's trades will keep, and a pause for one key.** `create_event_rule` and `update_event_rule` take
  `protection`: the smallest liquidity and market cap a token must have, the chains, how many positions at once, the
  rule's budget (what is left counts the result of its closed sales), the most it may lose in a day on closed sales,
  a stop after so many losing sales in a row, and how far above the wallet's price it may buy. Each is optional and
  only what the person names is set. Your agent may tighten them, and bring a rule's end nearer, but never loosen them
  or move the end later: only the account owner does that. Rules do not trade yet, so for now each firing of a wallet's
  buy in `get_events` shows `protectionCheck`, what the chain and the two minimums would have said about its token; a
  token whose liquidity or market cap is not known counts as not measured, never as too small. The account owner can
  also pause one key and resume it later: the key's waiting buys are cancelled when the pause begins and do not come
  back, its buys, buy orders and moves of a waiting buy are refused `key_paused`, its copy rules copy no buy (they still read active in `list_copy_rules`) and its
  event rules stay quiet, while its sells, stop losses, take profits and cancels keep working; `list_event_rules` and
  `get_usage` show since when. Server 0.5.60, plugin 0.4.40.
- **Event rules: tell Qwerti once what to watch, and hear it the moment it happens.** Seven new tools. With
  `create_event_rule` your agent picks what to watch: the trades of wallets you name or of your whole Tracker (only buys
  or sells, a size or market cap range, chains or tokens), Alpha wallets piling into one token (say 10 KOLs who bought
  it within the hour and still hold), or your own orders and alerts (a stop filled, an alert reached). Qwerti's server
  watches around the clock, with the agent offline, and each firing lands within seconds in a feed the agent reads with
  `get_events` (50 a page, only what is new since the last read), and where the rule says: your Qwerti Telegram bot, or
  your own server through a signed webhook (`set_event_webhook`: an HTTPS POST, tried again for 81 minutes when the
  server is down), also straight into a Claude Code routine or a Cursor automation. An event that reached Qwerti more
  than 2 minutes late says so. `list_event_rules`, `update_event_rule` (pause, resume, change) and `delete_event_rule`
  manage them; a key changes only the rules it set. The seven cost 0 units of the daily norm. Server 0.5.59, plugin 0.4.39.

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
  usage beside the rules of the limits:
  today's units against your plan's day and when it resets, or the units of the last 7 or 30 days, split by tool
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
  its stop loss on the whole amount, and that stop could later sell coins you bought yourself.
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
