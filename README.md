# opencode-model-price-intel

[![CI](https://github.com/chris15joseph/opencode-model-price-intel/actions/workflows/ci.yml/badge.svg)](https://github.com/chris15joseph/opencode-model-price-intel/actions/workflows/ci.yml)
[![npm](https://img.shields.io/npm/v/opencode-model-price-intel)](https://www.npmjs.com/package/opencode-model-price-intel)
[![license](https://img.shields.io/npm/l/opencode-model-price-intel)](LICENSE)

An OpenCode 2 plugin for `/models` that shows model costs and Artificial
Analysis metrics next to each model. Every part is independently configurable:
input/output/cache prices, the Intelligence Index score, and AA's cost per
Intelligence Index task. It also opens a native `Model overview` dialog with a
sortable table of the enabled columns.

```text
/models
  GPT 6 Astra · in $2.5 out $15 · cache read $0.25 write $0 (2 tiers) · AA 56.9
  Kimi K3 · in $3 out $15 · cache read $0.3 write $3 · AA n/a
  Big Pickle · free · AA n/a
```

Enable `showCostPerIndex` to append AA's cost per task, or turn off the token
prices for a compact view:

```text
GPT 6 Astra · $2.5/$15/$0.25/$0 · AA 56.9 · AA $1.74/task
MiniMax M4 · AA $1.74/task
```

Token prices are USD per 1M tokens, read from the live OpenCode model registry.
AA data comes from Artificial Analysis and refreshes in the background. Scores
and cost/task values are cached, so the first `/models` render is instant and
the network never blocks it.

## Install

Requires OpenCode 2.4.x (the plugin pins `@opencode/plugin` to `2.4.5`) and
Node.js 20 or newer.

```sh
opencode plugin add opencode-model-price-intel
```

Or add it to `opencode.json(c)` yourself:

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "plugins": ["opencode-model-price-intel"]
}
```

Local checkout:

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "plugins": ["/absolute/path/to/opencode-model-price-intel"]
}
```

A plugin directory under `.opencode/plugins/` also loads automatically. Do not
list the same plugin twice.

### Options

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "plugins": [
    {
      "package": "opencode-model-price-intel",
      "options": {
        "decorateNames": true,
        "costFormat": "compact",
        "showTokenCost": true,
        "showIntelligenceIndex": true,
        "showCostPerIndex": false,
        "aaApiKey": "{env:ARTIFICIALANALYSIS_API_KEY}",
        "refreshHours": 12
      }
    }
  ]
}
```

| Option | Default | Meaning |
| --- | --- | --- |
| `decorateNames` | `true` | Append the configured price/AA summary to `/models` names. The `/model-pricing` dialog still works when this is off. |
| `costFormat` | `"detailed"` | `"detailed"` renders `in $2.5 out $15 · cache read $0.25 write $0`; `"compact"` renders `$2.5/$15/$0.25/$0`. |
| `showTokenCost` | `true` | Show input, output, and cache prices on `/models` names and in the overview table. Set `false` for an AA-only row: `Model · AA $1.74/task`. |
| `showIntelligenceIndex` | `true` | Show the Artificial Analysis Intelligence Index score on `/models` names and as a table column. Set `false` to hide it. |
| `showCostPerIndex` | `false` | Show Artificial Analysis' cost per Intelligence Index task (USD) on `/models` names and as a `COST/TASK $` table column. Live AA data only; the bundled snapshot has scores but not costs. |
| `aaApiKey` | unset | Artificial Analysis API key. Falls back to `ARTIFICIALANALYSIS_API_KEY`. Without either, the public leaderboard page is used. |
| `refreshHours` | `12` | AA cache TTL and refresh interval, clamped to `1..596` hours. |

Invalid option values log one warning and fall back to the defaults.

## Usage

Open the native model picker with `/models`. Each row's name carries the
one-line summary:

```text
GPT 6 Astra · Turbo · in $2.5 out $15 · cache read $0.25 write $0 (2 tiers) · AA 56.9
```

Multi-tier models show the tier count; the `/models` row itself stays a single
line. With `showCostPerIndex: true`, AA's weighted average cost per Intelligence
Index task is appended too:

```text
GPT 6 Astra · Turbo · in $2.5 out $15 · cache read $0.25 write $0 · AA 56.9 · AA $1.74/task
```

Set `showIntelligenceIndex: false` and/or `showCostPerIndex: false` to keep only
the segments you prefer. The same switches hide the corresponding columns in
`/model-pricing`. Set `showTokenCost: false` to drop the input/output/cache
segment entirely, which gives an AA-only row:

```text
MiniMax M4 · AA $1.74/task
GLM-5.4 · AA 41.7 · AA $5.08/task
```

For the full table, run `/model-pricing` (or `/prices`). It opens a native TUI
dialog titled `Model overview` with an aligned, scrollable table using the
enabled price, cost/task, and score columns. Click any column header to sort by
it; click the same header again to reverse the order. The active header shows
`▲` (ascending) or `▼` (descending), and multi-tier models stay together with
their continuation rows. The dialog can be dismissed with `Esc`, `Ctrl+C`, or a
click outside. The command handler is a toggle, so invoking it again while the
dialog is open closes it (the dialog is modal, so `Esc` is the usual path from
the prompt). The table is a TUI feature; the `/models` decoration is
server-side and works in every client.

The TUI part asks the server for structured rows over RPC, so the dialog uses
the same live registry and AA cache as `/models`. It does not send a prompt
or make a model call. The table is laid out for the current terminal width and
scrolls vertically (and horizontally when the window is narrow).

## How it works

- Prices come from `Model.Info.cost` in the live OpenCode registry. The plugin
  does not bundle a price table and does not convert currencies.
- AA data is fetched from the Free Data API when a key is configured, otherwise
  from the public leaderboard page. The index version
  (including patch releases such as v5.0.1) is read from the live payload, so
  new releases are adopted automatically. When `showCostPerIndex` is on, the
  same payload supplies AA's weighted average USD cost per Intelligence Index
  task (`intelligenceIndexCostPerTask`, or the API's nested
  `artificial_analysis_intelligence_index_cost.cost_per_task.total_cost`).
- A bundled v5.0.1 snapshot (captured 2026-11-14) is registered before any
  network or storage work, so the first render is immediate. It is only merged
  with live data from the exact same index version.
- The last good result is cached in OpenCode plugin storage for `refreshHours`.
  A cache older than 30 days is ignored. The cache schema version is part of the
  storage key, so upgrades that add fields (such as cost/task) force one fresh
  fetch instead of serving incomplete data.
- The model registry reloads only when the AA data actually changes.
- The TUI part is registered through the package's `./tui` export and fetches
  the table through the server-side RPC in `./rpc`.
- Unscored models show `AA n/a`. A model with no registry cost shows
  `pricing n/a` (or `n/a` in compact mode). Models without a published AA
  cost/task value show `AA cost n/a` on names or `n/a` in the table.

## Limitations

- The built-in picker has no plugin column API, so the summary is appended to
  the model **name**. Set `decorateNames: false` to leave names untouched.
- Prices are catalog prices, not your invoice. Providers can add surcharges,
  discounts, or regional pricing that the registry does not carry.
- AA scores are comparative within one index version. The plugin never mixes
  scores from different versions, including patch releases.
- Cost per Intelligence Index task comes from live AA data. The bundled
  snapshot contains scores only, so `COST/TASK $` shows `n/a` until a live fetch
  succeeds. AA does not publish the metric for every model or variant; those
  entries show `n/a` even with live data. AA computes the metric from its own
  evaluation runs, so it can differ from a simple registry-price calculation.
- The plugin only decorates the model list and renders the overview dialog. It
  does not route requests or change model selection.
- The `/model-pricing` dialog requires the TUI. Other clients still get the
  `/models` decoration.

## Development

Requires Node.js 20 or newer.

```sh
npm ci
npm run typecheck
npm test
npm pack --dry-run
```

The package exports raw TypeScript (`src/index.ts`, `src/rpc.ts`, and
`src/tui.tsx`); OpenCode 2.4.x transpiles it at load. Plain Node cannot import
the installed package from `node_modules`. The TUI part uses the host's
`@opentui` packages, declared as peer dependencies.

## Attribution

Scores, cost-per-task values, and related model data are produced by
[Artificial Analysis](https://artificialanalysis.ai/). The `Model overview`
dialog carries the source, index version, capture/fetch date, and attribution
link. See [`NOTICE`](NOTICE) and [`SNAPSHOT-NOTICE.md`](SNAPSHOT-NOTICE.md)
for further provenance.

## License

MIT. See [LICENSE](LICENSE).
