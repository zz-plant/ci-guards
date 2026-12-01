# bun-test-network-guard

## 0.2.2

### Patch Changes

- 4dbb77b: Reword the messages each tool prints so they read without knowing the internals.
  
  - **suppression-census** prints a labelled table of counts against the baseline instead of `lintSuppressions 1/1, …`. A failure reads "type-checker suppressions rose from 1 to 2", and a fall names the exact key to lower, such as `baseline.lintSuppressions`. Only the category line is marked ❌; the matching files are indented under it. The library's `errors` and `improvements` strings change to match, and `labelFor(key)` is exported. `--json` output is unchanged.
  - **bun-test-network-guard** explains a blocked call in plain terms ("Tests in this suite may not reach the internet") and says "once" or "3 times" instead of "1 time(s)". The one-line `blocked outbound fetch to <origin>` error is unchanged, so tests that match on it keep passing.
  - **landmark-audit** talks about pages rather than routes, pluralises counts, and says "error page" instead of "error shell". Per-page issue strings for a nested `<main>`, a missing skip link, and an error page are worded differently.

## 0.2.1

### Patch Changes

- 862e990: Point package source, README and issue links to the canonical ci-guards monorepo and identify each package directory.

## 0.2.0

### Minor Changes

- bd7547f: Refuse every connection API, not only `fetch` (`WebSocket`, `node:http`/`node:https`, `node:net`/`node:tls`, `net.Socket`, `Bun.connect`), and fail the test that made a refused attempt even when the code under test caught the error.

  #### Migration Guidance
  - **Swallowed Refusals**: If your test previously passed while catching a network refusal (e.g. testing fallback or offline behavior against a live URL), the runner now charges the refusal and fails after the test completes. To migrate:
    - Mock the client call directly or assign `globalThis.fetch` in that test with a mock that throws/rejects, restoring `globalThis.fetch` in `afterEach`.
    - Or run a local mock server using `Bun.serve({ hostname: "127.0.0.1", port: 0 })`.
  - **Localhost & Allow Boundaries**: Loopback connections (`127.0.0.1`, `localhost`, `0.0.0.0`, `::`, and IPv4-mapped loopback) remain permitted. To stand down the guard and run against real external networks, set `TEST_ALLOW_NETWORK=1`.
