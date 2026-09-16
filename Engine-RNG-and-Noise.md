# RNG & Noise Modules

Procedural variation is driven by robust sampling and noise generators located in `engine/sample/`.

## Key Modules
* **3D Simplex Noise + fBm (`engine/noise.js`):** `createNoise(seed)` returns an isolated `{ noise3D, fBm3D }` instance — fractal Brownian motion over simplex noise warps geometric arrangements and drives swarm displacement.
* **Deterministic Seeding:** Seed-locked PRNG channels for reproducible generative outputs; same seed always produces identical samples, even with multiple noise instances interleaved.
