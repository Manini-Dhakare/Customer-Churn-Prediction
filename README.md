# Customer-Churn-Prediction
Customer Churn Prediction using machine learning to identify customers likely to leave. The project covers data preprocessing, exploratory data analysis, feature engineering, model building, and evaluation using classification metrics. Built with Python, Pandas, NumPy, Matplotlib, Seaborn, and Scikit-learn.

## 📌 Project Overview
This project is a **Customer Churn Prediction** application that uses machine learning to predict whether a customer is likely to leave a service.

A **Gradient Boosting Classifier** is used to make predictions based on customer information. The trained model is saved as a `.pkl` file and integrated into a Python application.

## 🎯 Objective
The main objective of this project is to:

* Predict customer churn using machine learning.
* Identify customers who are likely to leave.
* Use customer-related features to generate predictions.
* Provide a simple application for making churn predictions.

## 🛠️ Technologies Used

* **Python**
* **Pandas**
* **NumPy**
* **Scikit-learn**
* **Gradient Boosting Classifier**
* **Pickle**
* **Streamlit / Python App**

## 📂 Project Structure

```text
Customer-Churn-Prediction/
│
├── app.py                    # Application for customer churn prediction
├── Churn_Modelling.csv       # Customer dataset
├── final_gb_classifier.pkl   # Trained Gradient Boosting model
└── README.md                 # Project documentation
```
## 📊 Dataset

The project uses `Churn_Modelling.csv`, which contains customer information used for predicting churn.
The dataset includes customer-related attributes such as:
* Credit Score
* Geography
* Gender
* Age
* Tenure
* Balance
* Number of Products
* Credit Card Status
* Active Membership Status
* Estimated Salary
* Churn status

## 🤖 Machine Learning Model

The project uses a **Gradient Boosting Classifier** for customer churn prediction.

The trained model is stored in:

```text
final_gb_classifier.pkl
```
The application loads this trained model and uses it to generate predictions for new customer information.

## 🚀 How to Run the Project

### 1. Clone the repository

```bash
git clone https://github.com/Manini-Dhakare/Customer-Churn-Prediction.git
```

### 2. Navigate to the project directory

```bash
cd Customer-Churn-Prediction
```

### 3. Install required libraries

```bash
pip install pandas numpy scikit-learn streamlit
```

### 4. Run the application

If `app.py` is a Streamlit application:

```bash
streamlit run app.py
```

If it is a normal Python application:

```bash
python app.py
```
## 🔮 Prediction

The application takes customer information as input and predicts whether the customer is likely to churn.
**Prediction:**

* `1` → Customer is likely to churn
* `0` → Customer is likely to stay

## 📈 Future Improvements

* Improve model accuracy through hyperparameter tuning.
* Compare multiple machine learning algorithms.
* Add data visualizations to the application.
* Deploy the application online.
* Add model performance metrics to the interface.

## 👩‍💻 Author
**Manini Dhakare**

---

⭐ If you find this project useful, consider giving the repository a star!
