# NDMI incremental-value decision

**Project:** Environmental EO Evidence Reliability Audit

## Decision

`NDMI_INCREMENTAL_SIGNAL=NO_GO`

NDMI is not authorised as an additional woodland-screening classifier feature.

## Evidence

Analysis was conducted at the native B11 analytical resolution of 20 m.

Threshold-free separability:

- NDVI ROC AUC: 0.694973;
- NDMI direction-free ROC AUC: 0.676161.

Feature dependence:

- NDVI / NDMI Pearson r: 0.917469.

## Interpretation

NDMI has weaker separability against the NFI operational woodland reference
than NDVI.

NDMI is also strongly correlated with NDVI.

The additional SWIR-derived index therefore does not provide enough
independent discriminatory information to justify a two-feature classifier.

## Consequence

No NDMI threshold will be frozen.

No NDVI + NDMI classifier will be developed.

No further Sentinel-2 spectral features will be added merely to search for a
better-performing classifier.

This is a deliberate stopping rule preventing feature fishing.

NDMI_INCREMENTAL_SIGNAL=NO_GO
NDMI_THRESHOLD_DEFINED=NO
TWO_FEATURE_RULE_AUTHORISED=NO
MULTIBAND_ML_AUTHORISED=NO
FURTHER_SPECTRAL_EXPANSION_AUTHORISED=NO
PROJECT_CONTINUES=YES
NEXT=CHARACTERISE_EO_REFERENCE_DISAGREEMENT
