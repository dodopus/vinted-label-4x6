# Label Tools

A tiny static web app with one uploader that auto-detects what you drop:

- **Vinted shipping PDF** → cropped to just the **4×6 label** and rotated upright.
- **Royal Mail QR image** (the QR you get after buying postage) → decoded and laid
  out as your own **4×6 label** so you can print it yourself instead of taking the QR
  to the Post Office.

Both flows are **100% in-browser** — nothing is uploaded.

## Vinted PDF cropper

- **Carrier-agnostic.** Works across formats (InPost, Evri, …) by auto-detecting
  the label rather than hardcoding one carrier's position — no per-carrier table.
- **Vector-perfect.** It rewrites the PDF page box and rotation rather than
  rasterizing, so barcodes and text stay razor-sharp at any size.
- **Batch.** Drop multiple PDFs at once; each downloads as `<name>_label.pdf`.
  Only one area on the first page of each PDF is cropped. Split files with
  multiple labels before uploading if you need all of them.

## Royal Mail QR → 4×6 label

Royal Mail's QR (from Click & Drop) contains the **whole label** as a plain text
payload — not a token. The app decodes it with `jsQR` and re-renders the 4×6 using
only that data, with **real** barcodes (bwip-js, vector):

- **2D** = the QR's `QRCode=` payload rendered verbatim as **Data Matrix** (RM's
  symbology, confirmed against a real printed label).
- **1D** = the `1DBarcode` tracking number as **Code128**.
- Addresses, weight, post-by and the `45-02A 509 ACE` reference are all derived from
  the QR — nothing is invented. The read-only field table + raw-payload toggle show
  exactly what was decoded.
- **Not** in the QR (so never fabricated): the service *name* (only an internal
  `Label` id is present — you confirm it once per id, remembered in `localStorage`)
  and the `E67`/`F52` sortation codes (RM computes those at print time — left as
  optional inputs).
- The RM logo is a crop of a real label, in `assets/rm-logo.png`.

> A reprint's acceptance in RM's network is only truly proven by physically scanning
> one. The original QR remains a fallback, so trying a print costs nothing.

## Use it

Open `index.html` in any browser, or visit the deployed site, then drag in
(or click to choose) your Vinted PDFs or paste/drop a Royal Mail QR image.

## Deploy to GitHub Pages

1. Put all the files in a repo together (`index.html`, `pdf-lib.min.js`,
   `jsQR.min.js`, `bwip-js.min.js`, and the `assets/` folder) — e.g. all in the
   repo root, or all in a `/docs` folder.
2. Repo **Settings → Pages → Build and deployment**.
3. Source: **Deploy from a branch**, branch `main`, folder `/ (root)`
   (or `/docs` if you put them there).
4. Save. Your site appears at `https://<user>.github.io/<repo>/` in a minute or two.

No build step — it's plain static files.

## How detection works

Every carrier draws the label as a form XObject sized ~4×6 (100×150mm) on an
otherwise A4 sheet. `findLabelBox()` in `index.html` walks the page content
stream, tracks the CTM through `q`/`Q` + `cm`, and computes the page-space
rectangle of each placed XObject. `labelScore()` keeps the one whose dimensions
match a 4×6 label and rejects the A4-sized background. The app then crops to that
box and rotates 270° only if the box is landscape.

## Tuning

In the `<script>` block of `index.html`:

- `PAD` — margin (pt) around the label so the border stroke never clips. Bump it
  if a future label ever gets cut off.
- `labelScore()` — the size window that decides what counts as a 4×6 label. Widen
  the bounds if a new carrier uses a slightly different label size.
