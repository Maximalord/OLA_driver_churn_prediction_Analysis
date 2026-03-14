# OLA Driver Attrition Prediction

## 📋 Overview
Predict driver churn for OLA using demographics, performance, and tenure data to enable proactive retention.

## 🎯 Business Goal
Reduce driver churn → lower acquisition costs, better fleet utilization

## 📊 Dataset
- **Source**: OLA driver data (19k monthly records → 2.3k drivers)
- **Features**: Age, Gender, City, Education, Grade, Income, Ratings, Business Value
- **Target**: Whether driver left (1) or stayed (0)

## 🛠️ Tech Stack
Python • pandas • scikit-learn • imbalanced-learn • matplotlib/seaborn

## 🔄 Workflow
1. **Data Prep**: Clean, impute missing, create target
2. **Aggregation**: One row per driver with first/last/mean/std features
3. **EDA**: Analyze distributions and churn patterns
4. **Feature Engineering**: Tenure, rating/income change, normalized metrics
5. **Modeling**: Bagging (baseline) vs HistGradientBoosting (advanced)
6. **Evaluation**: ROC AUC, recall, precision, decile analysis

## 📈 Results
| Model | ROC AUC | Recall | Precision |
|-------|---------|--------|-----------|
| Bagging | 0.925 | - | - |
| Boosting | **0.937** | **96%** | **90%** |

- **Top 10% risk drivers**: 3-4x higher churn than average
- **Targeting top 30%**: Captures ~80% of all churn

## 💡 Key Risk Factors
1. **Low average income** → Financial stress
2. **Declining ratings** → Performance issues
3. **Short tenure** → Early exit risk
4. **Negative income growth** → Deteriorating earnings

## 🚦 Recommendations

| Risk Level | Criteria | Action |
|------------|----------|--------|
| 🔴 Critical | Top 10% | Personal outreach, retention offers |
| 🟡 High | Next 20% | Monitor, preventive offers |
| 🟢 Low | Bottom 70% | Regular engagement |

## 🚀 Next Steps
- Deploy model as monthly scoring service
- A/B test interventions
- Retrain quarterly with new data

## 📁 Setup
```bash
pip install pandas numpy matplotlib seaborn scikit-learn imbalanced-learn
jupyter notebook OLA_Driver_Attrition.ipynb
