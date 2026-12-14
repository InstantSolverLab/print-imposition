# Imposer

**Turn a PDF into a foldable booklet, put several pages on one sheet, or fill a sheet with business cards and labels. All in your browser, free, and it works offline.**

### [Open the app → instantsolverlab.github.io/print-imposition](https://instantsolverlab.github.io/print-imposition/)

No account, no install, no upload. Your files never leave your computer.

---

## What it does

Imposer rearranges the pages of a PDF (or pictures) so they print correctly on a normal sheet of paper. It has three modes.

### Booklet
Lays out your pages in the right order to print double-sided and fold in half.

- Adds blank pages automatically, since a booklet needs a multiple of four. Put them at the end or before the back cover.
- Fits two pages side by side on a sheet (for example, half-letter pages on a Letter sheet), and shrinks larger pages to fit.
- Left or right binding (right is for Arabic, Hebrew and manga).
- Splits thick books into smaller sections that you fold separately and then stack.
- Prints on both sides, or on one side only. One side only gives you two files: print the fronts, put the stack back in the tray without changing its order, then print the backs.
- Outer margin, spine gap, fold marks and creep (it shifts inner sheets toward the spine so the edges stay even on thick booklets).

### Pages per sheet
Handouts, slide notes and proofs.

- 2, 4, 6, 8, 9, 12 or 16 pages per sheet.
- Picks the orientation that keeps your pages as large as possible.
- Reading order (across then down, or down then across), margin, gap, and an optional line around each page.
- **Cut and stack order**: cut the printed pile, stack the piles, and everything is in page order. Useful for notes and flashcards.

### Cards and labels
Repeats each page across a sheet.

- Item sizes such as business card, postcard, label, ticket, A6 or a custom size. It fits as many as it can.
- Crop marks to guide your cuts.
- **Page 2 is the back of page 1**: the backs are lined up so each one prints directly behind its front.

You can mix PDFs with PNG and JPEG pictures, and switch between modes without reloading your files. Measurements can be shown in inches or millimetres.

## How to use it

1. Open the app (link above) in any modern browser, such as Chrome, Edge, Firefox or Safari.
2. Choose a mode: **Booklet**, **Pages per sheet**, or **Cards and labels**.
3. Drag your PDF onto the page, or click **Choose files**.
4. Check the live preview of every printed sheet, front and back. The summary at the top says how many sheets you'll get and at what scale.
5. Click **Download PDF**. The file is built in your browser and saved to your Downloads folder.
6. Print it using the instructions shown under the summary. For a booklet, choose double-sided, flip on the short edge, and set the scale to **Actual size** (not "Fit to page"). Cards need flipping on the long edge.

## Use it offline

Imposer is one self-contained HTML file, with nothing to download while you use it.

- **Easiest:** open the page, then press `Ctrl + S` (`Cmd + S` on a Mac) and save it. Double-click the saved file whenever you need it.
- **From this repo:** download the HTML file and open it in your browser.

Once the page has loaded, everything runs on your own computer, so it keeps working with the Wi-Fi off.

## Privacy

Files are read and processed locally in your browser. Nothing is uploaded, there are no accounts, and the page makes no network calls to process your documents.

## Run or host it yourself

There is no build step and no server code. Open the HTML file directly, or host it on any static host. On GitHub Pages: **Settings → Pages**, then choose the branch and folder that contain the file.

## Built with

- [pdf-lib](https://github.com/Hopding/pdf-lib) to build the output PDFs
- [PDF.js](https://github.com/mozilla/pdf.js) to read and preview pages

## License

Imposer is released under the **MIT License**. It bundles third-party code under its own licenses: pdf-lib (MIT), pako (MIT/zlib), @pdf-lib/standard-fonts and @pdf-lib/upng (MIT), tslib (0BSD) and PDF.js (Apache License 2.0). The full notices are at the top of the script inside the HTML file.
