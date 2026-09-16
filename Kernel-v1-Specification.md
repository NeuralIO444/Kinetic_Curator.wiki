# Kernel v1 Specification

The pure calculation kernel (`engine/kernel/`) handles deterministic math, layout distribution, and generative rules without any React dependency or UI side effects.

## Specifications
* **Index-Stable Channel RNG:** Ensures object identities remain locked and deterministic across layout scaling and parameter adjustments.
* **Headless Execution:** Designed to support headless batch renders and test suites cleanly.
