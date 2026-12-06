# Collage Splitter

A single-file, browser-based tool that cuts photo collages into individual images, enlarges them, and exports everything as ZIP files. No install, no server, no uploads: all processing happens locally in your browser.

## Features

- Load many collages at once (drag and drop or file picker)
- Adjustable grid: set rows and columns, then drag any line, including the outer edges, to match the photos
- Click a cell to skip it (e.g. empty slots)
- The next collage reuses your previous grid, so similar layouts need little or no adjusting
- Enlarge tiles 1x to 4x with high-quality smoothing
- Export as JPG or PNG
- ZIP export for one collage or all of them (split into batches of 40 collages)
- Collage queue with progress marks, live output-size info, and an export progress bar
- Light and dark themes
- Works offline; no dependencies

## Usage

1. Open `collage-splitter.html` in Chrome or Edge (double-click it).
2. Drop in your collages.
3. Set **Rows** and **Columns**, then drag the red lines to the photo edges.
4. Click any cell you want to skip.
5. Press **Next** (or the right arrow key) for the next collage.
6. Choose **Enlarge** and **Format**, then click **Export all as ZIP**.

Output files are named `<collage-name>_<NN>.jpg` (or `.png`), numbered row by row.

| Key | Action |
| --- | --- |
| Right arrow | Next collage |
| Left arrow | Previous collage |

## Notes and limitations

- Only collages you have opened (and set up) are exported; you are warned about any skipped ones.
- Enlarging is a smooth resize, not AI upscaling. For sharper results, export at 1x and run the output folder through a batch upscaler such as Upscayl.
- Each export batch is built in memory. For very large images, 4x enlarging, or PNG output, export fewer collages at a time.
- Grid settings are not saved. Closing or refreshing the tab resets them.
- Your browser may ask permission to download multiple files; allow it.

## Requirements

- A current desktop browser (Chrome or Edge recommended; Firefox and Safari should also work)
- At least 8 GB of RAM recommended for large batches

## Deployment

It is a static file. Host it anywhere that serves HTML (rename to `index.html` if you like), or just share the file. If your host sets a strict Content Security Policy, allow inline scripts and styles and `img-src data: blob:`.

## License

MIT. See [LICENSE](LICENSE).
