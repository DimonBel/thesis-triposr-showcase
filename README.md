# TripoSR showcase — single-image 3D reconstruction on thesis scenes

Static site published with GitHub Pages: **https://dimonbel.github.io/thesis-triposr-showcase/**

Six thesis objects reconstructed by [TripoSR](https://github.com/VAST-AI-Research/TripoSR)
([weights](https://huggingface.co/stabilityai/TripoSR), [paper](https://arxiv.org/abs/2403.02151)) from a
single masked frame each, on CPU, shown next to the multi-view baseline for comparison.

- `index.html` — the showcase page (Google model-viewer 0.8.2 bundled as `model-viewer.min.js`)
- `models/<scene>.glb` — TripoSR web-optimised meshes (vertex colours, 50k–60k faces, 1.3–1.6 MB each)
- `baseline/<scene>.glb` — multi-view baseline web GLBs for side-by-side comparison
- `data/results.json` — measured stats per scene (source frame name, faces, runtime, peak RAM, baseline)

Single-image TripoSR output is generative: unseen sides are guessed by the model, not measured. It is a
supplementary baseline, not ground truth. Only generated meshes, measured numbers and source-frame file
names are published — no input photographs or masks.
