# MO Print Ready

Desktop app: pick a printer, drop a zip of SVGs, get print-ready PDFs in that
printer's folder.

There are six printers: one MO-240 and five LEF2-300 (#1 to #5). Each has its own
output folder - the folder that printer's RIP reads from. Pick the printer, click
**Change...** next to "PDFs go to" and choose its folder (a network path such as
`\\server\hot\lef3` works). Folders and the last printer used are remembered.
Until a folder is chosen it defaults to `Documents\MO Print Ready PDFs\<printer name>`.

| Model    | What it does |
|----------|--------------|
| MO-240   | Regroups the cards onto the 4x5 bed layout (page 1728 x 1296 pt) keeping their order - bottom row first, right to left, then upward - and fills FILL / FILL GLOSS with the RDG_WHITE spot color. (MOFillAndRegroup2_4.jsx) |
| LEF2-300 | Fills FILL / FILL GLOSS with the RDG_WHITE spot color only; the PDF page is the SVG's own size. (!SVG fill PDF.jsx) |

PDFs are written straight into the printer's folder (no subfolders) as
`<name>-PrintReady.pdf`. Each file is written under a temporary name and renamed
when complete, so a RIP watching the folder never sees a half-written PDF. An
existing file is never overwritten: a repeat gets ` (2)`, ` (3)`, ...

## Run from source

    npm install
    npm start

## Build a single portable .exe (Windows)

    npm install
    npm run dist

The finished exe is in `dist/`. It needs no installer and no Node.js or
Illustrator on the target PC.

## How it works

Each SVG is loaded into a hidden Chromium window (the one built into Electron).
`page-script.js` runs inside it: it measures every item with the browser's own
layout engine, (MO-240 only) moves each card's items onto the bed slots, and
recolors the FILL groups with a placeholder colour. Chromium then prints the page to PDF and
`postprocess.js` swaps the placeholder for a real `RDG_WHITE` Separation color.

## Files

- `main.js`           Electron main process (zip reading, conversion, settings)
- `converter-core.js` printer list, constants (copied from the .jsx files), HTML wrapper
- `page-script.js`    regroup + fill logic that runs inside Chromium
- `postprocess.js`    swaps the placeholder color for the RDG_WHITE spot color
- `preload.js`        safe bridge between window and main process
- `renderer/`         the window (HTML, CSS, JS)

Web fonts referenced by an SVG (e.g. Century Gothic from its CDN) are fetched
while converting, so the PC should be online for exact text rendering.

## Settings you may want to change

In `converter-core.js`:

- `rightToLeftBottomUp: true` - MO-240 card order (bottom row first, right to left, then
  upward). Set it to `false` for the old order (top row first, left to right).
- `PRINTERS` lists the printers (names, and which model each uses). Rename them or add
  more there. `MODELS` defines the two processing modes (`regroup: true` = MO-240
  layout steps, `regroup: false` = fill only).
"# Tag-Grading-Printing-App" 
