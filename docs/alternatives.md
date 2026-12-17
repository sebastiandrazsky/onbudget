# Claude Code's own limits, and other plugins

## What Claude Code already does

- `--max-budget-usd` works in print mode and the SDK only. It is checked after each response, and its documentation says spend can pass it. onbudget checks before each request and also works in a terminal session.
- The `<total_tokens>` countdown is undocumented and set by the server, padded to 15 million tokens. It has been in Claude Code builds since at least 2.1.200, on by default since at least 2.1.235, and 2.1.304 sends it only for models with a certain capability. It is not a task budget. While a budget is open onbudget leaves it out of new requests (see [how-it-works.md](how-it-works.md#claude-codes-countdown)).
- Claude Code warns you at 85% of the session limit. onbudget acts on the model's requests themselves.
- Auto-continue at a reset (2.1.234 and later) carries on after the limit resets. A budget does not grow at a reset.
- The Wrap-Up Allowance lets a response in progress finish at the 5-hour limit. It is rolling out gradually and does not apply to API keys. onbudget stops before either limit, including the weekly one, where the allowance does not apply.
- A near-limit note ("Claude will wrap up the current step") has been in the binaries since 2.1.250 behind a flag. onbudget's meter tells the model what is left throughout.
- The hidden `--task-budget` flag and the SDK's `taskBudget` (alpha) set an API-side budget in tokens. onbudget does not use them.

None of these gives a task a budget in an interactive session, and none acts at the weekly limit.

## Other plugins

Budgets on the weekly window already exist: redline (sankalpgunturi/redline, `80% 7d`), markwpearce/rainy-day-plugin, nikhilsitaram/claude-caliper's usage-guard (`--window 7d`, stopping at 99% by default), MohammadMD1383/claude-usage-plugin and michael-L-i/agent-budget. HeyCubit/effortless lowers effort near the limit. ccdwyer/budget-governor (a mod), cost-guard and budgetclaw cap dollars in interactive sessions.

They enforce by locking tools, blocking prompts, ending the process (Keesan12/martin-loop) or proxying the API (metahumansworld/SIwithin). As far as both Anthropic marketplaces and a GitHub search showed on 2026-10-21, onbudget is the only one that refuses the individual model request from inside Claude Code, and the only one that publishes an evaluation with its raw data.
