# Emissive Pattern Editor

A standalone, browser-based PNG texture utility for applying a separate emissive pattern to a base texture.

## Features

- Import a base texture and a separate emissive pattern (PNG, JPEG, or WebP).
- Tile or use a single pattern.
- Adjust scale, rotation, horizontal offset, and vertical offset.
- Drag the pattern directly on the preview.
- Adjust opacity, brightness, color tint, and blend mode.
- Preview the combined texture, emissive map, or base texture independently.
- Export a combined PNG or a black-backed emissive PNG at the base texture's original dimensions.
- All image processing happens locally in the browser; no upload to a server.

## Run locally

Open `index.html` in a modern browser, or serve this directory with any static web server.

For example:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## Notes

The emissive map is generated as a separate black-backed image. For best mask-style results, use a white pattern on a transparent background. The combined export composites the pattern over the base texture using the selected blend mode.
