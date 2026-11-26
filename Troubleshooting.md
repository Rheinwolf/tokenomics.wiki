# Troubleshooting

## The bar does not show

- Check that `tokenomics-bar` is installed and enabled in Claude Code's plugin management.
- Look for a **grey line** in the chat that starts with `tokenomics-bar`, for example `reload failed: …` or `hooks module did not load: …`. It names the problem. Please paste it into a [bug report](https://github.com/Rheinwolf/tokenomics/issues/new/choose).
- The bar hides itself while Claude Code reports no figures yet. Send one message and it appears.
- If the band above the prompt is collapsed, expand it again.

## A command is missing from the `/` list

Claude Code reads the command list when a session starts. Start a new session. Until then the same functions work with a space: `/tokenomics setup`, `/tokenomics explain`, `/tokenomics reset`.

## No 5h / 7d limits

Limits only exist on subscriptions, and only after the first answer in a session. On API billing they are left out on purpose.

## No project or branch

The folder is not a git repository, git is not installed, or you answered *No* to project + git in `/tokenomics-setup`.

## The cost looks different from my invoice

The figure is a client-side estimate at list prices. See [[The cost figure]].

## My setup was reset after an update

Version 0.4.2 changed the install name to `tokenomics-bar`, so saved choices started fresh once. Run `/tokenomics-setup` again.
