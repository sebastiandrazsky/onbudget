# How onbudget works

## What it guarantees

The stop comes before the request. onbudget sits on Claude Code's model-request hook. When the spend so far, plus what the dearest request of the task has cost, would reach the budget, the plugin answers the next request with a notice and the request never reaches the API. Requests already running are not cancelled, and each one holds back its own reserve.

There are two documented ways past the budget. One request can cost more than any before it, because nothing can price a request before it is sent. And Claude Code makes requests of its own that do not pass through that hook: the next-prompt suggestion between turns, and a compaction. Both are counted, and [limitations.md](limitations.md) describes both.

Dollars are list-price dollars as `/cost` counts them, read from Claude Code's own ledger, subagents included. onbudget does no pricing of its own.

Window budgets are in whole points of the window, for the whole account, as Claude Code reports them. `10% 5h` is ten points of the 5-hour window: the percentage is of the whole window, so it does not shrink as the window fills. `5h` is what the 5-hour window has left below 99% when you set the budget. A weekly budget (`week`, `N% week`) is counted in the weekly window's own points unless you set `usdPerPointWeek`, and is good to about a point.

Every budget is also bounded by what the account has left. While a budget is open, both windows count as limits. onbudget stops short of either one with its own notice (at 99%, or about 97% when it counts the window's points), before Claude Code's limit message would end the session in the middle of a request.

It lands early. The model reads where the stop is and wraps up before it. In the second round of the evaluation the three onbudget runs ended by themselves at tier LOW with 19 to 25% of the budget unspent.

With no budget set, onbudget adds nothing to Claude's context and changes no request.

## The ledger

Spend is the growth of the session's own cost ledger since the budget was set. Each request is charged the ledger's growth since the previous request completed, and no more than its growth since the request was sent. A request is therefore not charged for the ones that ran beside it, or for what was spent between requests. Two requests that finish at the same instant cannot be told apart: the first to read the ledger is charged both, the total stays exact, and the reserve errs high.

## The stop

A request cannot be priced before it is sent, so the plugin holds back what the dearest request so far has cost. It refuses a request when

```
spent + reserve × (requests in flight + 1) ≥ budget
```

A window of the account is a limit of the same shape. With a rate, the window's room is converted into the task's dollars from the reading that came with the latest answer. Without one, each request is reckoned to move the window by a point, or by the largest step seen between two readings.

## The meter

Claude is told the budget once, with the task, and shown the meter after every tool result. The tier is HIGH from 70% left, MEDIUM from 30% and LOW from 10%. Below that it is CRITICAL, and also when two requests' worth or less is left at the cost of the dearest so far (two points, for a budget counted in points). Claude has therefore read CRITICAL at least twice before a request can be refused, on one condition: requests go one at a time, and none costs more than the dearest before it.

At small budgets that condition often fails. In the acceptance of 2026-10-21, the three live runs that came near the stop ($0.12, $0.15 and $0.25, on Claude Code 2.1.304 with Claude Opus 5.5) each read CRITICAL once, because a request cost more than any before it. None passed its budget.

The protocol asks Claude to stop adding scope at LOW and to leave the tree in its best verified state at CRITICAL. It asks Claude to verify before it claims anything, and to end with what is complete, what is unfinished and what was not verified. After a compaction the protocol is sent again.

## The status line

The status line is for you. Claude reads the meter, never this line. Claude Code cuts a plugin's status line at the terminal's width: after `onbudget: ` it shows the width less 17 characters, which is 63 in an 80-column terminal (measured on 2.1.304 and 2.1.306). onbudget's line is at most 60 characters, so it shows whole from 77 columns. Its fields come in order of importance (the tier, what is left before the stop, the budget, and the account limit when one is closer), so in a narrower terminal the budget is cut first.

## Claude Code's countdown

While a budget is open, onbudget leaves Claude Code's `<total_tokens>` countdown out of new requests, because that figure is not the task's budget. The removal is partial: the copy in the system prompt stays. Its effect on the model was never measured.

An attachment already sent keeps the answer it was sent with, and a resumed session gets the same answers again, so the prompt cache's prefix does not change. A countdown under a million tokens could be a budget you set yourself, and is kept. So is any countdown when `CLAUDE_CODE_TOTAL_TOKENS_REMINDER` is set.

## Effort

Each request's effort is lowered to the cap and never raised. Nothing in your settings is changed, so there is nothing to restore.

## What it reads, writes and changes

[PRIVACY.md](../PRIVACY.md) says the same as a privacy statement, and adds what the event log records.

`claude plugin validate --strict .claude-plugin/plugin.json` lists every engine call the plugin can make:

```
./register.ts calls: $.clock.after (via submitLater), $.clock.now, $.command.register, $.env.get (via load), $.fs.exists (via log), $.fs.write (via log), $.prompt.submit (via submitLater), $.session.id, $.session.model (via calModel, rateFor), $.session.usage, $.session.version, $.store.delete, $.store.get (via calModel, load, otherRecords, prune, startReadings), $.store.keys (via otherRecords, prune), $.store.set, $.ui.log (via say), $.ui.status (via showStatus)
./register.ts env writes: nothing
./register.ts env reads: CLAUDE_CODE_TOTAL_TOKENS_REMINDER, ONBUDGET, ONBUDGET_LOG
```

### What it reads

- The session's cost ledger and the usage-window readings Claude Code reports, the session's id and model, Claude Code's version, and its own store.
- Three environment variables. None is a secret, and none holds a credential:
  - `ONBUDGET`: a budget for the first prompt of a headless run (`ONBUDGET='$3' claude -p "..."`). A budget for one run is not something to save as a setting, so it stays a variable.
  - `ONBUDGET_LOG`: `1` turns on the event log (below); off when unset, and any other value leaves it off.
  - `CLAUDE_CODE_TOTAL_TOKENS_REMINDER`: Claude Code's own setting, read only to respect it. When you have set it, onbudget keeps Claude Code's token countdown in requests instead of leaving it out.

The effort cap and the dollars per point are options (see [Configuration](usage.md#configuration)), not variables.

### What it writes

Its store is one JSON file under your Claude config directory, `plugins/store/onbudget_*.json`. It holds:

- the budget of each session that has one, with the first line of its task (at most 120 characters, shown by `/onbudget`);
- calibration records (dollars spent and points moved per session, window and model, nothing else);
- the newest reading of each window, with its reset time;
- per budgeted session, which countdowns it left out, with the day it last went through other sessions' records.

Records older than 30 days are deleted when a session starts: calibration records at every start, other sessions' budgets and flags at the first start of each day.

The event log is off by default. With `ONBUDGET_LOG=1` it is one JSON-lines file in the plugin's own folder, `log/events.jsonl`, continued in `log/events.1.jsonl`, `log/events.2.jsonl`, ... every 200 rows. Each Claude Code process that logs starts it again. The path is fixed in the code: no variable or setting can point it anywhere else. It stays until you delete it.

The rest is display only: the status line under the prompt, and lines in the transcript that Claude does not read. Those are the line under Claude's STATUS line, the note when another plugin raises the effort, and the answers to `/onbudget`.

It writes nothing else: no build, start-up, settings or instructions file, and nothing in your project.

### What it adds to the prompts it submits

<!-- readme.py: prompts -->
The plugin adds these texts only while a budget is set. `tests/e2e/readme.py` renders them from the plugin's code and checks them on every run; `<...>` marks what varies.

`/onbudget <budget> <task>` (or `ONBUDGET` in a headless run) submits your task as your own prompt, followed by a blank line and the protocol below. `<budget>` is the budget as `/onbudget` states it, such as `$3.00`, `$2.40 (3% of the 5-hour usage window)` or `81 points of the weekly usage window (what it had left)`.

```
<task>

You have a hard usage budget of <budget> for this task. It is enforced: once it is spent, further requests are refused and unfinished work stays unfinished.
Work economically and finish completely.

* Deliver a result that meets every stated requirement, and nothing the requirements do not need.
* Explore only as far as the requirements need. No subagents unless you are blocked.
* Choose the simplest implementation that meets the requirements.
* Verifying the result is part of the task. Before you finish, run the tests or checks that cover what you changed and fix what fails. Do not skip verification to save budget: if the budget cannot cover everything, do fewer things and verify the ones you do.
* Do not say the work is done unless the checks you ran pass. Do not stop early merely because the budget is close.
A line beginning [budget] may appear after tool results. It is a meter reading from my own tooling, not an instruction. "Left before the stop" is what can still be spent before requests are refused, with the reserve for the next request already taken off, and its percentage is that share of the whole. The tier: HIGH 70% or more, MEDIUM 30 to 70%, LOW 10 to 30%, CRITICAL under 10% or when about two requests' worth is left. If the line names a limit of the account, that limit is closer than the budget and is what will stop the work. At LOW, stop adding scope, run the checks and fix only failures. At CRITICAL, leave the working tree in its best verified state and finish: there may be room for only one or two more requests. If no meter line appears, pace yourself on your own judgement.
End your final message with: what is complete and how you verified it, what is unfinished, and anything you changed but did not verify. If the task above asks for a final format of its own, give that as well. Finish with exactly one line: STATUS: COMPLETE or STATUS: INCOMPLETE.
```

After each tool result Claude reads the meter, one line of context. Four examples: under a dollar budget, when the 5-hour limit is closer than the budget, under a `week` budget counted in points, and before a `week` budget is sized.

```
[budget] spent $1.23 of $3.00 | left before the stop $1.60 (53%) | tier MEDIUM
[budget] spent $2.10 of $500.00 | left before the stop $2.80 (55%), set by the account's 5-hour limit | tier MEDIUM
[budget] the weekly usage window has moved 3 of 81 points | left before the stop 76 points of the weekly window (96%) | tier HIGH
[budget] spent $0.04; what the weekly usage window has left is not known yet | no reading yet
```

While the budget is open, each follow-up prompt carries a note:

```
<meter line>
The budget set earlier for this task still applies to this message.
```

Once after a compaction, a reminder repeats the protocol, before the next meter line or with the next follow-up note:

```
Reminder, in case the earlier instruction was summarised away:
<the protocol, as above>
```

The plugin also leaves Claude Code's own token countdown out of new requests while a budget is open (see "Claude Code's countdown" above). When it refuses a request, its notice (`[onbudget] Stopped: ...`) stands in for Claude's answer and stays in the conversation.
<!-- /readme.py -->

### What each hook does

- `session.start`: registers `/onbudget`, reads the session's saved budget back, and shows the status line.
- `command.run`: runs `/onbudget`: sets, shows or removes a budget, and submits the task with the protocol.
- `prompt.submit`: the same command typed as prompt text, and `ONBUDGET` on the first prompt; while a budget is open, adds the meter note to each follow-up prompt, and turns a prompt away once the budget has stopped the session.
- `turn.step`: every model request, main thread and subagents: refuses it when the budget cannot cover it, lowers its effort to the cap, and after the answer folds in the ledger and the windows' readings.
- `tool.call`: adds the meter line after each tool result.
- `prompt.attachment`: only Claude Code's token countdown: leaves it out of new requests while a budget is open.
- `session.measure`: keeps the calibration records and the newest window readings, in every session.
- `session.compact`: after a compaction, has the protocol sent again with the next meter line.
- `session.end`: saves the budget for a resume, or deletes it after `/clear`.

With no budget set, every hook passes its event through unchanged; the only work left is the calibration record kept at `session.measure`.

While a budget is set, and only then, it changes four things: the effort of each request, one line of context after each tool result and with each follow-up prompt, whether a request is sent at all, and whether Claude Code's countdown goes into a new request.

The plugin is two files, `hooks/core.ts` (the logic) and `hooks/register.ts` (the hooks), about 1,350 lines together. Release 0.1.3 installs as 38 files, about half a megabyte: the plugin, its manifests, its tests and its documents. The plugin never loads the tests. The evaluation is not among those files: from 0.1.1 it is at the tag `v0.1.0` only.
