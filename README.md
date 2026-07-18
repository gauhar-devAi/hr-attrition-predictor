# 🏢 HR Employee Attrition Risk Predictor

> End-to-end Machine Learning solution to predict which employees are at risk of leaving — before they do.

## 🔗 Live Demo
**[👉 Try the Live App Here](your-streamlit-url-here)**
*(Replace with your actual Streamlit URL after deployment)*

---

## 📊 Key Findings (SQL Analysis)
- **Overall attrition rate:** 16.1% across 1,470 employees
- **Overtime risk:** Overtime workers leave at **30.5%** vs **10.4%** for non-overtime — **2.9x higher risk**
- **Highest risk department:** Sales at **20.6%** attrition
- **Age group:** Employees aged 20-30 show **24.4%** attrition — highest of all groups
- **Travel impact:** Frequent travelers leave at **24.9%** vs 8% for non-travelers

---

## 🤖 ML Model Performance
| Metric | Value |
|--------|-------|
| Algorithm | Random Forest Classifier |
| Optimization | GridSearchCV (5-Fold CV) |
| Best AUC Score | **0.7957** |
| Training Data | 1,176 employees |
| Test Data | 294 employees |

---

## 💡 Executive Recommendations
1. **Cap Overtime** — Overtime workers leave at 30.5% rate. Implement
