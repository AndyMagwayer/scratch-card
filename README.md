# Scratch-card prototype

Open [iindex.html](iindex.html) to inspect the static cover and prize layers.

## SVG filters are definitions, not the reveal itself

The trailing zero-size SVG declares `#remove-black` (a color matrix followed by a composite) and `#noise` (turbulence). Declaring these filters alone does not apply either effect to another element. Before implementing a canvas reveal, inspect the computed filter on the intended layer: it must explicitly reference the appropriate `url(#...)`. Use a tiny test with black, white and transparent pixels to check the mask independently of the prize artwork; the two filters serve different purposes.
