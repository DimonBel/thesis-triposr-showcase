# TripoSR showcase — single-image 3D reconstruction on thesis scenes

Static site published with GitHub Pages: **https://dimonbel.github.io/thesis-triposr-showcase/**

Twelve thesis datasets reconstructed by [TripoSR](https://github.com/VAST-AI-Research/TripoSR)
([weights](https://huggingface.co/stabilityai/TripoSR), [paper](https://arxiv.org/abs/2403.02151)) from a
single masked frame each, on CPU, each shown next to the multi-view baseline for comparison. TripoSR's image
tokenizer is DINO ViT-B/16 (`facebook/dino-vitb16`, as set in the shipped `config.yaml`).

Scenes: `templeRing`, `bust`, `ganesha`, `fine_octopus`, `fine_plant`, `fine_dino_skull`, `dinoRing`,
`fine_fence`, `fine_flower`, `ignatius`, `templeSparse`, `dinoSparse`.

- `index.html` — the showcase page (Google model-viewer 0.8.2 bundled as `model-viewer.min.js`)
- `models/<scene>.glb` — TripoSR web-optimised meshes (vertex colours, 34.8k–60k faces, 0.9–1.6 MB each)
- `baseline/<scene>.glb` — multi-view baseline web GLBs for side-by-side comparison
- `data/results.json` — measured stats per scene (source frame name, faces, runtime, peak RAM, baseline provenance)

## Baseline provenance

- `templeRing`, `bust`, `ganesha`, `fine_octopus`, `fine_plant`, `dinoRing`: byte-identical copies of the
  shared showcase assets in `_shared/baseline/`.
- `fine_dino_skull`: **not** a shared asset. Built locally from the scene's `object_display.glb` with the shared
  `_tooling/build_glb.mjs --faces 60000 --tex 1024 --quality 82 --error 0.002`; simplification stopped at
  **154,302 faces / 9.57 MB** at the 0.002 tolerance instead of 60,000. Kept textured because the lighter
  alternatives (59k textured "sloppy" 1.37 MB; 65k vertex-colour 1.92 MB) damaged/softened the bone detail.
  It is the heaviest file on the page.
- `fine_fence` and `fine_flower`: **not** shared assets. Built locally with the shared `bake_vcolor.mjs
  --faces 65000` (vertex-colour bake, no texture, 1.86 MB / 1.91 MB) after the textured `build_glb.mjs` run
  stalled at 292,955 faces / 17.48 MB (fence) and 498,755 faces / 30.97 MB (flower); textured "sloppy"
  variants (59k faces) shredded the fence lattice and turned the flowers brown, and were rejected.
- `ignatius`: built locally with the shared `build_glb.mjs --faces 0 --tex 1024 --quality 82` from
  `output/iter2_coverage/final/object.glb` (58,120 faces kept, texture 1024 WebP, 1.68 MB).
- `templeSparse` / `dinoSparse`: built locally with the shared `build_glb.mjs --faces 60000 --tex 1024
  --quality 82 --error 0.002` from the `templeSparseRing` (312,746 → 60,000 faces, 3.41 MB) and
  `dinoSparseRing` (568,578 → 60,000 faces, 3.01 MB) reconstructions.

## Frames vs. baseline views

Baseline captions count the views the thesis pipeline actually used. Only two scenes differ from their image pool:

- `bust`: 52 frames available, 47 used (photogrammetry counters: 4 unregistered + 1 inactive/blurry dropped) →
  "47 of 52 images".
- `fine_fence`: 53 frames available, 32 used (COLMAP registered 32 of 53; 21 unregistered) → "32 of 53 images".

## Scene-set notes

- `templeSparse`: the first frame and mask are byte-identical to `templeRing`'s first frame and mask, so TripoSR
  produces the identical raw mesh and web GLB (SHA-256 equal to `models/templeRing.glb`); the comparison baseline
  differs (16-view `templeSparseRing` vs 47-view `templeRing`).
- `templeSparseRing` / `dinoSparseRing` are the same scenes as `templeSparse` / `dinoSparse` and are not duplicated.
- The eight new-scene inference runs (round 3) overlapped with baseline builds and other work on the same 4-core
  machine, so their init / forward / mesh timings are slower than the idle-machine round-1 runs; both wall and
  in-process times are measured.

## Honesty

Single-image TripoSR output is generative: unseen sides are guessed by the model, not measured. It is a
supplementary baseline, not ground truth. Only generated meshes, measured numbers and source-frame file names
are published — no input photographs or masks. Each viewer loads its GLB only when the card scrolls into view
(model-viewer's default viewport-triggered loading).
