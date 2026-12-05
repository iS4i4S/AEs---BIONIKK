# AEs---BIONIKK
Code for reproducing analysis on the paper "Immune determinants of response and Immune-related toxicities in metastatic clear cell renal cell carcinoma patients treated with immune checkpoints inhibitors"
![alt text](https://github.com/iS4i4S/AEs---BIONIKK/blob/main/graphical_abstract_BIONIKK_v2.png "Graphical Abstract")

## Abstract
Biomarkers capable of predicting therapeutic benefit and adverse events (AEs) remain an unmet need in metastatic clear cell renal cell carcinoma (ccRCC). While tertiary lymphoid structures (TLS) have emerged as predictors of response to immune checkpoint inhibitors (ICIs), the mechanisms linking their functional state to clinical outcomes and toxicity remain poorly understood. Intratumoral gamma-aminobutyric acid (GABA) signaling can suppress TLS functionality, raising the possibility that the GABA–TLS axis contributes to both antitumor efficacy and treatment-associated toxicity.
We analyzed transcriptomic, pathological and clinical data from patients enrolled in the biomarker-driven phase II BIONIKK trial. Whole-tumor immunohistochemistry was performed to quantify mature/immature TLS, immune infiltrates and tumor-bound immunoglobulins. Response, survival and AEs were analyzed according to treatment arm, TLS status and intratumoral GABA levels. AE were analyzed as rates per treatment-month to account for differences in treatment exposure.
Although TLS presence alone did not predict survival, TLS-positive tumors with low intratumoral GABA displayed higher response rates and prolonged progression-free survival under ICI. Immune-related AEs (irAE) mainly occurred early and declined over time, with severe grade ≥3 events occurring less frequently during nivolumab (N) monotherapy than under nivolumab+ipilimumab (NI) treatment. After accounting for exposure, ICI responders had higher irAE rates per treatment-month than non-responders (incidence rate ratio 2.01, 95% CI 1.23–3.26). Neither TLS presence nor TLS-GABA status was associated with overall irAE rates or with the most frequent organ-specific toxicities, although renal and urinary disorders occurred only in TLS-positive GABA-Low tumors. High intratumoral CD8 infiltration and tumor cell IgG coverage were associated with increased rates of organ-specific irAEs, whereas tumor cell IgA coverage was associated with lower renal irAE rates. Our findings suggest that TLS functional state and abundance, rather than TLS presence or maturation alone, are associated with response to PD-1-based immunotherapy, whereas toxicity tracks with productive antitumor immunity and local immune features rather than TLS presence. The GABA-TLS axis may thus be a target to improve efficacy, and its link with selected toxicities warrants validation.
​​

## Citation
If you use any data or code derived from this study, please cite:

- Isaias Hernández-Verdin, Cheng-Ming Sun,et al. Immune determinants of response and Immune-related toxicities in metastatic clear cell renal cell carcinoma patients treated with immune checkpoints inhibitors.  Under revision (2026).
- DOI: Currently under revision.


## Code to reproduce main Figures
The HTML files below contain the full code and output used to generate each main figure. Click a link to view it:

 * [Figure 1. BIONIKK trial design, treatment response and TLS landscape across treatment arms](http://htmlpreview.github.io/?https://github.com/iS4i4S/AEs---BIONIKK/blob/main/Figure1/Figure1.html): uses `Figure1_metaDat.csv` from the EGA (see Data availability below).

 * [Figure 2. TLS functional state, rather than TLS presence, is associated with response to immunotherapy](http://htmlpreview.github.io/?https://github.com/iS4i4S/AEs---BIONIKK/blob/main/Figure2/Figure2.html): uses `Figure2_metaDat.csv` from the EGA.

 * [Figure 3. Kinetics and burden of adverse events differ by treatment and are associated with distinct clinical outcomes](http://htmlpreview.github.io/?https://github.com/iS4i4S/AEs---BIONIKK/blob/main/Figure3/Figure3.html): panels a–e use the event-level table `Figure4_metaDat.csv`; panels f–h (Kaplan–Meier analyses) use the patient-level table `Figure3_metaDat.csv`. Both tables are available from the EGA.

 * [Figure 4. Exposure-adjusted irAE rates associate with response and tumor immune features, not TLS presence](http://htmlpreview.github.io/?https://github.com/iS4i4S/AEs---BIONIKK/blob/main/Figure4/Figure4.html): panels a, d, e (AE counts), b (schema of the landmark analysis), c, f, g, h (exposure-adjusted rate ratios, restricted to nivolumab + ipilimumab, nivolumab and pooled ICI) and i (multivariable negative binomial model). It uses `Figure1_metaDat.csv`, `Figure3_metaDat.csv` and `Figure4_metaDat.csv` from the EGA. Because the EGA tables were pseudonymized independently, they are linked with the crosswalk file `Figure4_ID_crosswalk.csv`, which contains figure-specific pseudonyms.

## Data availability
All data needed to reproduce the main figures, including clinical variables (OS, PFS, TST) and adverse events, have been deposited in the European Genome-phenome Archive (EGA) under controlled access, under accession [EGAD50000003292](https://ega-archive.org/datasets/EGAD50000003292). Access is subject to approval by the designated Data Access Committee and to the applicable Data Access Agreement.

## Contact
E-mail any questions to [isaias.hernandez@inserm.fr].












