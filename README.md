# onbudget

onbudget is a Claude Code plugin that gives a task a spending limit, in dollars or as a share of your 5-hour or weekly usage window. Claude sees what is left as it works, and onbudget stops the task before the limit runs out.

Claude Code's own `--max-budget-usd` works only in print mode and the SDK. It is checked after each response, and its documentation says spend can pass it. onbudget checks before each model request, in interactive sessions as well as headless ones, and also stops short of the account's 5-hour and weekly limits. With no budget set it adds nothing to Claude's context and changes no request.

```
/onbudget $3 Implement authentication
/onbudget 10% 5h Build this application
/onbudget week Write the migration
```

## Install

onbudget needs Claude Code 2.1.287 or later.

```bash
claude plugin marketplace add sebastiandrazsky/onbudget
claude plugin install onbudget@onbudget
```

Inside a session the same two commands start with `/plugin`. Then type `/onbudget`: it should answer `onbudget: no budget is set` and name its version and the Claude Code builds it was tested on. If the plugin is not running there is no budget at all. [docs/usage.md](docs/usage.md) explains how to tell, and also how to pin a release or load a local checkout.

## Usage

```
/onbudget $3 <task>         # dollars, as /cost counts them
/onbudget 10% 5h <task>     # ten points of the 5-hour window
/onbudget 5% week <task>    # five points of the weekly window
/onbudget 5h <task>         # what the 5-hour window has left below 99%
/onbudget week <task>       # what the weekly window has left below 99%
/onbudget                   # the full reading
/onbudget off               # remove the budget
```

A status line under the prompt shows the tier, what is left before the stop and the budget, for example `onbudget: tier MEDIUM · $1.60 left · budget $3.00`. Follow-up prompts draw on the same budget. While a budget is set, each request's effort is capped (at `medium` unless you change the `effort` option). The options `effort`, `usdPerPoint5h` and `usdPerPointWeek` are set with `/config`.

For a headless run, put the budget in the environment:

```bash
ONBUDGET='$3' claude -p "Implement authentication"
```

Use `ONBUDGET` there. The form `claude -p "/onbudget <budget> <task>"` can exit before the task is sent, a known issue in 0.1.0 to 0.1.3.

## How it works

The plugin is two TypeScript files: `hooks/register.ts` holds the Claude Code function hooks and `hooks/core.ts` the budget logic they call. Spend is the growth of the session's cost ledger since the budget was set, subagents included, so a dollar is a list-price dollar as `/cost` counts it. A request cannot be priced before it is sent, so the plugin holds back what the dearest request so far has cost. On the model-request hook it refuses the next request when

```
spent + reserve × (requests in flight + 1) ≥ budget
```

The refused request never reaches the API, and a notice from the plugin takes its place. After each tool result Claude sees a one-line meter with what is left and a tier (HIGH, MEDIUM, LOW or CRITICAL). The protocol sent with the task asks Claude to stop adding scope at LOW and to leave the work in its best verified state at CRITICAL.

A window budget is sized in whole points of the account's usage window, as Claude Code reports them. A 5-hour budget is converted to dollars once onbudget knows what a point costs on your account, learned from your usage or set in `usdPerPoint5h`. A weekly budget stays in points unless you set `usdPerPointWeek`.

Two things can still pass a budget: one request that costs more than any before it, and Claude Code's own requests that skip the hook (the next-prompt suggestion and a compaction). Both are counted.

The plugin reads the session's cost ledger, usage-window readings, id and model, three environment variables (none a secret) and its own store. It writes only its store (`~/.claude/plugins/store/onbudget_*.json`), a status line, and an event log in its own folder when `ONBUDGET_LOG=1` is set. It makes no network calls and runs no commands. It never reads credentials.

## Results

The evaluation's second round gave Claude Opus 5.5 seven real bug fixes in Python libraries, in one prompt per headless session, on Claude Code 2.1.304 with a $2.47 budget. The result was parity: onbudget finished no more tasks than plain Claude Code under `--max-budget-usd` or with a budget sentence in the prompt (n = 2 or 3 per arm). No onbudget run has gone over its budget, across 12 runs with the real model on Claude Code 2.1.289 and 2.1.304. In `claude -p`, Claude Code's own `--max-budget-usd` did as well as onbudget (n = 2 against 3), so there you may not need the plugin. [docs/evaluation.md](docs/evaluation.md) has the table and its caveats.

## Tests

```bash
claude plugin validate --strict .claude-plugin/plugin.json   # the plugin manifest and hooks as the engine reads them
claude plugin validate --strict .                            # the marketplace manifest
claude plugin test .                                         # tests/*.test.ts, run inside the engine
python3 tests/e2e/run.py                                     # a real `claude -p` with a scripted model
python3 tests/e2e/wire.py                                    # a real `claude -p` against a fake API on localhost: what is sent
python3 tests/e2e/interactive.py                             # a real terminal session through a pseudo-terminal, 80 columns
python3 tests/e2e/modeltext.py <plugin folder A> <plugin folder B>  # what the model receives from two builds, byte for byte
python3 tests/e2e/readme.py                                  # docs/how-it-works.md against the plugin's code, hooks, variables and calls
```

None of these makes a model request or spends anything. [docs/development.md](docs/development.md) has the details.

## Documentation

- [docs/usage.md](docs/usage.md): install, every budget form, headless runs, configuration
- [docs/how-it-works.md](docs/how-it-works.md): the guarantees, the stop rule, the meter, and what the plugin reads, writes and adds to prompts
- [docs/limitations.md](docs/limitations.md): how a budget can be passed, and what was not tested
- [docs/evaluation.md](docs/evaluation.md): the benchmark results; [REPORT.md](REPORT.md) has the full engineering and evaluation report
- [docs/alternatives.md](docs/alternatives.md): Claude Code's own limits and other budget plugins
- [docs/development.md](docs/development.md): test setup, the paid evaluation, releasing
- [CHANGELOG.md](CHANGELOG.md), [PRIVACY.md](PRIVACY.md), and [SECURITY.md](SECURITY.md) for reporting a vulnerability

## License

MIT, copyright 2026 Sebastian Drazsky. See [LICENSE](LICENSE). Code quoted from the benchmark's upstream projects in `eval/`, at the tag `v0.1.0`, keeps its own licences; see [`eval/THIRD_PARTY_NOTICES.md`](https://github.com/sebastiandrazsky/onbudget/blob/v0.1.0/eval/THIRD_PARTY_NOTICES.md).
