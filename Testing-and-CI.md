# CI & Golden Fixtures

Regression testing ensures mathematical stability across kernel updates.

## Verification
* **Self-Check Suite (`npm run selfcheck`):** Plain `node`, no test framework — over 20 `*.selfcheck.mjs` files covering the kernel, state slices, and engine, run in CI on every PR (`lint-build-selfcheck` workflow).
  * `goldenPlacement.selfcheck.mjs` compares placement output against a canonical SHA-256 hash (still `kernel.v1`).
  * `firewall.selfcheck.mjs` / `watchdog.selfcheck.mjs` drive the real store slices through a tiny hand-rolled harness (no React) to assert state-firewall and live-hardening invariants directly.
  * `particles.selfcheck.mjs` is an exact `Object.is` behavior-lock across pinned swarm configs — any change to neighbour-visit order or spatial-hash cell size must update it deliberately.
  * `perf.selfcheck.mjs` measures against target budgets (informational; `ENFORCE_BUDGET` is currently off for two documented gaps).
* **E2E smoke (`e2e-smoke` workflow, Playwright):** boots the built app and exercises the boot/autosave/quarantine path in a real browser.
