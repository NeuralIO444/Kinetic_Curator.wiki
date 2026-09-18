# Tutorial: GPU Accumulation & Trails
*Part 2 of the Creative Technologist Series*

## Step 2: Time-Integrated Frames
1. Flip the **ACCUM** toggle on the live stage. Trails render through the GPU ping-pong buffer — halation, bloom, and echoes included — and SNAP / WebM REC read the real trail pixels.
2. For true-resolution trail stills (offline), run `python3 studio/studio.py render my.project.json -o trails.png --accum --steps 24`.
