# Scan to Print

Turn faded phone scans into crisp, print-ready PDFs.

Phone cameras never capture paper as white or ink as black. Scans come out as grey text on grey paper, with shadows along the folds, and they print faded no matter how you set brightness or contrast. Scan to Print fixes this in your browser: the paper becomes pure white, the text becomes solid black, and you download a PDF that prints clean on any printer.

**Try it live: [navidhaider.github.io/scan-to-print](https://navidhaider.github.io/scan-to-print/)**

Made by [LogicFectum](https://logicfectum.com).

## Features

- **Works with photos and PDFs.** JPG, PNG or PDF, several pages at once.
- **Three modes.** *Text form* for forms and letters, *Has photos* to keep shades in photos and ID card copies, *Keep colour* to keep stamps, logos and coloured ink.
- **Two simple sliders.** Background cleanup removes grey patches and fold shadows. Text darkness strengthens faint print.
- **Before and after.** Hold a button to compare with the original.
- **Page tools.** Rotate, remove or add pages, then export them all as one PDF.
- **Paper sizes.** A4, Letter, Legal, or the same size as the scan.
- **Dust and edge cleanup.** Removes stray specks and the dark borders around a scanned page.
- **Private.** Everything runs on your device. Your documents are never uploaded anywhere.

## How to use

1. Open the [live tool](https://navidhaider.github.io/scan-to-print/), or download `index.html` and open it in any modern browser.
2. Drop in a scan, photo or PDF.
3. Pick a mode and adjust the sliders if needed.
4. Click **Download print-ready PDF** or **Print now**.

When printing, choose *Grayscale* or *Black ink only* and *Fit to page*.

## How it works

1. **Measures the paper.** It estimates the shade of the blank paper in every area of the page, including shadows and folds, and divides it out so the whole background becomes one even tone.
2. **Sets white and black points.** Anything as light as paper becomes pure white. Anything clearly darker (text and lines) is pushed to near black. Unlike a contrast slider, this pins white and black to fixed points.
3. **Cleans up.** Small isolated specks and dark page edges are removed, while dots that belong to letters are kept.
4. **Exports.** Pages are placed on your chosen paper size and saved as a PDF.

## Host your own copy with GitHub Pages

1. Fork this repository, then open its **Settings**, then **Pages**.
2. Under *Build and deployment*, choose **Deploy from a branch**, branch `main`, folder `/ (root)`.
3. Save. After a minute your copy is live at `https://YOUR-USERNAME.github.io/scan-to-print/`.

## Built with

- Plain HTML, CSS and JavaScript, in a single file
- [PDF.js](https://mozilla.github.io/pdf.js/) for reading PDFs
- [jsPDF](https://github.com/parallax/jsPDF) for creating PDFs

## License

[MIT](LICENSE). Free to use, change and share.
