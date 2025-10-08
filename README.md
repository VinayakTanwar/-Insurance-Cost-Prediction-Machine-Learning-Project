#  Insurance Cost Prediction — Machine Learning Project

##  Overview
This project aims to **predict medical insurance costs** based on personal and lifestyle factors such as age, BMI, smoking habits, gender, and region.  
It demonstrates a complete **end-to-end data science workflow**, including data preprocessing, exploratory data analysis (EDA), model training, and performance evaluation.

Achieved an **R² score of 0.78** using **Linear Regression**, indicating that the model explains around 78% of the variance in medical charges — a strong result for a first-level regression model.

---


---

## 🧾 Dataset Description
- **Source:** Public Insurance Dataset (commonly used in ML tutorials)  
- **Rows:** 1338  
- **Columns:** 7  

| Feature | Description | Type |
|----------|--------------|------|
| `age` | Age of the person | Numerical |
| `sex` | Gender of the person | Categorical |
| `bmi` | Body Mass Index | Numerical |
| `children` | Number of children covered by insurance | Numerical |
| `smoker` | Whether the person is a smoker (`yes`/`no`) | Categorical |
| `region` | Residential region (`northeast`, `northwest`, `southeast`, `southwest`) | Categorical |
| `charges` | Individual medical costs billed by health insurance | Target |

---

## ⚙️ Technologies Used
- **Python 3**
- **NumPy** – numerical computing  
- **Pandas** – data cleaning and manipulation  
- **Matplotlib / Seaborn** – data visualization  
- **Scikit-learn** – machine learning modeling and metrics  

---

## 🔬 Exploratory Data Analysis (EDA)
Key insights discovered during EDA:
- **Smokers** have significantly higher insurance costs.  
- **BMI** and **charges** show a strong positive correlation.  
- **Age** positively influences cost — older people pay higher premiums.  
- **Gender** and **region** have relatively weaker effects.

---

## 🧠 Model Development
### Model Used
- **Linear Regression** (Baseline model)

### Preprocessing Steps
1. Encoded categorical features using `.map()` and `pd.get_dummies()`.  
2. Applied **StandardScaler** for numerical feature normalization.  
3. Split data into **80% training** and **20% testing** using `train_test_split()`.  
4. Trained and evaluated the Linear Regression model.  

---

## 📈 Model Performance
| Metric | Score |
|---------|--------|
| **R² Score** | 0.78 |
| **Mean Absolute Error (MAE)** | 4205.37 |
| **Root Mean Squared Error (RMSE)** | 6061.28 |

Interpretation:  
The model explains ~78% of the variation in medical charges.  
Error metrics are reasonable for a linear model on real-world data.

---

## 🚀 Future Improvements
To enhance the model further:
- Introduce **Polynomial Regression** to capture non-linear effects.  
- Apply **Ridge** and **Lasso Regression** for regularization.  
- Experiment with **Random Forest** and **XGBoost** for better accuracy.  
- Optimize hyperparameters using **GridSearchCV**.  
- Log-transform the target variable to handle skewness.

---

## 🧩 How to Run the Project
1. **Clone the repository**
   ```bash
   git clone https://github.com/YOUR-USERNAME/insurance-cost-prediction.git
   cd insurance-cost-prediction


## ⭐ Acknowledgements
This project was created as part of my Data Science learning journey.
