# Project 48 — Final figure visual QA

## Figure 1

**File:** Figure_1_EO_NFI_disagreement_map

Visual QA: PASS

Checks:
- map orientation visually plausible;
- AOI shape visually coherent;
- legend readable;
- state labels avoid false-positive / false-negative terminology;
- disclaimer visible;
- disclaimer does not overlap legend;
- CRS correctly shown as WGS 84 / UTM zone 30N;
- EPSG:32630 explicitly stated;
- axes correctly labelled in UTM zone 30N kilometres.

The initial Figure 1 incorrectly labelled the analytical grid as British
National Grid. This was corrected after direct CRS inspection.

No reprojection or analytical recalculation was performed during the
correction.

## Figure 2

**File:** Figure_2_EO_positive_NFI_negative_LCM_composition

Visual QA: PASS

Checks:
- category labels readable;
- percentages readable;
- dominant Improved grassland result clear;
- contextual-evidence caveat visible;
- LCM2024 not presented as ground truth.

## Figure 3

**File:** Figure_3_Evidence_state_matrix

Visual QA: PASS

Checks:
- all eight evidence-state rows readable;
- pixel counts readable;
- valid-AOI percentages readable;
- median LCM confidence readable;
- confidence caveat visible;
- no implication of ecological truth probability.

## Release status

FIGURE_1_VISUAL_QA=PASS
FIGURE_2_VISUAL_QA=PASS
FIGURE_3_VISUAL_QA=PASS
FINAL_FIGURES_VISUAL_QA=PASS
FIGURE_1_CRS_LABEL=EPSG_32630
FIGURE_1_REPROJECTION_APPLIED=NO
ANALYTICAL_DATA_CHANGED_DURING_VISUAL_QA=NO
FINAL_FIGURES_FROZEN=YES
