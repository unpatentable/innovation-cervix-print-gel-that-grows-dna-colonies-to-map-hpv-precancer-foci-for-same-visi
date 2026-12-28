# Cervix-Print Gel That Grows DNA Colonies to Map HPV Precancer Foci for Same-Visit Treatment

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Life Sciences & Biotechnology](https://unpatentable.org/innovation/?domain=life-sciences-biotechnology)
**Subdomain:** [Medical Diagnostics](https://unpatentable.org/innovation/?domain=life-sciences-biotechnology&subdomain=medical-diagnostics)

---

### Why We Invented This Technology
Docket: open problem #12692 from the problem list (no invention yet). Multi sibling 1/3.

### The Innovation
## Abstract
This test replaces the pooled cervical swab with a flat "print" of the cervix. Surface cells stay in position on a porous film, and circular probes are ligated on their HPV messenger RNA. DNA polymerization in a primer-bearing polyacrylamide gel then grows a visible colony over each positive cell. A phone counts early (E6/E7) and late (L1) colonies in every 2 mm window. Clustered early colonies with few late ones indicate a transforming focus. Scattered false colonies are ignored, so inexpensive, locally made reagents become usable. The estimated result time is 75 minutes and the at-cost price about US$1.02. The 95%/99% accuracy figures are design targets and have not been demonstrated.

## Background & Prior Work
The main molecular incumbent is Xpert HPV. Visual inspection (VIA) is cheaper but misses many lesions (recalled). Pooled HPV DNA tests detect infection, most of which is harmless. **Expected margin: about 15 times cheaper than Xpert, with at least 11 times fewer false positives if the specificity target is met.**
*Basis: Xpert costs about [$15](https://digitalcommons.library.tmc.edu/cgi/viewcontent.cgi?article=1181&context=med_ethics) against $1.02 (estimate), and 15/1.02 = 14.7. Its [85–88% field specificity](https://www.probiologists.com/article/near-point-of-care-molecular-hpv-diagnostics-pathways-to-scalable-cervical-cancer-screening-in-low-and-middle-income-countries) gives 118–147 false positives per 980 disease-free women, against 10 at 99%.*

Position-preserving collection exists ([US6663576B2](https://patents.google.com/patent/US6663576B2/en), [cervical cell-lift](https://onlinelibrary.wiley.com/doi/10.1002/jmv.71196)), as does [single-molecule E6/E7 staining](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC10101027/). In the material reviewed, none makes the diagnosis from local colony clustering plus a per-focus early/late ratio.

## Competitive Landscape & Strategic Edge
Cepheid sells cartridges, careHPV relies on batching, and Rice University projects [under $8](https://news.rice.edu/news/2025/new-one-hour-low-cost-hpv-test-could-transform-cervical-cancer-screening-africa-and) for a one-hour test. All of them homogenize the sample. That is the blind spot: a 3 mm lesion is averaged with the whole infected field, and one contaminating amplicon can turn a tube positive. Developers therefore pay for ultrapure enzymes and sealed cartridges. Keeping position inverts this economy, because random background can be tolerated and only organized signal counts. The map also shows clinicians where disease lies, which a tube result cannot do.

## Core Concept
**Inversion and principle.** Conventional tests ask whether HPV is present anywhere in the sample. This test asks whether any 2 mm patch of cervix behaves like a transforming lesion. Polymerization is used twice: factory free-radical polymerization makes the gel and anchors one primer, and clinic-side DNA polymerization grows colonies from that primer. No acrylamide monomer reaches the clinic, and no assay reagent touches the patient.

**Collection (about 3 min).**
- During a normal speculum exam, before acetic acid, mucus and loose cells are removed with a saline swab.
- A soft sponge dome, 30 mm across, carries a six-petal rosette of hydrophilic track-etched polyester (12 µm thick, 3 µm pores, 12 o'clock notch). It is pressed axially for 20 s at about 5 kPa (roughly 3.5 N), without rotation, while the sponge wicks fluid through the pores.
- A standard cytobrush then samples the canal and is rolled once along a separate 150 mm² strip on the same frame.
- The film is fixed for 3 min in 80% ethanol containing 0.01% Fast Green, then photographed. Tiles with fewer than 50 cells are flagged, so a poor print is repeated immediately.

**Ligation (20 min, 37°C).**
- The film receives 150 µL containing 42 padlock probes at 10 nM each. For each of 14 high-risk types, two probes target E6/E7 mRNA and one targets L1 mRNA.
- Probes are about 90 nt, with 5′ phosphates and 18–20 nt arms. At least three mismatches against low-risk types are placed near the junction.
- All early probes share backbone E and all late probes share backbone L, so 14 types need only two primer pairs.
- PBCV-1 DNA ligase closes probes splinted by RNA. The mix includes 10 µM ATP, 10 mM MgCl₂, 0.1% Tween-20 and RNase inhibitor. There is no denaturation step, so double-stranded viral DNA stays largely inaccessible.
- Two 0.5 mL washes drawn through the film into an absorbent pad remove unbound probes.

**Colony growth (40 min, 63°C).**
- The film is closed against a dry 6%T/3%C polyacrylamide layer, 150 µm thick when swollen, cast on clear polyester.
- One primer of each pair is 5′-acrydite modified and copolymerized into the gel at 5 µM. The free partner (0.5 µM) carries FAM for E or ROX for L, paired with a quencher oligo that is displaced on copying.
- Trehalose-dried contents rehydrate to 0.32 U/µL Bst large fragment, 1.4 mM of each dNTP and 8 mM MgSO₄.
- Bst copies each circle repeatedly, and the anchored primer converts those repeats into tethered, branching DNA. Anchoring limits spread to an estimated 60–250 µm.
- The sandwich is never reopened, which contains amplicons.

**Reading.** The reader is a two-zone (37/63°C) battery heater with 470 and 565 nm LEDs, a dual-band filter and a phone. It images every 2 min from 14 to 40 min at about 11 µm per pixel. Recording when each colony first appears separates neighbours before they merge. Dried synthetic E and L RNA dots at the rim act as reaction controls and alignment marks.

**Decision algorithm.**
1. Align the image using the rim dots, and rejoin the petals in cervix coordinates.
2. Record each colony's position, colour and first appearance. Colonies closer than 60 µm count once.
3. Slide a 2 mm circular window across the map, counting early colonies n_E and late colonies n_L.
4. Call a focus when n_E ≥ 8 and those colonies occupy at least four 0.5 mm sub-tiles. The second condition rejects single shed cell clumps.
5. Compute the late fraction f = n_L/(n_E + n_L). Provisionally, f ≤ 0.25 is *transforming* and f > 0.25 is *productive*. Foci with fewer than 20 total colonies trigger a repeat print.
6. Report one of four results:
   - **Transforming focus on the rosette:** assess visually and offer same-visit thermal ablation.
   - **Transforming focus on the canal strip:** refer for excision.
   - **Productive focus only:** rescreen at 12 months.
   - **No focus and adequate cells:** routine interval.

**Why background is tolerable.** A 2 mm window covers 3.14 mm². Suppose sloppy chemistry leaves 110 random colonies on the 700 mm² rosette, or 0.5 per window. The Poisson probability of eight or more in one window is 6×10⁻⁸. Across about 2,250 effectively overlapping windows, this gives a false-focus risk near 1.4×10⁻⁴ per woman. The same background would turn any presence/absence tube test positive. By contrast, a 2 mm lesion exposes about 14,000 small dysplastic cells. At an assumed 5% transfer and 10% detection per cell, it yields about 70 colonies. With four times poorer yield (17.5 expected), the chance of falling below eight is still only about 0.4%.

**Skill Development element.** The map gives operators immediate knowledge of results. Trainees practise on a silicone cervix, see which quadrant they missed, and graduate after 10 consecutive adequate prints. The app reopens practice if adequacy drops. This replaces scheduled refresher visits and expert supervision.

## Physics & Logical Feasibility
Each biochemical step is established individually. A monomer-length amplicon with an assumed gel diffusivity of 15 µm²/s would spread about 380 µm in 40 min, which is why one primer is anchored. The ligation, amplification and handling steps total about 75 minutes.

The accuracy targets are met only on paper, using these allocations:
- **Sensitivity:** lesion printed 0.98 × type covered 0.985 × enough colonies 0.99 × ratio correct 0.995 = 0.951.
- **Specificity:** if 118 of 980 disease-free women carry high-risk HPV, no more than eight ratio miscalls plus one technical error gives 99.1%.

**Plainly stated:** polymerization can solve the noise and cost problems, but it cannot create a biological difference. The ratio must correctly classify about 93% of infected, disease-free women while losing almost no CIN2+. To my knowledge, no published marker has achieved this.

## Implementation Readiness & Key Constraints
Human development is planned over 24 months, for an estimated $950,000:
- **Months 0–6 ($200,000):** probe design, gel casting and cell-line prints.
- **Months 4–10 ($250,000):** enzyme production transfer, heater and app.
- **Months 6–20 ($400,000):** blinded study against histology, with at least 140 CIN2+ cases enriched from colposcopy clinics and 1,000 women with CIN1 or less.
- **Months 12–24 ($100,000):** quality system and regulatory dossier.

The first gate comes after 60 women. If f does not separate CIN1 from CIN2+ foci, treatment decisions must not rely on it. Main dependencies are print yield on wet mucosa, RNA survival and dry-reagent stability at 40°C. Existing speculum examinations, thermal ablation devices and referral routes remain unchanged.

## Utility & Purpose
The test serves women who travel far and may not return. A nurse can print, test, locate and treat within one visit, without mains power, a laboratory or connectivity. At 2% CIN2+ prevalence, meeting the targets would mean 19 of 20 cases found per 1,000 women, with about 10 women treated unnecessarily. At Xpert's reported field specificity, 118–147 would be false positives. Immediate users are district clinics, mobile outreach teams and HIV programmes. HIV programmes need separate validation because multiple infections and foci are more common in their patients.

## Potential Applications & Impact
Beyond screening, the maps could guide biopsy placement, check for residual disease after treatment, and show how productive infection becomes transforming. Researchers would gain an inexpensive spatial RNA assay that needs no sequencer or fluorescence microscope. With new padlock probes and the same two primer pairs, the film could be adapted to oral or anal lesions.

The broader contribution is a design rule: when disease is spatially organized, preserving position can substitute for reagent purity. Adopted widely, this could let regional laboratories make useful diagnostics from modest-grade enzymes, reducing dependence on single-source cartridges. Long term, screening could shift from detecting infection towards locating treatable disease.

## Market/Adoption Feasibility
Estimated at-cost materials at one million tests per year:

| Item | US$ |
|---|---|
| Film, sponge, brush | 0.32 |
| Gel film | 0.10 |
| Padlock probes | 0.12 |
| Primers | 0.06 |
| Locally made enzymes | 0.10 |
| Buffers, dNTPs | 0.08 |
| Frame, pad, pouch | 0.14 |
| Controls | 0.05 |
| $250 reader over 5,000 tests | 0.05 |
| **Total** | **1.02** |

Labour, freight and margin are excluded, and pilot batches will cost more. The non-physics bottleneck is addressed directly: open sequences, generic films, several possible suppliers, a repairable heater and regional enzyme production. Eight-film staggered batches suit clinic queues. The main barriers are regulatory evidence and procurement agencies' preference for established manufacturers.

## Risk & Counterarguments
The largest risk is biological: CIN2 is heterogeneous, some CIN1 may show low L1, and some CIN2+ may retain it. Contact prints may miss folds, bleeding surfaces or lesions deep in the canal. Rolling the brush only partly preserves position, so canal thresholds are less certain. Shed cells can cluster, breaking the Poisson assumption. Patents on RNA-splinted ligation with PBCV-1 ligase may remain active (recalled), so freedom to operate needs checking; T4 RNA ligase 2 with modified probes is a fallback. The software is a regulated medical device. Until validated, results should not direct treatment without current-standard testing.

## Open Questions & Future Research Directions
What fraction of surface cells transfers from CIN2+ compared with normal epithelium? Does L1 alone separate lesion states, or would E4 improve classification? Should the f threshold vary by HPV type, age or HIV status? Can pre-dried ligase survive humid storage for 12 months? Further work should measure real background clustering, replace the Poisson model with an empirical null, and test whether shorter colony growth preserves accuracy. An optional higher-risk embodiment would use self-collected prints. It would extend reach, but uncontrolled placement could leave the transformation zone unsampled, so it is not recommended until adequacy is proven.

## Novelty Threshold Justification
**Medium Novelty.** The closest prior art is [US6663576B2](https://patents.google.com/patent/US6663576B2/en) (cervical mapping), [cervical cell-lift](https://onlinelibrary.wiley.com/doi/10.1002/jmv.71196) (layout-preserving film), [E6/E7 single-molecule staining](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC10101027/), and [WO2014160949A1](https://patents.google.com/patent/WO2014160949A1/en) (transient versus persistent infection by in situ hybridization). Anchored-primer DNA colonies are also known (recalled). These individual elements are not claimed as new. What appears new is their coupling: RNA-splinted circles amplified into gel-anchored colonies on a cervix-registered print, a cluster threshold that deliberately tolerates reagent background, and an early/late ratio calculated within each focus. Only search excerpts were reviewed, so full claims need professional examination.

## References & Prior Art Checks
- Found by search: the sources linked above, plus [RNAscope on scraped cervical cells](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8785513/).
- Recalled: Mitra and Church, in-gel DNA colonies, 1999; Tanner et al., quencher-displacement LAMP detection, 2012; Pérot et al., HPV RNA-Seq early/late transcript triage, 2019.

**Prior art searched:**
1. "padlock probe rolling circle amplification HPV E6/E7 mRNA in situ single cell exfoliated cervical cells L1 late transcript early/late ratio CIN2+" (the tool reported shortening this query, dropping "exfoliated", "late transcript", "early/late ratio" and "CIN2+"). Used: PMC10101027.
2. "cervical cell collector membrane imprint preserves spatial location of cells on cervix map lesion HPV E6 E7 detection patent". Used: US6663576B2, WO2014160949A1, jmv.71196, PMC8785513.
3. "point-of-care HPV test cost per test Xpert HPV ScreenFire price low-income countries sensitivity specificity CIN2+ $1 HPV DNA test Rice University". Used: the Texas Medical Center assay paper, the near-point-of-care review and the Rice news release.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/cervix-print-gel-that-grows-dna-colonies-to-map-hpv-precancer-foci-for-same-visit-treatment)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-cervix-print-gel-that-grows-dna-colonies-to-map-hpv-precancer-foci-for-same-visit-treatment)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-cervix-print-gel-that-grows-dna-colonies-to-map-hpv-precancer-foci-for-same-visit-treatment)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Cervix-Print-Gel-That-Grows-DNA-Colonies-to-Map-HPV-Precancer-Foci-for-Same-Visit-Treatment.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Cervix-Print-Gel-That-Grows-DNA-Colonies-to-Map-HPV-Precancer-Foci-for.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Cervix-Print-Gel-That-Grows-DNA-Colonies-to-Map-HPV-Precancer-Foci-f.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/xbBSA1fA9DDW2_qPKDZO_EsPPiBQ7JsUrOqOkvZVnrA)
- [View Implementation Guide on Arweave](https://arweave.net/uNScP7OQ79JFkwBeIyi0JJ-Hv7aCjC9chVng4ZsQE5Y)

**Suggested Citation:**
> Unpatentable.org (2026). *Cervix-Print Gel That Grows DNA Colonies to Map HPV Precancer Foci for Same-Visit Treatment.* Defensive Publication Series.
> https://unpatentable.org/innovation/cervix-print-gel-that-grows-dna-colonies-to-map-hpv-precancer-foci-for-same-visit-treatment

---

```json
{
  "domain": "Life Sciences & Biotechnology",
  "subdomain": "Medical Diagnostics",
  "published": "2026-12-28",
  "arweave_main_tx": "xbBSA1fA9DDW2_qPKDZO_EsPPiBQ7JsUrOqOkvZVnrA",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "uNScP7OQ79JFkwBeIyi0JJ-Hv7aCjC9chVng4ZsQE5Y",
  "value_unlocked": "$9B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
