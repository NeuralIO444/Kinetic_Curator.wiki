# Tutorial: Composition Root & Panel Registry
*Part 1 of the Developer Series*

Kinetic Curator is built on a strict separation of concerns: a pure calculation kernel decoupled entirely from React UI components.

## Step 1: Extending the Shell
1. Inspect `src/components/shell`. Notice that the core `Shell` contains zero business logic. 
2. Register new UI panels data-first using the `PanelRegistry` by mapping out an object containing your `id`, `title`, `icon`, `component`, and display `zone`.
