# Giant kelp gametophyte biobank

R analyses for:

> Schwoerbel J, Scharfenstein H, Layton C, Iha C,  Nardelli A, Silke H & Willis A. Establishing an Australian giant kelp gametophyte biobank including phenotypic characterization. *Journal of Applied Phycology* (in review).

The giant kelp (*Macrocystis pyrifera*) gametophyte biobank is maintained at the Australian National Algae Culture Collection (ANACC), CSIRO, Hobart. `Biobank.Rmd` summarises the biobank holdings and analyses a gametophyte growth assay (surface area growth and chlorophyll *a* fluorescence).

## Contents

| Path | Description |
|------|-------------|
| `Biobank.Rmd` | All analyses and figures |
| `data/Applied Phycology - supplementary tables.xlsx` | Input data: the manuscript's supplementary tables |
| `output/` | Created when the script is run: figures (`plots/`) and `Statistical results.xlsx` |

The script reads three sheets of the supplementary tables:

- **Table S1**: gametophyte cultures in the biobank (one row per culture)
- **Table S2**: spore release attempts (one row per parental sporophyte)
- **Table S4**: growth assay data (one row per well)

## What the script does

1. **Biobank holdings:** spore release success per site, maps of sampled sites, and individuals biobanked per site and population.
2. **Growth assay:** specific growth rate of gametophyte surface area between days 7 and 29, and chlorophyll *a* fluorescence on day 29.
   - Population differences are tested for each sex with linear mixed-effects models on individual wells (population and plate as fixed effects, parental sporophyte as a random effect), with residual checks in DHARMa.
   - Fluorescence and absorbance are regressed on surface area for each sex.
   - Cultures from parental sporophytes sampled in 2019 and 2024 at the same three sites are compared to test for effects of time in culture.
3. **Outputs:** saves all figures as PDF and all statistical results to one workbook.

Wells flagged in the `Measurement excluded` column of Table S4 (bacterial contamination, imaging issue or missing measurement) are removed from all timepoints. This is controlled by `exclusion.tgle` at the top of the script.

## Running the analysis

Open the repository folder in RStudio (or set it as the working directory) and knit `Biobank.Rmd`. All paths are relative to the repository root.

Required R packages:

```r
install.packages(c("readxl", "tidyverse", "broom", "lmerTest", "lme4", "DHARMa",
                   "ggOceanMaps", "ggspatial", "ggrepel", "scales", "cowplot", "writexl"))
```

The analyses were run with R 4.5.3, lme4 2.0-1, lmerTest 3.2-1 and DHARMa 0.5.0. `ggOceanMaps` may download basemap data the first time it is run. Full package versions are printed by `sessionInfo()` at the end of the knitted report.

## Related data

- Whole-genome sequences of the parental sporophytes: NCBI Sequence Read Archive, BioProject PRJNA1478354
- ddRAD sequences of the 2019 cultures: European Nucleotide Archive, PRJEB55054
- Heat tolerance assay data: CSIRO Data Access Portal, https://data.csiro.au/collection/csiro:79125
- Image analysis pipeline for gametophyte surface area: Silke & Scharfenstein (2026), Zenodo, https://doi.org/10.5281/zenodo.25364451

## Access to cultures

Cultures are available for non-commercial purposes under a transfer agreement. Contact ANACC (anacc@csiro.au).
