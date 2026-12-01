# suppression-census

## 0.1.2

### Patch Changes

- 4dbb77b: Reword the messages each tool prints so they read without knowing the internals.
  
  - **suppression-census** prints a labelled table of counts against the baseline instead of `lintSuppressions 1/1, …`. A failure reads "type-checker suppressions rose from 1 to 2", and a fall names the exact key to lower, such as `baseline.lintSuppressions`. Only the category line is marked ❌; the matching files are indented under it. The library's `errors` and `improvements` strings change to match, and `labelFor(key)` is exported. `--json` output is unchanged.
  - **bun-test-network-guard** explains a blocked call in plain terms ("Tests in this suite may not reach the internet") and says "once" or "3 times" instead of "1 time(s)". The one-line `blocked outbound fetch to <origin>` error is unchanged, so tests that match on it keep passing.
  - **landmark-audit** talks about pages rather than routes, pluralises counts, and says "error page" instead of "error shell". Per-page issue strings for a nested `<main>`, a missing skip link, and an error page are worded differently.
- d272325: Count a lint or type-checker suppression only where the directive opens a comment. A comment that mentions `@ts-expect-error`, `@ts-nocheck`, `eslint-disable` or `biome-ignore` mid-sentence suppresses nothing and is no longer counted, so `typeSuppressions` and `lintSuppressions` can fall on upgrade.

## 0.1.1

### Patch Changes

- 862e990: Point package source, README and issue links to the canonical ci-guards monorepo and identify each package directory.
