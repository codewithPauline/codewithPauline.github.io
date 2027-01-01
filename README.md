# Pauline Owusu-Ansah — Research Portfolio

A responsive computational and evolutionary biology portfolio at **https://codewithpauline.github.io/**.

The site presents Pauline as a computational biologist and PhD researcher, with selected work in genomic representations, statistical reliability, ecological modeling, and reproducible population genomics.

## Implementation

The homepage is an academic-first portfolio introducing Pauline's doctoral research, academic background, teaching, and public research software. The research software page at `software.html` uses the same academic visual identity, with a concise catalogue of projects, links to their repositories, and documented research evidence.

- `index.html` — academic homepage with local portrait and teaching/outreach photos.
- `cv.html` — printable web CV containing the documented academic record, presentations, teaching, honors, service, experience, and selected software.
- `academic.css` — responsive, accessible styles for the academic pages.
- `software.html`, `software.css` — research software catalogue with scoped styles, case study figure, and expandable validation/benchmark details. Previous presentation styles and scripts remain in Git history and on their original paths for compatibility.
- `assets/` — existing photographs, figures, typefaces and artwork.

No build process or external dependencies are required. Serve locally using `python -m http.server 8000`. GitHub Pages serves the root of `main`; the previous versions remain available in Git history.

The academic pages use Pauline’s October 2026 CV, her public GitHub profile README (reviewed January 2027), and the prior academic portfolio. Conference presentations, fellowships, professional service, and degree dates are drawn from the CV. The academic contact is the institutional email from the CV. No unverified peer-reviewed publication list or unpublished dissertation results were added. The 125-individual, seven-state sampling scope is already public in the GitHub profile.

## Content provenance

Reviewed 8 November 2026 against public project documentation. Project results are development evidence, not claims of peer review or general biological validity.

- **GeneScope-FM:** `docs/benchmarks/chromosome-holdout/README.md`, content SHA `664c04b1f168c725c7dda4cae4e5d0411a921720`. Human non-TATA promoter classification; 3,000 sequences, 600 test examples, six held-out chromosomes. Balanced accuracy: 68.2%, 73.7%, 80.2%. AUROC: 0.736, 0.815, 0.859. The paired NT-versus-3-mer difference is +6.5 percentage points (95% interval +3.33 to +9.67), or +0.0439 AUROC (+0.0072 to +0.0768). Differences use the report's unrounded paired results. They must not be reconstructed from rounded displayed scores. The current page reports both performance metrics in a plain table. Six groups, one partition, and possible homology/pretraining overlap limit generalization.
- **snpflowR:** `validation/uncertainty/README.md`, content SHA `f50e1f84412542041e8ae00d9700ea2246959517`. The prospective internal study includes 15,125 synthetic datasets, 17 scenarios, and four resampling methods. All failed the overall calibration screen. The displayed false-support comparison is one specific scenario: 1,000 datasets, 40:40 samples, and four identical SNP copies per block; locus 33.5%, block 6.1%. It does not establish general error rates, validated migration inference, or a calibrated replacement method.
- **RangeShift AI:** README content SHA `d192edfe5d953759553edd47a8e10b6b7d61b8f6`. The public demonstration's uncertainty analysis includes 12 model fits × six climate scenarios = 72 projections. The original figure shows the habitat-suitability case study, not the 72-projection uncertainty decomposition. These are software demonstrations, not validated conservation forecasts.
- **Existing identity, education, teaching, affiliations, contact links, and photographs:** retained from the previously published portfolio. Research terminology uses “PhD researcher,” with the degree clearly in progress.

The site links to the full public reports so readers can inspect assumptions, limitations, methods, and saved evidence. The previous decorative helix remains an asset but is no longer displayed on the software page.

## Asset credits

- Personal photographs: previously published `codewithPauline` profile and portfolio assets. Speaking photograph: The Story Collider, Montréal, 2024; original filename `Majolica_Photo_StoryCollider _Pauline_15.jpeg`.
- RangeShift figure: public `RangeShift-AI/docs/assets/plethodon_cinereus_case_study.png`, retained without changing its scientific content.
- Manrope: Google Fonts distribution, SIL Open Font License; see `assets/fonts/OFL.txt`.
- Helix, favicon, and social preview: site-specific vector artwork and typography.

Existing unused GeneScope synthetic demo and PopGenMapper example assets remain available at their original paths for link compatibility. Personal photos and third-party assets retain their existing rights.

## Verification

The revised software view retains the documented benchmark and validation results, caveats, case study, and source links. The academic homepage and CV have been statically checked for unique IDs, internal links, local asset paths, and structured data. A live visual review is still needed. Review the academic details and add peer-reviewed publications only after complete citations and status are verified.
