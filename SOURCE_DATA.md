# Source data

Third-party source data are not redistributed in this repository.

The workflow uses a bring-your-own-source-data model.

## Sentinel-2

Product:
Copernicus Sentinel-2 Level-2A

Scene used:
`S2B_30UVC_20240602_0_L2A`

Acquisition date:
2 June 2024

The analytical workflow used Earth Search public cloud-optimised GeoTIFF
delivery.

Relevant bands:
- B04
- B08
- B11
- Scene Classification Layer

Attribution:
Contains modified Copernicus Sentinel data (2024).

## National Forest Inventory Wales 2024

Publisher:
Forestry Commission

Dataset:
National Forest Inventory Wales 2024

Analytical role:
Primary operational woodland reference.

Reference rule used:
`CATEGORY == "Woodland"`

All other locations are interpreted as not mapped as NFI woodland, not as
proof of ecological absence.

Raw NFI data are not redistributed here.

## UKCEH Land Cover Map 2024

Dataset:
Land Cover Map 2024 (10m classified pixels, GB)

Authors:
Rowland, C.S.; Marston, C.G.; O'Neil, A.W.

Year:
2025

Publisher:
NERC EDS Environmental Information Data Centre

DOI:
`10.5285/4dd9df19-8df5-41a0-9829-8f6114e28db1`

Analytical role:
Secondary contextual comparator only.

Band 1:
UKCEH Land Cover Class identifier.

Band 2:
Associated classification-probability/confidence indicator.

Raw LCM2024 ZIP files and GeoTIFFs are not redistributed here.

## Bridgend boundary

Publisher:
Office for National Statistics

Dataset:
Counties and Unitary Authorities (December 2025) Boundaries for the United
Kingdom.

Study area:
Bridgend County Borough.

Raw boundary data are not redistributed here.

## Reproduction principle

Users should acquire authoritative source datasets themselves and follow the
documented provenance, semantic and analytical decisions before regenerating
derived results.

SOURCE_DATA_INCLUDED=NO
REPOSITORY_MODEL=BRING_YOUR_OWN_SOURCE_DATA
