# TripoSR showcase — single-image 3D reconstruction on thesis scenes

Static site published with GitHub Pages: **https://dimonbel.github.io/thesis-triposr-showcase/**

Six thesis objects reconstructed by [TripoSR](https://github.com/VAST-AI-Research/TripoSR)
([weights](https://huggingface.co/stabilityai/TripoSR), [paper](https://arxiv.org/abs/2403.02151)) from a
single masked frame each, on CPU, shown next to the multi-view baseline for comparison. TripoSR's image
tokenizer is DINO ViT-B/16 (`facebook/dino-vitb16`, as set in the shipped `config.yaml`).

- `index.html` — the showcase page (Google model-viewer 0.8.2 bundled as `model-viewer.min.js`)
- `models/<scene>.glb` — TripoSR web-optimised meshes (vertex colours, 50k–60k faces, 1.3–1.6 MB each)
- `baseline/<scene>.glb` — multi-view baseline web GLBs for side-by-side comparison
- `data/results.json` — measured stats per scene (source frame name, faces, runtime, peak RAM, baseline provenance)

## Baseline provenance

- `templeRing`, `bust`, `ganesha`, `fine_octopus`, `fine_plant`: byte-identical copies of the shared showcase
  assets in `_shared/baseline/`.
- `fine_dino_skull`: **not** a shared asset. No prebuilt baseline existed for this scene, so this GLB was built
  locally from the scene's `output/scenes/fine_dino_skull/final/object_display.glb` with the shared
  `_tooling/build_glb.mjs --faces 60000 --tex 1024 --quality 82 --error 0.002`. Quadric simplification stopped
  at **154,302 faces / 9.57 MB** at the 0.002 error tolerance instead of the 60,000-face target (866,016 source
  faces → 154,302; WebP baseColor 1024×347). It is the heaviest file on the page.

## Frames vs. baseline views

Baseline captions count the views the thesis photogrammetry stage actually used. Only `bust` differs from the
image pool: 52 frames available, 47 used (the pipeline counters record 4 unregistered and 1 inactive/blurry frame
dropped); the card reads "47 of 52 images". The other scenes used all their frames.

## Honesty

Single-image TripoSR output is generative: unseen sides are guessed by the model, not measured. It is a
supplementary baseline, not ground truth. Only generated meshes, measured numbers and source-frame file names
are published — no input photographs or masks. Each viewer loads its GLB only when the card scrolls into view
(model-viewer's default viewport-triggered loading).
