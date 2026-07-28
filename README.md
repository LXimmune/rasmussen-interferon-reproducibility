# Rasmussen encephalitis public-data reanalysis — reproducibility release candidate

Status: **portable release v1.0.0 validated locally; public deposit pending**

This bundle contains the code, selected donor/sample maps, locked derived result tables, software-session information, and selected display files needed to document the Rasmussen encephalitis cross-cohort pathway-replication analysis described in the accompanying manuscript draft.

The public execution route uses paths relative to this repository and does not depend on any local absolute project path. Public GEO and Bioconductor inputs can be prepared with `code/prepare_public_inputs.R`; the user must separately obtain the selected MSigDB Hallmark GMT under the applicable terms. A clean-directory execution and locked-result comparison are required before public deposit.

## Study data

- Discovery dataset: NCBI GEO **GSE310367**
- Validation resource: NCBI GEO **GSE121010**
- Gene-set collection: MSigDB Hallmark **v2026.1.Hs**, used under the applicable license terms

The public GEO accessions are the source-data locations. This bundle does not redistribute the full GEO raw-data packages or any restricted MSigDB files.

## Included files

- `code/prepare_public_inputs.R`: downloads the public GEO inputs and annotation-package source and extracts GSE310367 counts.
- `code/rasmussen_formal_analysis_20260727.R`: portable formal analysis script using repository-relative paths.
- `code/make_jni_figures_v0.1.R`: portable manuscript display-generation script; run after the formal analysis.
- `docs/analysis_specification.md`: frozen study, statistical, pathway, and replication rules.
- `inputs/README.md`: required input layout and lawful MSigDB setup.
- `metadata/`: public sample maps, selected QC tables, and the R session record.
- `results/`: locked pathway-level and prespecified sensitivity tables used in the manuscript.
- `figures/`: selected PDF display files for release review.

## Portable execution

From the repository root:

```bash
Rscript code/prepare_public_inputs.R
```

Then obtain `h.all.v2026.1.Hs.symbols.gmt` from MSigDB and place it in `inputs/` as described in `inputs/README.md`. Run the analysis with:

```bash
Rscript code/rasmussen_formal_analysis_20260727.R
```

Outputs are written to `outputs/results`, `outputs/figures`, and `outputs/logs`. The locked manuscript-facing tables in `results/` are retained for deterministic comparison.

To regenerate the manuscript display set after the formal analysis:

```bash
Rscript code/make_jni_figures_v0.1.R
```

These displays are written to `outputs/figures/manuscript`.

## Validated release state

The v1.0.0 release candidate was executed from a clean temporary directory on 28 July 2026 with R 4.6.1. The formal analysis completed successfully, and the three manuscript-facing core tables reproduced byte-for-byte against the locked copies. The generated input-hash table records repository-relative paths only. Details are provided in `RELEASE_VALIDATION.md` and `SHA256SUMS.txt`.

## Reproducibility and interpretation boundaries

The primary analysis is a donor-level, pathway-focused secondary analysis. It does not establish causality, cell-type specificity, diagnostic utility, prognostic utility, or therapeutic efficacy. The stage-2 validation cohort is small, and a public metadata conflict for GSM3423910 is disclosed in the manuscript.

The repository release must preserve the exact code, software versions, input-accession references, and result hashes used for the submitted manuscript. Any post-submission change should create a new tagged release and a new persistent identifier.

## Before public deposit

1. Create the public repository or archival record and deposit this exact release.
2. Obtain and verify the public URL and persistent identifier.
3. Insert the final URL and DOI into the manuscript Data availability statement and submission system.

Until the external deposit is published, this directory is a locally validated release bundle and must not be cited as a persistent identifier.
