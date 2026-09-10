# Project 48 — Release manifest v0.1

**Project:** Environmental EO Evidence Reliability Audit

**Study area:** Bridgend County Borough

**Release state:** public release candidate

## Analytical status

- NDVI-only binary screening: NO-GO
- NDMI incremental signal: NO-GO
- classifier development: CLOSED
- spectral expansion: CLOSED
- evidence-reliability analysis: COMPLETE

## Core public-facing outputs

- Project_48_Interpretive_Findings.md
- technical note: COMPLETE
- final figures: COMPLETE

## Core analytical evidence

- EO_NFI_LCM2024_evidence_state_matrix.txt
- LCM2024_OOF_disagreement_stratification.txt
- NDVI_only_2km_OOF_disagreement_diagnostic.tif
- LCM2024_Bridgend_aligned_to_OOF_10m.tif

## Claim boundaries

- ecological ground truth: NOT established
- ecological accuracy: NOT estimated
- statutory ecological advice: NOT provided
- NFI error rate: NOT estimated
- LCM2024 error rate: NOT estimated
- LCM2024 used as independent validation: NO

## Source dependence

NFI and LCM2024 both include remotely sensed evidence in their production.
LCM2024 is EO-derived.
The Sentinel diagnostic is therefore not independently validated by LCM2024.

## File hashes

- `05_Outputs/Project_48_Interpretive_Findings.md`  `a992be4e1638db4741dd289b460fc4358407aeb0eacc19777efb733294f9ad03`
- `00_Control/ANALYTICAL_STOP_DECISION.md`  `977d4c3dd31773a7327ce85fc944acd3c02519d56ade4acbf56883246d22f959`
- `00_Control/LCM2024_BAND_AND_CLASS_SEMANTICS.md`  `27b25bc909d81d7ee25ae8de1fa04a71eff2b4fe669db721c360e852f342dd8b`
- `00_Control/NDVI_ONLY_FEASIBILITY_DECISION.md`  `1c889d36c7f0d926ef3da9997d3359186068e18ae9c824b6e2dcb4dd851950cc`
- `00_Control/NDMI_INCREMENTAL_VALUE_DECISION.md`  `6d9ed92adbcab26e685cc68572c7b22bb8f31c6fb7c2437feb79e36b074cafcf`
- `04_QA/source_checks/EO_NFI_LCM2024_evidence_state_matrix.txt`  `417d2cd92df00835bbf5d8e856be38f9021b3112fa07a3d103e8b87696a0e096`
- `04_QA/source_checks/LCM2024_OOF_disagreement_stratification.txt`  `970484f63668d6ca8edb8a30e7864da9cb0405a5ea7949fb5fb1a6e629516bf0`
- `04_QA/source_checks/LCM2024_delivery_2_AOI_coverage_QA.txt`  `b2261b14dc5b7d5f265fc7e6663a7353c26d9b7002178d5ebca500314efc5c0f`
- `03_Analysis/NDVI_only_2km_OOF_disagreement_diagnostic.tif`  `4818cb1ac3b6d0d3d8333f8b162e7950b143f5111e15ef36f22120920b4a187c`
- `03_Analysis/LCM2024_Bridgend_aligned_to_OOF_10m.tif`  `f4b32e699f5ac973ad92e451de8926809404fcaec32ddcf6fe01baeab4dfd6d0`
- `03_Analysis/S2B_30UVC_20240602_Bridgend_NDVI_COG_corrected.tif`  `6cf2c926de86508c0add150fdf730a301a3de9a62e5dbc605ea62fa90d118140`
- `02_Data/reference/Bridgend_AOI_mask_10m.tif`  `81d3e14db9a379176f80112062d4ea0294b49556bb8e9ae64246684a83f66b35`

## Release gate

PUBLIC_RELEASE_AUTHORISED=NO
TECHNICAL_NOTE_COMPLETE=YES
FINAL_FIGURES_COMPLETE=YES
FINAL_FIGURES_VISUAL_QA=PASS
FINAL_FIGURES_FROZEN=YES
LICENCE_CHECK_COMPLETE=YES
REPRODUCIBILITY_CHECK_COMPLETE=YES

## Final figure freeze

### Figure 1

`05_Outputs/figures/Figure_1_EO_NFI_disagreement_map.png`

SHA256:
`cf66142d1b28859f8439d7de4ad52a3adc724f49ae8f480931d73d255743896e`

`05_Outputs/figures/Figure_1_EO_NFI_disagreement_map.svg`

SHA256:
`ae3da14eccbab044ea964987487c797bfe44d12730471733dd71d37eaef7fa3e`

CRS:
WGS 84 / UTM zone 30N (EPSG:32630)

### Figure 2

`05_Outputs/figures/Figure_2_EO_positive_NFI_negative_LCM_composition.png`

SHA256:
`2552d21aa0fd9d543b0f9977d22d1df65598994e89e447d5ab193d31d9b45084`

`05_Outputs/figures/Figure_2_EO_positive_NFI_negative_LCM_composition.svg`

SHA256:
`a16e9cf7e189c1010c03b2a75aee7ac14b015398e58d0a0d960d97c86b25623b`

### Figure 3

`05_Outputs/figures/Figure_3_Evidence_state_matrix.png`

SHA256:
`226f623b233f7262ae51911ae57ee593ca34c0d0e3f9648ad41c0b6295ad2013`

`05_Outputs/figures/Figure_3_Evidence_state_matrix.svg`

SHA256:
`09bb0a6166a69c53561f6f06e21e4f0de667ecbadad417c057d63e29fe4b226b`

### Visual QA

`04_QA/figure_checks/FINAL_VISUAL_QA.md`

FINAL_FIGURES_VISUAL_QA=PASS
FINAL_FIGURES_FROZEN=YES


## Public reproducibility boundary

No standalone analysis scripts were preserved.

Accordingly:

PUBLIC_CODE=NO
TURNKEY_COMPUTATIONAL_REPRODUCIBILITY=NO
DOCUMENTED_ANALYTICAL_REPRODUCIBILITY=YES

The release contains the analytical record, source provenance, QA outputs,
decision gates, figures and methods required to inspect and reconstruct the
analysis, but it does not claim a script-complete rerun.

## LCM2024 release condition

The UKCEH Land Cover Map Raster licence permits publications/reports and
derived products for Personal or Non-commercial use subject to its terms.

The source LCM2024 raster and ordered archive remain excluded.

LCM2024_RAW_REDISTRIBUTION=NO
LCM2024_DERIVED_NONCOMMERCIAL_PUBLICATION=YES

PUBLIC_RELEASE_AUTHORISED=YES
FINAL_PUBLICATION_GATE=PASS


## Final public staging authorization

The isolated public staging tree passed final pre-Git release QA.

Verified conditions:

- final figure hashes match the frozen release figures;
- Markdown targets resolve;
- raw third-party source data are absent;
- superseded figures are absent;
- virtual environments and backups are absent;
- private local paths are absent;
- required UKCEH and Copernicus attribution is present;
- no standalone analysis code is claimed;
- documented analytical reproducibility is stated explicitly;
- turnkey computational reproducibility is not claimed.

PUBLIC_STAGING_QA=PASS
RAW_THIRD_PARTY_DATA_INCLUDED=NO
PUBLIC_CODE=NO
TURNKEY_COMPUTATIONAL_REPRODUCIBILITY=NO
DOCUMENTED_ANALYTICAL_REPRODUCIBILITY=YES
PUBLIC_RELEASE_AUTHORISED=YES
FINAL_PUBLICATION_GATE=PASS

