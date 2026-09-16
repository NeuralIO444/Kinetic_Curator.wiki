# Tutorial: Testing Against Golden Fixtures
*Part 3 of the Developer Series*

## Step 3: Regression Prevention
1. When modifying math inside `engine/kernel/`, always verify your changes against the regression suite.
2. Run `npm run selfcheck` to execute `goldenPlacement.selfcheck.mjs`, ensuring your updated placement calculations match the canonical SHA-256 hash output.
