# Audio & Davis Engine

Designed for live performance and reactive motion design.

## Features
* **Real-time Audio Bands:** Isolates low-end kicks for positional displacement and high-frequency shimmers for rapid scaling.
* **Honest Permission Handling:** A denied mic prompt turns `audioEnabled` back off and shows a MasterBar pill immediately — it no longer fails silently with a console-only warning.
* **Davis / Evolve Engine:** Phrase looping and live state morphing for seamless visual setlist transitions. Morph pushes exactly one undo entry for the whole transition (not one per animation frame), and an in-flight morph is cancelled if the operator undoes mid-transition.
