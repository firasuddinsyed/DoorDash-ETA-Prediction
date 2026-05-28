# 🚗 DoorDash ETA Prediction

**Applied Machine Learning (BUAN 6341) — UT Dallas | Jan 2025 – May 2025**

Iterative ML pipeline to predict food delivery times on 197,428 DoorDash orders. Built across 3 preprocessing versions — from raw baseline to feature-engineered XGBoost — reducing average ETA error to under 8 minutes.

---

## 🎯 Results

| Version | Model | MAE | RMSE | R² |
|---------|-------|-----|------|----|
| Benchmark (raw) | XGBoost | 12.05 | 18 | 0.163 |
| V2 (outlier removal + PCA) | XGBoost | 10.21 | 12.85 | 0.211 |
| **V3 (feature engineering + tuning)** | **XGBoost** | **7.83** | **10.22** | **0.494** |

XGBoost cross-validation R²: **0.5015** — best generalization across all models.

---

## 🛠️ Tech Stack

`Python` `XGBoost` `scikit-learn` `Pandas` `NumPy` `Matplotlib` `Seaborn` `category_encoders`

---

## 📁 Repository Structure

```
DoorDash-ETA-Prediction/
│
├── V2.ipynb                    # Benchmark — baseline models on raw data
├── V3.ipynb                    # Version 2 — outlier removal + PCA
├── V3_2_-_final.ipynb          # Version 2 refined
├── Final_Version_3.ipynb       # Version 3 — feature engineering
├── Final_Version_4.ipynb       # Final model — hyperparameter tuning (best results)
│
├── doordash.csv                # Dataset — 197,428 orders × 16 features
├── doordash_report.pdf         # Full project report
├── Presentation.pptx           # Project presentation
│
├── requirements.txt
└── README.md
```

---

## 🔬 Approach

### Dataset
197,428 DoorDash orders with 16 features including order details, dasher availability, and estimated durations. Target variable: `delivery_duration_minutes = (actual_delivery_time - created_at) / 60`

### Iterative Preprocessing

**Benchmark** — Raw numeric features only. Linear, Ridge, Random Forest, XGBoost on unprocessed data. Established baseline R² ~0.21.

**Version 2** — Added IQR outlier removal and PCA dimensionality reduction (95% variance retained in ~5 components). RMSE dropped from ~47 to ~13 minutes after outlier removal.

**Version 3 (Final)** — Replaced PCA with domain-driven feature engineering:
- `avg_delivery_time` — average delivery duration per store-hour combination
- `dashers_per_order` — ratio of on-shift dashers to outstanding orders
- `avg_price` — average of min/max item price as an order complexity proxy
- `orderPlaced_to_home_location_time` — estimated total time from order placement to delivery

### Hyperparameter Tuning
Applied cross-validation tuning on Ridge, Random Forest, and XGBoost. XGBoost achieved test R² of 0.4938 and mean CV R² of 0.5015.

### Top Feature Importances (XGBoost)
1. `avg_delivery_time` — store-level performance signal
2. `dashers_per_order` — real-time delivery pressure
3. `orderPlaced_to_home_location_time` — end-to-end time estimate
4. `estimated_store_to_consumer_driving_duration`
5. `day_of_week`, `hour_of_day` — temporal patterns

---

## 🚀 Getting Started

```bash
git clone https://github.com/firasuddinsyed/DoorDash-ETA-Prediction
cd DoorDash-ETA-Prediction
pip install -r requirements.txt
jupyter notebook Final_Version_4.ipynb
```

---

## 📦 Requirements

```
xgboost
scikit-learn
pandas
numpy
matplotlib
seaborn
category_encoders
```

---

## 💡 Key Takeaways

- Feature engineering contributed more lift than model selection or hyperparameter tuning
- Naive null removal (V1) hurt performance — smart imputation (V3) retained data and boosted accuracy
- PCA reduced dimensionality but lowered interpretability without meaningful accuracy gains
- XGBoost's engineered feature importances directly inform operational decisions (dasher allocation, store SLAs)

---

## 🎓 Context

Group project for BUAN 6341 Applied Machine Learning at UT Dallas, taught by Prof. Ziyi Cao (Spring 2025).
