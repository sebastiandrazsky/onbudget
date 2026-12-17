# Using onbudget

## Install

onbudget needs Claude Code 2.1.287 or later. From that release the mods API it is built on (function hooks in plugins) is on by default. Its test suites passed on Claude Code 2.1.288, 2.1.304, 2.1.306 and 2.1.347 on macOS. GitHub Actions runs the validations, the in-engine tests, `run.py` and `wire.py` on Linux with the release current at each push and every week.

```bash
claude plugin marketplace add sebastiandrazsky/onbudget
claude plugin install onbudget@onbudget
```

Inside a Claude Code session the same two commands start with `/plugin` instead of `claude plugin`. To stay on this release until you choose to move, add the marketplace pinned to its tag instead:

```bash
claude plugin marketplace add sebastiandrazsky/onbudget#v0.1.3
```

From a local checkout, for one session: `claude --plugin-dir /path/to/onbudget`.

Type `/onbudget`. It should answer `onbudget: no budget is set` and name its version and the Claude Code builds it was tested on.

## When onbudget is not running, there is no budget

Nothing outside the plugin enforces a budget. If the plugin does not run, requests are neither metered nor refused, and `ONBUDGET` is ignored, so a headless task runs with no budget at all. That happens:

- when Claude Code starts in safe mode (`--safe-mode`) or `--bare` mode, which load no plugins;
- when an organisation's managed settings turn plugins or mods off;
- when Anthropic switches the mods API off;
- when Claude Code unloads the plugin (see [the hooks worker](limitations.md#the-hooks-worker)).

A plugin that runs before onbudget can also skip its hooks. From 2.1.304 the transcript names the plugin and the event when it does. A request whose hook does not run is not checked, though its cost is in the ledger the next check reads. A hook that runs and fails, or runs out of time, is handled differently: while a budget is set, the request is not sent, and the plugin says so (`[onbudget] Not sent: the budget check could not be completed`).

To tell whether it is running in a terminal session, type `/onb`: `/onbudget` should be offered. Once a budget is set, a status line under the prompt shows the tier and what is left. Without the plugin, `/onbudget` is not offered, and if you type it anyway it is sent to Claude as an ordinary prompt.

In a headless run, `claude -p "/onbudget"` prints `onbudget: no budget is set` without a model request when the plugin is running. To check one particular run, start it with `ONBUDGET_LOG=1`. As the session starts, the plugin writes `log/events.jsonl` in its own folder, beginning with a `session.start` row. For an install from the marketplace that folder is `plugins/cache/onbudget/onbudget/0.1.3` under your Claude config directory. Delete the file before the run; if the run does not write it again, the plugin did not run.

## What you see

The capture below was rendered by Claude Code 2.1.306 in an 80-column terminal, with the test suite's scripted model answering in place of Claude, at no cost. The three passages are copied from the screen as drawn, and nothing in them is edited.

```
  ⚠ onbudget: tier MEDIUM · $0.21 left · budget $0.50

⏺ [onbudget] Stopped: $0.07 of $0.12 is used, and the next request could cost up
  to $0.07, so it was not sent.
  This notice comes from the onbudget plugin, not from Claude. The work was
  interrupted: treat anything Claude has not reported as complete and verified
  as unfinished.
  To go on: /onbudget off (no budget), or /onbudget <budget> <instructions> (a
  new budget).

⏺ onbudget: Claude ended the task with STATUS: COMPLETE, at $0.20 of
  $0.50. The budget is still open: a follow-up prompt draws on it, and
  /onbudget off removes it.
```

The first line is Claude Code's status line under the prompt: the tier, what is left before the stop, and the budget. The second passage is a stop, under a $0.12 budget. The third ends a task.

## A dollar budget

```
/onbudget $3 Implement authentication
```

The task is sent with a short protocol appended, which you can read in the transcript. The protocol gives the budget, how to work under it, and how to report at the end. From then on:

- A status line under the prompt shows the tier, what is left before the stop and the budget, for example `onbudget: tier MEDIUM · $1.60 left · budget $3.00`. When one of the account's windows is closer than the budget it is named, as in `tier HIGH · $61.16 left (5h limit) · budget $500.00`. Under a budget counted in points the figures are points, as in `tier HIGH · 78 pts left · budget 81 pts (week)`, and a budget that has stopped reads `STOPPED · $2.91 of $3.00 · /onbudget off`. `/onbudget` gives the full reading.
- After each tool result Claude is shown the meter, a longer line with the same figures: `[budget] spent $1.23 of $3.00 | left before the stop $1.60 (53%) | tier MEDIUM`. "Left before the stop" is exactly what the stop rule still allows, so the meter and the status line read $0.00 when the next request will be refused.
- Reasoning effort is capped at `medium` while the budget is set. Your setting comes back when the budget is removed.
- When Claude ends the task with its STATUS line, the plugin adds a line of its own in a terminal session. It says how the task ended, the spend against the budget, how many whole points each usage window moved, and that the budget is still open. Under a budget counted in points it gives the points the window moved against the points budgeted, and the task's own spend in dollars apart.

Follow-up prompts draw on the same budget. Once the budget has stopped the session, a further prompt is turned away with the reason, and nothing is spent on it. `/onbudget off` removes the budget, and `/onbudget <budget> <instructions>` replaces it with a new one.

## A share of a usage window

```
/onbudget 10% 5h Build this application
/onbudget 5% week Fix these bugs
```

A 5-hour point is worth a different number of dollars on every plan, so onbudget learns the rate from your own usage. In every session where the plugin is loaded it records how far each window moved and how much the session cost. A 5-hour percentage budget set after it has seen three points of movement is converted into dollars at that rate, and the dollars are enforced as a dollar budget is. Before a rate is known, the budget is enforced on the window reading itself, in whole points, with a 3% minimum. `/onbudget` shows the rate.

A weekly percentage budget is always enforced on the weekly window's own reading, in whole points, with a 3% minimum, unless you set `usdPerPointWeek` (see [Configuration](#configuration)). The weekly rate onbudget learns errs far low (see [window readings](limitations.md#window-readings)), and converting with it would have given at most about two fifths of the share named.

## What a window has left

```
/onbudget 5h Refactor the parser
/onbudget week Write the migration
```

The budget is the points between the window's reading and 99% when you give the command. For `5h` they are converted to dollars when a rate is known; for `week`, only when you have set `usdPerPointWeek`. Otherwise the budget is counted in the window's own points, and onbudget stops about two points short of 99%, because the reading may not yet show the last requests.

onbudget keeps one point back from the account's limit because a reading can be up to a point below the true figure. A session with no reading yet (a new session, or a headless run) sizes the budget from the first one, which arrives with Claude's first answer, so that first request goes out before the budget is known. If the window resets while the task runs, the budget stays what it was when you set it.

## The account's limits apply to every budget

The meter follows whichever comes first, the budget or one of the windows, and names the window when it is the closer one: `left before the stop $0.40 (17%), set by the account's 5-hour limit`. The status line marks it `(5h limit)`. A budget larger than what a window has left says so when you set it and runs against the window.

A window with nothing left refuses the budget in one line. A new session that has no reading of its own uses the last reading seen on this machine for that check, as long as that window has not reset since.

Accounts that report no usage window (an API key, a gateway) have no such limits. Dollar budgets work as described, and budgets counted in a window cannot be enforced. A gateway's own spend limit, which Claude Code also reports, is not used.

## Headless runs

```bash
ONBUDGET='$3' claude -p "Implement authentication"
ONBUDGET='5h' claude -p "Build this application"
```

`ONBUDGET` applies to the first prompt of the session, once. If the value cannot be used, the prompt is dropped with the reason; the task is not run without its budget. When the budget stops a headless run, the run's result is the plugin's notice, which begins `[onbudget] Stopped:`.

In `claude -p`, set the budget with `ONBUDGET`. The form `claude -p "/onbudget <budget> <task>"` sets the budget but can exit before the task is sent (exit code 0, nothing run, nothing spent). This is a known issue in 0.1.0 to 0.1.3.

## Configuration

Set these with `/config` after installing, or in `pluginConfigs` in your settings. The installer says the three options are not yet set; until you set them, the defaults below apply.

| Option | Default | Meaning |
| --- | --- | --- |
| `effort` | `medium` | Effort cap while a budget is set: `low`, `medium`, `high`, or `keep` to leave effort alone. |
| `usdPerPoint5h` | `0` | Dollars of list-price usage per point of your 5-hour window. `0` means learn it. |
| `usdPerPointWeek` | `0` | Dollars per point of your weekly window. `0` means weekly budgets count the window's own points; the learned rate is then used only for the weekly limit under other budgets. |

Environment variables: `ONBUDGET` (a budget for the first prompt, in any of the forms above) and `ONBUDGET_LOG=1` (the event log). [how-it-works.md](how-it-works.md#what-it-reads) says why each is read.
