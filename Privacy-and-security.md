# Privacy and security

**Tokenomics sends nothing anywhere.** No network requests, no telemetry, nothing loaded from the internet.

## What it reads

- Session figures from Claude Code's plugin interface: cost, limits, context, start time, model, project folder
- Your recent chat messages, **only during `/tokenomics-setup`**, to guess your language; counted locally, never stored or sent

## The only program it runs

`git`, with three fixed read-only commands in your project folder (5-second timeout):

| Command | For |
|---|---|
| `git rev-parse --abbrev-ref HEAD` | branch name |
| `git status --porcelain` | the `✗` for uncommitted changes |
| `git diff --numstat HEAD` | `+/− lines` |

They change nothing and contact no server. Untick **Project + git** in `/tokenomics-setup` and none of them runs.

## What it stores

Only your setup choices, in Claude Code's local plugin store.

## Reporting a security problem

Privately, through the repository's [Security tab](https://github.com/Rheinwolf/tokenomics/security) → **Report a vulnerability**. Details in [SECURITY.md](https://github.com/Rheinwolf/tokenomics/blob/main/SECURITY.md).
