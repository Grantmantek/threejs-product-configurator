# threejs-product-configurator

A small 3D product configurator. Spin the model around, swap its material and
color, and download a PNG of whatever you've set up. Built with Three.js and
Vite.

**Live demo:** _add your GitHub Pages / Vercel link here_

![Demo](docs/demo.gif)

> The demo model is just a rounded box so there are no files to download. Point
> it at your own glTF model and it becomes an actual product page — see
> [Fork this](#fork-this).

## Features

- Orbit / pinch-zoom with damping (mouse, trackpad, touch)
- Swap between four materials — matte, satin, metal, gloss
- Six color swatches (edit the list in one place)
- One-click PNG export of the current view
- Image-based lighting with a soft ground shadow, no HDR file needed
- Honors `prefers-reduced-motion` (auto-spin turns off)
- Keyboard-focusable controls with labels

## Prerequisites

- Node 20 or newer

## Install

```bash
npm install
npm run dev
```

Then open the URL Vite prints (usually http://localhost:5173).

## Usage

- Drag to rotate, scroll or pinch to zoom.
- Pick a color, pick a material.
- Hit **Download PNG** to save the current view.

Build for production:

```bash
npm run build
npm run preview
```

## Config

Everything you'd normally tweak lives at the top of `src/main.ts`.

| What | Where | Notes |
| --- | --- | --- |
| Colors | `COLORS` | Any hex strings; the swatches are generated from this array. |
| Materials | `MATERIALS` | Each entry returns a fresh Three.js material. Add or remove freely. |
| Camera start | `camera.position.set(...)` | Starting angle and distance. |
| Zoom limits | `controls.minDistance` / `maxDistance` | How far in/out you can zoom. |
| Auto-spin speed | `controls.autoRotateSpeed` | Ignored when reduced motion is on. |
| Background | `scene.background` | Solid color behind the product. |

## Fork this

Start here:

1. **Drop in your model.** Add `@types/three` is already set up, so import the
   loader and replace the `product` mesh in `src/main.ts`:

   ```ts
   import { GLTFLoader } from "three/addons/loaders/GLTFLoader.js";

   const gltf = await new GLTFLoader().loadAsync("/model.glb");
   scene.add(gltf.scene);
   ```

   Put `model.glb` in `public/` and point the material swap at your mesh(es).

2. **Edit `COLORS` and `MATERIALS`** to match what you actually sell.
3. **Replace `docs/demo.gif`** with a real recording, and drop your live link
   at the top.

## License

MIT — see [LICENSE](LICENSE).
