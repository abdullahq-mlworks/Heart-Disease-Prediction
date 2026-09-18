# 🫀 Heart Disease Prediction
This project uses the **UCI Heart Disease Dataset** to build a machine learning pipeline that predicts the presence of heart disease. The pipeline includes preprocessing, feature engineering, model training, evaluation, and model saving.

---

## 📊 Dataset 
- Source: UCI Heart Disease Dataset  
- Target variable: Heart Disease (0 = Absence, 1 = Presence)  
- Features: Age, Sex, Chest pain type, BP, Cholesterol, Max HR, ST depression, Vessels, Thallium, etc.  

---

## 📂 Project Structure
heart-disease-prediction/
- House Disease Prediction.ipynb
- heart-disease-model.pkl
- Heart_Disease_Prediction.csv
- requirements.txt
- README.md

---

## ⚙️ Pipeline Steps
1. **Preprocessing**
   - Handle missing values
   - Encode target (Absence → 0, Presence → 1)
   - Standardize features (`StandardScaler`)
2. **Feature Engineering**
- `age_feature`
- `bp_feature`
- `maxhr_featur`
- `chol_feature`
3. **Model Training**
   - Algorithm: Logistic Regression
   - Trained using scikit-learn `Pipeline`
4. **Evaluation**
   - Accuracy: ~92%
   - ROC-AUC: ~0.91
   - Metrics: Precision, Recall, F1-Score
5. **Model Saving**
   - Trained pipeline saved with `joblib`
   - File: `heart-disease-model.pkl`

---

## 🚀 How to Run
1. Clone this repository:
   git clone https://github.com/abdullahq-mlworks/Heart-Disease-Prediction.git
   cd heart-disease-prediction
2. Install dependencies:
   pip install -r requirements.txt
3. Run the script:
   House Disease Prediction.ipynb
4. Load the trained model:
   import joblib
   model = joblib.load("heart_disease_model.pkl")
   y_pred = model.predict(X_test)

---

## 📈 Results
* Accuracy after feature engineering: **92.6%**
* ROC-AUC Score: **0.91**

Feature engineering improved performance compared to baseline Logistic Regression (90.7% accuracy).

---

## 🛠️ Tech Stack
* Python
* Pandas, NumPy
* Scikit-learn
* Matplotlib, Seaborn

---

## ✨ Future Improvements
* Try other ML models (Random Forest, XGBoost, SVM)
* Use Cross-Validation & Hyperparameter Tuning
* Deploy using Streamlit or Flask

---