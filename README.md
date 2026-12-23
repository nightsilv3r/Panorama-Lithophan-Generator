# Panorama Lithophane Generator

A single-file, browser-based 3D generator for conical and cylindrical panoramic lithophane sleeves—designed for tealight glasses and ready for 3D printing.

## Features

- **Interactive 3D Preview**: Real-time Three.js viewport with orbit controls, auto-rotation, and simulated warm tealight backlighting.
- **Interactive Crop & Tone Controls**: Drag to pan, scroll to zoom, adjust contrast, or invert to negative directly on the target circumference-to-height aspect ratio.
- **Custom Dimensions (mm)**: Configure inner bottom diameter, inner top diameter, height, and minimum/maximum wall thickness in millimeters (1:1 scale).
- **High-Resolution Watertight STL Export**:
  - Supports resolutions from `360 × 120` (~0.80 mm/px) up to `1800 × 600` (~0.15 mm/px) in both the 3D preview and STL output.
  - Direct binary Z-Up STL export with outward-facing normals, exact seam closure, and a smooth single-segment inner frustum to keep file sizes compact and slicing fast.
- **Zero Build Step**: Pure HTML, CSS, and ES Modules (Three.js loaded via CDN).

## Usage

Serve the folder locally with any static HTTP server (needed so the browser can load the default panorama image and ES modules):

```bash
python3 -m http.server 8000
```

Then open **http://localhost:8000** in your browser.

1. Use the included default winter forest panorama (`christmas_forest_panorama.jpg`) or upload/drop your own JPG, PNG, or WebP photo.
2. Adjust crop, zoom, contrast, and glass dimensions (bottom Ø, top Ø, height, wall thickness).
3. Select your target mesh resolution and click **Download STL (.stl)**.

## 3D Printing Tips

- **Material**: White or natural/ivory PLA works best for warm light transmission.
- **Layer Height**: `0.12 mm` – `0.16 mm` for crisp detail.
- **Infill / Walls**: `100%` infill (or enough perimeters so the wall prints completely solid).
- **Orientation**: Exported Z-Up, ready to drop flat onto the build plate. Add a small brim if needed for bed adhesion.

## Files

- `index.html` — Complete application (UI, crop editor, Three.js 3D preview, binary STL exporter).
- `christmas_forest_panorama.jpg` — Default 4.44:1 panoramic winter forest scene.
