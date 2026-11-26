# Installation

## Terminal

At the prompt of a Claude Code terminal session:

```
/plugin install tokenomics-bar --marketplace Rheinwolf/tokenomics
```

Answer `y` to add the marketplace, then choose the **user** scope so the bar appears in every session.

## Shell

```
claude plugin install tokenomics-bar --marketplace Rheinwolf/tokenomics
```

## Desktop app

`/plugin` does not run in the desktop app. Instead click **+** next to the prompt box → **Plugins** → **Add marketplace** with `Rheinwolf/tokenomics` → **Add plugin**.

A plugin installed at the user scope from a terminal also shows in the desktop app's Code tab.

## After installing

Type `/tokenomics-setup` to choose what the bar shows. Until then the defaults are used: normal detail, everything visible, USD only.

## Updating

Updates arrive through Claude Code's plugin management. The bar always starts with its version (`Tokenomics x.y.z`), so you can see which one you have. All versions: [Releases](https://github.com/Rheinwolf/tokenomics/releases).

## Uninstalling

Remove `tokenomics-bar` in Claude Code's plugin management. Nothing is left behind except your saved setup choices in Claude Code's local plugin store.
