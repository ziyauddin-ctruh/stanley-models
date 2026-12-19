# Upholstery swatch textures

Web copies of the Stanley fabric and leather swatch library (1024 × 1024):

- `*_albedo.webp`: colour (sRGB).
- `*_normal.jpg`: tangent-space normal, OpenGL +Y. Shades that share a normal per the
  library's "Normal Map Reuse Guide" point at the same file, with a strength in the
  shop's `src/materials.json`.
- `*_thumb.webp`: 160 px swatch for the shop's pickers.

The shop loads these pinned to a commit, so replace files only in a new commit and
update the commit in the shop's `src/upholsteryLibrary.js`.
