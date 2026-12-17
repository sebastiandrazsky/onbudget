# Limitations

## One request can pass the budget

The API cannot cap what one request costs, and a request can cost more than any before it. Usually that is the first request after a long idle period, which re-reads the whole conversation at the cache-write price. That request overruns the budget and can skip the CRITICAL tier; the plugin stops at the next one with the real figure. A compaction's own request is sent by Claude Code and is not checked, though its cost is counted.

## Claude Code's own requests are counted, never stopped

In a terminal session Claude Code makes a request of its own when a turn ends, to suggest your next prompt. It does not pass through the hook the plugin refuses requests on, so the spend can end a few cents past the budget. In a test on Claude Code 2.1.289, a $0.07 budget stopped at $0.069 finished at $0.115. `CLAUDE_CODE_ENABLE_PROMPT_SUGGESTION=false` removes that request. Headless runs do not make it.

## A small budget gives little warning

A budget that fits only a few requests leaves little room for the meter to warn. In live terminal sessions on 2026-10-21 (Claude Code 2.1.304, Claude Opus 5.5), the first request of a session cost about $0.03 to $0.07 and the next up to three times as much. Before any request has been priced the reserve is $0.05, so at $0.12 a first request of $0.065 left no room for a second, and the meter had no request at CRITICAL to show. If Claude is to see the stop coming, give a task room for several of its dearest requests.

## It lands early

The meter makes the model wrap up before the stop, so part of the budget usually goes unspent: 19 to 25% in the second round's three onbudget runs, which all ended at LOW. Under a budget counted in points the meter turns CRITICAL with two points left, which is a large share of a small weekly budget.

## The stop falls between requests

The plugin can refuse a request. It cannot choose a good moment in the work. If the model does not wrap up in time, the stop can land in the middle of an edit. Parallel subagents make the stop come early, because each request in flight holds back a reserve. In the evaluation the real model never started a subagent under onbudget, so the accounting for requests in flight is tested with a scripted model running two subagents side by side in a real Claude Code process.

## Window readings

Window readings are whole points for the whole account. Your other sessions move the same readings. If they are busy between two readings they can move them by more than the point onbudget keeps back, and then Claude Code's own limit can still end the task first.

On the account onbudget was built on, a 5-hour point was worth about $0.81 to $0.95 of list-price usage, so a `5h` budget, or the 5-hour limit under any budget, is known to within about a dollar there. A weekly point was worth at least $8.50: the first round's $59.49 of evaluation spend moved the weekly reading 6 whole points, so fewer than 7 true points. An upper bound needs a span in which nothing else used the account, which the evaluation did not have. A weekly budget in points is therefore good to about a point, at least $8.50 there.

The rate onbudget learns for the weekly window stood at $3.24 to $3.49. It had seen the window move only 4 points in 19 sessions, so its allowance for rounding halves the raw $6.49, and other sessions' movement is counted against each session's own spend. That is why weekly budgets count points unless you set `usdPerPointWeek`. The learned weekly rate is still used for the weekly limit under dollar and 5-hour budgets, where it errs toward stopping early. A 5-hour percentage budget converted with a learned rate buys somewhat less than its nominal share, because the rate errs low on purpose.

## Model-specific limits are not seen

Some plans also limit individual models. Claude Code's mods API reports only the 5-hour and weekly windows and a gateway's spend limit. The per-model figures exist only on an undocumented endpoint that needs the session's credential and a network call, and onbudget makes neither. A model-specific limit can end a task without onbudget seeing it coming.

## The hooks worker

Installed mods share one worker thread. While it restarts, Claude Code refuses the calls a mod's guard hook would have seen, rather than let them past (changelog, 2.1.292 and 2.1.295). If the worker crashes and Claude Code traces the crash to one mod, it unloads that mod. After three crashes it cannot trace, it unloads every installed mod until `/reload-plugins` or a new session (Claude Code docs, "Troubleshoot mods"). With onbudget unloaded there is no budget; the transcript says which mod was unloaded.

## Effort defaults differ by model

Claude Code's default effort is medium on Opus, Sonnet and Haiku 5.5, so the cap changes nothing there unless you raised it. On Fable 5.1 the default is high and the cap applies. The effortless plugin reports that changing effort in the middle of a conversation rewrote most of the prompt cache on Fable 5.1 and older Opus models (not verified here). Setting a budget in a long Fable conversation may therefore cost one cache rewrite; the `effort` option `keep` avoids it.

## Another plugin can override the effort cap

effortless (HeyCubit/effortless) also sets each request's effort. Claude Code orders plugins only by their manifests' dependencies, so which one wins depends on the order they load in. When a request goes out above the cap, onbudget names the plugin once, logs every such request, and shows it in `/onbudget`. The stop is unaffected, because it reads the ledger.

## One countdown can show after a resume

In the first request of a resumed session, a new countdown cannot be told from the ones already sent, so it is kept.

## What the evaluation covered

One model (Claude Opus 5.5; one plain run's subagents ran on Claude Sonnet 5.5) and one kind of task (bug fixes in Python libraries with test suites), on macOS. Windows, the VS Code, desktop and mobile surfaces, other models, teammates and workflow agents have not been tested. Linux is tested only by the test suites. No evaluated run used a weekly budget.

## Completion claims are Claude's

The plugin measures spend. It does not check whether the work is right. The protocol asks Claude to verify before claiming and to say what it did not verify, and the STATUS line can still be wrong. In the first round (Claude Code 2.1.289) one of 42 claims made under onbudget was wrong, a task reported complete with 47 of its 48 hidden tests passing. In the second (2.1.304) none of 21 was.

## Dollar figures are list prices

On a subscription you are not billed these dollars. They are the unit Claude Code's ledger counts in.
