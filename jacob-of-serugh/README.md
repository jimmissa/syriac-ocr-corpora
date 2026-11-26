# Jacob of Serugh: Qoruyo OCR Corpus

This directory contains a page-level Qoruyo OCR corpus for the five volumes of
Paul Bedjan's edition of Jacob of Serugh's homilies (*Homiliae selectae Mar-Jacobi
Sarugensis*, Paris and Leipzig, 1905–1910), which are in the public domain. It
also records the source editions and the prepared page crops used to generate
the OCR.

The sixth volume of the later Bedjan–Brock edition (Gorgias Press, 2006), edited
by Sebastian Brock, is a recent publication and is not included.

## Contents

- `03_qoruyo_ocr/vol1/` through `vol5/`: one UTF-8 plaintext OCR file per
  processed page.
- `01_original_sources/`: the source editions.
- `02_prepared_page_crops/`: documentation for the cropped page images
  supplied to Qoruyo (not currently published).
- `jacob-of-serugh-volume-1-complete-qoruyo-ocr.txt` through
  `jacob-of-serugh-volume-5-complete-qoruyo-ocr.txt`: five numerically ordered
  merged transcriptions, placed in this directory for direct access.
- `manifest.json`: page counts, relative paths, page numbers, and SHA-256
  checksums for every page-level OCR file.
- `build_merged_ocr.py`: rebuilds the merged files and manifest from the
  page-level OCR directories.
- `qoruyo_parallel_kaggle.ipynb`: reproduces the volume-aware, parallelized
  Kaggle OCR workflow used for large image collections.

The page-level collection contains 4,335 OCR files:

| Volume | OCR pages |
| --- | ---: |
| 1 | 720 |
| 2 | 890 |
| 3 | 912 |
| 4 | 914 |
| 5 | 899 |

## Rebuilding merged texts

From this directory, run:

```bash
python3 build_merged_ocr.py
```

The script discovers page files by their `_page_N.txt` suffix, orders them
numerically within each volume, recreates the five merged files in this
directory, and regenerates `manifest.json`.

## OCR workflow

The page texts were generated with Kraken using the Qoruyo printed-page
segmentation model and Eastern Syriac recognition model. The validated
right-to-left settings were:

```bash
kraken -i page.jpg page.txt \
  segment -bl -i syr_print_seg03_91.mlmodel -d horizontal-rl \
  ocr -m SyrEastSyr_01_18.mlmodel --reorder --base-dir R
```

See the Qoruyo models guide's [printed-text workflow](https://github.com/jimmissa/qoruyo-models-guide/blob/main/docs/printed-text-ocr.md)
and [right-to-left guidance](https://github.com/jimmissa/qoruyo-models-guide/blob/main/docs/right-to-left.md). Cite the relevant
Zenodo model records rather than attributing the models to this repository.

## Parallel OCR in Kaggle

The included [`qoruyo_parallel_kaggle.ipynb`](qoruyo_parallel_kaggle.ipynb)
divides one Jacob volume into deterministic, non-overlapping parts that can be
processed simultaneously in separate Kaggle notebook sessions.

1. Create a Kaggle notebook and import `qoruyo_parallel_kaggle.ipynb`.
2. Use **Add Input** to attach a Kaggle dataset containing the cropped page
   images, `syr_print_seg03_91.mlmodel`, and
   `SyrEastSyr_01_18.mlmodel`. Kaggle mounts attached datasets below
   `/kaggle/input/`; this is a standard Kaggle path, not a private local path.
3. Set `VOLUME` to the volume being processed. Set `N_PARTS` to the number of
   parallel sessions and give every session a distinct `PART_INDEX` from `1`
   through `N_PARTS`. For four sessions, all four use `N_PARTS = 4`, while
   their `PART_INDEX` values are `1`, `2`, `3`, and `4`.
4. Run both notebook cells. Each session installs Kraken, discovers the
   attached models and appropriate volume images, executes Qoruyo with the
   validated right-to-left settings, and writes a ZIP archive under
   `/kaggle/working/`.
5. Download every part ZIP and combine their text files into the volume's OCR
   directory. Output filenames use deterministic volume-wide page numbers, so
   independently processed parts do not overlap.

The notebook handles each volume as a single image collection. It can also
process a volume supplied as two sequential image collections, assigning the
second an offset so that its output page numbers continue from the first.
Saved execution output and account-specific dataset paths have been removed
from the published notebook.

## Scope and reuse

The OCR is a machine-generated transcription rather than a critical edition.
It should be checked against the printed edition before scholarly citation or
text-critical use. Together, `01_original_sources/`,
`02_prepared_page_crops/`, and `03_qoruyo_ocr/` preserve the reproducibility
chain from source edition to prepared crop to Qoruyo OCR output.
