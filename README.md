# scratch-card

Browser prototype. Source: [iindex.html](iindex.html), [index.js](index.js).

## Separate drawing resolution from display size

The scratch canvas in [`iindex.html`](iindex.html) starts at 320 × 320 pixels and the SVG cover uses a matching `viewBox`. If a future implementation scales the card responsively, convert pointer coordinates from the displayed bounding box to canvas pixels before drawing; otherwise the reveal can drift from the pointer.
