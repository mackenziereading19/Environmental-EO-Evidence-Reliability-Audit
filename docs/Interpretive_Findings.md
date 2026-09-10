# Environmental EO Evidence Reliability Audit

## Interpretive findings

**Study area:** Bridgend County Borough

**EO source:** Sentinel-2 Level-2A, 2 June 2024

**Primary operational reference:** National Forest Inventory Wales 2024

**Secondary contextual comparator:** UKCEH Land Cover Map 2024

## Purpose

This project tested how reliably a transparent, single-date Sentinel-2
screening signal could correspond with mapped woodland evidence, where
different sources disagreed, and when that disagreement should prevent a
simple EO layer from being treated as decision-ready evidence.

The analysis does not estimate ecological truth.

NFI is treated as an operational woodland reference.

LCM2024 is treated as a secondary contextual classification product and is
itself EO-derived.

## 1. NDVI-only woodland screening was not adequate

Corrected NDVI showed only moderate threshold-free discrimination against the
NFI operational woodland reference:

`ROC_AUC=0.692303`

Spatial block cross-validation at 1 km, 2 km and 4 km produced mean balanced
agreement of approximately 0.65.

Mean held-out non-woodland recall was approximately 0.50.

The diagnostic NDVI rule therefore substantially overpredicted woodland-like
conditions.

The NDVI-only binary screening rule was consequently rejected.

`NDVI_ONLY_BINARY_SCREENING=NO_GO`

## 2. Adding NDMI did not solve the problem

At the native 20 m B11 analytical resolution:

`NDVI20_ROC_AUC=0.694973`

`NDMI20_DIRECTION_FREE_AUC=0.676161`

`NDVI_NDMI_PEARSON_R=0.917469`

NDMI was weaker than NDVI and strongly correlated with it.

A two-feature NDVI + NDMI rule was therefore not justified.

`NDMI_INCREMENTAL_SIGNAL=NO_GO`

Further spectral expansion was deliberately stopped to avoid feature fishing.

## 3. The dominant EO-positive disagreement is structured

The 2 km out-of-fold diagnostic identified:

`EO_POSITIVE_NFI_NOT_WOODLAND_N=1015640`

This represented 41.263383% of valid analytical pixels.

LCM2024 classified:

`EO_POSITIVE_NFI_NEGATIVE_LCM_NONWOODLAND_PCT=84.984936`

and:

`EO_POSITIVE_NFI_NEGATIVE_LCM_WOODLAND_PCT=15.015064`

Within the EO-positive / NFI-negative / LCM-non-woodland state, the largest
LCM2024 classes were:

- Improved grassland: 74.688261%
- Acid grassland: 9.421520%
- Supralittoral sediment: 5.558883%
- Suburban: 4.018463%
- Arable: 3.369438%
- Heather grassland: 1.464419%
- Fen, Marsh and Swamp: 1.150102%

This indicates that high vegetation greenness in a single Sentinel-2 scene is
not specific to operational woodland.

The main NDVI failure is therefore not merely an unstable threshold. It is a
semantic limitation of the spectral proxy.

## 4. The opposite disagreement has a different structure

The out-of-fold diagnostic also identified:

`NFI_WOODLAND_EO_NEGATIVE_N=80167`

Within this state:

`NFI_WOODLAND_EO_NEGATIVE_LCM_WOODLAND_PCT=84.044557`

Earlier NFI stratification showed particularly high EO-negative disagreement
for:

- Windblow: 69.647463%
- Felled: 35.872613%
- Conifer: 32.122643%
- Low density: 26.569640%
- Young trees: 22.287633%

This pattern is materially different from the EO-positive overprediction
problem.

It is consistent with cases where operational woodland status and
instantaneous spectral expression are not equivalent.

The analysis does not establish whether NFI or the EO signal is "correct" at
any individual location.

## 5. Evidence convergence is informative but not independent validation

The evidence-state matrix identified:

`TRIPLE_CONVERGENCE_WOODLAND=12.415215%`

and:

`TRIPLE_CONVERGENCE_NOT_WOODLAND=40.968790%`

Combined, these account for approximately 53.38% of valid analytical pixels.

However, this must not be interpreted as independent validation because:

- NFI incorporates remotely sensed evidence in its production;
- LCM2024 is itself an EO-derived classification;
- the Sentinel-2 diagnostic uses optical EO from the same broad evidence
  domain.

Convergence therefore indicates agreement among evidence products, not
independent confirmation of ecological truth.

## 6. LCM2024 confidence adds useful context

Median LCM2024 classification probability differed among evidence states.

Examples include:

- triple-convergence woodland: 95
- triple-convergence non-woodland: 80
- EO-positive / NFI-negative / LCM-non-woodland: 81
- EO-positive / NFI-negative / LCM-woodland: 56
- NFI-woodland / EO-negative / LCM-woodland: 79
- NFI + EO woodland / LCM-non-woodland: 51

This suggests that some three-source disagreements coincide with lower
LCM2024 classification confidence.

The probability value remains a product confidence indicator, not a
probability that a location is truly woodland.

## 7. Decision-use implication

A transparent single-date EO screening layer can be useful as an evidence
component, but it should not automatically be promoted to a binary woodland
decision layer.

For this case, evidence states are more useful than a forced binary
classification.

A practical screening interpretation is:

### Higher convergence

Where EO, NFI and LCM2024 point toward the same broad woodland/non-woodland
state, the evidence is comparatively internally consistent.

This is still not independent ecological validation.

### EO-positive / NFI-negative / contextual non-woodland

This state should not be interpreted as newly detected woodland without
additional evidence.

The dominant presence of improved and acid grassland demonstrates the risk of
equating greenness with woodland.

### NFI-woodland / EO-negative / contextual woodland

This state should not automatically be treated as an NFI error.

Operational woodland categories such as felled, windblow, young trees and
some conifer areas may have spectral expressions that diverge from a simple
single-date vegetation threshold.

### Mixed or low-confidence states

Where the products disagree and contextual classification confidence is low,
additional evidence should be sought before making a spatial decision.

Potential additional evidence could include current aerial imagery, temporal
EO evidence, authoritative management records, or field evidence, depending
on the decision context.

## Main conclusion

The project demonstrates that:

**mapped status, instantaneous spectral condition, and contextual land-cover
classification are different forms of spatial evidence and should not be
treated as interchangeable.**

A simple EO proxy can appear technically plausible while still being
decision-inadequate because its errors are produced by meaningful differences
in what each evidence source represents.

The appropriate response is not necessarily a more complex classifier.

In this case, the stronger analytical product is an explicit account of
agreement, disagreement, uncertainty and the conditions under which
additional evidence is required.

## Claim boundaries

`ECOLOGICAL_GROUND_TRUTH_ESTABLISHED=NO`

`ECOLOGICAL_ACCURACY_ESTIMATED=NO`

`STATUTORY_ECOLOGICAL_ADVICE=NO`

`NFI_ERROR_RATE_ESTIMATED=NO`

`LCM_ERROR_RATE_ESTIMATED=NO`

`FINAL_WOODLAND_CLASSIFIER_PRODUCED=NO`

`SPECTRAL_EXPANSION_CLOSED=YES`

`EVIDENCE_RELIABILITY_ANALYSIS_COMPLETE=YES`
