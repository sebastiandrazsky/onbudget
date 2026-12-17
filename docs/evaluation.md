# Evaluation

The benchmark is seven real bug fixes in Python libraries (boltons, falcon, markdown-it-py, pluggy, pydantic-settings and two in werkzeug). They are given in one prompt to one headless session and scored by upstream tests the model never saw. [`eval/TASKS.md`](https://github.com/sebastiandrazsky/onbudget/blob/v0.1.0/eval/TASKS.md) names each task's repository, commits and hidden tests. The model was Claude Opus 5.5 at medium effort.

[REPORT.md](../REPORT.md) has the method, both rounds' full tables and the exceptions, and [`eval/`](https://github.com/sebastiandrazsky/onbudget/tree/v0.1.0/eval) has the raw data. That evidence, the harness included, is at the tag `v0.1.0`. From 0.1.1 it is not on `main`, so an install does not carry it.

## Round two

At $2.47 on Claude Code 2.1.304 (the release current on 2026-10-20):

| | n | Tasks complete, of 7 | Within $2.47 | Ended by itself, with a report | Cost, each run |
| --- | --- | --- | --- | --- | --- |
| onbudget | 3 | 5, 5, 5 | 3 of 3 | 3 of 3 | $2.00, $1.86, $1.97 |
| Plain, `--max-budget-usd 2.47` | 2 | 5, 6 | 2 of 2 | 2 of 2 | $2.06, $2.25 |
| Budget sentence in the prompt | 2 | 5, 5 | 2 of 2, one only because a safety cap refused its next request | 1 of 2 | $2.38, $2.10 |

No onbudget run has gone over its budget: 12 runs with the real model, on Claude Code 2.1.289 and 2.1.304 (10 seven-task sessions and 2 single tasks). 11 of the 12 ended by themselves with a report.

On 2.1.304 the result is parity. onbudget finished no more tasks than plain Claude Code under its own cap or a sentence in the prompt, and with n of 2 or 3 a difference of a task or less is noise. The six-task `--max-budget-usd` run did most of its work in seven subagents that Claude Code ran on Claude Sonnet 5.5 ($1.32 of its $2.25). The other run in that row, Opus only, finished 5 of 7.

On 2.1.289, with an earlier build of onbudget (git tag `eval-freeze`), plain Claude Code under a cap split the work across subagents in six of eight runs and was cut off mid-work. That round's table is in REPORT.md.

Every run had a one-line `~/CLAUDE.md` in context, a pointer to a writing-style skill.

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
