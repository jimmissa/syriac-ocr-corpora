# Syriac OCR Corpora

Author-level OCR of printed Syriac editions, made with the Qoruyo models for
[Kraken](https://kraken.re/). These corpora were split out of the
[Qoruyo models guide](https://github.com/jimmissa/qoruyo-models-guide) so that the
guide stays small; the guide documents the models and the workflows used here.

Where available, a corpus keeps the linked evidence chain from page image to
OCR output:

1. the original page photographs;
2. the cleaned and cropped images actually supplied to Kraken; and
3. the resulting page-level Qoruyo OCR, plus a merged text file when available.

## Collections

- [`isaac-of-antioch/`](isaac-of-antioch/): the complete 837-page Isaac of
  Antioch corpus (Bedjan, 1903) with source images, prepared crops, and OCR.
- [`isaac-of-nineveh/`](isaac-of-nineveh/): 638 uncropped source page images,
  a single archive of all 638 prepared page crops, 638 page-level Qoruyo OCR
  files, and a cleaned merged OCR for the Isaac of Nineveh edition (Bedjan,
  1909) documented at Archive.org.
- [`jacob-of-serugh/`](jacob-of-serugh/): 4,335 page-level OCR files from
  Bedjan's five public-domain volumes of Jacob of Serugh's homilies
  (1905–1910), with one merged text per volume. Page images are not included.

See each collection's README and notices before reusing images or text.

## Downloading

The page images and the Isaac of Nineveh crop archive are stored with Git LFS.
Install [Git LFS](https://git-lfs.com/) before cloning to retrieve them; to
fetch only the text, clone with `GIT_LFS_SKIP_SMUDGE=1`.

## Preparing page images

When an edition is not already available as clean page images, the guide's
optional [`document-ai-preprocessing/`](https://github.com/jimmissa/qoruyo-models-guide/tree/main/document-ai-preprocessing)
workflow is one reproducible way to make body-only crops before OCR. It uses
Google Cloud Document AI, a paid service.

## Models and attribution

The Qoruyo models were created by Beth Mardutho and are published on Zenodo,
which remains the authoritative source for the model files, licences and
citations; see the guide's [model catalogue](https://github.com/jimmissa/qoruyo-models-guide/blob/main/docs/model-catalogue.md). Cite
the Zenodo record of every model used. This repository is not an official Beth
Mardutho repository.

The OCR is a machine-generated transcription rather than a critical edition and
may contain recognition, segmentation, or ordering errors. Check it against the
printed edition before scholarly citation.

## Licence

The source editions are public-domain printed books. The OCR, the prepared
images and the documentation in this repository are released under
[CC BY 4.0](LICENSE).
