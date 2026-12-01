# Privacy and security

**Tokenomics sends nothing about you anywhere.** No telemetry. By default no network requests at all.

## The only network request (opt-in)

Only if you choose *Daily ECB rate* in `/tokenomics-setup`: at most once per day Tokenomics downloads the public reference rates of the European Central Bank from `https://www.ecb.europa.eu/stats/eurofxref/eurofxref-daily.xml`. No account, no key, no data about you in the request (the ECB's server sees your IP address, as with any website). The result is cached for the day. A download that fails (no internet, or a currency the ECB does not list) counts as that day's request too. With a fixed rate or USD only, no request is made.

## What it reads

- Session figures from Claude Code's plugin interface: cost, limits, context, start time, model, project folder
- Your recent chat messages, **only during `/tokenomics-setup`**, to guess your language; counted locally, never stored or sent

## The only program it runs

`git`, with three fixed read-only commands in your project folder (5-second timeout):

| Command | For |
|---|---|
| `git rev-parse --abbrev-ref HEAD` | branch name |
| `git status --porcelain --untracked-files=all` | the `✗` for uncommitted changes, new files for the changes pane |
| `git diff --numstat --no-ext-diff --no-textconv HEAD` | `+/− lines` |

Each one starts with `git -c core.quotePath=false -c core.fsmonitor=false`: file names with non-English letters are printed as they are, and git starts no helper program that a repository's own git configuration could name.

They change nothing and contact no server. Answer *No* to project + git in `/tokenomics-setup` and keep the changes pane closed, and none of them runs.

## What it stores

In Claude Code's local plugin store, on your computer only:

- your setup choices
- today's session costs for the daily total: two numbers per session (what it added today and its total so far), keyed by its start time, kept until the day after
- which limit periods were already announced, so the limit notice shows only once
- if you opted in, the day's ECB rate for your currency

## Reporting a security problem

Privately, through the repository's [Security tab](https://github.com/Rheinwolf/tokenomics/security) → **Report a vulnerability**. Details in [SECURITY.md](https://github.com/Rheinwolf/tokenomics/blob/main/SECURITY.md).
