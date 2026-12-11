<p align="center">
  <img src="assets/banner.svg" alt="CV Pipeline — Single YAML source rendered with Typst and tested against 6 PDF extractors" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/0xDSousa/resume/actions/workflows/build-cv.yml"><img src="https://github.com/0xDSousa/resume/actions/workflows/build-cv.yml/badge.svg" alt="Build CV" /></a>
  <a href="https://typst.app/"><img src="https://img.shields.io/badge/typeset%20with-Typst-239DAD?style=flat-square&logo=typst&logoColor=white" alt="Typst" /></a>
  <a href="#structure"><img src="https://img.shields.io/badge/ATS%20extractors-6%20tested-10B981?style=flat-square" alt="6 ATS Extractors Tested" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/tooling-MIT-22C55E?style=flat-square" alt="MIT License" /></a>
</p>

Code-based, ATS-friendly CV driven by a single YAML source (`cv.yaml`) and rendered with [Typst](https://typst.app/).

## Latest PDF

Download the latest release from [GitHub Releases](https://github.com/0xDSousa/resume/releases/latest):

- [Diogo_Sousa_CV.pdf](https://github.com/0xDSousa/resume/releases/latest/download/Diogo_Sousa_CV.pdf) (Light mode, ATS-recommended)
- [Diogo_Sousa_CV_photo.pdf](https://github.com/0xDSousa/resume/releases/latest/download/Diogo_Sousa_CV_photo.pdf) (Light mode with photo)
- [Diogo_Sousa_CV_dark.pdf](https://github.com/0xDSousa/resume/releases/latest/download/Diogo_Sousa_CV_dark.pdf) (Dark mode)
- [Diogo_Sousa_CV_dark_photo.pdf](https://github.com/0xDSousa/resume/releases/latest/download/Diogo_Sousa_CV_dark_photo.pdf) (Dark mode with photo)

## Prerequisites

- [Typst](https://typst.app/) (`typst`)
- [uv](https://docs.astral.sh/uv/) (for the `ats_audit.py` check)
- Poppler (`pdftotext`, `pdftoppm`) for ATS text auditing and PNG previews

## Usage

```bash
make all           # Build light, dark, and photo PDF variants + run ATS audit
make test          # Build all PDFs + run 6-extractor ATS pytest suite (149 tests)
make install-hooks # Enable the local git pre-commit hook (.githooks/pre-commit)
make previews      # Build all PDFs, run ATS audit, and generate PNG previews
make watch         # Live-recompile build/Diogo_Sousa_CV.pdf on edit
make clean         # Remove generated build/ outputs
```

### Variants Generated (`build/`)

- `Diogo_Sousa_CV.pdf` — Light mode, no photo (recommended for ATS portals)
- `Diogo_Sousa_CV_photo.pdf` — Light mode with headshot
- `Diogo_Sousa_CV_dark.pdf` — Dark mode, no photo
- `Diogo_Sousa_CV_dark_photo.pdf` — Dark mode with headshot

## Structure

- `cv.yaml` — CV content (single source of truth)
- `template.typ` — Typst layout template (single-column, ligatures & hyphenation disabled for ATS compatibility)
- `assets/photo.jpg` — Optional headshot toggled via `--input photo=/assets/photo.jpg`
- `scripts/ats_audit.py` — Audits generated PDFs with `pdftotext` and `pypdf` (checks page limit, ligatures, icon glyphs, hyphen breaks, clickable links, and text parity across variants)
- `tests/test_ats_extractors.py` — `pytest` suite verifying every PDF variant across 6 distinct PDF extractors (Poppler raw, Poppler layout, `pypdf`, `pdfminer.six`, `PyMuPDF`, `pypdfium2`)
- `.github/workflows/build-cv.yml` — Builds all 4 PDFs on `v*` tag pushes (or manual dispatch), runs the strict ATS audit + 6-extractor test suite, uploads PDFs as workflow artifacts, and publishes a GitHub Release

## Using This Template

The Typst layout, build tooling, and 6-extractor ATS test suite are MIT-licensed if you want to adapt them for your own CV:

1. Fork or clone this repository (`git clone https://github.com/0xDSousa/resume.git`).
2. Replace `cv.yaml` with your own details and swap (or omit) `assets/photo.jpg`.
3. Run `make test` to build all variants and verify ATS text extraction across all 6 PDF parsers.

## License

The Typst template, build tooling, ATS audit script, and test suite are licensed under the [MIT License](LICENSE). Personal CV content (`cv.yaml`), portrait photography (`assets/photo.jpg`), and generated CV PDFs are excluded from the MIT license and remain All Rights Reserved.
