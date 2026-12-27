# Smoke results

Date: 2026-12-28 (2.5.6); 2.5.5, 2.5.4, 2.5.3, 2.5.2, 2.5.1, 2.5.0, 2.4.1,
2.4.0, 2.3.0, 2.2.0, 2.1.0, 2.0.0, 1.2.0 and 1.1.0 checks were recorded
earlier.

Environment: DSH 0.2.1-rc.2, macOS. The 2.5.6, 2.5.5, 2.5.4, 2.5.3, 2.5.2,
2.5.1, 2.5.0, 2.4.1 and 2.4.0 checks are package-level unless noted; the full
isolated DSH/browser result remains the 1.2.0 run below. The 2.5.6, 2.5.5,
2.5.4 and 2.5.3 typechecks used the DSH 0.2.2-rc.5 development types (2.5.2
used rc.2; 2.5.1 used rc.1); the tested matrix in COMPATIBILITY.md stays at
0.2.1-rc.2.

## 2.5.6 toolchain-only patch checks (local)

- [x] `CI=true pnpm verify` passed: typecheck, build, 193 tests,
      `check-versions`, `check-dist`, `check-client` and release-notes
      extraction (`version ok: dsh-ollama-web@2.5.6`).
- [x] `node scripts/smoke.mjs` passed: search provider plus optional fetch
      provider registration.
- [x] `pnpm audit --prod` found no known vulnerabilities.
- [x] `npm pack --dry-run` includes `client.js`, `dist/index.js`,
      `dist/fetch-provider.js`, `dist/update/install.js`,
      `dist/update/records.js`, `dist/update/service.js`,
      `cordis.patch.yml` and `package.json` at 2.5.6 (69 files).
- [x] The built `dist` output is byte-identical to 2.5.5 (42 files, directory
      comparison against the 2.5.5 build); `client.js` is identical too.
- [x] The CodeQL pin `536ab0cf61cdc964bbc218ac93b5274e7c297b2c` is the commit of
      the annotated tag `v4.39.7` and is used for both `init` and `analyze`.
- [x] The workspace resolves one Schemastery 3.19.0 and Cordis 4.1.0 copy.
- [x] PR #64 (cordis 4.2.1 + @types/node 22.20.8) and #65 (schemastery 3.20.1)
      were reviewed but not merged: #64 fails the DSH WebRuntime integration
      test with cordis 4.2.1, and #65 fails typecheck from dual schemastery
      copies (3.19.0 via dsh-web 0.2.2-rc.5 and 3.20.1 from the bump).
- [x] npm `latest` points to `2.5.6`; the GitHub Release `v2.5.6` has
      `dsh-ollama-web-2.5.6.tgz` (94,863 bytes) and `SHA512SUMS`.
- [x] Published `dsh-ollama-web@2.5.6` tarball SHA-512 matches npm
      `dist.integrity` and the GitHub Release `SHA512SUMS`
      (`28645f0d9e4a886c850eecca6a684b02154095b5fba55cf1609d564b52790f28a12f7e544e568816a1276f9a15d3d90871026975b25ee84825c07720b3c411b4`).
- [x] Published package contains `client.js`, `dist/index.js`,
      `dist/fetch-provider.js`, `dist/update/service.js`,
      `dist/update/install.js`, `dist/update/records.js` and
      `cordis.patch.yml`; the packaged manifest is 2.5.6 with only
      `@deepseek-ai/schemastery` as a runtime dependency.
- [x] SLSA provenance subject is `pkg:npm/dsh-ollama-web@2.5.6` with the same
      digest; workflow ref is `refs/tags/v2.5.6`, path is
      `.github/workflows/release.yml`, and commit is
      `6227a3a840eeb8bda1ef8f27a3d807103ada8710`.
- [x] The tag-triggered release (`runs/52146043066`) published the package on
      the first attempt. The registry still reported "being processed" when
      the two-minute poll expired, so the failed `publish` job was re-run
      (attempt 2); it skipped the publish step and created the GitHub Release
      and assets.
- [x] PR CI passed on #68 and #69, including `test (22)`, `test (24)`,
      `analyze`, `review` and CodeQL. Main CI also passed after the release
      merge (`runs/52146028723`).
- [ ] The packaged DSH/browser card smoke was not rerun. The runtime bundle and
      `dist` output are identical to 2.5.5; the toolchain-only change does not
      alter the card.

## 2.5.5 toolchain-only patch checks (local)

- [x] `CI=true pnpm verify` passed: typecheck, build, 193 tests,
      `check-versions`, `check-dist`, `check-client` and release-notes
      extraction (`version ok: dsh-ollama-web@2.5.5`).
- [x] `node scripts/smoke.mjs` passed: search provider plus optional fetch
      provider registration.
- [x] `pnpm audit --prod` found no known vulnerabilities.
- [x] `npm pack --dry-run` includes `client.js`, `dist/index.js`,
      `dist/fetch-provider.js`, `dist/update/install.js`,
      `dist/update/records.js`, `dist/update/service.js`,
      `cordis.patch.yml` and `package.json` at 2.5.5 (69 files).
- [x] The built `dist` output is byte-identical to 2.5.4 (42 files, directory
      comparison against a clean 2.5.4 worktree build); `client.js` is
      identical too.
- [x] The setup-node pin `8fccf151e3ba8038c300f83b40c8fd1e94f9c5ce` is the
      commit of v7.2.0 and is used in CI and both release jobs; the CodeQL pin
      `819595899d1cfe1cc8699600736abce75d59edb3` is the commit of v4.39.6 and is
      used for both `init` and `analyze`.
- [x] The workspace resolves one Schemastery 3.19.0 and Cordis 4.1.0 copy.
- [x] npm `latest` points to `2.5.5`; the GitHub Release `v2.5.5` has
      `dsh-ollama-web-2.5.5.tgz` (94,810 bytes) and `SHA512SUMS`.
- [x] Published `dsh-ollama-web@2.5.5` tarball SHA-512 matches npm
      `dist.integrity` and the GitHub Release `SHA512SUMS`
      (`9c12d16459c649ea6005ee2ceb3af1a4ec62c45ad4616d727d4984c4f23af71810926c2a99e9056dedcce7ac91c8df41bde8b6837a9e22b438d48097f39c6e73`).
- [x] Published package contains `client.js`, `dist/index.js`,
      `dist/fetch-provider.js`, `dist/update/service.js`,
      `dist/update/install.js`, `dist/update/records.js` and
      `cordis.patch.yml`; the packaged manifest is 2.5.5 with only
      `@deepseek-ai/schemastery` as a runtime dependency.
- [x] SLSA provenance subject is `pkg:npm/dsh-ollama-web@2.5.5` with the same
      digest; workflow ref is `refs/tags/v2.5.5`, path is
      `.github/workflows/release.yml`, and commit is
      `f154fa26d2c45b7c840ac1f4724e0caf69b3baf8`.
- [x] The tag-triggered release (`runs/50793288258`) published the package on
      the first attempt. The registry still reported "being processed" when
      the two-minute poll expired, so the failed `publish` job was re-run
      (attempt 2); it skipped the publish step and created the GitHub Release
      and assets.
- [x] PR CI passed on #62, #63 and #66, including `test (22)`, `test (24)`,
      `analyze`, `review` and CodeQL. Main CI also passed after the release
      merge (`runs/50793264284`).
- [ ] The packaged DSH/browser card smoke was not rerun. The runtime bundle and
      `dist` output are identical to 2.5.4; the toolchain-only change does not
      alter the card.

## 2.5.4 toolchain-only patch checks (local)

- [x] `CI=true pnpm verify` passed: typecheck, build, 193 tests,
      `check-versions`, `check-dist`, `check-client` and release-notes
      extraction (`version ok: dsh-ollama-web@2.5.4`).
- [x] `node scripts/smoke.mjs` passed: search provider plus optional fetch
      provider registration.
- [x] `pnpm audit --prod` found no known vulnerabilities.
- [x] `npm pack --dry-run` includes `client.js`, `dist/index.js`,
      `dist/fetch-provider.js`, `dist/update/install.js`,
      `dist/update/records.js`, `dist/update/service.js`,
      `cordis.patch.yml` and `package.json` at 2.5.4 (69 files).
- [x] The built `dist` output is byte-identical to 2.5.3 (42 files, directory
      comparison against a clean 2.5.3 worktree build); `client.js` is
      identical too.
- [x] The CodeQL pin `915412ff23e8b7659517e607487dbeae018f2934` is the commit
      of the annotated tag `v4.39.5` and is used for both `init` and `analyze`;
      the `@types/node@22.20.7` lockfile integrity matches the registry.
- [x] npm `latest` points to `2.5.4`; the GitHub Release `v2.5.4` has
      `dsh-ollama-web-2.5.4.tgz` (94,753 bytes) and `SHA512SUMS`.
- [x] Published `dsh-ollama-web@2.5.4` tarball SHA-512 matches npm
      `dist.integrity` and the GitHub Release `SHA512SUMS`
      (`37005e6b761bc9bcc877e36421bb6723195656149cc8ddcfbac3d0e0aa7eb688e7cdaed72edfd49fa04f7fbae75056029c50ad1a8fae5bc622ccf36fd04efc5d`).
- [x] Published package contains `client.js`, `dist/index.js`,
      `dist/fetch-provider.js`, `dist/update/service.js`,
      `dist/update/install.js`, `dist/update/records.js` and
      `cordis.patch.yml`; the packaged manifest is 2.5.4 with only
      `@deepseek-ai/schemastery` as a runtime dependency.
- [x] SLSA provenance subject is `pkg:npm/dsh-ollama-web@2.5.4` with the same
      digest; workflow ref is `refs/tags/v2.5.4`, path is
      `.github/workflows/release.yml`, and commit is
      `e4856310a4cc7e0edc2ff03cb813c6d316768b4d`.
- [x] The tag-triggered release (`runs/47604474955`) published the package on
      the first attempt. The registry still reported "being processed" when
      the two-minute poll expired, so the failed `publish` job was re-run; it
      skipped the publish step and created the GitHub Release and assets.
- [x] PR CI passed on #58, #59 and #60, including `test (22)`, `test (24)`,
      `analyze`, `review` and CodeQL.
- [ ] The packaged DSH/browser card smoke was not rerun. The runtime bundle and
      `dist` output are identical to 2.5.3; the toolchain-only change does not
      alter the card.

## 2.5.3 toolchain-only patch checks (local)

- [x] `CI=true pnpm verify` passed: typecheck, build, 193 tests,
      `check-versions`, `check-dist`, `check-client` and release-notes
      extraction (`version ok: dsh-ollama-web@2.5.3`).
- [x] `node scripts/smoke.mjs` passed: search provider plus optional fetch
      provider registration.
- [x] `pnpm audit --prod` found no known vulnerabilities.
- [x] `pnpm install --frozen-lockfile --config.minimumReleaseAge=10080` passes.
      Before the `minimumReleaseAgeExclude` update, the same command failed with
      `ERR_PNPM_MINIMUM_RELEASE_AGE_VIOLATION` on the nine 0.2.2-rc.5 DSH
      packages.
- [x] `npm pack --dry-run` includes `client.js`, `dist/index.js`,
      `dist/fetch-provider.js`, `dist/update/install.js`,
      `dist/update/records.js`, `dist/update/service.js`,
      `cordis.patch.yml` and `package.json` at 2.5.3 (69 files).
- [x] The built `dist` output is byte-identical to 2.5.2 (42 files, directory
      comparison against a clean 2.5.2 worktree build); `client.js` is
      identical too.
- [x] The development workspace typechecks against the `@deepseek-ai/dsh-web`
      0.2.2-rc.5 type surface with a single `@deepseek-ai/schemastery` 3.19.0
      and a single `@deepseek-ai/cordis` 4.1.0.
- [x] The rc.5 type changes used here are additive: `WebSearchRequest` gains an
      optional `llmProvider`, and an unpinned search prefers the DeepSeek
      provider for the request's model route. The settings card pins
      `web.searchProvider: ollama`, so the supported path is unchanged. The 193
      tests include the real rc.5 `WebRuntime` integration path.
- [x] npm `latest` points to `2.5.3`; the GitHub Release `v2.5.3` has
      `dsh-ollama-web-2.5.3.tgz` (94,700 bytes) and `SHA512SUMS`.
- [x] Published `dsh-ollama-web@2.5.3` tarball SHA-512 matches npm
      `dist.integrity` and the GitHub Release `SHA512SUMS`
      (`9022ed47aac29efb2e172e2e04b38ac67909f65e901da5bf7f66ec59758b7d676e1ca30e9d4c8fbf28884ad346f910e1a1c1ffd1115dc159949e844549184b72`).
- [x] Published package contains `client.js`, `dist/index.js`,
      `dist/fetch-provider.js`, `dist/update/service.js`,
      `dist/update/install.js`, `dist/update/records.js` and
      `cordis.patch.yml`; the packaged manifest is 2.5.3 with only
      `@deepseek-ai/schemastery` as a runtime dependency.
- [x] SLSA provenance subject is `pkg:npm/dsh-ollama-web@2.5.3` with the same
      digest; workflow ref is `refs/tags/v2.5.3`, path is
      `.github/workflows/release.yml`, and commit is
      `9b81de534dad9897586e3be34b8851a51edc830d`.
- [x] The tag-triggered release (`runs/45092948808`) passed the build and
      publish jobs in one pass, including the `npm` environment wait timer.
- [x] PR CI passed on #54, #55 and #56, including `test (22)`, `test (24)`,
      `analyze`, `review` and CodeQL.
- [ ] The packaged DSH/browser card smoke was not rerun. The runtime bundle and
      `dist` output are identical to 2.5.2; the toolchain-only change does not
      alter the card.

## 2.5.2 toolchain-only patch checks (local)

- [x] `CI=true pnpm verify` passed: typecheck, build, 193 tests,
      `check-versions`, `check-dist`, `check-client` and release-notes
      extraction (`version ok: dsh-ollama-web@2.5.2`).
- [x] `node scripts/smoke.mjs` passed: search provider plus optional fetch
      provider registration.
- [x] `pnpm audit --prod` found no known vulnerabilities.
- [x] `pnpm install --frozen-lockfile --config.minimumReleaseAge=10080` passes.
      Before the `minimumReleaseAgeExclude` update, the same command failed with
      `ERR_PNPM_MINIMUM_RELEASE_AGE_VIOLATION` on the nine 0.2.2-rc.2 DSH
      packages.
- [x] `npm pack --dry-run` includes `client.js`, `dist/index.js`,
      `dist/fetch-provider.js`, `dist/update/install.js`,
      `dist/update/records.js`, `dist/update/service.js`,
      `cordis.patch.yml` and `package.json` at 2.5.2 (69 files).
- [x] The built `dist` output is byte-identical to 2.5.1 (42 files, directory
      comparison against a clean 2.5.1 worktree build).
- [x] The development workspace typechecks against the `@deepseek-ai/dsh-web`
      0.2.2-rc.2 type surface with a single `@deepseek-ai/schemastery` 3.19.0
      and a single `@deepseek-ai/cordis` 4.1.0.
- [x] The rc.2 type changes used here are additive (`title`, `description`,
      `listProviders`, `web/providers-changed`); the 193 tests include the real
      rc.2 `WebRuntime` integration path.
- [x] The rc.2 dependency bump also moved the development-only `zod` 4.4.3 →
      4.6.6, fixing Dependabot alert GHSA-mrhx-c7xc-m3w5. `zod` is not a
      production dependency of the package.
- [x] npm `latest` points to `2.5.2`; the GitHub Release `v2.5.2` has
      `dsh-ollama-web-2.5.2.tgz` (94,629 bytes) and `SHA512SUMS`.
- [x] Published `dsh-ollama-web@2.5.2` tarball SHA-512 matches npm
      `dist.integrity` and the GitHub Release `SHA512SUMS`
      (`bf868d48e41f2790a5155179f54876c941a6139f449b56a8c384a200ec6a798945fcffde8a36fc4e8943ffefa0d156edde6e1578e50dae7a20269c7ea9308ab9`).
- [x] Published package contains `client.js`, `dist/index.js`,
      `dist/fetch-provider.js`, `dist/update/service.js`,
      `dist/update/install.js`, `dist/update/records.js` and
      `cordis.patch.yml`; the packaged manifest is 2.5.2 with only
      `@deepseek-ai/schemastery` as a runtime dependency.
- [x] SLSA provenance subject is `pkg:npm/dsh-ollama-web@2.5.2` with the same
      digest; workflow ref is `refs/tags/v2.5.2`, path is
      `.github/workflows/release.yml`, and commit is
      `5a235f73e42b1214cdb1dfb6b0dbebb12e8119a7`.
- [x] The tag-triggered release (`runs/43781495161`) passed the build and
      publish jobs in one pass.
- [x] PR CI passed on #51 and #52, including `test (22)`, `test (24)`,
      `analyze`, `review` and CodeQL.
- [ ] The packaged DSH/browser card smoke was not rerun. The runtime bundle and
      `dist` output are identical to 2.5.1; the toolchain-only change does not
      alter the card.

## 2.5.1 toolchain-only patch checks (local)

- [x] `CI=true pnpm verify` passed: typecheck, build, 193 tests,
      `check-versions`, `check-dist`, `check-client` and release-notes
      extraction (`version ok: dsh-ollama-web@2.5.1`).
- [x] `node scripts/smoke.mjs` passed: search provider plus optional fetch
      provider registration.
- [x] `pnpm audit --prod` found no known vulnerabilities.
- [x] `npm pack --dry-run` includes `client.js`, `dist/index.js`,
      `dist/fetch-provider.js`, `dist/update/install.js`,
      `dist/update/records.js`, `dist/update/service.js`,
      `cordis.patch.yml` and `package.json` at 2.5.1 (69 files).
- [x] The built `dist` output is byte-identical to 2.5.0 (42 files, SHA-256
      list compared).
- [x] The development workspace resolves a single
      `@deepseek-ai/schemastery` 3.19.0 and a single `@deepseek-ai/cordis`
      4.1.0 against the `@deepseek-ai/dsh-web` 0.2.2-rc.1 type surface.
- [x] npm `latest` points to `2.5.1`; the GitHub Release `v2.5.1` has
      `dsh-ollama-web-2.5.1.tgz` (94,573 bytes) and `SHA512SUMS`.
- [x] Published `dsh-ollama-web@2.5.1` tarball SHA-512 matches npm
      `dist.integrity` and the GitHub Release `SHA512SUMS`
      (`fcfe280a1d9df273813095775b3d7f5b18956ae1099d8b181d61c82b4882f20b267c18203e4481c91a6f6f5c82f25b982bb7956e93c7253e1d91a84143f918aa`).
- [x] Published package contains `client.js`, `dist/index.js`,
      `dist/fetch-provider.js`, `dist/update/service.js`,
      `dist/update/install.js`, `dist/update/records.js` and
      `cordis.patch.yml`.
- [x] SLSA provenance subject is `pkg:npm/dsh-ollama-web@2.5.1` with the same
      digest; workflow ref is `refs/tags/v2.5.1`, path is
      `.github/workflows/release.yml`, and commit is
      `c6e41dcbf4f19579b049ab2c9a69870f4a013c8a`.
- [x] The tag-triggered release (`runs/42924065861`) passed the build and
      publish jobs in one pass, including `pnpm/action-setup` 6.1.1.
- [x] PR CI passed on #48 and #49, including `test (22)`, `test (24)`,
      `analyze`, `review` and CodeQL.
- [ ] The packaged DSH/browser card smoke was not rerun. The runtime bundle
      and `dist` output are identical to 2.5.0; the toolchain-only change does
      not alter the card.

## 2.5.0 provider selection and profile record checks (local)

- [x] `CI=true pnpm verify` passed: typecheck, build, 193 tests,
      `check-versions`, `check-dist`, `check-client` and release-notes
      extraction.
- [x] `node scripts/smoke.mjs` passed: search provider plus optional fetch
      provider registration.
- [x] `pnpm audit --prod` found no known vulnerabilities.
- [x] `npm pack --dry-run` includes `client.js`, `dist/update/records.js`,
      `dist/update/service.js`, `dist/update/install.js`,
      `dist/fetch-provider.js`, `dist/index.js`, `cordis.patch.yml` and
      `package.json` at 2.5.0 (69 files).
- [x] npm `latest` points to `2.5.0`; the GitHub Release `v2.5.0` has
      `dsh-ollama-web-2.5.0.tgz` and `SHA512SUMS`.
- [x] Published `dsh-ollama-web@2.5.0` tarball SHA-512 matches npm
      `dist.integrity` and the GitHub Release `SHA512SUMS`
      (`f626c0c5766bc60ecf7e534c5191aca485945193dfde45504062ba6ddc143f2bbbc371beacd149719ae5c89dbe302369651d6787486c0c3ba536816175bf6620`).
- [x] Published package contains `client.js`, `dist/update/records.js`,
      `dist/update/service.js`, `dist/update/install.js`,
      `dist/fetch-provider.js`, `dist/index.js` and `cordis.patch.yml`.
- [x] SLSA provenance subject is `pkg:npm/dsh-ollama-web@2.5.0` with the same
      digest; workflow ref is `refs/tags/v2.5.0`, path is
      `.github/workflows/release.yml`, and commit is
      `e0d2e020e735a258d6a9e9a229f12db1e70dd1a5`.
- [x] The release workflow passed the DSH tag/version checks, build, tests,
      `pnpm check`, `pnpm audit --prod`, npm trusted publishing, npm tarball
      integrity verification, package-half checks, GitHub Release creation and
      asset upload in one run.
- [x] PR CI passed on #38, #39 and #40, including `test (22)`, `test (24)`,
      `analyze`, `review` and CodeQL.
- [x] Tests cover provider selection, the partial `web` row warning,
      `configForms` unavailable fallback, failed save/draft retention, stale
      exact pins, newer exact pins, ranges/file/link/missing dependencies,
      lockfile drift, malformed records, write failures and the update
      status/log path.
- [ ] The packaged DSH/browser card smoke was not rerun against a disposable
      desktop profile in the release environment. Automated client tests and
      the host smoke passed; the live card interaction remains a manual
      post-release check.

## 2.4.1 CI-only patch checks (local)

- [x] `pnpm verify` passed: typecheck, build, 165 tests, `check-versions`,
      `check-dist`, `check-client` and release-notes extraction.
- [x] `node scripts/smoke.mjs` passed: search provider plus optional fetch
      provider registration.
- [x] `pnpm audit --prod` found no known vulnerabilities.
- [x] `npm pack --dry-run` includes `client.js`, `dist/fetch-provider.js`,
      `dist/index.js`, `dist/update/service.js`, `cordis.patch.yml` and
      `package.json` at 2.4.1 (66 files, the same set as 2.4.0).
- [x] npm `latest` points to `2.4.1`; the GitHub Release `v2.4.1` has
      `dsh-ollama-web-2.4.1.tgz` and `SHA512SUMS` assets.
- [x] Published `dsh-ollama-web@2.4.1` tarball SHA-512 matches npm
      `dist.integrity` and the GitHub Release `SHA512SUMS`
      (`d7e94076a3a768a756d6cbfa1732b694019551ea2ea078bb9b31f53aea0377a21294f4a0c4c5c42caafb67ccaedc4ad1f87db1f45794c6d2e920c8494c29e3a1`).
- [x] Published package contains `client.js`, `dist/fetch-provider.js`,
      `dist/index.js`, `dist/update/service.js` and `cordis.patch.yml`.
- [x] SLSA provenance subject is `pkg:npm/dsh-ollama-web@2.4.1` with the same
      digest; workflow ref is `refs/tags/v2.4.1`, path is
      `.github/workflows/release.yml`, and commit is
      `8ffb1e988a5198ca584225c99e16fa87f807511f`.
- [x] The tag-triggered release with the updated actions completed in one
      `publish` pass: `actions/upload-artifact` 7.0.2 and
      `actions/download-artifact` 8.0.2 performed the build/publish hand-off,
      including the v8 digest check.
- [ ] The packaged DSH/browser smoke was not rerun; the package files are
      unchanged from 2.4.0 apart from the `package.json` version, so the 2.4.0
      results apply.

## 2.4.0 optional Ollama fetch checks (local)

- [x] `pnpm install --frozen-lockfile --ignore-scripts` passed.
- [x] `pnpm verify` passed: typecheck, build, 165 tests, `check-versions`,
      `check-dist`, `check-client` and release-notes extraction.
- [x] `pnpm audit --prod` found no known vulnerabilities.
- [x] `node scripts/smoke.mjs` passed: search provider plus optional fetch
      provider registration, with `available() === false` when disabled and
      `true` when enabled.
- [x] `npm pack --dry-run` includes `client.js`, `dist/fetch-provider.js`,
      `dist/index.js`, `dist/update/dsh.js`, `cordis.patch.yml` and
      `package.json` at 2.4.0 (66 files).
- [x] Tests cover fetch request/mapping, synthetic status 200, title/links
      folding, content/newline sanitization, link cap/filtering, char/byte caps,
      timeout, abort, redirect, HTTP statuses, invalid JSON, missing key,
      credentials/launch-env resolution, invalid/private URLs, live availability,
      disabled-provider rejection, missing fetch seam, provider ambiguity and
      default search regression.
- [x] `pnpm --filter dsh-ollama-web test:e2e` skipped the live search and fetch
      tests because `OLLAMA_API_KEY` was not exported; the literal key in the
      desktop profile was not read.
- [x] Isolated `DSH_HOME=/tmp/dsh-ollama-fetch-smoke` install of the packed
      2.4.0 tarball succeeded. `--dump-config` composed
      `web.searchProvider: ollama`, `web.fetchProvider: ollama`,
      `enableFetchProvider: true`, `fetchPath: /api/web_fetch`, and the
      `ollama-web` row.
- [x] The isolated Web server served the combined plugin bundle containing
      `enableFetchProvider`, `fetchPath`, `FetchToggle.css`,
      `Use Ollama for web fetch` and the `dsh-ollama-web#ollama-web` row key.
- [ ] Full browser Configure-card smoke was not run; client VM tests cover the
      new fetch fields/toggle and the served bundle was checked separately.
      This follows the package-level 2.3.0 smoke.
- [x] Published `dsh-ollama-web@2.4.0` tarball SHA-512 matches npm
      `dist.integrity` and the GitHub Release `SHA512SUMS`
      (`570b647b25846b0382a6b307c4224c2c626aae8a3d7ba1bad2b572eb50f8a9e55908479dc6f31ae04d09b12a7c1a39f579eb4b8aeeb098f0a7223760240c2a6d`).
- [x] Published package contains `client.js`, `dist/fetch-provider.js`,
      `dist/index.js`, `dist/update/service.js` and `cordis.patch.yml`.
- [x] SLSA provenance subject is `pkg:npm/dsh-ollama-web@2.4.0` with the same
      digest; workflow ref is `refs/tags/v2.4.0`, path is
      `.github/workflows/release.yml`, and commit is
      `a08b429550c76a321952de7b0f34be18091c6eb9`.
- [x] npm `latest` points to `2.4.0`; the GitHub Release `v2.4.0` has
      `dsh-ollama-web-2.4.0.tgz` and `SHA512SUMS` assets with the same digest.
- [x] The first publish job published the package and then failed while npm
      propagation exceeded the workflow's 24-attempt download loop. Rerunning
      the failed `publish` job skipped the existing version and completed the
      GitHub Release.

## 2.3.0 update-on-open checks (local)

- [x] `pnpm install --frozen-lockfile --ignore-scripts` passed.
- [x] `pnpm verify` passed: typecheck, build, 139 tests, `check-versions`,
      `check-dist` and `check-client`.
- [x] `pnpm audit --prod` found no known vulnerabilities.
- [x] `npm pack --dry-run` includes `client.js`, `dist/index.js`,
      `dist/update/dsh.js`, `cordis.patch.yml` and `package.json` at 2.3.0.
- [x] Client tests cover the five-minute auto-check threshold, the manual
      **Check for updates** override (always fresh), silent automatic-check
      failure, and the skip for persisted install errors.
- [x] Published `dsh-ollama-web@2.3.0` tarball SHA-512 matches npm
      `dist.integrity` and the GitHub Release `SHA512SUMS`
      (`7190e1eeb23376c0c5b4bce42134853bedbccfaa105a2472495e2f05c98e08703a046764d4fce88ce61bda934f71f04651d80e44ee3080981fa00417cd6dc57c`).
- [x] Published `package/client.js` contains `autoCheckDue`,
      `AUTO_CHECK_MIN_INTERVAL_MS` and the support-card registration, and
      passes `node --check`.
- [x] SLSA provenance subject is `pkg:npm/dsh-ollama-web@2.3.0` with the same
      digest; workflow ref is `refs/tags/v2.3.0`, path is
      `.github/workflows/release.yml`, and commit is
      `de0d6859a0c0cdab124ffc1fc10159a42d029297`.
- [x] npm `latest` points to `2.3.0`; the GitHub Release `v2.3.0` has
      `dsh-ollama-web-2.3.0.tgz` and `SHA512SUMS` assets with the same digest.
- [x] The publish job completed in its first run; this release did not need the
      npm-propagation rerun used for 2.1.0 and 2.2.0.
- [ ] Full isolated DSH/browser smoke was not re-run for 2.3.0; the 1.2.0
      browser result below remains the last full UI smoke. The 2.3.0 change is
      covered by client unit tests and a published-bundle check.

## 2.2.0 support card checks (local)

- [x] `pnpm install --frozen-lockfile --ignore-scripts` passed.
- [x] `pnpm verify` passed: typecheck, build, 135 tests, `check-versions`,
      `check-dist` and `check-client`.
- [x] `pnpm audit --prod` found no known vulnerabilities.
- [x] `npm pack --dry-run` includes `client.js`, `dist/index.js`,
      `dist/update/dsh.js`, `cordis.patch.yml` and `package.json` at 2.2.0.
- [x] Client tests cover the second `plugins.detail.section` entry
      (`dsh-ollama-web-support`, `order: 10`), subject filtering, the support
      link URL/target/rel and the `data-view="detail"` marker.
- [x] Published `dsh-ollama-web@2.2.0` tarball SHA-512 matches npm
      `dist.integrity` and the GitHub Release `SHA512SUMS`
      (`01c3c47a25410bb36a1309e94751360708215ee80faf3964fbf3b981902feadd44413125ab7591b27fc69da18bd78ccfbd39ef4bfaaf852f401dc0a3aa52d72f`).
- [x] Published `package/client.js` contains `dsh-ollama-web-support`,
      `plugins.detail.section` and `makeSupportDetailSection`, and passes
      `node --check`.
- [x] SLSA provenance subject is `pkg:npm/dsh-ollama-web@2.2.0` with the same
      digest; workflow ref is `refs/tags/v2.2.0`, path is
      `.github/workflows/release.yml`, and commit is
      `a4f8109ed29a56b9aa093b114d9b87838b12b610`.
- [x] npm `latest` points to `2.2.0`; the GitHub Release `v2.2.0` has
      `dsh-ollama-web-2.2.0.tgz` and `SHA512SUMS` assets with the same digest.
- [x] The first publish run published the package but failed while npm
      propagation took about three minutes; re-running the failed `publish`
      job completed the GitHub Release and asset upload.
- [ ] Full isolated DSH/browser smoke was not re-run for 2.2.0; the 1.2.0
      browser result below remains the last full UI smoke. The 2.2.0 change is
      additive and covered by client unit tests and a published-bundle check.

## 2.1.0 compatibility checks (local)

- [x] `pnpm install --frozen-lockfile --ignore-scripts` passed.
- [x] `pnpm verify` passed: typecheck, build, 134 tests, `check-versions`,
      `check-dist` and `check-client`.
- [x] `pnpm audit --prod` found no known vulnerabilities.
- [x] `npm pack --dry-run` includes `client.js`, `dist/index.js`,
      `dist/update/dsh.js`, `cordis.patch.yml` and `package.json` at 2.1.0.
- [x] Tests cover `engines.dsh` range matching (including prereleases), reading
      `DSH_CLIENT_VERSION` / `DSH_APP_VERSION`, incompatible/unknown status,
      blocking a known-incompatible install, and pausing auto-update.
- [x] Published `dsh-ollama-web@2.1.0` tarball SHA-512 matches npm
      `dist.integrity` and the GitHub Release `SHA512SUMS`
      (`c4ed60bc5c01cbbd7de9831e26f462b1dda1baeac99cb0a14cbf9812f946f5e86db539ffb96ae16398957dabc6381cb63157252ad7e27d96eda6dea8d8584438`).
- [x] SLSA provenance subject is `pkg:npm/dsh-ollama-web@2.1.0` with the same
      digest; workflow ref is `refs/tags/v2.1.0`, path is
      `.github/workflows/release.yml`, and commit is
      `57cd1e0e4709f179c577a3c3fcac061b86887460`.
- [x] npm `latest` points to `2.1.0`; the GitHub Release `v2.1.0` has
      `dsh-ollama-web-2.1.0.tgz` and `SHA512SUMS` assets with the same digest.
- [x] The first publish run published the package but failed while npm
      propagation took about three minutes; re-running the failed `publish`
      job completed the GitHub Release and asset upload.

## 2.0.0 single-package checks

- [x] `pnpm verify` passed: typecheck, build, 125 tests, `check-versions`,
      `check-dist` and `check-client`.
- [x] `npm pack --dry-run` contains `client.js`, `dist/index.js`,
      `cordis.patch.yml` and `package.json`; the manifest declares
      `dsh.bundle.patch`, `dsh.client.platform: web`, `exports['./client']` and
      `files` includes `client.js`.
- [x] Published `dsh-ollama-web@2.0.0` tarball SHA-512 matches npm
      `dist.integrity` and the GitHub Release `SHA512SUMS`
      (`ed806d62d2f27d3208b774657060a90fd938e59d136d2ad96ed120e7c58ed441131b4d2ea2bde0a3229c9eeb56f50cfb0e764de80faa4128e79253aeba7703c8`).
- [x] SLSA provenance subject is `pkg:npm/dsh-ollama-web@2.0.0` with the same
      digest; workflow ref is `refs/tags/v2.0.0`, path is
      `.github/workflows/release.yml`, and commit is
      `4e455172ca443d84c1da8450b4c83d0848dccbe6`.
- [x] npm `latest` dist-tag points to `2.0.0`.
- [x] Published tarball host smoke: importing `dist/index.js` and applying it
      with a mock `ctx.web` registers the `ollama` provider as available.
- [x] Published tarball client smoke: `client.js` registers the module id
      `dsh-ollama-web` and contains the `dsh-ollama-web#ollama-web` row key and
      the `plugins.detail.section` registration.
- [ ] Full isolated DSH install / browser Configure card / desktop update flow
      was not re-run for 2.0.0. The 1.2.0 browser result below remains the last
      full UI smoke; run the isolated profile smoke before treating the 2.0 UI
      as fully verified.

## Verified (1.2.0)

- [x] Both tarballs install with `dsh plugin --profile smoke add ...`.
- [x] The profile's `dsh.profile.bundles` contains `dsh-ollama-web` and
      `dsh-ollama-web-client`.
- [x] `dsh --profile smoke --dump-config` composes:
      `web.searchProvider: ollama`, `web.fetchProvider: http`,
      `web-search-deepseek` disabled, rows `ollama-web` and
      `ollama-web-client`.
- [x] The host plugin inventory reports both entries as `enabled: true` and
      `fiberPhase: active`.
- [x] The Web boot graph contains `dsh-ollama-web-client` with the expected
      injects (`@deepseek-ai/dsh-client-ui-plugin-manager`,
      `@deepseek-ai/dsh-client-ui-primitives`).
- [x] The served `/plugins/.../dsh-ollama-web-client/client.js` bundle matches
      the built client source and contains the `dsh-ollama-web#ollama-web`
      row key.
- [x] `settings/describe` serves the `ollama-web` namespace with the expected
      9 fields, secret/credential-ref roles and defaults.
- [x] `settings/mutate` with `{ns:"ollama-web", ops:[{op:"set",
      path:["snippetMax"], value:1500}], expectedRevision:0}` succeeds; a
      subsequent `settings/describe` returns `snippetMax: 1500`,
      `user.snippetMax: 1500`, `revision: 1`.
- [x] **Browser Configure card:** headless Chrome opened the isolated DSH Web
      UI, dismissed the preview notice, opened Plugins -> `dsh-ollama-web` ->
      row `ollama-web` -> Configure. The card rendered all eight value fields
      plus the write-only API key field. Editing **Snippet cap** from 2000 to
      1600 and clicking **Save** persisted `snippetMax: 1600` (confirmed by
      `settings/describe`, `revision: 1`). Screenshot:
      [configure-card.png](configure-card.png).

- [x] **npm registry install:** `dsh plugin --profile smoke add
      dsh-ollama-web@1.0.0 dsh-ollama-web-client@1.0.0` installed both published
      packages into an isolated profile; `--dump-config` composed the expected
      host/client rows and `web.searchProvider: ollama`.

## 1.1.0 update feature (automated)

- [x] Host tests cover semver comparison, packument parsing and registry
      fallback, `minimumReleaseAge`, SHA-512 integrity, tar traversal/symlink/
      oversize rejection, staging and rollback, state persistence, the update
      service (check/install/auto-update/major guard), and the RPC routes.
- [x] Client tests cover the update states, Check/Install/Auto-update RPC calls,
      detail-section subject filtering, localized dictionaries, and the
      no-external-network policy.
- [x] `pnpm check` enforces version lockstep, changelog presence, the update-only
      filesystem allowlist, and the client update/detail registrations.
- [x] The update tests use temporary profiles and an injected local registry;
      no live npm request or user profile is touched.

## 1.1.0 update feature (isolated DSH smoke)

Date: 2026-10-18. DSH 0.2.1-rc.2, isolated `DSH_HOME`, headless Chrome, macOS.
The user's desktop profile was not modified.

- [x] Installed the 1.1.0 tarballs into an isolated profile. The
      `/ollama-web-update/status` route returned host/client 1.1.0 without a
      network request.
- [x] `/ollama-web-update/check` fetched the real npm registry, returned
      `phase: "idle"`, `busy: false`, and reported npm `1.0.1` as `ahead`.
- [x] `/ollama-web-update/setAutoUpdate` wrote
      `<profile>/data/dsh-ollama-web/update-prefs.json` and toggled back off.
- [x] A temporary local registry served test-only 1.1.1 tarballs. The `check`
      RPC reported an update; the `install` RPC replaced both installed
      directories, preserved the host `node_modules`, wrote state/backups and
      returned `state: "installed"`, `needsRestart: true`, `busy: false`.
- [x] After restarting the host, `status` reported running/current 1.1.1,
      cleared `needsRestart`, and removed the backup directories.
- [x] Headless Chrome opened Plugins -> `dsh-ollama-web` and rendered the
      Updates section. Check fetched npm, the auto-update switch toggled
      on/off, the version rows and release/provenance links rendered, and no
      client-request error was logged.
- [x] Updating from the published 1.1.0 to 1.2.0 over the real npm registry
      (see the 1.2.0 section below).

The earlier 1.1.1 artifacts and local registry were temporary test fixtures. The
1.2.0 isolated profile was also removed after this record; the user's desktop
profile was untouched.

## 1.1.0 publication

- [x] npm published `dsh-ollama-web@1.1.0` and `dsh-ollama-web-client@1.1.0`
      with trusted-publishing provenance. The SLSA subject SHA-512 values match
      the npm tarballs; see [PROVENANCE.md](PROVENANCE.md).
- [x] GitHub Release `v1.1.0` was created from the same published npm tarballs;
      its `SHA512SUMS` matches the attestation subject digests.
- [x] The release workflow published both packages successfully. Its
      asset-listing step then hit a `tar | grep -q` SIGPIPE under `pipefail`;
      the GitHub Release assets were created from the same tarballs and the
      workflow check was fixed on `main` for later releases.
- [x] Updating from the published 1.1.0 to 1.2.0 over the real npm registry
      (verified in the 1.2.0 section below).

## 1.2.0 automated and isolated checks

Date: 2026-10-19. DSH 0.2.1-rc.2, isolated `DSH_HOME`, macOS. The user's
desktop profile was not modified.

- [x] `pnpm verify` passed: typecheck, build, 102 host tests, 20 client tests,
      version lockstep, dist allowlist and client bundle checks.
- [x] `node scripts/smoke.mjs` passed.
- [x] `readMinimumReleaseAge()` returns `0` for the repository profile (no
      setting) and `60` for the local desktop profile (explicit
      `minimumReleaseAge: 60`).
- [x] New host tests cover: unset age with a just-published release installs
      normally; explicit `60` blocks manual and auto install; explicit `60` with
      an unknown publish time pauses auto-update but allows manual install;
      unset age with an unknown publish time allows auto-update.
- [x] Created an isolated DSH profile from the shipped `web` template (no
      `minimumReleaseAge` setting), installed the published 1.1.0 host/client,
      and ran the published 1.1.0 `UpdateService` against the real npm registry
      with `minReleaseAgeMinutes: 0`. `check` reported `state: "update"` and
      latest 1.2.0; `install` replaced both installed directories and returned
      `state: "installed"`, `current: 1.2.0`, `needsRestart: true`.
- [x] Re-opening the profile with the 1.2.0 service and
      `hostRunningVersion: "1.2.0"` reported `state: "current"`, cleared
      `needsRestart`, and removed the hidden backup directories.
- [x] `dsh --profile smoke --dump-config` after the update still composes the
      `dsh-ollama-web` and `dsh-ollama-web-client` rows.
- [x] The published `dsh-ollama-web@1.2.0` tarball contains
      `DEFAULT_MINIMUM_RELEASE_AGE_MINUTES = 0`, and both published tarballs
      report version 1.2.0.
- [x] npm and GitHub Release verification: both packages are `1.2.0`; the
      GitHub Release `SHA512SUMS` verifies against the downloaded npm tarballs;
      the SLSA subject digests match. See [PROVENANCE.md](PROVENANCE.md).
- [x] The release workflow completed successfully (`build` and `publish` jobs
      both `success`).

The update from 1.1.0 to 1.2.0 used the published 1.1.0 updater, so the smoke
explicitly set `minReleaseAgeMinutes: 0`; the 1.1.0 default would otherwise
wait 60 minutes. The new "unset means no wait" behavior is covered by the host
tests above and applies to updates after 1.2.0 is installed.

## Not yet verified

- [ ] Live Ollama `/api/web_search` and `/api/web_fetch` calls with a real
      `OLLAMA_API_KEY` (`pnpm --filter dsh-ollama-web test:e2e`). The 2.4.0 run
      skipped both because the key was not exported.
- [ ] macOS/Windows desktop browser matrix; only the host/API and bundle
      serving paths were exercised here.

## Commands

```bash
pnpm verify
node scripts/smoke.mjs
# isolated profile:
# DSH_HOME=/tmp/dsh-ollama-smoke dsh --profile smoke --from-default-profile web --dump-config
# DSH_HOME=/tmp/dsh-ollama-smoke dsh plugin --profile smoke add <host.tgz> <client.tgz>
# DSH_HOME=/tmp/dsh-ollama-smoke dsh --profile smoke --host 127.0.0.1 --port 0 --no-open
```

The temporary profile and its settings write were deleted after the smoke run.
