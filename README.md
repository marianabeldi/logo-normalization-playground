# Logo Normalization Playground

A standalone browser-based prototype for normalizing merchant logos, built for Benepass.

## Usage

Open `index.html` in a modern browser. No installation, backend or third-party API is required. Upload SVG, PNG, JPEG or WebP images or use the included samples.

## Normalization rules

- Detect transparent or solid backgrounds and the visible logo bounds using pixel analysis.
- Trim unnecessary whitespace.
- Fit proportionally within the configurable central area (70% by default) and center without stretching or cropping.
- Compensate for perceived visual weight by default (can be disabled).
- Extend detected solid backgrounds to fill the output canvas.
- Compare original and processed logos, adjust settings, and export individual images or a batch ZIP with JSON metadata.
- Flag ambiguous images for review. SVGs are rasterized for export.

Processing is deterministic and happens locally in the browser, without generative AI. This is a prototype; review results before production use.

## Deploy

In GitHub repository Settings → Pages, select **Deploy from a branch**, then `main` and `/ (root)`.

Merchant logos belong to their respective owners and are included as illustrative samples.
