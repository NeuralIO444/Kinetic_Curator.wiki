# Tutorial: Event Bus Architecture and Store Slices
*Part 2 of the Developer Series*

## Step 2: Clean Data Flow
1. Keep your custom panels strictly **emit-only**. Never mutate global stores directly from deep inside a localized panel component.
2. Emit typed domain events through `eventBus` and use `wireEventBus` to cleanly translate those events into actions handled by your Zustand state slices (`state/slices/*`).
