# Pan-Cancer Immunotherapy Response Prediction

Predicting response to immune checkpoint inhibitors (ICI) across multiple
cancer types using **only low-cost, clinically available data** — clinical
features and standard mutation panels. No RNA-seq, no imaging, no multi-omics.

---

## Tags / Topics

```
machine-learning · oncology · immunotherapy · pan-cancer ·
clinical-prediction · precision-medicine · healthcare-ai · biomarkers
```

---

## Motivation

Only 20–40% of patients respond to immunotherapy, yet the current FDA
standard biomarker (PD-L1) is weak (C-index ≈ 0.58). Each ineffective
treatment costs $150,000–200,000 and exposes patients to unnecessary
toxicity. There is a clear need for better, affordable, and accessible
response prediction.

---

## What Makes This Different

- **Affordable inputs only**: clinical data + standard mutation panels
  (e.g., MSK-IMPACT), which are far more accessible than the RNA-seq or
  multi-omics data used by existing pan-cancer models.
- **Pan-cancer**: a single model that generalizes across multiple cancer
  types, rather than one model per cancer.
- **Beats the standard**: aims to outperform PD-L1 alone as a predictive
  biomarker.

---

## Goal

Build a generalizable, low-cost ML model for ICI response prediction that
works across cancer types and could be deployed in resource-limited settings.

---

## Approach

| Phase | Description |
|-------|-------------|
| 1. Data | Collect and harmonize multi-cancer ICI cohorts |
| 2. EDA | Analyze response rates and features per cancer type |
| 3. Baseline | Single-cancer models + PD-L1 baseline for comparison |
| 4. Pan-cancer model | One unified model across all cancer types |
| 5. Transfer learning | Leverage data-rich cancers to help data-poor ones |
| 6. Validation | Compare against PD-L1, external validation |

---

## Inputs Used (Low-Cost Only)

**Included:**
- Clinical features (age, sex, stage, ECOG performance status, treatment history)
- Standard mutation panel data (TMB, common gene mutations)
- PD-L1 expression (when available, for baseline comparison)
- MSI status (when available)

**Deliberately excluded (to keep it affordable):**
- RNA-seq / gene expression
- Single-cell data
- Whole Slide Images (WSI)
- CT / radiology images
- Multi-omics

---

## Success Criteria

- **Quantitative**: AUC better than PD-L1 alone (> 0.65 in external validation)
- **Scientific**: demonstrate that low-cost data + pan-cancer modeling is sufficient
- **Practical**: a usable tool applicable across multiple cancer types

---

## Status

Work in progress — currently identifying suitable public datasets with
immunotherapy response labels across multiple cancer types.

---

## License

MIT
