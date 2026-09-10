# Project 48 — Licence and citation QA

## Status

This file records release-facing attribution, citation and redistribution
decisions for the Environmental EO Evidence Reliability Audit.

## 1. Sentinel-2

Source:
Copernicus Sentinel-2 Level-2A imagery.

Access route used in the project:
Earth Search public COG delivery.

Underlying Sentinel data use is governed by the Copernicus Sentinel data legal
notice and is available on a free, full and open basis.

Recommended attribution for public documentation:

"Contains modified Copernicus Sentinel data (2024)."

The public release should cite the Sentinel-2 source/provenance and preserve
the exact scene identifier used in the project.

SENTINEL_PUBLIC_ATTRIBUTION_REQUIRED=YES
SENTINEL_RAW_DATA_REDISTRIBUTION_PLANNED=NO

## 2. National Forest Inventory Wales 2024

Publisher:
Forestry Commission.

Dataset:
National Forest Inventory Wales 2024.

Licence:
Open Government Licence.

Required attribution statement from dataset metadata:

"© Forestry Commission copyright and/or database right 2025. All rights
reserved."

The public repository may include derived analytical outputs subject to the
OGL and appropriate attribution.

NFI_LICENCE=OPEN_GOVERNMENT_LICENCE
NFI_ATTRIBUTION_REQUIRED=YES
NFI_RAW_SOURCE_REDISTRIBUTION_PLANNED=NO

## 3. UKCEH Land Cover Map 2024

Dataset:
Land Cover Map 2024 (10m classified pixels, GB).

Authors:
Rowland, C.S.; Marston, C.G.; O'Neil, A.W.

Year:
2025.

Publisher:
NERC EDS Environmental Information Data Centre.

DOI:
10.5285/4dd9df19-8df5-41a0-9829-8f6114e28db1

Required citation:

Rowland, C.S.; Marston, C.G.; O'Neil, A.W. (2025). Land Cover Map 2024
(10m classified pixels, GB). NERC EDS Environmental Information Data Centre.
https://doi.org/10.5285/4dd9df19-8df5-41a0-9829-8f6114e28db1

The official dataset record states that licence terms and conditions apply.

The exact 10 m classified-pixel dataset page does not currently provide a
sufficiently explicit redistribution statement for this project to assume
that the ordered raw/subset GeoTIFF may be republished.

Therefore:

LCM2024_PUBLIC_CITATION_REQUIRED=YES
LCM2024_RAW_RASTER_REDISTRIBUTION_AUTHORISED=NO
LCM2024_ORDERED_ZIP_REDISTRIBUTION_AUTHORISED=NO
LCM2024_DERIVED_FIGURE_USE_SUBJECT_TO_ATTRIBUTION=YES

Until the specific licence terms are confirmed, the public repository should
exclude:

- the ordered EIDC ZIP;
- the raw/subset LCM.tif;
- any directly redistributed LCM raster extract.

The public repository may retain code that expects the user to obtain the
dataset independently, plus derived summary statistics and figures where
permitted by the applicable licence terms.

## 4. ONS boundary

Dataset:
Counties and Unitary Authorities (December 2025) Boundaries for the United
Kingdom.

Publisher:
Office for National Statistics.

This source is an ONS Geography boundary product.

Public release should include standard Crown copyright / OGL attribution
appropriate to the downloaded boundary product.

ONS_ATTRIBUTION_REQUIRED=YES
ONS_RAW_BOUNDARY_REDISTRIBUTION_DEFAULT=EXCLUDE

## 5. Release-data policy

To minimise licensing risk, the public repository should default to:

INCLUDE:
- source code;
- workflow documentation;
- analytical decision records;
- QA summaries;
- derived tables;
- final PNG/SVG figures;
- technical note;
- source acquisition instructions;
- checksums for independently obtained source files where useful.

EXCLUDE:
- EIDC ordered ZIP files;
- raw LCM2024 GeoTIFF;
- raw Sentinel imagery;
- raw NFI download;
- raw ONS boundary download;
- large intermediate rasters unless redistribution is explicitly confirmed.

This preserves reproducibility through source acquisition instructions and
hash/provenance checks without unnecessarily redistributing third-party data.

## Release gate

SENTINEL_CITATION_QA=PASS
NFI_CITATION_QA=PASS
LCM2024_CITATION_QA=PASS
ONS_CITATION_QA=PASS

LCM2024_RAW_REDISTRIBUTION_CLEARANCE=NO
RAW_THIRD_PARTY_DATA_PUBLICATION=NO

LICENCE_AND_CITATION_QA=CONDITIONAL_PASS
PUBLIC_RELEASE_AUTHORISED=NO

NEXT=ADD_REFERENCES_AND_BUILD_PUBLIC_REPOSITORY_EXCLUSION_POLICY

## LCM2024 raster licence clarification

The applicable UKCEH Land Cover Map Raster licence was inspected directly.

For an individual licensee, personal use is permitted.

For Non-commercial or Personal Use, the licence permits dissemination of
publications and reports based upon the Data to third parties, including
third-party internet sites.

Derived Products and Services may also be provided for Non-commercial or
Personal Use provided that:

- they do not act as a substitute for the source Data;
- access is restricted to Non-commercial uses;
- no Financial Gain is sought unless separately authorised.

The licence separately prohibits making the underlying Data available on an
internet site and prohibits redistribution of the Data to third parties.

Required acknowledgement/copyright notice:

"Data owned by UK Centre for Ecology & Hydrology"

"© Database Right/Copyright UKCEH"

The full LCM2024 dataset citation must also be retained.

For this project:

LCM2024_RAW_DATA_PUBLICATION=NO
LCM2024_RAW_DATA_REDISTRIBUTION=NO
LCM2024_DERIVED_NONCOMMERCIAL_PUBLICATION=YES
LCM2024_FINANCIAL_GAIN_USE_AUTHORISED=NO
LCM2024_ATTRIBUTION_REQUIRED=YES
LCM2024_FULL_CITATION_REQUIRED=YES
LCM2024_LICENCE_STATUS=PASS_FOR_CURRENT_NONCOMMERCIAL_RELEASE

LICENCE_AND_CITATION_QA=PASS_FOR_NONCOMMERCIAL_RELEASE
