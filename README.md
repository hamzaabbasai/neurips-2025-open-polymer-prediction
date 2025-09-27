# NeurIPS — Open Polymer Prediction 2025  
[Competition page](https://www.kaggle.com/competitions/neurips-open-polymer-prediction-2025)

Predicting polymer properties with machine learning to accelerate sustainable materials research.

## 🌍 Competition Overview
Polymers are the essential building blocks of our world, from the DNA in our bodies to the plastics we use every day. They drive innovation in medicine, electronics, and sustainability. The search for the next generation of eco-friendly, high-performance materials is on — but discovery has been slowed by a lack of large, accessible datasets.

**Open Polymer Prediction 2025** introduced a **large-scale open dataset (10× bigger than any before)**, with ground truth labels derived from multiple molecular dynamics simulations.  
The mission: **predict a polymer’s real-world performance directly from its SMILES string**.  

Participants forecasted **five key metrics** that define polymer behavior:  
- **Tg** — Glass transition temperature  
- **FFV** — Fractional Free Volume  
- **Tc** — Thermal conductivity  
- **Density** — Mass per unit volume  
- **Rg** — Radius of gyration  

---

## 🔧 My Solution
I built an end-to-end pipeline combining **chemistry features** and **stacked models**:
- **Features:** RDKit descriptors + Morgan (ECFP) fingerprints (2048 bits, r=3)  
- **Feature selection:** per-target top-K (mutual information)  
- **Models:** Gradient Boosting Regressor + Ridge (+ SVR for Tg)  
- **Stacker:** LightGBM trained on base model predictions  
- **CV:** 5-fold KFold with OOF (out-of-fold) evaluation  
- **Post-processing:** safe clipping of predictions per target (e.g., FFV ∈ [0,1])  

---

## 📊 Results

### FFV binary classification proxy (≥ median)
- **F1:** 0.9238  
- **Precision:** 0.9177  
- **Recall:** 0.9300  
- **Accuracy:** 0.9233  

### Out-of-fold regression metrics (per target)

| Target  | n    | MAE     | RMSE    | R²      | Pearson | Spearman |
|--------:|-----:|--------:|--------:|--------:|--------:|---------:|
| Tg      |  425 | 44.0970 | 60.2966 | 0.6423  | 0.8040  | 0.8071   |
| FFV     | 7030 | 0.005647| 0.011434| 0.8509  | 0.9231  | 0.9618   |
| Tc      |  737 | 0.024994| 0.035374| 0.8437  | 0.9190  | 0.9281   |
| Density |  613 | 0.044197| 0.074727| 0.7383  | 0.8597  | 0.9191   |
| Rg      |  614 | 1.335182| 1.935220| 0.8234  | 0.9078  | 0.9204   |
| **Mean**| 9419 | **9.1014** | **12.4707** | **0.7797** | **0.8827** | **0.9073** |

---

## 🏆 Key Achievements
- Achieved **strong predictive performance** with R² ≈ 0.85 on FFV/Tc and ≈ 0.82 on Rg.  
- High discriminability of FFV: **F1 ≈ 0.924** for binary split (≥ median).  
- Correlation with ground truth: **Pearson ≈ 0.88, Spearman ≈ 0.91** (averaged across targets).  




---

## 🚀 How to Reproduce
1. Download the Kaggle dataset (`train.csv`, `test.csv`, `sample_submission.csv`).  
2. Install RDKit (wheel provided on Kaggle or your environment).  
3. Run `Open_Polymer_2025_final.ipynb`.  
4. Figures are saved in `figs/` and predictions in `submission.csv`.  

---

## 📌 Repo Structure
```
.
├─ Open_Polymer_2025_final.ipynb
├─ README.md
├─ figs/                  
└─ submission.csv         # generated after run
```

---

**License:** Apache 2.0 

**Disclaimer:** Competition rules apply — don’t share private test labels or unreleased code.