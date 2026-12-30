# GNM v4 Lite — Live Web Demo

A single-page, zero-build web app that runs [sayakaaiart/gnm-v4-lite](https://huggingface.co/sayakaaiart/gnm-v4-lite) live in the browser using ONNX Runtime Web (WebGPU with automatic WASM fallback) and Three.js.

**Live Demo:** [https://ldenoue.github.io/GNM-v4-Lite-Web/](https://ldenoue.github.io/GNM-v4-Lite-Web/)

## Features

- **Webcam, Image, or Video**: Turn on your webcam or drag & drop any photo or video directly onto the page.
- **Full `gnm-v4-lite` Pipeline in Browser**:
  - `face_detector.onnx` (YuNet) for face localization
  - `landmarks.onnx` (Google GLR v4 Small) for 729 dense facial, iris, and tongue landmarks
  - `params.onnx` for GNM v4 expression (383), identity (253), joint rotations (4×3×3), and camera translation
  - Real-time JavaScript port of `refine.py` (`geometry.npz`) for tight landmark fitting, identity averaging, and eyeball gaze refinement
- **Interactive 3D GNM Head v4**: Automatically streams Google's 17,821-vertex `google/gnm-v4` head mesh (`gnm_head.npz`) in the background with anatomical coloring (skin, lips, scleras, irises, pupils, glossy cornea, teeth, gums, tongue), plus Clay, Wireframe, 729-point cloud, and pixel-aligned **AR Mesh Overlay** modes.
- **Browser Caching**: Models are fetched directly from Hugging Face and cached locally via the browser Cache API after the first load.
- **Export**: Download estimated parameters as JSON (`gnm-v4-params.json`) or the reconstructed 3D head mesh as Wavefront OBJ (`gnm-v4-head.obj`).

## Quick Start

Serve the directory over any static HTTP server (required for ES modules and webcam access):

```bash
python3 -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000).

## Attribution & Licenses

- [sayakaaiart/gnm-v4-lite](https://huggingface.co/sayakaaiart/gnm-v4-lite) — Apache 2.0
- [google/gnm-v4](https://huggingface.co/google/gnm-v4) — Apache 2.0
