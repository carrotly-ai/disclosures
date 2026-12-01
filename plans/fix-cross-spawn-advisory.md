# Disclosures maintenance sweep

Baseline was fetched from `origin/main` at `b3008d92f6674804a7d8d74b2a3c89bb4bdad3d8` on 2026-12-01.

- [x] Verify the repository, the `cotdp` GitHub identity, and the remote default branch.
- [x] Check open PRs, issues, and Dependabot, code scanning, and secret scanning alerts. Each query returned an empty list before the fix. CodeQL default setup was configured and the latest analysis matched the baseline SHA.
- [x] Review CI on the fetched revision. All four keyless source contracts passed in [the latest canary](https://github.com/carrotly-ai/disclosures/actions/runs/46570168787). The [last release validation](https://github.com/carrotly-ai/disclosures/actions/runs/42073936986/job/127408969772) failed at the live-source credential gate.
- [x] Reproduce the critical [cross-spawn advisory](https://github.com/advisories/GHSA-ghv9-86vm-4v8m) with the baseline Bun audit. Refresh only `cross-spawn` from 7.0.6 to 7.1.2, which satisfies the SDK's existing `^7.0.5` range. The frozen install resolves 7.1.2 and the complete lockfile audit reports zero vulnerabilities.
- [x] Typecheck, 1,198 unit tests, build, and stdio smoke passed. Runtime and installed-package checks passed on Node 18.20.8 and 24.18.0. The repository has no lint task, and the diff passed Git whitespace checks.
- [x] Compare the new server bundle with the baseline. The bytes are identical. The published 0.8.0 package is still the registry's latest release, and a static check found no cross-spawn source markers in its bundle.

[?] Release 0.9.0 validation requires provisioned Companies House, OpenDART, and EDINET CI credentials. The release gate remains required.
