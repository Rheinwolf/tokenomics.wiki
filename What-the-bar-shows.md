# What the bar shows

From left to right:

| Segment | Example | Notes |
|---|---|---|
| Name and version | `Tokenomics 0.6.0` | always first |
| Session time | `1h30m` | since the session started (a resumed session counts from its first start) |
| Cost or value | `API value this session: $4.37` | see [[The cost figure]] |
| 5-hour limit | `5h limit 41% · resets in 1h59m` | subscriptions only |
| 7-day limit | `7d limit 17% · resets in 3d11h` | subscriptions only |
| Context | `context 38%` | how full the model's context window is |
| Model | `Opus 5.5` | |
| Project and git | `my-project · main ✗` | folder name, branch, `✗` = uncommitted changes |
| Lines | `+120 / −30 lines` | uncommitted lines against the last commit; per file in the changes pane (`/tokenomics-changes`) |

Limits and context use the [[Traffic light]].

**Nothing is guessed.** If Claude Code does not provide a value (for example limits on API billing, or context before the first answer), that segment is simply left out.
