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
| Normal (default) | adds reset times, model, project + git branch and session time |
| Full | adds uncommitted lines (`+120 / −30 lines`) |

You can switch later with `/tokenomics`.

## Step 2: Segments

Tick what you want to see: **Limits (5h / 7d)**, **Context + model**, **Project + git**, **Session time**. The cost figure always shows.

Unticking *Project + git* also stops the git commands completely; see [[Privacy and security]].

## Step 3: Second currency

Dollars always stay. Optionally add EUR, GBP, CHF or any currency code you type.

## Step 4: Fixed rate

Type how much 1 USD is in your currency, e.g. `0.92`. Tokenomics never fetches live rates. In full mode the rate is shown next to the converted value: `$4.37 (≈ 4.02 EUR @ 0.92)`.

## Saved for every session

Your choices are stored in Claude Code's local plugin store and apply to every session. `/tokenomics-reset` goes back to the defaults and keeps your language.
