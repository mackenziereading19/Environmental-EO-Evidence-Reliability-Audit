# Environmental EO Evidence Reliability Audit

## When a plausible satellite proxy is not decision-ready evidence

### Bridgend County Borough case study

This project tested a simple question:

**Can a transparent Sentinel-2 vegetation signal be used as a reliable woodland
screening layer, and what should happen when EO evidence disagrees with mapped
woodland evidence?**

The result was not a better classifier.

The result was a clearer understanding of **why different spatial evidence
sources disagree, and when that disagreement matters for decision use**.

---

## The problem

Satellite-derived indicators are attractive because they are repeatable,
spatially complete and relatively easy to process.

But a technically valid EO signal is not automatically a valid decision
variable.

For woodland screening, three different things can easily be conflated:

- mapped woodland status;
- current spectral condition;
- contextual land-cover classification.

They overlap, but they are not equivalent.

This audit tested those distinctions explicitly.

---

## Study design

The study area was Bridgend County Borough, Wales.

The analysis combined:

- Sentinel-2 Level-2A imagery from 2 June 2024;
- National Forest Inventory Wales 2024 as the primary operational woodland
  reference;
- UKCEH Land Cover Map 2024 as a secondary contextual comparator.

The project deliberately used a bounded, transparent workflow.

It did not attempt:

- ecological ground-truthing;
- habitat condition assessment;
- protected-species assessment;
- statutory ecological advice;
- deep learning or advanced EO modelling.

---

## Step 1 — test a simple NDVI screening signal

A corrected Sentinel-2 NDVI layer was compared with mapped NFI woodland.

Threshold-free discrimination was only moderate:

**ROC AUC = 0.692**

Spatial block cross-validation produced balanced agreement of approximately
**0.65**.

The resulting diagnostic threshold substantially overpredicted woodland-like
conditions, particularly in areas of highly vegetated non-woodland.

The project therefore rejected a final NDVI-only binary classifier.

**Decision: NDVI-only woodland screening = NO-GO**

This was an important analytical gate.

The project did not continue optimising a weak decision variable simply
because further modelling was technically possible.

---

## Step 2 — test whether another spectral signal solved the problem

NDMI was added as a second EO signal using Sentinel-2 SWIR information.

At 20 m resolution:

- NDVI ROC AUC: **0.695**
- NDMI direction-free AUC: **0.676**
- NDVI–NDMI correlation: **0.917**

NDMI was weaker than NDVI and strongly redundant with it.

**Decision: NDMI incremental value = NO-GO**

Further spectral expansion was stopped.

---

## Step 3 — analyse disagreement rather than force a classifier

The analysis then shifted from:

> “How can the classifier be improved?”

to:

> “What do the disagreement states actually represent?”

A 2 km spatial out-of-fold diagnostic produced four evidence states:

1. EO positive / NFI woodland
2. EO negative / NFI not mapped as woodland
3. EO positive / NFI not mapped as woodland
4. NFI woodland / EO negative

These are diagnostic evidence states.

They are **not** false-positive and false-negative classes, because NFI is an
operational reference rather than ecological ground truth.

![Figure 1](figures/Figure_1_EO_NFI_disagreement_map.png)

*Figure 1. Sentinel-2 / NFI agreement and disagreement across Bridgend County
Borough. The analytical grid is WGS 84 / UTM zone 30N (EPSG:32630).*

---

## The dominant disagreement was structured

The largest disagreement state was:

**EO positive / NFI not mapped as woodland**

This contained:

**1,015,640 pixels**

When stratified using LCM2024, **84.98%** of those pixels were classified as
non-woodland by LCM2024.

Within that non-woodland subgroup:

- Improved grassland: **74.69%**
- Acid grassland: **9.42%**
- Supralittoral sediment: **5.56%**
- Suburban: **4.02%**
- Arable: **3.37%**

![Figure 2](figures/Figure_2_EO_positive_NFI_negative_LCM_composition.png)

*Figure 2. LCM2024 contextual land-cover composition of the EO-positive /
NFI-negative non-woodland subgroup.*

The implication is straightforward:

**high vegetation greenness is not specific to woodland.**

The main failure was therefore not simply poor threshold selection.

It was a mismatch between what NDVI measures and what the screening decision
was asking it to represent.

---

## The opposite disagreement had a different explanation

The state:

**NFI woodland / EO negative**

contained **80,167 pixels**.

Of these, **84.04%** were still classified as woodland by LCM2024.

Earlier NFI stratification showed particularly high EO-negative rates within
operational categories including:

- Windblow
- Felled
- Conifer
- Low density
- Young trees

This suggests a different mechanism.

Operational woodland status can persist even where current spectral
expression does not resemble a simple high-greenness woodland signal.

This is particularly relevant for disturbed, recently felled, young, sparse
or structurally atypical woodland.

---

## Evidence convergence and disagreement

The combined evidence-state matrix showed:

- triple convergence woodland: **12.42%**
- triple convergence non-woodland: **40.97%**
- EO positive / NFI negative / LCM non-woodland: **35.07%**
- EO positive / NFI negative / LCM woodland: **6.20%**
- NFI woodland / EO negative / LCM woodland: **2.74%**

![Figure 3](figures/Figure_3_Evidence_state_matrix.png)

*Figure 3. Evidence-state matrix showing pixel counts, share of valid AOI and
median LCM2024 classification confidence.*

LCM confidence was generally higher where the contextual classification was
more internally coherent, but it is important not to overinterpret this.

LCM probability is a **classification-confidence indicator**, not a
probability of ecological truth.

---

## Why this is not independent validation

LCM2024 was not treated as an independent accuracy benchmark.

That would be inappropriate because:

- LCM2024 is itself an EO-derived classification;
- NFI incorporates remotely sensed evidence in its production;
- the Sentinel diagnostic is also derived from optical EO.

Agreement between the three therefore represents **evidence convergence**, not
independent confirmation of ecological truth.

This distinction is central to the project.

---

## Decision-use framework

The analysis suggests a practical evidence hierarchy.

### Higher convergence

Where EO, NFI and LCM2024 indicate the same broad state, the evidence is
comparatively internally consistent.

That does not make it independent ecological validation.

### EO positive / NFI negative / contextual non-woodland

Do not interpret this automatically as newly detected woodland.

In this case the dominant explanation was productive grassland and other
vegetated non-woodland.

Additional evidence may be required.

### NFI woodland / EO negative / contextual woodland

Do not interpret this automatically as an NFI error.

This state may reflect a difference between operational woodland status and
current spectral condition.

### Mixed or low-confidence evidence

Where products disagree materially, or contextual classification confidence
is weak, the appropriate response is often to seek additional evidence rather
than force a binary answer.

Depending on the decision context, that additional evidence could include:

- current aerial imagery;
- multi-date EO evidence;
- authoritative management records;
- recent survey data;
- field evidence.

---

## Main finding

The central finding is:

> **Mapped status, instantaneous spectral condition and contextual land-cover
> classification are different forms of spatial evidence and should not be
> treated as interchangeable.**

A simple EO proxy can be technically reproducible, spatially complete and
statistically plausible while still being inadequate for a decision because
its disagreement is structurally related to what the proxy actually measures.

The correct response is not always a more complex classifier.

Sometimes the stronger spatial-analysis product is an explicit account of:

- agreement;
- disagreement;
- evidence provenance;
- uncertainty;
- semantic mismatch;
- and the conditions under which additional evidence is required.

---

## Analytical stopping decision

Further classifier optimisation was deliberately stopped.

The project did not proceed to:

- additional spectral indices;
- multiband machine learning;
- repeated threshold tuning;
- advanced EO models.

The evidence already showed that the limiting issue was not simply model
complexity.

Continuing would have shifted the project from bounded evidence analysis into
feature-searching without a clear decision need.

---

## Reproducibility

The project retains:

- source provenance;
- source hashes;
- frozen analytical decisions;
- CRS and alignment QA;
- spatial cross-validation diagnostics;
- disagreement-state outputs;
- LCM2024 class and confidence semantics;
- figure hashes;
- visual-QA records;
- explicit analytical stopping rules.

The final public figures are frozen and were visually inspected before
release packaging.

---

## Limitations

This work does **not** estimate ecological accuracy.

It does **not** establish whether NFI, LCM2024 or the Sentinel-derived signal
is correct at any individual location.

It does **not** replace ecological survey, habitat assessment or statutory
ecological advice.

The study also uses spatial evidence products that are not fully independent
of one another.

The results should therefore be interpreted as an audit of **evidence
reliability and semantic disagreement**, not ecological validation.

---

## Data sources and citation

### Sentinel-2

Copernicus Sentinel-2 Level-2A imagery, scene dated 2 June 2024.

Suggested attribution:

*Contains modified Copernicus Sentinel data (2024).*

### National Forest Inventory

Forestry Commission. *National Forest Inventory Wales 2024.*

Used as the primary operational woodland reference.

### UKCEH Land Cover Map 2024

Rowland, C.S.; Marston, C.G.; O'Neil, A.W. (2025).
*Land Cover Map 2024 (10m classified pixels, GB).* NERC EDS Environmental
Information Data Centre.

DOI: `10.5285/4dd9df19-8df5-41a0-9829-8f6114e28db1`

Used only as a secondary contextual comparator.

### Administrative boundary

Office for National Statistics.
*Counties and Unitary Authorities (December 2025) Boundaries for the United
Kingdom.*

Used to define the Bridgend County Borough study area.

---


## Repository reproducibility and data-use note

This repository is a **documented analytical record**, not a turnkey software
package. Standalone analysis scripts were not preserved, so the release does
not claim script-complete computational reproducibility.

Third-party raw datasets are not redistributed.

LCM2024-derived results are presented for Personal / Non-commercial use under
the applicable UKCEH Land Cover Map Raster licence.

**Data owned by UK Centre for Ecology & Hydrology.  
© Database Right/Copyright UKCEH.**

See [NOTICE.md](NOTICE.md), [SOURCE_DATA.md](SOURCE_DATA.md) and
[REPRODUCIBILITY.md](REPRODUCIBILITY.md).

---

## Project status

`ECOLOGICAL_GROUND_TRUTH_ESTABLISHED=NO`

`FINAL_WOODLAND_CLASSIFIER_PRODUCED=NO`

`SPECTRAL_EXPANSION_CLOSED=YES`

`CLASSIFIER_DEVELOPMENT_CLOSED=YES`

`EVIDENCE_RELIABILITY_ANALYSIS_COMPLETE=YES`

`FINAL_FIGURES_COMPLETE=YES`

`TECHNICAL_NOTE_COMPLETE=YES`
