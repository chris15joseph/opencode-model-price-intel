# Release checklist — `opencode-model-price-intel`

**Status: published.** `1.0.0` was published to npm on 2026-11-07. The package
and repository were renamed from `opencode-model-pricing` to
`opencode-model-price-intel` on the same day to avoid the existing npm package
of the old name. Publishing now happens through the `publish` workflow using
npm trusted publishing (OIDC): pushing a `vX.Y.Z` tag runs the full release
gate and publishes directly. No npm token is stored in this repository or on
npm; pushing a release tag is the explicit publish approval by the repository
owner.

## Release status (2026-11-07)

- [x] Package metadata, plugin ID, log prefix, README, changelog, CI, and
      release docs renamed.
- [x] GitHub repository renamed; the old URL redirects.
- [x] `main` is the default branch and is protected; direct pushes are limited
      to the owner/administrators.
- [x] Repository is public.
- [x] `npm pack --dry-run` and `npm publish --dry-run` verified locally.
- [x] `npm publish --access public` completed; `latest` is `1.0.0`.
- [x] `v1.0.0` tag and GitHub release.
- [ ] Directory listings — opencode.im submitted; awesome-opencode is blocked
      by its 30-day/25-star traction rules; opencode.cafe needs a signed-in
      browser submission.

### npm registry state

| Version | Tag | Notes |
| --- | --- | --- |
| `1.0.0` | `latest` | Published from commit `01567dc`; this is what `opencode plugin add opencode-model-price-intel` installs. |
| `0.0.0-stage` | none | Stub published only to reserve the name. Untagged, not installed by `@latest`, and marked for deprecation. |

## Supported runtime

- OpenCode 2.4.5 (`@opencode/plugin` pinned to exactly `2.4.5`).
- Node.js `>=20` for development, tests, and CI. CI runs Node 20, 22, 24, and
  26.
- The package entry is raw TypeScript (`exports["."] = "./src/index.ts"`). The
  OpenCode 2.4.x plugin host transpiles it. Plain Node cannot import the
  installed package from `node_modules` (`ERR_UNSUPPORTED_NODE_MODULES_TYPE_STRIPPING`);
  Bun and the OpenCode host can. The CI smoke job imports a copy of the
  installed payload outside `node_modules` to validate the module graph.

## Versioning and tags

- Follow SemVer: `MAJOR.MINOR.PATCH`.
- `1.0.0` is the first release, published 2026-11-07.
- Tag releases as annotated tags: `vX.Y.Z` (for example `v1.0.0`).
- The tag must match `package.json` `version` exactly. Never move or re-point a
  published tag.
- Tag only after the full checklist below passes on the commit being released.
- Do not tag or publish from a dirty working tree.

## Release checklist

### Pre-release gates

- [ ] Working tree clean (`git status --short` empty) and the release commit is
      on `main`.
- [ ] `npm ci` succeeds from the committed `package-lock.json`.
- [ ] `npm run typecheck` exits 0. Do not release while it fails.
- [ ] `npm test` passes on Node 20, 22, 24, and 26.
- [ ] CI matrix is green, including the `pack + install smoke` job.
- [ ] `npm pack --dry-run` contains only `package.json`, `README.md`,
      `LICENSE`, `NOTICE`, and `src/`. Tests, fixtures, lockfiles, and archives
      must not be shipped.
- [ ] `npm audit --omit=dev` has been re-run and the result is recorded below.
- [ ] `CHANGELOG.md` has an entry for the version and the date is set when
      released (it stays `Unreleased` until then).
- [ ] README claims match code and live behavior.
- [ ] No secrets, `node_modules/`, `*.tgz`, or coverage output are tracked.
- [ ] Release approval: pushing the `vX.Y.Z` tag (which triggers the publish
      workflow) is the recorded approval by the repository owner.
- [ ] The npm package's trusted publisher lists this repository and the
      `publish.yml` workflow (npmjs.com → package settings → Trusted
      publishing).

### Tag and publish (tag push triggers the publish workflow)

1. Update `CHANGELOG.md`: replace `Unreleased` with the release date.
2. Commit the release notes.
3. Create the annotated tag:
   `git tag -a vX.Y.Z -m "vX.Y.Z"`
4. Push the tag: `git push origin vX.Y.Z`.
5. The `publish` workflow (`.github/workflows/publish.yml`) verifies the tag
   matches `package.json`, runs the full gate (`npm ci`, typecheck, tests,
   `npm pack --dry-run`), and publishes with npm trusted publishing (OIDC).
   Publishing requires the package's npm trusted publisher to list this
   repository and workflow (`publish.yml`); a mismatch fails the publish.
   Provenance attestations are generated automatically.
6. Create the GitHub release from `CHANGELOG.md`.
7. Never publish with a local shell or a traditional npm token; if OIDC
   publishing fails, fix the trusted-publisher configuration instead of
   falling back to a token.

## Dependency audit (2026-11-02)

Command: `npm audit --omit=dev` (also `npm audit` for the full tree).

```text
24 moderate severity vulnerabilities
0 high, 0 critical, 0 low, 0 info
```

The install tree is 273 packages (about 201 MB on disk) because
`@opencode/plugin@2.2.5` pulled `@opencode/client`, `@opencode/schema`,
`@opencode/util`, `effect`, and, through `@opencode/util`, the npm
publishing/sigstore stack (`pacote`, `sigstore`, `tuf-js`, `@tufjs/models`,
`make-fetch-happen`, `cacache`, `glob`, `minimatch`, `npm-packlist`, and
related packages). The advisories are transitive and moderate (denial of
service / glob/minimatch and sigstore/TUF paths); most report "no fix
available" under the pinned 2.2.5 tree.

**These advisories are not fixed by this change.** They are documented as a
host-provided runtime risk: the plugin uses only `Plugin.define` from
`@opencode/plugin`, and the actual OpenCode host provides the plugin runtime.
The dependency is exact-pinned and the lockfile makes the tree reproducible.
`npm audit fix` was not run because it would change the pinned tree without a
compatibility test. Re-run `npm audit --omit=dev` at every release and revisit
when a newer `@opencode/plugin` release updates the transitive stack.

## Cross-repo duplication decision (2026-11-02)

The small cache/TTL/fetch/interval helpers stay **duplicated** between
`opencode-model-price-intel` and `opencode-zero-retention-models` for 1.0.0.

Rationale:

- The duplicated surface is small (cache freshness check, storage get/set,
  fetch fallback, interval setup and cleanup).
- The two plugins have different failure semantics (per-source AA degradation
  vs. policy-page completeness), so premature unification would either leak
  one plugin's policy into the other or add options the other does not need.
- A shared package would add a third versioned artifact, another publish/tag
  path, and another supply-chain surface for a few dozen lines.
- Revisit extraction only if a **third** plugin appears, or if the helpers grow
  past roughly 100 lines or start to diverge in behavior. Until then, keep the
  implementations side-by-side and review both repositories together.

## Shared cross-repo review checklist

Use this for every change to either plugin:

- [ ] `package.json`: exact `@opencode/plugin` pin (`2.4.5`),
      `engines.node >= 20`, `repository`, `author`, `homepage`, `bugs`,
      `publishConfig.access = public`, and a `files` allowlist.
- [ ] `package-lock.json` committed; CI uses `npm ci`; no `node_modules/`,
      `*.tgz`, or coverage output tracked.
- [ ] `tsconfig.json`: `strict`, `noEmit`, `module`/`moduleResolution`
      `NodeNext`, `allowImportingTsExtensions`, `types: ["node"]`,
      `skipLibCheck`; includes `src` and `test`.
- [ ] Scripts: `typecheck` (`tsc --noEmit`), `test` (`node --test test/`), and
      `prepublishOnly` (`npm run typecheck && npm test`).
- [ ] CI: Node 20/22/24/26 matrix, `npm ci`, typecheck, tests,
      `npm pack --dry-run`, and a packed-install smoke job. **No publish job.**
- [ ] `LICENSE` (MIT, 2026), `CHANGELOG.md`, this `RELEASE.md`, and fixture
      provenance under `test/fixtures/README.md`.
- [ ] `NOTICE` for third-party data where required (Artificial Analysis in
      `opencode-model-price-intel`).
- [ ] `npm audit --omit=dev` recorded; advisories documented, never silently
      claimed as fixed.
- [ ] Tarball contains only `package.json`, `README.md`, `LICENSE`, intended
      `NOTICE`, and `src/`; tests/fixtures are excluded.
- [ ] README refresh/caching/install/attribution claims match behavior.
- [ ] Version, changelog, and `vX.Y.Z` tag agree; publish approval recorded.
