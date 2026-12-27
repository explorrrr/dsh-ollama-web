# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.5.6] - 2026-12-28

### Changed

- CodeQL workflow pinned to `github/codeql-action` 4.39.7, which includes the
  GHSA-r4rr-x8p7-qv2x security fix. The `dist` output is identical to 2.5.5 and
  the production dependency set is unchanged.

## [2.5.5] - 2026-12-21

### Changed

- CI and release workflows pinned to `actions/setup-node` 7.2.0, and the CodeQL
  workflow pinned to `github/codeql-action` 4.39.6. The `dist` output is
  identical to 2.5.4 and the production dependency set is unchanged.

## [2.5.4] - 2026-12-06

### Changed

- CodeQL workflow pinned to `github/codeql-action` 4.39.5, and the
  `@types/node` development dependency bumped to 22.20.7. The `dist` output is
  identical to 2.5.3 and the production dependency set is unchanged.

## [2.5.3] - 2026-11-23

### Changed

- Development toolchain aligned with DSH 0.2.2-rc.5 (`@deepseek-ai/dsh-web`
  0.2.2-rc.5 devDependency), with the pnpm `minimumReleaseAgeExclude` entries
  updated to match. The `dist` output is identical to 2.5.2 and the production
  dependency set is unchanged.
- dependency-review workflow pinned to `actions/dependency-review-action`
  5.0.1.

## [2.5.2] - 2026-11-16

### Changed

- Development toolchain aligned with DSH 0.2.2-rc.2 (`@deepseek-ai/dsh-web`
  0.2.2-rc.2 devDependency), with the pnpm `minimumReleaseAgeExclude` entries
  updated to match. The `dist` output is identical to 2.5.1 and the production
  dependency set is unchanged.

## [2.5.1] - 2026-11-11

### Changed

- GitHub Actions pins updated to `github/codeql-action` 4.39.3 and
  `pnpm/action-setup` 6.1.1.
- Development toolchain aligned with DSH 0.2.2-rc.1 (`@deepseek-ai/dsh-web`
  0.2.2-rc.1, `@deepseek-ai/cordis` ^4.1.0, `@deepseek-ai/schemastery`
  ^3.19.0), resolving a single copy of each. The schemastery runtime is
  unchanged; the `dist` output is identical to 2.5.0.

## [2.5.0] - 2026-10-26

### Added

- `web.searchProvider` / `web.fetchProvider` switches in the row settings card,
  with effective-provider status and warnings for a partial `web` row config.
- `UpdateStatus.records` and an update-card warning when the profile
  `package.json` or `pnpm-lock.yaml` records a different version from the
  installed package.

### Changed

- The card writes the provider selection through `ctx.configForms.get('web')`
  and writes `enableFetchProvider` together with `web.fetchProvider: ollama`.
- `reconcileProfileRecords` rewrites only an exact profile `package.json` pin
  after a successful swap and reports a stale lockfile instead of editing it.

### Security

- The updater still runs no npm/pnpm command or lifecycle script. The manifest
  write is atomic, limited to the `dsh-ollama-web` dependency value, and
  preserves the rest of the profile manifest. `pnpm-lock.yaml` is not rewritten.

## [2.4.1] - 2026-10-25

### Changed

- CI only: the release workflow uses `actions/upload-artifact` 7.0.2 and
  `actions/download-artifact` 8.0.2 (Node.js 24, digest-verified downloads),
  and CodeQL uses `github/codeql-action` 4.39.1.

### Notes

- No change to the published package files or behavior.

## [2.4.0] - 2026-10-20

### Added

- An opt-in `OllamaFetchProvider` for `/api/web_fetch`, registered on DSH's
  fetch seam with the live `enableFetchProvider` setting.
- `fetchPath`, `fetchTimeoutMs` and `fetchMaxChars` config fields, plus a live
  fetch toggle and fetch fields in the settings card.
- URL validation, content/link sanitization and fetch-specific error codes
  (`WEB_FETCH_TIMEOUT`, `WEB_FETCH_TOO_LARGE`, `WEB_REDIRECT_BLOCKED`,
  `WEB_INVALID_URL`, `WEB_BLOCKED_URL`).

### Changed

- The default `web_fetch` remains DSH's HTTP provider. The Ollama provider is
  selected only with `enableFetchProvider: true` and
  `web.fetchProvider: ollama`.
- `buildEndpoint()` is generalized to validate `fetchPath` with the same origin
  and base-path rules as `searchPath`.

### Security

- The provider rejects non-http(s), credential-bearing, oversized and obvious
  local/private URLs before sending them to Ollama.
- Fetch results are capped and errors omit the API key, URL and upstream body.
- Ollama's target status/final URL are unavailable; successful results use a
  synthetic HTTP 200.

### Notes

- No new runtime dependency or lifecycle script.

## [2.3.0] - 2026-10-19

### Added

- Opening the plugin's update screen now performs a fresh update check when
  the last successful check is older than five minutes. The manual **Check for
  updates** button still checks at any time. A failed automatic check leaves
  the cached status visible.

## [2.2.0] - 2026-10-19

### Added

- The bundle detail page now shows the same Buy Me a Coffee support card as the
  settings card, below the Updates section. The link stays inert until the
  person clicks it.

## [2.1.0] - 2026-10-19

### Added

- The updater now compares the running DSH version (`DSH_CLIENT_VERSION` or
  `DSH_APP_VERSION`) with the release's `engines.dsh`. A known-incompatible
  release is reported as incompatible and blocked; automatic updates only
  install releases that accept the running DSH, while unverifiable compatibility
  pauses auto-update but leaves manual installation available.
- The settings card's support link is now a yellow Buy Me a Coffee button with
  the cup logo inlined as SVG, so the support action is easier to find. The
  logo does not make an external request.

## [2.0.0] - 2026-10-19

### Added

- The package now also ships the Web UI client bundle (`client.js`) with a
  `dsh.client` declaration and a `./client` export. One `ollama-web` Loader row
  serves both halves.

### Changed

- Update checks and installs target the single package: one packument, one
  tarball and one installed package. The status shape reports `running` and
  `current` as single versions.
- Update state uses schema 2 and reads the 1.x host/client shape.
- The updater still stages every installed copy and keeps the atomic swap,
  journal, rollback and lock behavior.

### Removed

- The separate `dsh-ollama-web-client` package, its row and its CI/release
  steps.
- The `release-mismatch` error code and the `versionsMatch` / `clientInstalled`
  fields.

### Notes

- 1.x users must remove `dsh-ollama-web-client` before installing 2.0.0. The
  1.x auto-updater only installs the current major.
- An interrupted 1.x journal that names the old client package is still
  recoverable.

## [1.2.0] - 2026-10-19

### Changed

- `minimumReleaseAge` is opt-in. The updater waits only when the profile
  explicitly sets a positive integer; an unset, unreadable, invalid or `0`
  setting means no wait.
- An unknown publish time no longer pauses auto-update when no age is
  configured. When an age is configured, auto-update still pauses and the
  explicit install remains available.

### Security

- Journal host/client swaps and restore backups if a previous install was
  interrupted.
- Serialize installs per profile with a mode-0600 lock and reclaim stale locks
  from dead or expired processes.
- Validate persisted update release metadata and drop unsafe or inconsistent
  release URLs before exposing them to the client.
- Neutralize Markdown delimiters in search result URLs, titles and publish
  dates before they reach the DSH source list.
- Keep `searchPath` under the configured `baseURL` path prefix and reject
  percent-encoded traversal.
- Restrict `apiKeyEnv` to `OLLAMA_*` environment variable names so the settings
  card cannot resolve unrelated environment or credential references.

## [1.1.0] - 2026-10-18

### Added

- Update service and `/ollama-web-update` RPC: npm/npmmirror packument checks,
  host/client version agreement, `minimumReleaseAge`, SHA-512 SRI verification,
  safe tar extraction, atomic install with rollback, backup cleanup, and opt-in
  six-hourly same-major auto-update.
- Linked-install refusal and dependency-resolution validation before replacing
  an installed package.
- Tests for semver, registry fallback/age, tar safety, install/rollback, state
  persistence, the update service and the RPC routes.

### Security

- Update I/O is confined to `src/update/**`; `check-dist` and the security test
  reject filesystem access elsewhere.
- No npm lifecycle script runs; no API key, query, session or file data is sent
  to the registry.

## [1.0.0] - 2026-10-18

### Added

- Host package `dsh-ollama-web`: Ollama Cloud `/api/web_search` provider for the
  DSH `ctx.web` seam, with HTTPS-only endpoints, redirect refusal, response-byte
  caps, query/snippet caps, credential resolution and sanitized errors.
- Client package `dsh-ollama-web-client`: Web UI settings card for the host row
  `ollama-web`, using the `plugins.row.config` slot and the official settings
  primitives.
- Unit, security, integration and contract tests; package/CI checks.
- English and Japanese documentation, security policy and contribution guide.
