# Lab-Scale Battery & Supercapacitor Carbon Reference Data

An open reference dataset of typical physical properties, formulation notes, and electrolyte matching baselines for common laboratory conductive carbon blacks, EDLC activated carbons, and coin cell hardware.

The full structured dataset is available in CSV format: [`electrode_carbon_lab_specs.csv`](./electrode_carbon_lab_specs.csv)

---

## 1. Typical Material Specifications

| Material Grade | Category | CAS No. | BET (m²/g) | DBP (mL/100 g) | Key Reference Specs | Lab Pack Sizes | Reference |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Super P Li** | Conductive Carbon Black | 1333-86-4 | 62 ± 5 | — | Carbon ≥99.5%; Ash ≤0.050%; Moisture ≤0.3% | 100 g | [Specs](https://electrodecarbon.com/products/super-p-li-conductive-carbon-black) |
| **Cabot VXC72 (VXC-72)** | Conductive Carbon Black | 1333-86-4 | 254 | 174 | Laboratory grade conductive carbon black | 100 g | [Specs](https://electrodecarbon.com/products/cabot-vxc72-conductive-carbon-black) |
| **Cabot BP2000** | Conductive Carbon Black | 1333-86-4 | 1500 | 330 | High-surface-area conductive carbon black | 100 g | [Specs](https://electrodecarbon.com/products/cabot-bp2000-conductive-carbon-black) |
| **Ketjenblack EC600JD** | Conductive Carbon Black | 1333-86-4 | 1270 | 495 | High-DBP hollow-structure conductive carbon black | 50 g | [Specs](https://electrodecarbon.com/products/ketjenblack-ec600jd-conductive-carbon-black) |
| **YEC-8A** | Supercapacitor Activated Carbon | 7440-44-0 | >1800 | — | Bulk density >0.40 g/mL; Ash <0.5%; Moisture <5%; Aqueous ref.: 260 F/g | 100 g; 500 g | [Specs](https://electrodecarbon.com/products/yec-8a-activated-carbon) |
| **YEC-8B** | Supercapacitor Activated Carbon | 7440-44-0 | >1800 | — | Bulk density >0.43 g/mL; Ash <0.2%; Moisture <3%; D50 ~9 µm; Organic ref.: 140 F/g | 100 g; 500 g | [Specs](https://electrodecarbon.com/products/yec-8b-activated-carbon) |
| **CR2032 Case Kit (304 SS)** | Coin Cell Components | — | — | — | 4-piece 304 SS kit; 15.8×1.0 mm flat spacer; 15.4×1.1 mm conical spring | 100 sets | [Specs](https://electrodecarbon.com/products/cr2032-coin-cell-case-kit-304-stainless-steel) |

*(Note: Values reflect typical grade specifications and supplier reference data. For lot-specific analytical values, always refer to the batch Certificate of Analysis.)*

---

## 2. Practical Lab Selection & Formulation Notes

### Conductive Carbon Black (Slurry & Percolation)
* **Avoid 1:1 weight swaps into high-BET/high-DBP carbons.** Baseline Li-ion recipes often use 5–10 wt% Super P Li. Substituting Ketjenblack EC600JD (DBP 495 mL/100 g) or BP2000 (BET 1500 m²/g) at the same weight percentage typically causes severe NMP/PVDF slurry gelling and mud-cracking during drying. Start around **1–3 wt%** for high-structure grades, or blend 1–2 wt% EC600JD with Super P Li.
* **Pre-dry high-surface-area grades.** High-BET carbons adsorb atmospheric moisture rapidly, which accelerates PVDF gelation. Vacuum dry at 100–120 °C overnight before slurry mixing.
* **Account for binder demand.** Higher surface area consumes more binder per gram of carbon; if coatings delaminate during punching, adjust the binder-to-carbon ratio rather than only adding solvent.

### EDLC Activated Carbon (Electrolyte Matching)
* **Match the carbon grade to your target electrolyte.** In this dataset, **YEC-8A** is benchmarked for aqueous systems (260 F/g aqueous reference; also used in CDI), whereas **YEC-8B** is benchmarked for organic electrolytes (140 F/g organic reference; lower ash <0.2% and moisture <3% with D50 ~9 µm).
* **Do not compare aqueous and organic F/g values directly.** Reported aqueous 3-electrode capacitance and organic 2-electrode symmetric capacitance differ in ion size, cell configuration math, and voltage window (1.0 V vs. 2.7 V).
* **Control moisture strictly for organic cells.** Vacuum dry punched activated carbon electrodes at 110–120 °C for at least 12 hours and transfer directly into an argon glovebox to minimize self-discharge and gas generation.

---

## 3. References & Extended Guides

* **Technical Comparisons & Lab Guides:** Detailed grade comparisons (Super P Li vs. XC72 vs. BP2000 vs. EC600JD; YEC-8A vs. YEC-8B) and coin cell assembly notes are published on [Electrode Carbon Lab Notes](https://electrodecarbon.com/blogs/lab-notes).
* **Peer-Reviewed Literature Index:** Curated journal references organized by carbon grade and electrochemical test setup are maintained on the [Research References](https://electrodecarbon.com/pages/research-references) page.

---

*Maintained by [Electrode Carbon](https://electrodecarbon.com) as an open technical reference for battery and supercapacitor researchers.*
# Lab-Scale Battery & Supercapacitor Carbon Reference Data

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24899886.svg)](https://doi.org/10.5281/zenodo.24899886)

An open reference dataset of typical physical properties, formulation notes...
