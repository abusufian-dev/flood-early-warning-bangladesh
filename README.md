# 🌊 Bangladesh Flood Early Warning System

![Python](https://img.shields.io/badge/Python-3.12-blue)
![Accuracy](https://img.shields.io/badge/Accuracy-88.70%25-brightgreen)
![Data](https://img.shields.io/badge/Data-CHIRPS%202015--2023-orange)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

## 📌 Overview

This project builds a Flood Early Warning System for Bangladesh
using 9 years of satellite-based rainfall data (CHIRPS) and
machine learning to predict flood risk with 88.70% accuracy.

**Key Result: 100% flood probability correctly detected for July 2017**
(Bangladesh's worst flood year with 2757mm annual rainfall)

---

## 🔬 Key Research Findings

| Metric | Value |
|---|---|
| Model Accuracy | 88.70% |
| Cross-validation Score | 88.70% ± 3.72% |
| Training Data | 108 months (2015-2023) |
| Flood Events Detected | 15 major flood months |
| Worst Flood Year | 2017 (2757mm annual rainfall) |

### Most Important Predictors
| Feature | Importance |
|---|---|
| Current Month Rainfall | 0.477 (most important) |
| 3-Month Average | 0.333 |
| Last Month Rainfall | 0.153 |

> July 2017 correctly predicted as 100% flood risk —
> matching Bangladesh's worst recorded flood in recent history.

---

## 🗺️ Visualizations

### Rainfall Analysis (2015-2023)
![Rainfall Analysis](rainfall_analysis.png)

### Model Performance
![Model Results](flood_warning_model.png)

---

## 🔬 Methodology

### Data Sources
- **CHIRPS Daily** — Climate Hazards Rainfall data (1981-present)
- **Known flood events** — 2017, 2019, 2020 major floods

### ML Pipeline
1. Monthly rainfall aggregation via Google Earth Engine
2. Lag features (1-month, 2-month, 3-month rolling average)
3. Random Forest + Gradient Boosting comparison
4. 5-fold cross validation

### How to Use
```python
predict_flood_risk(
    current_rain=500,
    last_month_rain=400,
    two_months_ago=200,
    month=7
)
# Output: 🔴 HIGH FLOOD RISK — 85% probability
```

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Google Earth Engine | CHIRPS rainfall data |
| Python 3.12 | ML pipeline |
| scikit-learn | Random Forest + Gradient Boosting |
| matplotlib | Visualization |
| pandas + numpy | Data processing |

---

## 📂 Project Structure
```
flood-early-warning-bangladesh/
│
├── 05-river-erosion-flood-warning-bangladesh.ipynb
├── rainfall_analysis.png
├── flood_warning_model.png
├── README.md
└── .gitignore
```

## 🚀 How to Run

1. Open Google Colab
2. Run the notebook
3. Authenticate Google Earth Engine
4. Run all cells in order

---

## 👨‍🔬 Researcher

**Abu Sufian**
Class 11 | Tongi Govt. College, Gazipur, Bangladesh
Focus: AI Engineering & Environmental Research
GitHub: [@abusufian-dev](https://github.com/abusufian-dev)

---

## 🎯 Research Portfolio

| # | Project | Status |
|---|---|---|
| 1 | Water Quality ML | ✅ Done |
| 2 | Remote Sensing & AI | ✅ Done |
| 3 | Flood-Prone Zone Prediction | ✅ Done |
| 4 | Flood Risk Checker App | ✅ Live |
| 5 | Flood Early Warning System (This) | ✅ Done |# 🌊 Bangladesh Flood Early Warning System

![Python](https://img.shields.io/badge/Python-3.12-blue)
![Accuracy](https://img.shields.io/badge/Accuracy-88.70%25-brightgreen)
![Data](https://img.shields.io/badge/Data-CHIRPS%202015--2023-orange)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

## 📌 Overview

This project builds a Flood Early Warning System for Bangladesh
using 9 years of satellite-based rainfall data (CHIRPS) and
machine learning to predict flood risk with 88.70% accuracy.

**Key Result: 100% flood probability correctly detected for July 2017**
(Bangladesh's worst flood year with 2757mm annual rainfall)

---

## 🔬 Key Research Findings

| Metric | Value |
|---|---|
| Model Accuracy | 88.70% |
| Cross-validation Score | 88.70% ± 3.72% |
| Training Data | 108 months (2015-2023) |
| Flood Events Detected | 15 major flood months |
| Worst Flood Year | 2017 (2757mm annual rainfall) |

### Most Important Predictors
| Feature | Importance |
|---|---|
| Current Month Rainfall | 0.477 (most important) |
| 3-Month Average | 0.333 |
| Last Month Rainfall | 0.153 |

> July 2017 correctly predicted as 100% flood risk —
> matching Bangladesh's worst recorded flood in recent history.

---

## 🗺️ Visualizations

### Rainfall Analysis (2015-2023)
![Rainfall Analysis](rainfall_analysis.png)

### Model Performance
![Model Results](flood_warning_model.png)

---

## 🔬 Methodology

### Data Sources
- **CHIRPS Daily** — Climate Hazards Rainfall data (1981-present)
- **Known flood events** — 2017, 2019, 2020 major floods

### ML Pipeline
1. Monthly rainfall aggregation via Google Earth Engine
2. Lag features (1-month, 2-month, 3-month rolling average)
3. Random Forest + Gradient Boosting comparison
4. 5-fold cross validation

### How to Use
```python
predict_flood_risk(
    current_rain=500,
    last_month_rain=400,
    two_months_ago=200,
    month=7
)
# Output: 🔴 HIGH FLOOD RISK — 85% probability
```

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Google Earth Engine | CHIRPS rainfall data |
| Python 3.12 | ML pipeline |
| scikit-learn | Random Forest + Gradient Boosting |
| matplotlib | Visualization |
| pandas + numpy | Data processing |

---

## 📂 Project Structure
```
flood-early-warning-bangladesh/
│
├── 05-river-erosion-flood-warning-bangladesh.ipynb
├── rainfall_analysis.png
├── flood_warning_model.png
├── README.md
└── .gitignore
```

## 🚀 How to Run

1. Open Google Colab
2. Run the notebook
3. Authenticate Google Earth Engine
4. Run all cells in order

---

## 👨‍🔬 Researcher

**Abu Sufian**
Class 11 | Tongi Govt. College, Gazipur, Bangladesh
Focus: AI Engineering & Environmental Research
GitHub: [@abusufian-dev](https://github.com/abusufian-dev)

---

## 🎯 Research Portfolio

| # | Project | Status |
|---|---|---|
| 1 | Water Quality ML | ✅ Done |
| 2 | Remote Sensing & AI | ✅ Done |
| 3 | Flood-Prone Zone Prediction | ✅ Done |
| 4 | Flood Risk Checker App | ✅ Live |
| 5 | Flood Early Warning System (This) | ✅ Done |
