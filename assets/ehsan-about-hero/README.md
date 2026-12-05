# About Me dot portrait

- `index.html` is embedded in the About Me image card.
- `assets/dotfield.bin` contains the 78,000-point bust field.
- `assets/portrait-cutout.png` is the photo layer used for reveal.
- `ehsan-about-hero-standalone.html` embeds both required assets and can be opened directly.

## Processing notes

The clay cut-outs, silhouette mesh, depth proxies, and dot field were generated earlier from the same three source images (the source-file hashes match). The existing processing notes say Depth Anything V2 Small ONNX was not run because the model/runtime were unavailable; the depth maps are local image-based proxies. The renderer is dependency-free raw WebGL, not Three.js. It includes a Canvas 2D fallback.
