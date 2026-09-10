# Public repository exclusion policy

## Project

Environmental EO Evidence Reliability Audit

## Purpose

This policy separates public-facing reproducibility material from local or
third-party source data whose redistribution is unnecessary or not explicitly
authorised.

## Public repository — include

The public repository may include:

- README and project overview;
- public technical note;
- interpretive findings;
- release manifest;
- analytical decision records;
- methods documentation;
- QA summaries;
- source acquisition instructions;
- source identifiers;
- checksums;
- documented analytical workflow and decision records;
- derived summary tables;
- final PNG figures;
- final SVG figures;
- citation metadata;
- licence and attribution notes;
- environment/dependency specification;
- analytical stopping decision.

## Public repository — exclude

The public repository must exclude:

- raw Sentinel-2 imagery;
- downloaded Earth Search COG source imagery;
- raw National Forest Inventory data;
- raw ONS administrative boundary data;
- ordered UKCEH LCM2024 ZIP files;
- raw or subset LCM2024 GeoTIFFs;
- direct redistributions of LCM2024 raster pixels;
- superseded or invalid NDVI diagnostic rasters;
- double-offset NDVI artifacts;
- large intermediate rasters unless separately cleared;
- local virtual environments;
- macOS metadata;
- temporary files;
- backups;
- downloads;
- credentials or tokens;
- personally identifying or unrelated material.

## Derived figures

Final PNG and SVG figures may be included subject to the attribution and
licence conditions documented in the release QA.

Derived figures must not be described as independent ecological validation.

## Reproducibility model

The public release should use a "bring your own source data" model.

A user should be able to:

1. obtain the source datasets from their authoritative providers;
2. verify identifiers and checksums where applicable;
3. run the documented processing steps;
4. reconstruct the analytical sequence from the documented methods;
5. independently check the published summary results.

The public repository is not required to redistribute third-party source data
for the workflow to be reproducible.


## Computational reproducibility boundary

No standalone analysis scripts were preserved during the exploratory project.

The public release therefore does not claim turnkey computational
reproducibility.

It provides:

- frozen analytical decisions;
- source identities and provenance;
- source and output hashes;
- methods and parameter descriptions;
- numerical QA outputs;
- final figures;
- explicit stopping rules.

A third party can inspect and reconstruct the analytical reasoning, but this
release does not provide a one-command or script-complete rerun of the
analysis.

PUBLIC_CODE=NO
TURNKEY_COMPUTATIONAL_REPRODUCIBILITY=NO
DOCUMENTED_ANALYTICAL_REPRODUCIBILITY=YES

## Release rules

RAW_THIRD_PARTY_DATA_PUBLICATION=NO
LCM2024_RAW_REDISTRIBUTION=NO
RAW_SENTINEL_REDISTRIBUTION=NO
RAW_NFI_REDISTRIBUTION=NO
RAW_ONS_REDISTRIBUTION=NO

FINAL_DERIVED_FIGURES_PUBLIC=YES
PUBLIC_TECHNICAL_NOTE=YES
PUBLIC_QA_SUMMARIES=YES
PUBLIC_CODE=NO
PUBLIC_SOURCE_ACQUISITION_INSTRUCTIONS=YES

REPOSITORY_MODEL=DOCUMENTED_BYOD_ANALYTICAL_RECORD

PUBLIC_RELEASE_AUTHORISED=NO
NEXT=REPRODUCIBILITY_AND_RELEASE_QA
