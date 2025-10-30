# SSP — Spin and Shape (corrected) Phase Curves

This repository provides asteroid phase-curve catalogs derived from ATLAS data, corrected for rotational and geometrical effects using precomputed spin-and-shape models.  
The project delivers phase-function parameters (`H,G1,G2`, `H,G12`, and `H,G12*`) separately for the **orange** and **cyan** filters and for three different shape models:  
1. Model 1 — Cellinoid  
2. Model 2 — Convex1  
3. Model 3 — Convex2  

Each model and filter combination includes a catalog of fitted parameters and uncertainties, derived using:
- **Least Squares (LS)** for `H,G1,G2`  
- **Nelder–Mead (NM)** optimization for `H,G12` and `H,G12*`

In total, 18 CSV files are provided:  
6 for `H,G1,G2`, 6 for `H,G12`, and 6 for `H,G12*`.

---

## 📊 Columns

### `H,G1,G2` catalogs
`id`, `H`, `H_error`, `G1`, `unc_G1`, `G2`, `unc_G2`, `BIC`, `wRes`, `RMS`

### `H,G12` and `H,G12*` catalogs
`id`, `H`, `H_error`, `G12`, `unc_G12`

---

## 🔗 Related Resources
- OSF project: [https://osf.io/7hn2d](https://osf.io/7hn2d) — The derived asteroid phase-curve catalogs (`H,G1,G2`, `H,G12`, and `H,G12*`) for orange and cyan filters can be downloaded from this page.  
- *Soon link to our article*  

---

## 🪐 Citation
If you use this dataset or methodology, please cite:  
> Colazo, M. (2025, October 30). Asteroid phase curve modeling with empirical correction for shape and viewing geometry. https://doi.org/10.17605/OSF.IO/7HN2D
When available, please also cite the corresponding article:  
> *Soon: citation of our article*

---

## 🧾 Notes
- The method normalizes sparse photometric data to a pole-on geometry, enabling consistent phase-curve fitting across apparitions.  
- The new numerical constraints ensure physically meaningful solutions, maintaining monotonic magnitude behavior and realistic slope ranges.  
- The SSP catalogs cover more than 25,000 asteroids observed by ATLAS.

