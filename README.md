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

### Find person
Search a big photo set for one person.

- **Scan faces** once. The tool finds every face and groups them into people, with a face thumbnail and photo count for each.
- Click a person, or choose a **reference photo** of them, to see every photo they appear in. Filter to photos where they are **alone** or **with others**.
- Export the matching photos as ZIP (originals, unchanged) or the list as CSV. Nothing is deleted.
- Uses the [face-api](https://github.com/vladmandic/face-api) face model (about 12 MB), downloaded once from a CDN and cached by the browser. To self-host it, copy the model files into the repo and change `FACE_LIB` and `FACE_MODELS` near the top of the Find person code.

## Privacy

Everything runs locally in your browser. Your photos are never uploaded anywhere. (Find person downloads the face model files once; your photos and face data stay on your device.)

## Limits

- Upscaled photos lose EXIF metadata (camera, date, GPS).
- Very large photos (about 30 MP and up after scaling) may exceed browser limits.
- Upscaling is CPU-heavy. Expect about a minute or two per 12 MP photo.
- Find similar does not match crops or mirrored copies.
- Find person needs an internet connection the first time (model download), scans at roughly 0.3-1 s per photo, and is less reliable for small faces, extreme angles, sunglasses or masks. Scan results are not saved between visits.

## Run locally

Open `index.html` in a modern browser (Chrome, Edge, Firefox or Safari). No install needed.

## Deploy

Any static host works. With GitHub Pages: **Settings → Pages → Deploy from a branch → main → / (root)**.

## License

See [LICENSE](LICENSE).
