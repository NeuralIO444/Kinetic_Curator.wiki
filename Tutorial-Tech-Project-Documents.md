# Tutorial: Project Document Structure & Serialization
*Part 1 of the Creative Technologist Series*

As motion designers and creative operators, our time is best spent designing systems, not waiting on render bars. 

## Step 1: Structuring the Project Document
1. Every composition in Kinetic Curator serializes down to a single source-of-truth JSON file via `projectDocument.js`. 
2. Configure your `layoutParams`—including blend modes, alpha curves, and custom swatches (`paletteCustom`)—knowing that the entire state can be completely round-tripped without data loss.
