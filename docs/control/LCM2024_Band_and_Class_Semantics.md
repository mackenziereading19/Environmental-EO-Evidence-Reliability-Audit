# LCM2024 band and class semantics

**Dataset:** UKCEH Land Cover Map 2024, 10 m classified pixels, GB

**Analytical role:** secondary disagreement stratifier only.

## Bands

Band 1:
- most likely UKCEH Land Cover Class identifier;
- integer class codes;
- zero = unclassified/masked.

Band 2:
- classification probability associated with the selected class;
- interpreted as classification-confidence indicator;
- stored on a 0–100 scale;
- zero may occur for unclassified/masked pixels.

## Class lookup

0 = Unclassified / masked
1 = Broadleaved woodland
2 = Coniferous woodland
3 = Arable
4 = Improved grassland
5 = Neutral grassland
6 = Calcareous grassland
7 = Acid grassland
8 = Fen, Marsh and Swamp
9 = Heather and shrub
10 = Heather grassland
11 = Bog
12 = Inland rock
13 = Saltwater
14 = Freshwater
15 = Supralittoral rock
16 = Supralittoral sediment
17 = Littoral rock
18 = Littoral sediment
19 = Saltmarsh
20 = Urban
21 = Suburban

## Evidence boundary

LCM2024 is itself an EO-derived classification product.

It is not independent ground truth.

LCM2024 is not authorised to replace NFI as the primary operational reference.

LCM2024 is not authorised as classifier-training data in this project.

The product documentation states that formal validation was performed against
the 25 m rasterised land-parcel product, not the 10 m classified-pixel product.

LCM2024_ROLE=DISAGREEMENT_STRATIFIER
BAND_1=UKCEH_CLASS_IDENTIFIER
BAND_2=ASSOCIATED_CLASSIFICATION_PROBABILITY
ZERO_VALUE=UNCLASSIFIED_OR_MASKED
CLASS_CODES_FROZEN=YES
PROBABILITY_ENCODING_FROZEN=YES
GROUND_TRUTH_CLAIM=NO
CLASSIFIER_TRAINING_AUTHORISED=NO
