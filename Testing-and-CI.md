# CI & Golden Fixtures

Regression testing ensures mathematical stability across kernel updates.

## Verification
* **Self-Check Suite (`npm run selfcheck`):** Executes `goldenPlacement.selfcheck.mjs` to compare placement calculations against canonical SHA-256 fixture hashes.
