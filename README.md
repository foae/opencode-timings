# opencode-timings

A tiny [OpenCode](https://opencode.ai) **TUI sidebar** plugin that shows
per-session timing — how much wall-clock the session has taken and how much of
that was spent in assistant turns (model inference plus any in-turn tools or
waits).

It renders into the same right-hand sidebar as the Quota / MCP / LSP / Todo /
Files panels, reading the session's messages directly from the TUI's reactive
state. Nothing is ever injected into the message stream, so there is **zero
context-window pollution**.

![The Timing panel in OpenCode's sidebar — api/wall 34%, api 19s · wall 56s, turns 5 · avg 4s, slowest 6s, per-turn sparkline — sitting between the built-in Quota and LSP sections](https://raw.githubusercontent.com/foae/opencode-timings/main/opencode-timings-screenshot.png)

> This older screenshot shows the `per-turn` chart. The preview below shows the current default layout, including the Timing panel’s `tok/s`, `tok in` / `out`, and `speed` rows.

```
Timing
api/wall ██████░░ 78%
api 31s · wall 40s
turns 4 · avg 8s
slowest 19s
tok/s avg 43 · last 51
tok in 1.2M · out 1.3k
per-turn ▂█▂▂
speed ▄▆█▇
```

Every row names itself, so there are no unlabeled numbers or glyphs to decode.

## Metrics

A **counted turn** is a completed assistant message with a positive duration
(`time.completed − time.created > 0`).

| Row        | Meaning |
|------------|---------|
| `api/wall` | Rounded share of `wall` spent in assistant turn time (`api`), as a bar gauge and percent (capped at 100%). |
| `api`      | Total assistant turn time — the sum of `time.completed − time.created` across counted turns (including tool execution and any wait on you). |
| `wall`     | Span from the first to the last message timestamp across all messages. Includes the time you spend reading/typing between turns; overlapping or retried assistant messages can push summed `api` past `wall`, so `api/wall` is capped at 100%. |
| `turns`    | Number of counted turns, plus their average duration. |
| `slowest`  | The single slowest counted turn. |
| `tok/s`    | Effective generation speed: tokens generated (`output + reasoning`) over turn time — `avg` across counted turns (`tokensOut / api`), `last` for the most recent counted turn. A counted turn without token data still adds its duration to `api` (with `0` tokens), lowering `avg`. |
| `tok in` / `out` | Total tokens read (`input + cache read/write`) vs generated (`output + reasoning`) across counted turns, using decimal `k`/`M`/`B` suffixes (base 1000). |
| `per-turn` | Sparkline of each recent counted turn's duration (up to the last 12). |
| `speed`    | Sparkline of each recent counted turn's `tok/s` (up to the last 12). |

The panel is always shown. Before the first counted turn completes, all enabled
numeric rows read zero (including `wall`, even while the first response is
streaming) and both sparkline rows are omitted.

A note on honesty: no metric reads the clock — everything derives from message
timestamps, so simply leaving a session open does not advance `wall` until a
later message timestamp arrives (at which point idling between turns moves only
`wall` and `api/wall`, which exist precisely to show that contrast).
The one thing timestamps can't separate is time *inside* a turn: a turn's span
(`completed − created`) includes tool execution and any wait on you (permission
prompts, questions), so on such turns `api` reads high and `tok/s` reads low —
it's the *effective* speed you experienced, not the model's raw decode speed.

## Install

Add it to the `plugin` array of the **TUI** config that OpenCode loads
(`~/.config/opencode/tui.json` or `tui.jsonc`) — this is a TUI plugin, so it
belongs in `tui.json`, not `opencode.json`:

```jsonc
{
  "$schema": "https://opencode.ai/tui.json",
  "plugin": ["@foae/opencode-timings@latest"]
}
```

OpenCode installs the plugin and its dependencies with Bun at startup. Restart
OpenCode and open the session sidebar to see the `Timing` panel.

You can also pin a version, e.g. `@foae/opencode-timings@0.4.0`.

## Configuration

Pass options using the tuple form (`[spec, options]`) in `tui.json`:

```jsonc
{
  "$schema": "https://opencode.ai/tui.json",
  "plugin": [
    ["@foae/opencode-timings@latest", {
      "mode": "fancy",
      "fields": {
        "ratio": true, "api": true, "wall": true, "turns": true, "avg": true, "slow": true,
        "tps": true, "lastTps": true, "tokIn": true, "tokOut": true,
        "sparkline": true, "speedline": true
      }
    }]
  ]
}
```

| Option   | Values | Default | Meaning |
|----------|--------|---------|---------|
| `mode`   | `"fancy"` \| `"simple"` | `"fancy"` | `fancy` draws the gauge bar on the `api/wall` row and adds the two sparklines; `simple` is the same rows without the bar or sparklines. |
| `fields` | object of booleans | all `true` | Each toggles exactly one value: `ratio` (the `api/wall` gauge + percent), `api`, `wall`, `turns`, `avg`, `slow`, `tps` (session-average tok/s), `lastTps` (latest turn's tok/s), `tokIn`, `tokOut`, `sparkline` (per-turn durations), `speedline` (per-turn tok/s) — the last two are fancy-only. Values that share a line drop out individually. |

With no options (a plain `"@foae/opencode-timings@latest"` string), it defaults to `fancy` mode with all fields shown.

## Requirements

- OpenCode `1.15.x` or newer (uses the TUI slot plugin API).

## Development

Built and run with [Bun](https://bun.sh).

- [`src/timing.ts`](./src/timing.ts) — pure timing math, formatting, and config parsing (no JSX), unit-tested.
- [`src/tui.tsx`](./src/tui.tsx) — the SolidJS sidebar component and the slot registration.
- [`test/timing.test.ts`](./test/timing.test.ts) — unit tests for `src/timing.ts`.
- [`scripts/build.ts`](./scripts/build.ts) — build script that compiles `src/` to `dist/` with `babel-preset-solid`.

```sh
bun install
bun run typecheck   # tsc --noEmit
bun test            # unit tests for the pure logic in src/timing.ts
bun run build       # compile src/ to dist/ with babel-preset-solid
```

The package ships `dist/tui.js`, pre-compiled with `babel-preset-solid`
(universal renderer, `moduleName: "@opentui/solid"`). Shipping raw `.tsx` no
longer works: OpenCode installs plugins under a `node_modules` path, and since
`@opentui/solid` 0.4.x the host's Solid JSX transform skips `node_modules`, so
raw JSX gets compiled by Bun's plain (non-reactive) JSX runtime and the panel
renders once and never updates. The compiled output imports bare
`@opentui/solid` / `solid-js` specifiers, which the host maps onto its own
shared runtime instances.

`@opentui/core`, `@opentui/solid`, `solid-js`, and `@opencode-ai/plugin` are **peer dependencies** (mirrored in `devDependencies` for local typecheck, tests, and build) — at runtime `@opentui/solid` and `solid-js` come from the OpenCode host so the plugin shares its renderer, while `@opencode-ai/plugin` and dev-only `@opencode-ai/sdk` are type-only imports erased at build time.

## License

MIT — see [LICENSE](./LICENSE).
