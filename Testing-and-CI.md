# CI, Golden Fixtures & the Hardened Backend

Regression testing keeps the math stable; the hardened backend keeps the whole system trustworthy. This is the "learn" leg of the loop.

## The selfcheck suite (`npm run selfcheck`)

Plain `node`, no test framework — dozens of `*.selfcheck.mjs` files covering the kernel, state slices, engine, and GL pipeline, run in CI on every PR (`lint-build-selfcheck` workflow):

- **Determinism:** `goldenPlacement` compares placement output against a canonical SHA-256 hash (`kernel.v1`). Same seed → same composition.
- **Kernel:** rng, noise, sample, field, color, bake, harmony, organisms, staged-eval checks.
- **GL pipeline:** scene contract, GL parity, composite, live-resolve, live-atlas, export-still, accum, cost-tier checks.
- **Governor:** watchdog, governor-event-log, cost-tier checks against the real store slices through a hand-rolled harness (no React).
- **Honest skips:** if Playwright/headless is unavailable, the affected checks skip loudly rather than weakening CI.

## Shader harness as a CI gate

Every shader — main renderer, composite, ACCUM/echo passes, template FX, built-ins, debug — compiles and links through the checked builders with a uniform audit. A bad shader fails the build **naming the effect, file, and line**. GL errors become loud thrown errors instead of silent black screens.

## Uniform-sweep property tests

Every effect is stress-tested across its full parameter range in headless Chromium (18 effects, 66 cases): no glitch pixels (NaN/Infinity), colors in range, and **zero is provably a true no-op** (11 bit-exact proofs). Tests/docs only — zero visual changes.

## Studio run manifests + `verify`

Every studio render writes a machine-readable **manifest** (run id, git sha, input hashes, per-edition results, classified failures) plus JSON-lines logs. `studio.py verify` re-renders from a manifest and proves byte-identical output. The farm's receipts.

## E2E smoke

The `e2e-smoke` workflow boots the built app in real Chromium (Playwright) and exercises the boot/autosave/quarantine path, including the live GL canvas and atlas bake on capture.

## MLX checks: loud skip, not silent pass

Two pure-math CI checks (semantic-golden cosine check, cost-tier predictor) **skip loudly** until the Mac Studio runbook artifacts exist (`mlx_artifacts/`). See [The Curator Engine & MLX](MLX-Curator).

## What this all buys

Not more features — a system you can trust when it matters: live, on stage, or at 8K export at 2am. Every shader proven before it ships. Every render traceable to the exact inputs that made it. Every failure explaining itself instead of going silently black. The governor cutting from measured reality, not guesses.
