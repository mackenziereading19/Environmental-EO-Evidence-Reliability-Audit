# Project 48 — Figure plan v0.1

## Purpose

The final figures should explain evidence reliability and disagreement.

They should not present the analysis as an ecological-accuracy benchmark or a
production woodland classifier.

## Figure 1 — Evidence-state disagreement map

Primary figure.

Show the four OOF states:

1. EO positive / NFI woodland
2. EO negative / NFI not mapped as woodland
3. EO positive / NFI not mapped as woodland
4. NFI woodland / EO negative

Purpose:
show the spatial structure of agreement and disagreement across Bridgend.

Public interpretation:
different evidence sources diverge spatially in systematic ways.

Do not label state 3 as "false positive".

Do not label state 4 as "false negative".

## Figure 2 — Composition of EO-positive / NFI-negative disagreement

Bar chart of LCM2024 contextual land-cover composition for:

EO_POSITIVE_NFI_NEGATIVE_LCM_NONWOODLAND

Priority categories:
- Improved grassland
- Acid grassland
- Supralittoral sediment
- Suburban
- Arable
- Heather grassland
- Fen, Marsh and Swamp

Purpose:
show that the dominant disagreement is mostly plausible non-woodland
vegetation/context rather than random error.

## Figure 3 — Evidence-state matrix

Compact matrix or table showing:

- triple convergence woodland
- NFI + EO woodland / LCM non-woodland
- EO positive / NFI negative / LCM woodland
- EO positive / NFI negative / LCM non-woodland
- NFI woodland / EO negative / LCM woodland
- NFI woodland / EO negative / LCM non-woodland
- agreement not woodland / LCM woodland
- triple convergence not woodland

Include:
- pixel count
- percent of valid AOI
- median LCM2024 confidence

Purpose:
show that disagreement states differ both semantically and in product
confidence.

## Optional Figure 4 — NFI operational state stratification

Only include if needed.

Show EO-negative rates within NFI IFT_IOA groups such as:

- Windblow
- Felled
- Conifer
- Low density
- Young trees
- Assumed woodland

Purpose:
illustrate how operational woodland categories can diverge from current
spectral expression.

## Exclude from public figure set

- invalid double-offset NDVI artifacts
- unbounded NDVI diagnostic
- raw threshold-search plots
- exploratory NDMI diagnostics
- anything implying ecological ground truth
- anything implying LCM2024 is independent validation

FINAL_PUBLIC_FIGURE_TARGET_N=3
OPTIONAL_FIGURE_4=CONDITIONAL
MAP_1_PRIORITY=HIGH
BAR_CHART_2_PRIORITY=HIGH
MATRIX_3_PRIORITY=HIGH
