# Reproducibility

## Scope

This repository is a documented analytical record.

It does not provide a turnkey or script-complete rerun of the analysis because
standalone analysis scripts were not preserved during the exploratory
workflow.

The release instead preserves:

- source identities and provenance;
- analytical definitions;
- frozen decision gates;
- numerical QA summaries;
- spatial cross-validation results;
- disagreement-state results;
- output hashes;
- final figures;
- explicit claim boundaries;
- the analytical stopping decision.

## Environment used

The completed workflow used:

- macOS
- Python 3.14.6
- NumPy 2.4.4
- GDAL 3.13.0
- Matplotlib 3.11.1 for final figures

## Analytical sequence

1. Define Bridgend County Borough as the study area.
2. Freeze and QA a Sentinel-2 Level-2A scene.
3. Prepare B04 and B08 and derive corrected NDVI.
4. Construct the NFI operational woodland reference.
5. Test NDVI separability using spatial block cross-validation.
6. Reject NDVI-only binary woodland screening.
7. Test NDMI as a bounded second spectral signal.
8. Reject NDMI incremental expansion.
9. Construct spatial out-of-fold EO/NFI disagreement states.
10. Obtain and QA LCM2024 as secondary contextual evidence.
11. Align LCM2024 to the analytical grid.
12. Stratify disagreement using LCM class and confidence.
13. Construct the EO/NFI/LCM evidence-state matrix.
14. Stop classifier development.
15. Produce and visually QA final figures.

## Important radiometric handling

For the Earth Search Sentinel-2 COGs used here:

`reflectance = COG_DN * 0.0001`

No additional `-0.1` offset was applied.

Applying the offset again was diagnosed as double application and produced
invalid reflectance/NDVI behaviour.

## Coordinate system

The final analytical raster grid used:

WGS 84 / UTM zone 30N
EPSG:32630

## Boundary

This repository supports inspection and reconstruction of the analytical
reasoning.

It does not claim exact software-level computational reproduction from a
single command.

TURNKEY_COMPUTATIONAL_REPRODUCIBILITY=NO
DOCUMENTED_ANALYTICAL_REPRODUCIBILITY=YES
PUBLIC_CODE=NO
RAW_DATA_REDISTRIBUTED=NO
