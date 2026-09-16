# Tutorial: Bypassing History for Peak Performance
*Part 2 of the Live VJ Series*

## Step 2: Frame-Rate Protection
1. Understand your history stack (`state/history.js`): it tracks high-level layout adjustments for undo/redo, but it safely ignores high-frequency audio streams. 
2. This architectural decoupling ensures your UI never stutters or drops frames while processing real-time gain levels and beat pulses at 60fps.
