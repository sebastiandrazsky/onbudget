# Development

## Tests

The commands are under [Tests](../README.md#tests) in the README. None of them makes a model request or spends anything. `ONBUDGET_CLAUDE_BIN` points the Python suites at another Claude Code build, and `EFFORTLESS_DIR` adds effortless to `wire.py`.

The test suites start Claude Code processes with a scripted model or a fake Anthropic API on 127.0.0.1, and a fake key. `run.py` and `wire.py` give each process a config directory of its own. `interactive.py` uses yours, because a new one stops at the first-run screens, and removes what its sessions stored there when it ends. Run it from a checkout Claude Code already trusts (start `claude` there once and accept the trust question). In a folder it has never trusted, its first session stops at that question and the run fails.

The GitHub workflow installs the current Claude Code release from npm and runs the validations, the in-engine tests, `run.py` and `wire.py`, on every push and weekly. The checks of the evaluation's own tools (the smoke script's permission-dialog matcher and the cap plugin) live with those tools, at the tag `v0.1.0` and in the development archive.

## The paid evaluation

The paid evaluation is not on `main`. It is in [`eval/` at the tag `v0.1.0`](https://github.com/sebastiandrazsky/onbudget/tree/v0.1.0/eval) and in the development archive, and runs from there. It starts headless Claude Code sessions under your own login and runs the test suites of the task repositories. Before each session it checks that `https://api.anthropic.com` answers and that `claude auth status` reports a login.

- [`eval/README.md`](https://github.com/sebastiandrazsky/onbudget/blob/v0.1.0/eval/README.md) explains how to run it and what it costs.
- [`eval/TASKS.md`](https://github.com/sebastiandrazsky/onbudget/blob/v0.1.0/eval/TASKS.md) identifies the tasks.
- [`eval/rebuild_tasks.py`](https://github.com/sebastiandrazsky/onbudget/blob/v0.1.0/eval/rebuild_tasks.py) rebuilds them from GitHub and PyPI.
- [`eval/runs/`](https://github.com/sebastiandrazsky/onbudget/tree/v0.1.0/eval/runs) keeps each run's logs and scores, with this machine's home path replaced by `/Users/user`.

## Releasing

Every change users should receive bumps `version` in `.claude-plugin/plugin.json`, in both places in `.claude-plugin/marketplace.json`, and `VERSION` in `hooks/core.ts` (a test compares them), with a `CHANGELOG.md` entry. Claude Code updates an installed plugin only when its version changes.

## Renaming

To rename the plugin, change `NAME` in `hooks/core.ts`, the two literal `'onbudget'` strings in `hooks/register.ts` (the command registration and its matcher), and the `name` fields in `.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json`. Change the `ONBUDGET*` variable names too if you want those to follow.
