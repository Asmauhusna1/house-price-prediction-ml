🏠 House Price Prediction Using Machine Learning Algorithms

This project predicts house prices using multiple regression models. It is part of the EjazTech.AI From Zero to Hero (Cohort 2) AI Mentorship Program, Phase 4 (Hands-On Projects).

---

📁 Project Overview
The goal of this project is to predict house sale prices based on several housing features (like square footage, number of bedrooms, bathrooms, etc.).  
Multiple regression models were implemented and compared to identify which algorithm performs best.

---

🧠 Models Implemented
The following models were used:
1. Linear Regression**
2. Decision Tree Regressor
3. Random Forest Regressor
4. XGBoost Regressor
5. Neural Network (Deep Learning)

---

📊 Model Performance

| Model | Mean Squared Error (MSE) | Mean Absolute Error (MAE) | R² Score |
| Linear Regression | 52,347,352,067.24 | 143,301.91 | 0.6541 |
| Decision Tree | 61,525,304,668.73 | 137,938.85 | 0.5935 |
| Random Forest | 44,769,280,459.22 | 121,235.35 | 0.7042 |
| XGBoost | 42,858,821,825.21 | 121,315.43 | 0.7168 |
| Neural Network | 41,342,996,052.90 | 129,393.94 | 0.7268|

✅ Best Model:Neural Network (R² = 0.7268)


🧩 Technologies Used
- Python 🐍  
- Pandas, NumPy (for data manipulation)  
- Matplotlib, Seaborn (for data visualization)  
- Scikit-Learn (for traditional ML models)  
- XGBoost  
- TensorFlow / Keras (for Neural Network)


🚀 Key Steps
1. Data Preprocessing: 
   - Checked for missing values  
   - Encoded categorical variables  
   - Scaled features using StandardScaler  

2. Model Training: 
   - Trained and evaluated all models on training/test split  

3. Evaluation: 
   - Compared models using MSE, MAE, and R² metrics  

4. Result Visualization:  
   - Plotted prediction comparisons and error metrics  

 🧾 Author
Asma’u Bala Usman  
AI & Machine Learning Enthusiast | EjazTech.AI Cohort 2  
  



🏁 Conclusion
This project demonstrates how different regression models perform on the same dataset.  
The Neural Networkachieved the highest accuracy, showing the potential of deep learning for complex, nonlinear relationships in housing data.

