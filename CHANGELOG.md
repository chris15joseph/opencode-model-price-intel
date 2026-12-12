# Changelog

All notable changes to `opencode-model-price-intel` are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.3.0] - 2026-12-12

### Added

- `showCostPerIndex` (default `false`) shows Artificial Analysis' weighted
  average USD cost per Intelligence Index task on `/models` names and as a
  `COST/TASK $` column in `/model-pricing`.
- `showTokenCost` (default `true`) hides the input/output/cache price segment
  from `/models` names and the corresponding columns from `/model-pricing`, for
  an AA-only view.
- `showIntelligenceIndex` (default `true`) independently hides the AA score from
  `/models` names and the overview table, so each AA value can be shown or
  hidden separately.

### Fixed

- The AA score cache key was bumped so a cache written before the
  cost-per-index field existed is discarded on upgrade. Previously a fresh
  `refreshHours` cache kept serving cost-less entries, which made every
  `COST/TASK $` value show `n/a` until the cache expired.

### Changed

- The cost column is labelled `COST/TASK $`, and the dialog title is the more
  general `Model overview`.
- The dialog description now adapts to the enabled columns instead of always
  saying "Prices per 1M tokens" and "Scores".

## [1.2.1] - 2026-12-08

### Changed

- `@opencode/plugin` pin bumped to `2.4.5` (identical `Plugin` entry types;
  the diff from `2.2.5` is additive experimental automation/push domains).
  Matches the installed OpenCode host (2.4.5) and the `opencode-zdr-models`
  bump.

### Added

- A tag-triggered `publish` workflow using npm trusted publishing (OIDC):
  pushing `vX.Y.Z` runs the release gate and publishes directly; no npm
  token exists in the repository. Provenance attestations are generated
  automatically.

## [1.2.0] - 2026-11-14

### Changed

- The Artificial Analysis index version is read from the live payload,
  including patch releases (`v5.0.1`), instead of assuming `v5.0`. Snapshot
  fallback merging now requires an exact version match so scores from an older
  patch are never presented as current.
- The no-key page source is now the public model leaderboard, which carries the
  complete scored-variant dataset (a superset of the model-list page). The
  bundled snapshot was regenerated at v5.0.1 (captured 2026-11-14). The score
  cache key was bumped so existing v5.0 caches are refreshed immediately.

### Fixed

- AA scores no longer disappear when the OpenCode model ID and display name
  resolve to different exact entries. A checkpoint-scored model such as
  `DeepSeek V4.1 Flash 1017` now uses its scored entry instead of reporting
  `AA n/a`; two genuinely different scores are still treated as ambiguous.
- Vendor-prefixed Artificial Analysis names now match their OpenCode short
  names (for example `Tencent Hy4` -> `Hy4`), without letting unrelated model
  families absorb each other's scores.
- Snapshot regeneration now refreshes existing entries from the current index
  version and turns previously scored entries into `null` when AA no longer
  scores them, rather than retaining stale scores.

## [1.1.0] - 2026-11-07

### Changed

- `/model-pricing` and `/prices` now open a native TUI dialog with an aligned,
  scrollable table. The dialog closes with Escape, Ctrl+C, or a click outside.
  The RPC returns structured rows plus pre-rendered text, so the TUI can lay
  the table out for the current terminal width while other clients still get a
  readable fallback. Previously the server command injected a synthetic
  session message, which was delivered to the model instead of displayed.
- The `/model-pricing` dialog's column headers are clickable. Sorting by model,
  provider, tier, input, output, cache, or AA keeps multi-tier models grouped
  with their continuation rows, toggles ascending/descending on repeat clicks,
  and marks the active header with `▲`/`▼`.

## [1.0.0] - 2026-11-07

First public release.

### Changed

- A `0.0.0-stage` stub was published first only to reserve the npm name. It is
  untagged and not what `opencode plugin add opencode-model-price-intel`
  installs; `latest` points at `1.0.0`.

### Added

- `/model-pricing` command (alias `/prices`) that prints the full per-model
  pricing and Artificial Analysis Intelligence Index table.
- Per-model `/models` decoration with input/output/cache prices and the
  Intelligence Index score, including multi-tier pricing labels.
- Live Artificial Analysis fetch with a bundled v5.0 snapshot fallback,
  version/date provenance, and an explicit "AA n/a" state for unscored models.
- Plugin storage cache with a validated payload shape and periodic refresh.
- CI matrix on Node 20, 22, 24, and 26 with `npm ci`, typecheck, unit tests,
  `npm pack --dry-run`, and a packed-install smoke job.
- MIT `LICENSE` (2026), `NOTICE` for Artificial Analysis attribution,
  `CHANGELOG.md`, `RELEASE.md`, fixture provenance, and package metadata
  (`repository`, `author`, `homepage`, `bugs`, `publishConfig`, `keywords`).
- Pinned `@opencode/plugin@2.2.5`, committed `package-lock.json`, and
  `engines.node >= 20`.

### Fixed

- `/model-pricing` and `/prices` now read the `ModelListOutput.data` envelope
  instead of iterating the response object.
- Model transforms and commands are registered before network/storage work;
  the first render uses snapshot/cache data and refreshes in the background.
- Invalid `refreshHours` values fall back to a safe finite interval, refresh
  ticks cannot overlap, and cleanup clears the timer and aborts in-flight work.
- Storage/cache failures and corrupt cache payloads no longer prevent the
  plugin from loading or decorating models.
- Artificial Analysis fetching uses the Free API endpoint, validates response
  shape/pagination, keeps per-source abort budgets, and preserves snapshot
  capture dates/versions.
- Pricing output corrects context-tier labels, preserves published precision,
  handles free/paid detection, and resolves remaining `lookupScore`/variant
  ambiguities.
- Package release hygiene: exact dependency pin, lockfile, strict typecheck
  config, LICENSE, CI, audit documentation, and fixture provenance.
- README refresh/caching, install, multi-tier, and attribution claims are
  aligned with the actual behavior.

### Security

- `npm audit --omit=dev` reports 24 moderate advisories in the transitive
  `@opencode/plugin@2.2.5` install tree (publishing/sigstore/glob/minimatch
  paths). They are documented as host-provided runtime risk in `RELEASE.md`
  and are **not** claimed as fixed.
