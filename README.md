# Geoplatform

[![ci](https://github.com/gagewrye/geoapp/actions/workflows/ci.yml/badge.svg)](https://github.com/gagewrye/geoapp/actions/workflows/ci.yml)

Label a local GeoTIFF in your browser. Paint class labels on it with a brush, outline regions with a segmentation model that runs on your own GPU, seed labels from an existing class raster, then export them as a label GeoTIFF. Your files and labels never leave your device: the app fetches only its own static files.

![The app with a 0.3 m aerial image of Melbourne open and six land-cover classes overlaid](docs/images/overview.jpg)

## What it does
- **No server, no upload.** A static site: rasters are read tile by tile from your disk, so large mosaics open without loading whole.
- **Smart select.** SAM 2.1 runs in the browser on WebGPU: click a roof, field or tree crown to preview its mask, click again to add to it.
- **Brush, erase, fill and polygon**, with one undo history and a key for every tool.
- **Seed, correct, export.** Import a model's class raster, fix it by hand, and export a GeoTIFF on the imagery grid with its class table.
- **Nothing lost.** Labels save in the browser as you work and are offered back when the file is opened again.

![Labelling roofs and a lawn with Smart select, a roof with Polygon and a car park with the brush](docs/images/labelling.gif)

| Smart select | Polygon | Brush |
|---|---|---|
| ![A lawn previewed in the grass class after one click](docs/images/smart-select.jpg) | ![A roof outlined by four corners](docs/images/polygon.jpg) | ![A car park painted as paved](docs/images/brush.jpg) |
| One click previews a region in the selected class | Click the corners, press Enter | Paint or erase at any brush size |

## Set up
1. **Install Node.js 22.12 or later** (it includes npm). Get the LTS installer from https://nodejs.org, or:
   - Windows: `winget install OpenJS.NodeJS.LTS`
   - macOS: `brew install node`
   - Linux: use your distribution's packages, or https://nodejs.org/en/download

   Open a new terminal, then check: `node --version`.
2. **Get the code and its packages:**
   ```
   git clone https://github.com/gagewrye/geoapp.git
   cd geoapp
   npm install
   ```
3. **Run it:** `npm run dev`, then open http://localhost:5173 in a Chromium-based browser (Chrome or Edge). Other browsers are untested.

If the page shows "Failed to fetch dynamically imported module", stop the server, run `npm run dev -- --force`, and reload the page.

## Use it
1. **Open GeoTIFF**: pick a GeoTIFF or COG in EPSG:4326, EPSG:3857 or WGS84 UTM (326xx/327xx). Large files might take a minute. Once a raster is open, the top bar holds the file actions, the strip on the left the tools and brush size, and the panel on the right the classes and label display. `\` hides both side columns so the map gets the full width, and `Home` or the ⌂ button under the zoom buttons zooms back to the raster. `?`, or the **?** button at the right of the top bar, lists every shortcut, and each tool button shows its key on hover.
2. **Label** with the brush: choose **Paint**. In **Paint** mode a left drag paints the selected class over any other, and a right drag erases the selected class. **Erase** (`E`) removes any label under the brush. Hold `` ` `` (the key left of `1`) to glance at the imagery. **Fill** (`F`, the ▧ button) gives the area under a click the selected class: every connected pixel with the same label, or with none, and specks of up to 2 px it encloses, as far as about 1000 px from the click and never across missing imagery. **Polygon** (`L`, the ⬠ button) fills an outline: click its corners, then press **Enter**, double-click, or click the first corner again. Backspace or a right click removes the last corner, and Escape discards the outline.
3. **Smart select** (`M`, or the ⌖ button) outlines a region for you, with a SAM 2.1 model running on your GPU, in Chromium-based browsers with WebGPU. Click a field, building or other region to preview its mask in the selected class colour; click more to add to it, and Shift+click to exclude a part. The model sees a 1024 x 1024 px window around your first click, in the preview's colours, so a larger object is filled in parts. **Enter** or **✓** applies the mask. Escape or a right click discards the mask.
4. **Import labels** to seed them instead of painting them all, then correct them with the brush: a single-band 8-bit GeoTIFF of class values, resampled onto the imagery by nearest pixel centre. On Chrome and Edge its chooser opens in the imagery's folder. Its classes come from the file's own class table (an **Export labels** file has one, and a `GEOAPP_CLASSES` metadata item written with GDAL or rasterio reads the same way), and "Class v" for each value the table doesn't name. Afterwards, **Apply class map** renames and recolours the imported classes from a JSON matched by file value (`[{ "value": 3, "name": "Water", "colour": "#1f77b4" }, ...]`).
5. **Export labels** saves the labels (your edits over the mask) and class list as a GeoTIFF on the imagery grid (0 = unlabelled). On Chrome and Edge you choose a folder (the picker opens in the imagery's folder) and type the file name. An existing file is never overwritten until the new file is complete, and the imagery itself is refused. Other browsers download the file.

Labels are kept in this browser as you work, and still never leave your device. They save about 2 s after your last change and when the tab is hidden; the status bar at the bottom shows when they last saved, and the browser asks before you leave with unsaved labels. Open the same file again to be offered them back. An imported mask is copied into the browser's storage too, using about as much disk as the file. Once that copy is saved the app stops reading the imported file, so you may move, edit or overwrite it.

v1 limits: labels beyond ±85.05° latitude are kept and exported but aren't drawn. EPSG:4326/3857 rasters crossing 180° are refused. Output is capped at 4 GiB (classic TIFF).

## Develop
After **Set up**:
```
npm run check        # lint + typecheck + unit tests (Vitest)
npx playwright install chromium
npm run e2e          # builds, serves on :4173, runs Playwright
npm run e2e:changed  # only the e2e files that differ from main, and those that import a changed file
```
The e2e suite runs in CI (GitHub Actions, `.github/workflows/ci.yml`) on every PR to main and every push to it.
Smart select runs SAM 2.1 Hiera Tiny (Meta, Apache-2.0; its licence is in `public/models/sam2.1-hiera-tiny/LICENSE`) with onnxruntime-web (Microsoft, MIT). Its 78 MB of weights come from Hugging Face the first time Smart select is chosen, after a confirm, and stay in the browser's cache (ADR 0035). The tests use a fake model.
`shelf/` holds shelved code that the app doesn't use and `npm run check` doesn't see (ADR 0017; see `shelf/README.md`).
Layout and rules: see `CLAUDE.md`. Features are specified in `docs/specs/` and decisions in `docs/adr/`.

## How it was built
Every feature starts as a one-page spec and every design choice as a short decision record (67 specs and 37 ADRs in `docs/`), then goes through separate implement, test and review steps before CI. The pure logic in `src/core/` (projections, label store, undo, fills, masks) has no DOM and is unit-tested; the browser behaviour is covered by Playwright tests.

## Picture credits
The pictures show aerial imagery of Melbourne, Australia by the City of Melbourne (open data, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)) with land-cover labels from OpenEarthMap (Xia et al., WACV 2023; [Zenodo 7223446](https://zenodo.org/records/7223446)), as four adjoining tiles of that dataset joined, cropped and overlaid by the app. In the animation and the three small pictures only the road and tree labels were imported; the rest was labelled in the app.

## Licence
Copyright (c) 2026 Gage Wrye. The code is under the [PolyForm Noncommercial License 1.0.0](LICENSE.md): research, teaching, personal and other noncommercial use is permitted, including by universities, public research organisations, charities and government bodies. Commercial use needs a separate licence from the author. The SAM model files and the pictures keep their own licences, given above.
