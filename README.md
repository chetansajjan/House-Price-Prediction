# 🏠 California House Price Prediction using Machine Learning

## 📌 Project Overview

This project predicts the median house value of California houses using Machine Learning. It demonstrates an end-to-end machine learning workflow, including data preprocessing, model training, evaluation, and deployment with a Flask web application.

The project uses the California Housing dataset and implements a complete preprocessing pipeline with Scikit-learn before training a Random Forest Regression model.

---

## 🚀 Features

- Data preprocessing using Scikit-learn Pipeline
- Handling missing values with Median Imputation
- Feature Scaling using StandardScaler
- One-Hot Encoding for categorical features
- Stratified Train-Test Split based on income categories
- Model training using Random Forest Regressor
- Model persistence using Joblib
- Prediction on new input data
- User-friendly Flask web application

---

## 🛠️ Technologies Used

- Python
- Flask
- Pandas
- NumPy
- Scikit-learn
- Joblib
- HTML
- CSS

---

## 📊 Machine Learning Workflow

1. Load the California Housing dataset
2. Perform data preprocessing
3. Handle missing values
4. Scale numerical features
5. Encode categorical features
6. Split data using Stratified Sampling
7. Train multiple regression models
8. Evaluate model performance using Cross Validation
9. Select the best-performing model
10. Save the trained model and preprocessing pipeline
11. Predict house prices for new input data

---

## 🤖 Models Evaluated

The following regression models were trained and evaluated:

- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor

After comparing the models using Cross Validation and RMSE, the **Random Forest Regressor** achieved the best performance and was selected as the final model.

---

## 📈 Model Evaluation

The project uses:

- Root Mean Squared Error (RMSE)
- Cross Validation

These evaluation metrics help ensure that the model generalizes well to unseen data.

---

## 📂 Project Structure

```text
House-Price-Prediction/
│
├── app.py
├── train_model.py
├── model.pkl
├── pipeline.pkl
├── housing.csv
├── requirements.txt
├── README.md
│
└── templates/
    └── index.html
```

---

## ▶️ How to Run the Project

### Clone the repository

```bash
git clone https://github.com/chetansajjan/House-Price-Prediction.git
```

### Install dependencies

```bash
pip install -r requirements.txt
```

### Train the model

```bash
python mai..py
```

### Run the Flask application

```bash
python app.py
```

Open your browser and visit:

```
http://127.0.0.1:5000
```

---

## 📌 Project Highlights

- Built an end-to-end Machine Learning pipeline.
- Implemented automated preprocessing using Scikit-learn Pipelines.
- Used Stratified Sampling for balanced train-test splitting.
- Compared multiple regression algorithms.
- Selected Random Forest based on performance.
- Saved the trained model using Joblib.
- Developed a Flask web application for real-time predictions.

---

## 📷 Application Screenshots

### Home Page

![Home Page](screenshots/home.png)

### Input Form

![Input Form](screenshots/input.png)

### Prediction Result

![Prediction Result](screenshots/prediction.png)

## 🎯 Future Improvements

- Hyperparameter tuning using GridSearchCV
- Model deployment on Render or AWS
- Interactive data visualization dashboard
- REST API integration
- Docker containerization

---

## 👨‍💻 Author

**Chetan Sajjan**

Aspiring Data Scientist | Python | Machine Learning | SQL | Flask | SAP Business One

---

⭐ If you found this project useful, consider giving it a star on GitHub.