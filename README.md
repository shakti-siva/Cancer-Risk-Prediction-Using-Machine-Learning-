# Cancer Risk Prediction Using Machine Learning

## 📌 Project Overview

This project develops a machine learning-based system to estimate cancer risk using patient-related features such as age, gender, BMI, smoking habits, genetic risk, physical activity, alcohol intake, and cancer history.

Multiple machine learning algorithms are implemented and evaluated to identify a suitable prediction model. An interactive interface built using Python's `ipywidgets` allows users to enter feature values and view the model's prediction.

**Note:** This project is for educational purposes only and is not intended to provide medical diagnosis or replace professional medical advice.

## 🎯 Objectives

- Develop a machine learning model for cancer risk prediction.
- Compare the performance of multiple classification algorithms.
- Address class imbalance using SMOTE.
- Evaluate models using standard classification metrics.
- Build an interactive prediction interface.

## 📊 Dataset

The project uses `The_Cancer_data_1500_V2.csv`.

The dataset contains the following input features:

- Age
- Gender
- BMI
- Smoking
- Genetic Risk
- Physical Activity
- Alcohol Intake
- Cancer History

**Target variable:** `Diagnosis`

The notebook uses the first 1,200 records from the dataset.

## 🛠️ Technologies Used

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- XGBoost
- LightGBM
- CatBoost
- Imbalanced-learn (SMOTE)
- Jupyter Notebook / Google Colab
- ipywidgets

## 🤖 Machine Learning Algorithms

The following nine classification algorithms are implemented:

1. Logistic Regression
2. K-Nearest Neighbors (KNN)
3. Support Vector Machine (SVM)
4. Decision Tree
5. Random Forest
6. Gradient Boosting
7. XGBoost
8. LightGBM
9. CatBoost

## ⚙️ Methodology

1. **Data Loading:** Load the cancer dataset using Pandas.
2. **Exploratory Data Analysis:** Examine data types, missing values, duplicates, outliers, and feature distributions.
3. **Data Preprocessing:** Separate input features and target variable, split the data into training and testing sets, and apply feature scaling.
4. **Class Balancing:** Apply SMOTE to the training data to address class imbalance.
5. **Model Training:** Train and compare nine machine learning classification algorithms.
6. **Model Evaluation:** Evaluate performance using accuracy, precision, recall, F1-score, and confusion matrices.
7. **Feature Importance:** Analyze feature importance using the CatBoost model.
8. **Model Saving:** Save the trained CatBoost model, scaler, and feature names using Pickle.
9. **Prediction Interface:** Build an interactive interface using ipywidgets for user input and risk estimation.

## 📈 Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

## 🖥️ Interactive User Interface

The project uses `ipywidgets` to create an interactive interface inside Jupyter Notebook or Google Colab.

Users can enter the required feature values and click the prediction button. The system processes the inputs using the saved scaler and trained CatBoost model and displays:

- Predicted class label
- Risk category (Low, Moderate, or High)
- Model probability
- Predicted-class confidence score

The risk categories are based on thresholds defined in the project code and are not clinically validated.

## 📂 Project Structure

```text
Cancer-Risk-Prediction/
│
├── The_Cancer_data_1500_V2.csv
├── cancer_risk_prediction.ipynb
├── catboost_model.pkl
├── scaler.pkl
├── features.pkl
└── README.md
```

*The model and supporting `.pkl` files are generated when the notebook is executed.*

## 🚀 How to Run the Project

### Option 1: Google Colab

1. Open the notebook in Google Colab.
2. Upload the dataset.
3. Run the notebook cells in sequence.
4. Install the required libraries if prompted.
5. Train and evaluate the models.
6. Use the interactive prediction interface.

### Option 2: Run Locally

Clone the repository:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd Cancer-Risk-Prediction
```

Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn imbalanced-learn xgboost lightgbm catboost ipywidgets
```

Open the notebook:

```bash
jupyter notebook
```

Run `cancer_risk_prediction.ipynb` cell by cell.

## 🔮 Future Enhancements

- Improve model validation and generalization.
- Compare different class imbalance handling techniques.
- Optimize model hyperparameters.
- Develop a web-based interface.
- Evaluate probability calibration and clinically appropriate decision thresholds.

## 👩‍💻 Author

**Your Name**

[GitHub Profile](YOUR_GITHUB_PROFILE_LINK)

---

⭐ If you find this project interesting, feel free to explore the repository!