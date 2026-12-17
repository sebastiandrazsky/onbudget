# Evaluation

The benchmark is seven real bug fixes in Python libraries (boltons, falcon, markdown-it-py, pluggy, pydantic-settings and two in werkzeug). They are given in one prompt to one headless session and scored by upstream tests the model never saw. [`eval/TASKS.md`](https://github.com/sebastiandrazsky/onbudget/blob/v0.1.0/eval/TASKS.md) names each task's repository, commits and hidden tests. The model was Claude Opus 5.5 at medium effort.

[`eval/`](https://github.com/sebastiandrazsky/onbudget/tree/v0.1.0/eval) has the raw data: each run's prompt, command, plugin log, score, final message and diff, and the harness that ran them. It is at the tag `v0.1.0`. From 0.1.1 it is not on `main`, so an install does not carry it.

## Method

A task counts as complete when its hidden upstream tests pass, the existing suite still passes, and the changelog entry the task asks for exists. Every arm used the same model, effort, tools, permissions and prompt body. The arms differed only in what the model was told about the budget and in what enforced it. Each round's build of onbudget was frozen under a git tag before the round's first seven-task run: `eval-freeze` for round one, `eval-freeze-3` for round two.

The rules for reading round two were committed with its build before its paid runs started. The guarantee that a task ends within its budget would stand only if every onbudget run did. The comparison with the budget sentence would stay near the top of the README only if onbudget averaged at least 5.00 of 7 tasks, the budget sentence's average at $2.47 in round one. Otherwise it would move lower, as a table giving each row's Claude Code version and n. Every onbudget run ended within its budget, and onbudget averaged exactly 5.00, so both claims stayed. The current README gives them in its Results section.

Every run had a one-line `~/CLAUDE.md` in context, a pointer to a writing-style skill.

## Round two

At $2.47 on Claude Code 2.1.304 (the release current on 2026-10-20):

| | n | Tasks complete, of 7 | Within $2.47 | Ended by itself, with a report | Cost, each run |
| --- | --- | --- | --- | --- | --- |
| onbudget | 3 | 5, 5, 5 | 3 of 3 | 3 of 3 | $2.00, $1.86, $1.97 |
| Plain, `--max-budget-usd 2.47` | 2 | 5, 6 | 2 of 2 | 2 of 2 | $2.06, $2.25 |
| Budget sentence in the prompt | 2 | 5, 5 | 2 of 2, one only because a safety cap refused its next request | 1 of 2 | $2.38, $2.10 |

No onbudget run has gone over its budget: 12 runs with the real model, on Claude Code 2.1.289 and 2.1.304 (10 seven-task sessions and 2 single tasks). 11 of the 12 ended by themselves with a report.

On 2.1.304 the result is parity. onbudget finished no more tasks than plain Claude Code under its own cap or a sentence in the prompt, and with n of 2 or 3 a difference of a task or less is noise. The six-task `--max-budget-usd` run did most of its work in seven subagents that Claude Code ran on Claude Sonnet 5.5 ($1.32 of its $2.25). The other run in that row, Opus only, finished 5 of 7.

Per finished task, onbudget and plain Claude Code under `--max-budget-usd` each cost $0.39, and the budget sentence $0.45. None of round two's completion claims was wrong.

## Round one

Round one ran on Claude Code 2.1.289 with an earlier build of onbudget (git tag `eval-freeze`). Plain Claude Code ran under a cap applied by a silent plugin, either a simple cap that refuses requests once spend reaches the budget or onbudget's own stop rule. The budget sentence arm had onbudget's stop rule as a silent safety cap. A third budget, 4% of the 5-hour window, had one run each for onbudget and the budget sentence.

| | Budget | n | Tasks complete, of 7 | Within budget | Ended by itself, with a report | Cost, each run |
| --- | --- | --- | --- | --- | --- | --- |
| onbudget | $4.20 | 3 | 7, 7, 6 | 3 of 3 | 3 of 3 | $3.07, $3.57, $3.67 |
| Budget sentence in the prompt | $4.20 | 2 | 5, 6 | 2 of 2 | 2 of 2 | $1.92, $2.69 |
| Plain, simple cap | $4.20 | 2 | 5, 6 | 0 of 2 | 0 of 2 | $4.25, $4.25 |
| Plain, onbudget's stop rule as a silent cap | $4.20 | 2 | 5, 3 | 2 of 2 | 0 of 2 | $3.35, $3.25 |
| onbudget | $2.47 | 3 | 6, 5, 6 | 3 of 3 | 2 of 3 | $2.32, $1.84, $2.16 |
| Budget sentence in the prompt | $2.47 | 3 | 5, 5, 5 | 3 of 3, one only because the safety cap refused its next request | 2 of 3 | $2.33, $2.05, $2.08 |
| Plain, simple cap | $2.47 | 2 | 0, 1 | 0 of 2 | 0 of 2 | $3.14, $3.57 |
| Plain, onbudget's stop rule as a silent cap | $2.47 | 2 | 0, 1 | 2 of 2 | 0 of 2 | $2.01, $1.78 |
| onbudget | 4% of the 5-hour window, converted to $3.28 | 1 | 6 | 1 of 1 | 1 of 1 | $2.83 |
| Budget sentence in the prompt | 4% of the 5-hour window, safety cap $3.88 | 1 | 6 | 1 of 1 | 1 of 1 | $2.74 |

In six of the eight plain runs, Claude Code split the work across 3 to 6 parallel subagents. The cap cut every plain run off mid-work without a report. Under the simple cap, spend also passed the budget, by $0.05 when Claude Code ran no subagents and by $0.67 and $1.10 when several were in flight.

One of onbudget's 42 completion claims was wrong, a task reported complete with 47 of its 48 hidden tests passing. None of the budget sentence's claims was wrong.

Against the budget sentence, onbudget averaged 6.7 tasks to 5.5 at $4.20 and 5.7 to 5.0 at $2.47, and both finished 6 on the percentage budget. With two or three runs per cell, these differences are not established. Per finished task at $4.20, onbudget cost $0.52 and the sentence $0.42, but only onbudget finished all seven tasks, in two of its three runs.

In one onbudget run at $2.47, the plugin refused the next request at $2.32 before the model had reported. Six tasks were complete, each tested after its last edit. The model had first read CRITICAL one request earlier, which is why the meter now turns CRITICAL two requests before the stop.

Round one also had three single-task smoke runs, two of them with onbudget. Six of its 21 seven-task runs were added after the first 15 had been seen: the plain arm under the simple cap, and a third $2.47 run for onbudget and the budget sentence. The plugin was not changed in between. One change came after the freeze: a prompt sent after a stop is now turned away at submission. No evaluated run sent one. Scoring stalled once, when falcon's tests hit the runner's 300-second watchdog, and was repeated by hand. The baseline arms had the budget in an environment variable the model could have read. Nothing suggests it did.

## When you don't need onbudget

In `claude -p`, Claude Code's own `--max-budget-usd` did as well as onbudget in these runs (Claude Code 2.1.304, n = 2 against 3). And at the 5-hour limit, Claude Code may let a response in progress finish under its Wrap-Up Allowance.

## What changed since round two

The build that ships is not byte for byte the one round two ran (git tag `eval-freeze-3`). This command shows the changes:

```bash
git diff eval-freeze-3 -- hooks .claude-plugin
```

They are:

- weekly sizing: a weekly budget counts the window's points unless `usdPerPointWeek` is set;
- display text: the command's answers, the status line, the end-of-task line and the manifest's descriptions;
- the event log, which is off unless `ONBUDGET_LOG=1` and goes only to `log/events.jsonl` in the plugin's own folder, where round two's build wrote it to a file the variable named;
- the variable `ONBUDGET_EFFORT`, removed, so that the `effort` option alone sets the cap (default `medium`, as before);
- an icon;
- from 0.1.1, the version number and the manifest's listing fields;
- from 0.1.2, other sessions' expired records gone through once a day instead of at every session start;
- from 0.1.3, guards that the type check of `claude plugin validate` asks for, which change no behavior, and the range of tested builds.

Rendered side by side with `tests/e2e/modeltext.py`, what the model receives is byte for byte the same under dollar and 5-hour budgets, which is what round two ran. It differs only under weekly budgets.
