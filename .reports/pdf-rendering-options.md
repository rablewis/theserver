# PDF rendering for the SPA: options analysis

**Date:** 2026-12-13. **Status:** the recommendations are now in the development plan (Stages 13,
14, 16, 17 and 18, the assumptions, DN-3) and in P-2. Corrections found while doing so are noted
below.

**Question.** The plan has Poppler (`pdftocairo -svg`) turn each page of an uploaded PDF into an SVG
on the server (P-2, Stages 13–14), and has the SPA display drawings from those SVGs (Stage 17). Is
this a good choice, and what are the alternatives?

**Goal it must meet.** The same functions as the current SPA, without processing or storing PDFs
in the browser. Legend scanning must read as well as it does now. Automatic detection of symbols in
drawings will be added later.

## Summary

- **Poppler SVG is a good choice for display, and the best measured so far.** It is quick to make
  (at most 2.4 s a page), the smallest download once gzipped (0.46 MB a page on average), and, being
  vector, it can stay sharp across the SPA's whole zoom range, which today's display can't.
- **The plan uses the SVGs for more than display, which it shouldn't.** The uploaded PDF stays on
  the server and is a far better source for legend reading and symbol detection:
  - **Legends:** read the PDF's own text in the legend box first, and use OCR only where there is
    no text. All six sample drawings have their legends as real text, so this reads labels exactly.
  - **Symbol detection:** run it on the server from the PDF's vector paths or from a raster made
    from the PDF, never from the SVG.
- **The SVG's zoom advantage is lost unless Stage 17 is changed.** It draws the SVG once onto the
  288 DPI canvas. Stage 17 must redraw at the zoom level, and Stage 13 must measure what that costs
  in the browser. That measurement decides between SVG and the fallback.
- **The fallback is a 144 DPI raster made on the server**, which matches today's display quality.
- **One part of the plan still put PDFs in the browser**: the specification reader (Stage 17). It
  needs to move to the server to meet the goal. (The export, which Stage 17 also had downloading the
  PDF, turns out not to need it: see recommendation 4.)

## How the SPA displays and zooms a drawing now

From the SPA repository (`src/routes/+page.svelte`, `src/lib/pdf/render.ts`, `src/lib/zoom.ts`,
`src/lib/canvas-scale.ts`, commit `ecf7177`):

- **Coordinates are 288 DPI.** The page canvas is 4 pixels per PDF point (`coordScale = 4`), and all
  markup is stored in those pixels.
- **The picture is 144 DPI.** pdf.js renders a 36 DPI preview (`previewRenderScale = 0.5`), then a
  final pass at 144 DPI (`finalRenderScale = 2`), which is stretched onto the 288 DPI canvas ("~4×
  faster than rendering at 4×").
- **Legend OCR is the only true 288 DPI render.** `renderRegionForOcr` renders just the selected
  region at scale 4 for Tesseract.js.
- **Zoom is CSS scaling, from 0.5× to 4× in steps of 0.25** (`MIN_ZOOM`, `MAX_ZOOM`, `ZOOM_STEP`).
  The canvas is shown at `pageWidthInPdfPixels * zoom` CSS pixels and is never rendered again when
  the zoom changes.

So today a drawing is sharp only up to about **zoom 2 on a normal screen, or zoom 1 on a high-DPI
(2×) screen**. Beyond that it is stretched: at zoom 4 on a 2× screen, each pixel of the 144 DPI
picture is stretched four times in each direction.

## Measurements

The six sample drawings in `take-off-backend/tests/fixtures/pdfs/`: 14 pages, 7.8 MB of PDF.
Poppler 25.03.0 in WSL on an Intel Core i5-8300H (x86). Times are for one `pdftocairo` run per
page; memory is that process's peak (`os.wait4`). The Lambda runs on arm64 (Graviton), so its
times will differ: Stage 13 measures them.

| Drawing | Pages | PDF | SVG per page | SVG gzipped | SVG elements | Time to make SVG | Peak memory |
|---|---|---|---|---|---|---|---|
| `10939-…Electrical and Drainage Layout` | 1 | 0.53 MB | 6.78 MB | 0.56 MB | 23,299 | 0.5 s | 104 MB |
| `2403-12-C Ground Floor and Roof Plans…` | 1 | 0.73 MB | 13.65 MB | 1.14 MB | 130,533 | 1.9 s | 143 MB |
| `Electrical Plan - 13 East London Street` | 1 | 0.24 MB | 0.61 MB | 0.21 MB | 1,942 | 0.1 s | 51 MB |
| `MORNINGSIDE GALLERY…REV C` | 5 | 1.60 MB | 0.88–1.95 MB | 0.20–0.42 MB | 1,229–5,567 | 1.1–2.0 s | 235 MB |
| `Sheila Fleet Hanover St…` | 5 | 2.56 MB | 1.60–2.16 MB | 0.40–0.56 MB | 4,120–5,413 | 1.5–1.9 s | 264 MB |
| `Spyglass Books - Services Plan…` | 1 | 2.09 MB | 2.56 MB | 0.69 MB | 5,839 | 2.4 s | 322 MB |
| **All 14 pages** | | **7.8 MB** | **39.3 MB (2.81 average)** | **6.5 MB (0.46 average)** | | | |

**What the SVGs contain:**

- **No text.** Every page has 0 `<text>` elements: Poppler draws each letter as an outline
  (`<path>` glyphs reused through `<use>`).
- **Embedded images** go in as base64: 0.2–1.7 MB a page.
- **They can be very complex:** `2403-12-C…` has 130,533 elements on one page.

**What the PDFs contain:** real text on every drawing (81 to 3,135 words on page 1), legends
included. For example, `Electrical Plan…` gives "ELECTRICAL KEY / Existing Pendant / Existing
Spotlight / New Spotlight / Wall light / Existing Dbl Socket…" from `pdftotext`.

**Raster images for comparison** (Poppler PNG):

| Resolution | Size per page | Time per page | Matches |
|---|---|---|---|
| 144 DPI (all 14 pages) | 0.54 MB average (0.08–2.44 MB) | 0.4–3.1 s | Today's display |
| 288 DPI (page 1 of each drawing) | 0.45–5.4 MB | 1.0–7.5 s | Today's coordinate space and legend OCR |

**At the expected usage** (40,000 pages a month, high-level requirements §4), the average sizes
above give about 112 GB of SVG a month as made, about 18 GB gzipped, or about 22 GB as 144 DPI PNG,
against about 25 GB of PDFs. The samples are small, so Stage 13 should confirm the averages (DN-12).

## What matters for each requirement

- **Display and zoom.** Only a vector format, or raster tiles at several resolutions, can be sharp
  at zoom 4 on a high-DPI screen (up to 1,152 DPI). A single raster per page can only match today's
  quality (144 DPI) or do somewhat better (288 DPI).
- **Legend scanning.** Today Tesseract.js reads a 288 DPI render of the names column. Stage 18
  already moves this to the server, rendering from the PDF with Poppler, so the display format
  doesn't affect it after Stage 18. Reading the PDF's text layer instead gives exact labels where
  the text exists. OCR remains for scans and for text drawn as outlines.
  - Page segmentation: the SPA asks for mode 6 but tesseract.js 7 ignores it, so mode 3 is used
    (Stage 13 compares the two).
- **Symbol detection.** Either matching vector geometry (best done on the PDF's own drawing
  commands) or a raster model (template matching or machine learning, on a raster at a known DPI).
  Both can run on the server from the stored PDF, so the display format doesn't limit it. The SVG
  is a poor source: symbols are split into many paths under nested transforms, and text becomes
  shapes.
- **Making the images within NF-4's 2 minutes.** The processing Lambda has 80 seconds for up to 20
  pages, an average of 4 s a page (P-4).
- **Licence.** Poppler is GPL, run as a separate program inside a hosted service (DN-3, awaiting
  an answer).

## Options

### 1. Poppler `pdftocairo -svg` (the current plan)

**For:**

- Free, mature, and already installed and tested here.
- Fast to make: 0.1–2.4 s a page measured, so 20 pages fit in 80 s (to be confirmed on arm64).
- The smallest download once gzipped: 0.46 MB a page on average.
- Sizes the page from its crop box and applies `/Rotate`, as pdf.js does, so markup coordinates
  don't change.
- One file per page; Python and a container image, as planned (AD-4).
- Vector, so it can be redrawn sharply at any zoom.

**Against:**

- GPL (DN-3).
- Very large before compression (5 times the PDF in total, up to 19 times for one drawing), so it must be
  stored gzipped (`Content-Encoding: gzip`). S3 doesn't compress, and Stage 16's links go straight
  to S3, so CloudFront's compression doesn't apply.
- Text becomes outlines: no text to search or select in the image.
- **Drawing it in the browser costs time and memory that grow with its complexity, and haven't been
  measured.** A 130,000-element SVG must be redrawn at every zoom level to stay sharp.
- Cairo's output may differ slightly from pdf.js's.

### 2. A raster image (PNG or WebP) made on the server, one per page

**For:**

- At 144 DPI it shows exactly what users see now, at today's zoom limits.
- Predictable cost in the browser: just decode an image, whatever the drawing's complexity.
- The same tool and licence as option 1 (or option 4's, with PDFium).
- Small at 144 DPI: 0.54 MB a page on average.

**Against:**

- No sharper than today when zoomed, unless made at a higher resolution.
- At 288 DPI: slow to make (up to 7.5 s a page, so 20 complex pages won't fit in 80 s) and large
  (up to 5.4 MB a page).
- At 144 DPI the slowest page took 3.1 s: 20 such pages would be about 62 s, inside 80 s but tight.

### 3. Raster tiles at several resolutions (as maps do)

**For:**

- Sharp at every zoom, with a quick first view, and only the visible tiles fetched.
- Handles the largest sheets, with bounded memory in the browser.

**Against:**

- Many files and requests per page. Stage 16's link for each image doesn't suit tiles: they would
  need CloudFront with signed cookies scoped to each user's folder.
- A more complex viewer in the SPA.
- The most work to make: even more than option 2, so tiles at higher zoom levels may have to be
  made on first request.

### 4. pypdfium2 (PDFium, Chrome's PDF engine): raster images, plus text

**For:**

- **A permissive licence (Apache 2.0 / BSD): removes the GPL question.**
- A Python package with prebuilt wheels: it could fit a zip Lambda, without a container.
- High fidelity, and generally faster than cairo at rasters.
- Gives text with positions, and page objects: useful for legends and symbol detection.

**Against:**

- No SVG output, so it means raster display (options 2 or 3), with their costs.
- Not measured here. It would need adding to P-2's shortlist and testing in Stage 13.

### 5. PyMuPDF (MuPDF)

**For:**

- One Python library for SVG (it can keep text as text), raster images, text with positions, and
  vector paths (`get_drawings`), which are very useful for symbol detection.
- Fast and faithful.

**Against:**

- **AGPL, or a paid licence from Artifex.** The AGPL's network clause obliges a hosted service to
  offer its source to users: stricter than the GPL. P-2 already lists it as the paid fallback.

### 6. pdf.js on the server (Node.js Lambda)

**For:**

- Renders exactly as the SPA does today, so legend reading behaves exactly as now.
- Apache 2.0 licence.

**Against:**

- Node.js rather than Python (changes AD-4).
- Its canvas packages for Node.js are native code, awkward in Lambda.
- Slower than Poppler or PDFium; produces rasters only.

### 7. Apache PDFBox with Batik, or hayro-svg (already in P-2)

**For:** permissive licences; both produce SVG.

**Against:** Java or Rust (changes AD-4). P-2 notes PDFBox is slower and less faithful on complex
PDFs, and hayro-svg is young and unproven.

### 8. A paid document SDK (for example Apryse or Nutrient)

**For:** a complete viewer with annotation and server-side rendering, with support.

**Against:** expensive; ties the project to one vendor; replaces much of the SPA's own canvas and
markup code.

### Not an option: keep pdf.js in the browser

Streaming the PDF to pdf.js in the browser would change nothing, but the goal rules it out.

## Comparison

| | 1. Poppler SVG | 2. Raster, 144 DPI | 3. Tiles | 4. pypdfium2 raster | 5. PyMuPDF | 6. pdf.js on server |
|---|---|---|---|---|---|---|
| Sharp at zoom 4 | Yes, if redrawn | No (as today) | Yes | No (as 2) or as 3 | Yes (SVG) | No |
| Download per page | 0.46 MB gzipped | 0.54 MB | Visible tiles | As 2 or 3 | As 1 or 2 | As 2 |
| Time to make (measured) | 0.1–2.4 s | 0.4–3.1 s | More than 2 | Not measured | Not measured | Not measured |
| Browser cost | Unmeasured, grows with complexity | Low | Low | Low | As 1 or 2 | Low |
| Licence | GPL | GPL | GPL or permissive | Permissive | AGPL or paid | Permissive |
| Language (AD-4) | Python + program | Python + program | Python + program | Python | Python | Node.js |
| Text for legends and symbols | From the PDF (Poppler) | From the PDF | From the PDF | Yes, itself | Yes, itself | Yes, itself |

## Recommendation

1. **Keep Poppler SVG for display**, saved gzipped.
2. **Make Stage 13's "Drawing in the browser" check the deciding test.** For `2403-12-C…` and one
   typical sheet, measure, with pdf.js today as the comparison:
   - the time to a first view at zoom 1;
   - the time to a sharp redraw at zoom 4, at device pixel ratio 1 and 2;
   - the memory used;
   
   for both ways of drawing in (3).
3. **Have Stage 17 say how zoom is drawn**, choosing from Stage 13's results between:
   - **(a)** the SVG as an `<img>` sized by CSS behind the markup, which the browser redraws sharply
     at every zoom with little code. At zoom 4 on a 2× screen `2403-12-C…` would be about
     19,000 × 13,500 device pixels, which may be slow or exceed browser limits;
   - **(b)** the canvas kept, with only the visible area redrawn from the SVG at the current zoom
     and screen density after each zoom or scroll. Memory stays bounded; it needs more code.
   
   Either way, symbol cutting (`symbolDataUrl`) and legend reading draw the region they need from
   the SVG on demand.
4. **Treat the stored PDF as the source for everything except display:**
   - legends (Stage 18): the PDF's text layer first (Poppler's `pdftotext -cropbox -bbox-layout`,
     no new licence, or `pdfplumber`, MIT), with Tesseract only where there is no text. Checked with
     Poppler 25.03.0 and 24.08.0: `pdftotext` uses the media box unless given `-cropbox`, and gives
     the words' positions with `/Rotate` applied, so they match the displayed page and a rotated
     page's rectangle needs no turning (corrected on 2026-12-24). The page width and height it gives
     are not turned;
   - symbol detection (future): on the server, from the PDF;
   - export of the marked-up PDF: **needs no PDF.** Today's `exportPdf.ts` renders each page with its
     marks to a canvas at 288 DPI, saves it as a JPEG, and puts the JPEGs into a new PDF with pdf-lib.
     Drawing each page from its image instead of with pdf.js gives the same export. (Laying the markup
     over the original PDF on the server, keeping its vectors, would be better than today, but isn't
     needed for equivalence.)
   - specifications: uploaded and read on the server, instead of opened in the browser.
5. **Name the fallback:** a raster made on the server at 144 DPI, which matches today's quality. Use
   pypdfium2 if the GPL answer (DN-3) is no, and Poppler PNG otherwise. Go to 288 DPI or to tiles
   only if sharper zoom is wanted without SVG.
6. **Add pypdfium2 to P-2's shortlist**, as the permissive option for raster images and text.

## Changes made to the plan

- **Stage 13:** the browser drawing test as in (2); compare text-layer legend reading with OCR; the
  sample drawings have 14 pages, not 13.
- **Stage 17:** how zoom is drawn (3); export drawn from the images; specifications on the server
  (4).
- **Stage 18:** text layer first, OCR as the fallback (4).
- **P-2 and DN-3:** pypdfium2 added, and the raster fallback named (5, 6).
