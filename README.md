# Atlantic Hurricane Intensity Analysis (1990–2025)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24768714.svg)](https://doi.org/10.5281/zenodo.24768714)

**Statistical analysis of NOAA's Atlantic Hurricane Database (HURDAT2)**  
**Author:** Kaleena Ann LaBerge  
**Tools:** R, descriptive statistics, Pearson correlation, simple linear regression, Spearman correlation, regression diagnostics

## Project overview

This project explores whether the year in which an Atlantic tropical or subtropical cyclone occurred is associated with its **maximum recorded sustained wind speed** between 1990 and 2025.

The NOAA/National Hurricane Center HURDAT2 data were cleaned and aggregated from **17,820 six-hourly observations** into **593 storm-year records representing 592 unique storm identifiers**, one maximum wind-speed observation per storm. This aggregation reduces the within-storm dependence that would arise from treating repeated measurements as independent storms.

## Research question

> Is there a statistically significant linear relationship between calendar year and the maximum recorded sustained wind speed of individual Atlantic tropical and subtropical cyclones from 1990–2025?

## Methods

- Select Atlantic records from 1990 through 2025.
- Convert the raw HURDAT2 storm records into analyzable variables.
- Aggregate repeated storm observations into storm-level maximum sustained wind speeds.
- Fit a simple linear regression of storm maximum wind speed on calendar year.
- Evaluate regression assumptions using residual plots.
- Check sensitivity using Spearman rank correlation and year-clustered standard errors.

### Unit of Analysis and Reproducibility Note

The processed dataset contains 17,820 observations representing
592 unique storm identifiers. Aggregation by StormID and Year
produces 593 storm-year records because one cyclone (AL312005)
spans two calendar years.

The original data preparation script was not retained.
The supplied R script reproduces the statistical analysis
using the prepared dataset.

## Data Visualizations

### Atlantic Storm Maximum Wind Speed (1990–2025)

![Atlantic Hurricane Wind Speed Regression](storm_trend.png)

**Figure 1.** Maximum recorded sustained wind speed for individual Atlantic storms from 1990–2025. The fitted regression line indicates a weak positive association between year and maximum wind speed; however, the relationship was not statistically significant (p = .1317).

### Regression Diagnostic Plots

![Storm-Level Regression Diagnostics](storm_model_diagnostics.png)

**Figure 2.** Four-panel diagnostic plots for the storm-level linear regression model. These plots were used to examine residual patterns, normality, variability, and influential observations.

## Results

| Metric | Result |
| --- | ---: |
| Storms analyzed | 593 |
| Six-hourly observations used in preparation | 17,820 |
| Pearson correlation | 0.0620 |
| Regression slope | 0.1965 knots/year |
| Linear relationship p-value | 0.1317 |
| R-squared | 0.003841 (about 0.38%) |
| Spearman correlation | 0.0570 (p = 0.1655) |
| Year-clustered regression p-value | 0.1373 |

**Interpretation:** The estimated relationship was weakly positive but **not statistically significant** at α = .05. This result does **not** establish that hurricane intensity is unchanged or rule out other climate-related trends; it reflects this particular outcome, region, period, and linear model.

## Project Files

- [Research Paper](Atlantic_Hurricane_Research.docx) — Complete research report, methodology, statistical findings, and references.
- [Recovered R Analysis Code](hurricane_analysis_recovered.R) — Original R commands recovered from session history, including regression, correlations, and diagnostic analysis.
- [Storm Trend Visualization](storm_trend.png) — Scatterplot of maximum wind speed by year with fitted regression line.
- [Regression Diagnostics](storm_model_diagnostics.png) — Four-panel diagnostic plots evaluating regression assumptions.

The analysis code was recovered from the original R command history. The complete raw HURDAT2 data preparation script is not yet included. Full reproducibility will require restoring or reconstructing that preprocessing workflow.

## Data source

National Hurricane Center (NHC), **HURDAT2 Atlantic hurricane database**: https://www.nhc.noaa.gov/data/

The source data belong to their respective providers and are not included in this repository.

## Reproducibility status

The report documents the methodology and findings. Full code-level reproduction will require adding the original R parsing, aggregation, modeling, and plotting scripts. No unverified code has been presented as original research code.

## Portfolio

[Professional website](https://kaleenaann.github.io/) · [LinkedIn](https://www.linkedin.com/in/kaleena-ann-laberge)

## Research Data and Reproducibility

The following datasets are included to support research transparency,
independent verification, and reproducibility.

| File | Description |
|---|---|
| `hurdat2-1851-2025-091226.txt` | Original NOAA Atlantic Hurricane Database (HURDAT2) source data |
| `hurdat_1990_2025.csv` | Processed tropical cyclone dataset covering 1990–2025 |
| `hurdat_1990_2025.RData` | Saved R data for statistical analysis |
| `hurricane_analysis_recovered.R` | R script supporting the statistical analysis |
| `storm_model_diagnostics.png` | Regression model diagnostic visualizations |
| `storm_trend.png` | Visualization of storm intensity trends |

### Original Data Source

National Oceanic and Atmospheric Administration (NOAA),
National Hurricane Center (NHC).

https://www.nhc.noaa.gov/data/

### Research Purpose

This repository supports independent examination of Atlantic
tropical cyclone intensity trends through statistical analysis,
correlation, regression modeling, and data visualization.

## Revision History

| Date | Description of Changes |
|---|---|
| 2026-12-03 | Published Version 1.0 on Zenodo. Added DOI, ORCID identifier, publication metadata, and recommended academic citation. |
| 2026-12-02 | Added original NOAA HURDAT2 source data, processed CSV dataset, and RData file. Updated documentation to support research reproducibility. |
| 2026-11-13 | Initial research repository established, including research paper, R analysis script, and statistical visualizations. |

## Research Publication

**Publication Repository:** Zenodo  
**Publication Type:** Preprint (non-peer-reviewed)  
**Version:** 1.0  
**Publication Date:** December 3, 2026  
**License:** Creative Commons Attribution 4.0 International  

**DOI:** https://doi.org/10.5281/zenodo.24768714

**ORCID:** https://orcid.org/0009-0007-1148-3342

### Recommended Citation (APA 7)

LaBerge, K. (2026). *Statistical analysis of Atlantic
tropical cyclone intensity trends using HURDAT2,
1990–2025* (Version 1.0) [Preprint]. Zenodo.
https://doi.org/10.5281/zenodo.24768714
