# ⚡ Week-2 — Electric Vehicle Range Prediction (EVSpecBot)

### 📅 AICTE Internship – Week 2 Project  
**Student:** Gayathri  
**Dataset:** [Electric Vehicle Specifications Dataset 2025](https://www.kaggle.com/datasets/urvishahir/electric-vehicle-specifications-dataset-2025)

---

## 🎯 Project Objective
The objective of this project is to **predict the driving range (in km)** of electric vehicles using machine-learning regression models.  
The cleaned dataset generated in Week-1 was used to train and evaluate multiple ML algorithms.

---

## 🧩 Tasks Performed

1. **Data Loading**  
   - Loaded the cleaned dataset `electric_vehicles_spec_2025_cleaned.csv`.

2. **Data Preprocessing**  
   - Encoded categorical variables such as `brand` and `manufacturer`.  
   - Scaled numeric columns using `StandardScaler`.  
   - Split the dataset into 80% training and 20% testing data.

3. **Model Development**  
   The following regression models were trained and compared:
   - Linear Regression  
   - Decision Tree Regressor  
   - Random Forest Regressor  
   - Support Vector Regressor (SVR)

4. **Model Evaluation**  
   Performance was evaluated using:
   - Mean Absolute Error (MAE)  
   - Mean Squared Error (MSE)  
   - Root Mean Squared Error (RMSE)  
   - R² Score

5. **Model Comparison**  
   A comparison chart (`model_comparison_rmse.png`) was generated to visualize RMSE values across models.

6. **Model Saving**  
   - The best-performing model was saved as `best_ev_model.pkl` using **Joblib**.

---

## 📊 Results Summary

| Model | MAE | RMSE | R² Score |
|--------|------|------|----------|
| **Linear Regression** | **12.292** | **15.787** | **0.976** |
| Decision Tree | 15.677 | 23.043 | 0.950 |
| Random Forest | 14.574 | 20.120 | 0.962 |
| SVR | 70.033 | 83.800 | 0.336 |

✅ **Best Model:** Linear Regression  
✅ **Best Model File:** `best_ev_model.pkl`

---

## 🧠 Key Learnings
- Implemented and compared multiple regression algorithms.  
- Learned to preprocess data using encoding and scaling pipelines.  
- Evaluated model performance using standard regression metrics.  
- Saved the trained model for reuse in deployment (Week-3).

---

## 🧰 Tools & Libraries Used
- Python  
- Pandas, NumPy  
- scikit-learn  
- Matplotlib, Seaborn  
- Joblib  

---

## 🚀 How to Run

1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

2. Open `week2_ML_model.ipynb` in **VS Code** or **Jupyter Notebook**.

3. Run all cells sequentially.

4. After execution:
   - A chart `model_comparison_rmse.png` will be created.  
   - The best model will be saved as `best_ev_model.pkl`.

---

## 📂 Folder Structure

```
Week-2-EVSpecBot/
│
├── week2_ML_model.ipynb
├── electric_vehicles_spec_2025_cleaned.csv
├── requirements.txt
├── best_ev_model.pkl
└── README.md
```

---

## ✅ Status
All machine-learning models trained and evaluated successfully.  
**Linear Regression** achieved the best performance with **R² = 0.976**.  
The model has been saved for future deployment in Week-3.
