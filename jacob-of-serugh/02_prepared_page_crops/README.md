# Prepared Page Crops

This directory documents the prepared Jacob of Serugh page crops used for
Qoruyo OCR.

The crop set is distributed as a single release archive rather than as
thousands of individual Git-tracked image files:

<https://github.com/jimmissa/qoruyo-models-guide/releases/download/jacob-prepared-page-crops-v1/jacob-of-serugh-prepared-page-crops.zip>

The archive contains:

- `vol1/` through `vol6/`, with one cropped page image per processed page;
- `manifest.json`, recording page counts, relative paths, page numbers, and
  SHA-256 checksums for the cropped images.

These are the page images supplied to Kraken/Qoruyo to produce the page-level
OCR in `../03_qoruyo_ocr/`.
