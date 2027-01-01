# Supplementary material: own and co-insured claims history in health insurance cost prediction

This repository accompanies the article "Individual and co-insured claims history in health insurance cost prediction: a policy-grouped temporal evaluation" by Farrikh Alzami, Muhammad Naufal and Nurul Hashimah Ahamed Hassain Malim, submitted to Statistics, Optimization & Information Computing.

## Contents

| Item | Content | File |
|---|---|---|
| Table S1 | Smearing factors of the lognormal two-part model | `data/s6_02_t2_smearing.csv` |
| Table S2 | Selection rule by fold (GLM minus LightGBM) | `data/s6_04_lstar.csv` |
| Table S3 | Registry of covariate shift between cohorts | `data/s6_01_shift_registry.csv` |
| Table S4 | Training and inference time | `data/s6_04_runtime_pareto.csv` |
| Table S5 | Mean absolute error and R2 (post hoc, descriptive) | `data/s8_04_mae_r2.csv` |
| Figure S1 | Deviance explained and P1 over the scoring power | `data/s6_08_deviance_curves.csv` |
| Table S6 | Observed over predicted cost by 2019 exposure band (post hoc) | `data/s8c_01_exposure_bands.csv` |
| Tables S7, S8 | Credibility benchmark: parameters and increments (post hoc) | `data/s8c_05_credibility_parameters.csv`, `data/s8c_05_credibility_estimates.csv` |
| Table S9 | Leakage registry: role and use of every column | `data/s6_01_leakage_registry.csv` |
| Section S10 | Scopus queries | `supplementary_material.pdf` |
| Section S11 | Pseudocode of the LightGBM offset | `supplementary_material.pdf` |

`supplementary_material.pdf` typesets all items; its LaTeX source is in `latex/`. The CSV files are aggregate result tables; they contain no insured-level records.

## Data

The analysis uses the public dataset of Lledó, Espinosa and Pérez, Mendeley Data, doi:10.17632/386vmj2tbk.4, described in Scientific Data 13:54 (2026), doi:10.1038/s41597-025-06372-z.

## Code and archive

Code, fold assignments keyed by hashed policy identifiers, the exposure and premium audit tables, the tuned configurations and the analysis plan with its amendment log will be added on acceptance of the article. The repository will then be archived on Zenodo with a DOI.

## License

[To be chosen by the authors before the repository is made public.]
