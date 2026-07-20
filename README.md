# 🚗 Lagos Traffic Congestion Predictor (Brief AI-16)
**Fellow:** Okedara Ayobami  
**Cohort:** AI & Machine Learning NextGen Cohort  
**Track:** AI/ML Capstone Project  

---

## 📌 Problem Context
Lagos commuters lose hundreds of hours annually to unpredictable traffic gridlock, exacerbated by peak-hour rush flows and flash flooding. Existing mapping platforms provide real-time updates but lack predictive modeling tailored to localized environmental triggers like rain intensity and day-of-week patterns.

## 🎯 Solution Architecture
This MVP uses a **Random Forest Classifier** wrapped in a `scikit-learn` pipeline to forecast traffic severity levels (`Low`, `Medium`, `Heavy`, `Severe`) across 5 major Lagos transit corridors based on temporal and environmental inputs.

### Core Features
- **Data Engineering:** Incorporates localized Lagos variables (e.g., "The Friday Effect", flash flooding thresholds > 15mm/h, peak rush hour windows).
- **Scikit-Learn Pipeline:** Uses `OneHotEncoder` and `StandardScaler` for categorical and numerical features.
- **Predictive Engine:** Classifies traffic conditions with **73% accuracy** and generates real-time commuter advisory logic.
- **Visual Analytics:** Generates 24-hour route trend graphs comparing clear vs. rainy conditions.

---

## 📊 Model Evaluation
- **Overall Accuracy:** 73%
- **Severe Gridlock Precision:** 82%
- **Metrics Breakdown:** Evaluated via Classification Report and Confusion Matrix.

---

## 🛠️ How to Run
1. Clone repository and install dependencies: `pip install pandas scikit-learn matplotlib seaborn`
2. Open and run `Lagos_Traffic_Predictor.ipynb` in Google Colab or Jupyter Notebook.
3. Use the `predict_lagos_traffic()` function to run custom inferences.
