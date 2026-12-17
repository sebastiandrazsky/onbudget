# Security

onbudget runs inside your Claude Code session and makes no network calls. It runs no commands and reads no credentials. The section "What it reads, writes and changes" in [docs/how-it-works.md](docs/how-it-works.md#what-it-reads-writes-and-changes) lists everything it touches.

## Reporting a vulnerability

Please report it privately, not in a public issue:

- on GitHub, with "Report a vulnerability" on the repository's Security tab, or
- by e-mail to sebastian@sebastiandrazsky.com, with "onbudget security" in the subject.

Include the onbudget version (`/onbudget` prints it), the Claude Code version (`claude --version`), and how to reproduce the problem.

## What counts

A vulnerability is anything that lets onbudget, or another plugin through it, do one of these:

- read or write beyond what docs/how-it-works.md lists (its own store, and its event log only with `ONBUDGET_LOG=1`);
- make a network call or run a command;
- expose data;
- send a request that a budget should have refused, without saying so.

A budget passed in one of the two documented ways (docs/how-it-works.md, "What it guarantees") is a known limit and does not count as a vulnerability.

Only the latest release is supported.
