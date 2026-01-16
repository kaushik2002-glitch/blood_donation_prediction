# blood_donation_prediction

## 📌 Overview
This project predicts whether a person will donate blood in March 2007 based on their donation history.  
The dataset is imbalanced, so **SMOTE** was used to handle class imbalance.

---

## 🎯 Objectives
- Perform exploratory data analysis (EDA) on the blood donation dataset.  
- Build machine learning models to identify potential repeat donors.

---

## 📂 Dataset Information
**Columns:**  
- `Months since Last Donation` → Time since last donation  
- `Number of Donations` → Total donations made  
- `Total Volume Donated (c.c.)` → Total blood volume donated  
- `Months since First Donation` → Time since first donation  
- `Made Donation in March 2007` → Target label (1 = Donated, 0 = Not Donated)

**Dataset Size:** 576 samples, 5 columns  
**Class Distribution:** 438 non-donors, 138 donors (imbalanced)

---

## 🔍 Exploratory Data Analysis (EDA)
- Most donors have fewer donations  
- Recent donations increase likelihood of donating again  
- Dataset imbalance handled using **SMOTE**  
- Visualizations include:  
  - Distribution plots  
  - Correlation heatmap  
  - Class balance before & after SMOTE

---

## ⚙️ Methods

### Data Preprocessing
- Dropped unnecessary columns  
- Train-test split with stratification  
- Applied SMOTE to balance the training data

### Models Applied
- Logistic Regression  
- Decision Tree  
- Random Forest  
- K-Nearest Neighbors (KNN)  
- Gradient Boosting

### Evaluation Metrics
- Accuracy, Precision, Recall, F1-score  
- ROC-AUC, PR-AUC  
- Confusion Matrix

---

## 📊 Results
- **Best model:** Threshold-tuned Logistic Regression  
  - Accuracy: ~76%  
  - F1-score (donors): ~0.52  
  - Recall (donors): ~54%  
- Random Forest & Gradient Boosting performed moderately well  
- Limitation: Few features and class imbalance affect accuracy

---

## ✅ Conclusion
- Threshold-tuned Logistic Regression is currently the best model  
- Accuracy alone is not meaningful → focus on **recall/F1 for donors**  
- Adding more features (age, health data, demographics, campaigns) can improve performance

---

## 🚀 Future Work
- Collect additional features for better predictions  
- Experiment with advanced methods: XGBoost, LightGBM, Ensemble Learning  
- Deploy model with **Flask** or **Streamlit** for donor campaign targeting

---

## 📦 Requirements
- Python 3.x  
- pandas, numpy  
- scikit-learn  
- imbalanced-learn  
- matplotlib, seaborn

**Install dependencies:**
```bash
pip install -r requirements.txt
