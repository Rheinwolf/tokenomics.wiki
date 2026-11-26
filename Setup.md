# Setup

```
/tokenomics-setup
```

The setup runs in Claude Code's own question dialog, one step at a time. You can cancel at any step; nothing changes then.

## Step 0: Language

*Which language do you speak?* English is always offered. The second option is the language Tokenomics detects from your recent messages, e.g. `Deutsch (detected)`. You can also type any language under **Other**, in English or in your own language: `German`, `Deutsch` and `I speak German` all work.

Setup and explain texts exist in English, Deutsch, Français, Español, Italiano, Polski, Nederlands and Português. Other languages fall back to English. See [[Translations]].

## Step 1: Detail level

| Level | Shows |
|---|---|
| Compact | cost, limits and context, no reset times |
| Normal (default) | adds reset times, model, project + git branch, changed lines (`+120 / −30 lines`) and session time |
| Full | also shows the exchange rate used |

You can switch later with `/tokenomics`.

## Step 2: Segments

Tick what you want to see: **Limits (5h / 7d)**, **Context + model**, **Project + git**, **Session time**. The cost figure always shows.

Unticking *Project + git* also stops the git commands completely; see [[Privacy and security]].

## Step 3: Second currency

Dollars always stay. Optionally add EUR, GBP, CHF or any currency code you type.

## Step 4: Rate

Two choices:

- **Daily ECB rate (internet)**: opt-in. Once per day Tokenomics downloads the European Central Bank's public reference rates (about 30 currencies). Full mode shows the date: `$4.37 (≈ 4.16 EUR · ECB 2026-11-26)`. See [[Privacy and security]].
- **Fixed rate**: type how much 1 USD is in your currency under **Other**, e.g. `0.92`. No internet at all. Full mode shows the rate: `$4.37 (≈ 4.02 EUR @ 0.92)`.

If the ECB has no rate for your currency, or you are offline, the converted value is left out (the last known rate of the day is kept).

## Saved for every session

Your choices are stored in Claude Code's local plugin store and apply to every session. `/tokenomics-reset` goes back to the defaults and keeps your language.
