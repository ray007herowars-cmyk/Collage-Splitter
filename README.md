# Image Toolkit

A small, private, browser-based toolkit for working with photos. It is a single `index.html` with no dependencies, no build step and no server.

## Tools

### Collage splitter
Cut collages into separate tiles, optionally enlarge them, and export everything as ZIP.

- Set rows and columns, then drag the red lines to the photo edges.
- Click a cell to skip it.
- The next collage reuses your last grid.
- Export one collage or all of them. Large batches are split into ZIP parts of 40 collages.

### Upscale
Enlarge photos 2× or 3× without AI.

- Method: Lanczos resize, then iterative back-projection, then halo-free sharpening.
- It sharpens real edges but does not invent detail.
- Output as PNG (lossless) or JPEG (95%). Save photos one by one or as ZIP.

### Find similar
Find near-duplicate photos: the same picture after resizing, recompression, upscaling, small brightness or contrast changes, or EXIF rotation.

- Uses perceptual hashing with a similarity threshold you choose (default 95%).
- Groups matches, suggests which one to keep (highest resolution), and exports the pairs as CSV.
- Nothing is ever deleted.

## Privacy

Everything runs locally in your browser. Your photos are never uploaded anywhere.

## Limits

- Upscaled photos lose EXIF metadata (camera, date, GPS).
- Very large photos (about 30 MP and up after scaling) may exceed browser limits.
- Upscaling is CPU-heavy. Expect about a minute or two per 12 MP photo.
- Find similar does not match crops or mirrored copies.

## Run locally

Open `index.html` in a modern browser (Chrome, Edge, Firefox or Safari). No install needed.

## Deploy

Any static host works. With GitHub Pages: **Settings → Pages → Deploy from a branch → main → / (root)**.

## License

See [LICENSE](LICENSE).
