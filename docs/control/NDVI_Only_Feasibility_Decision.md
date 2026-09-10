# NDVI-only woodland screening feasibility decision

**Project:** Environmental EO Evidence Reliability Audit

## Decision

`NDVI_ONLY_BINARY_SCREENING=NO_GO`

A single NDVI threshold is not authorised as the project's operational
woodland-screening rule.

## Evidence

Corrected Sentinel-2 / Earth Search COG NDVI:

- ROC AUC against NFI operational woodland reference: 0.692303;
- whole-AOI diagnostic balanced agreement: 0.654146;
- whole-AOI woodland recall: 0.803447;
- whole-AOI non-woodland recall: 0.504844;
- whole-AOI predicted positive share: 54.572494%.

Spatial block cross-validation produced similar results.

Mean held-out balanced agreement:

- 1 km blocks: 0.653453;
- 2 km blocks: 0.653243;
- 4 km blocks: 0.654896.

Mean held-out non-woodland recall:

- 1 km blocks: 0.505291;
- 2 km blocks: 0.506016;
- 4 km blocks: 0.501254.

Training-selected thresholds were relatively stable, approximately 0.81–0.83.

## Interpretation

The problem is not primarily threshold instability.

NDVI contains some ranking information, but NDVI-only screening substantially
overpredicts NFI operational woodland because high vegetation greenness is not
specific to woodland.

The NFI reference is also operational woodland mapping, not ecological ground
truth.

Therefore the result must not be framed as ecological classification accuracy.

## Consequence

The project now shifts from:

`FIND_SINGLE_NDVI_WOODLAND_THRESHOLD`

to:

`DIAGNOSE_EO_REFERENCE_AGREEMENT_AND_DISAGREEMENT`

The next analytical stage may use out-of-fold diagnostic predictions to
identify where disagreement occurs and whether disagreement is structured by:

- NFI IFT_IOA state;
- landscape context;
- spatial location;
- operational-reference semantics.

Out-of-fold diagnostic classifications are analytical diagnostics only.

They are not an authorised production woodland map.

NDVI_ONLY_BINARY_SCREENING=NO_GO
NDVI_THRESHOLD_FROZEN=NO
FINAL_NDVI_CLASSIFIER_AUTHORISED=NO
OUT_OF_FOLD_DIAGNOSTIC_AUTHORISED=YES
PROJECT_CONTINUES=YES
PROJECT_FOCUS=EO_REFERENCE_RELIABILITY
