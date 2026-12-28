# 🎓 Student Mental Health Predictor

### An End-to-End Machine Learning Application

A machine learning project that explores the relationship between students' social media usage, lifestyle habits, and mental health scores.

The application uses a trained Random Forest regression pipeline to estimate a student's mental health score based on demographic information, social media behaviour, academic habits, sleep, physical activity, and stress level.

**Project Type:** Supervised Machine Learning — Regression  
**Dataset:** 5,000 student records  
**Target Variable:** `Mental_Health_Score`

> This project is intended for educational and analytical purposes. Predictions are not medical advice, a clinical assessment, or a mental health diagnosis.

---

## ✨ Project Highlights

- End-to-end machine learning workflow using Python.
- Exploratory Data Analysis and data cleaning.
- Feature engineering for categorical variables.
- Multiple regression model comparisons.
- Random Forest hyperparameter tuning.
- Scikit-learn preprocessing pipeline.
- Model serialization using Joblib.
- REST API built using FastAPI.
- Interactive frontend using HTML, CSS, and JavaScript.

---

## 🎯 Problem Statement

Social media has become a major part of student life. Usage patterns, sleep schedules, academic pressure, physical activity, and stress may be associated with students' mental well-being.

This project investigates these relationships through data analysis and builds a regression model that estimates a numerical mental health score from student-related attributes.

The objective is to demonstrate how machine learning can transform raw data into a usable prediction application.

---

## 📊 Dataset

The dataset contains 5,000 student records and 13 columns.

### Input Features

| Feature | Description |
|---|---|
| Age | Student's age |
| Gender | Gender |
| Country | Country of residence |
| Academic_Level | Educational level |
| Most_Used_Platform | Most-used social media platform |
| Purpose_Of_Use | Primary reason for social media usage |
| Avg_Daily_Usage_Hours | Average daily social media usage |
| Daily_Unlocks | Daily phone unlock count |
| Study_Hours | Daily study hours |
| Physical_Activity_Hours | Physical activity hours |
| Sleep_Hours_Per_Night | Average nightly sleep |
| Stress_Level | Reported stress category |

### Target

`Mental_Health_Score` — the numerical value predicted by the regression model.

---

## ⚙️ Machine Learning Workflow

### 1. Data Understanding and Cleaning
- Loaded the dataset using Pandas.
- Examined data types, distributions, and statistical summaries.
- Checked missing values and duplicate records.
- Investigated unusual numerical values.

### 2. Exploratory Data Analysis
- Analysed numerical and categorical features.
- Explored relationships between lifestyle variables and mental health scores.
- Used Matplotlib and Seaborn for visualization.

### 3. Feature Engineering
The `Country` feature contained 111 unique categories.

To reduce categorical complexity:
- Retained the 10 most frequent countries.
- Grouped the remaining countries into `Other`.

### 4. Data Preprocessing

A Scikit-learn `ColumnTransformer` combines multiple preprocessing operations.

| Feature Type | Technique |
|---|---|
| Skewed numerical feature | Log transformation |
| Numerical features | StandardScaler |
| Stress level | Ordinal encoding |
| Nominal categorical features | One-hot encoding |

### 5. Model Development

Three regression configurations were evaluated:

- Linear Regression — baseline.
- Random Forest Regressor — default configuration.
- Random Forest Regressor — hyperparameter-tuned configuration.

### 6. Hyperparameter Tuning

Used `RandomizedSearchCV` with:
- 15 parameter combinations.
- 5-fold cross-validation.
- R² scoring.
- Random state of 42.

The tuned model was evaluated against the default Random Forest model.

### 7. Model Selection

The default Random Forest performed better on the recorded test results, so it was selected as the final deployment model.

The complete fitted preprocessing and prediction pipeline is saved using Joblib.

---

## 📈 Model Evaluation

The notebook's recorded test results:

| Model | Test R² | MAE | RMSE |
|---|---:|---:|---:|
| Linear Regression | 0.7398 | 0.5362 | 0.6760 |
| Random Forest (Default) | **0.8776** | **0.3472** | **0.4637** |
| Random Forest (Tuned) | 0.8650 | 0.3689 | 0.4869 |

**Final Model:** Random Forest Regressor (Default)

The default Random Forest achieved the strongest test-set performance among the evaluated configurations.

---

## 🏗️ Application Architecture

```text
              USER
                |
                v
       HTML / CSS / JavaScript
                |
                v
          FastAPI Backend
                |
                v
       Input Validation (Pydantic)
                |
                v
       Saved ML Pipeline (.pkl)
                |
                v
        Predicted Mental Health
                |
                v
          Frontend Result
```

The frontend collects student information and sends it to the FastAPI prediction endpoint. The backend validates the input, passes it through the saved machine learning pipeline, and returns the predicted score.

---

## 🛠️ Tech Stack

| Technology | Usage |
|---|---|
| Python | Main programming language |
| NumPy | Numerical operations |
| Pandas | Data processing |
| Matplotlib | Visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Machine learning and preprocessing |
| Joblib | Model serialization |
| Jupyter Notebook | Model experimentation |
| FastAPI | Backend REST API |
| Pydantic | Input validation |
| HTML | Frontend structure |
| CSS | Frontend styling |
| JavaScript | Frontend interactions |

---

## 📁 Project Structure

```text
ML_Capstone/
│
├── Student_Mental_health_Predictor.ipynb
├── Student Social Media And Mental Health Impact.csv
│
├── Mental_Health_Model.pkl
│
├── main.py
├── index.html
├── style.css
├── script.js
│
├── requirements.txt
├── README.md
│
└── venv/
```

`Mental_Health_Model.pkl` is generated by executing the final model-saving cell in the notebook.

The `venv/` directory is local and should not be uploaded to GitHub.

---

## 🚀 Installation and Setup

### 1. Clone the Repository

```bash
git clone <your-repository-url>
cd ML_Capstone
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

### 3. Install Dependencies

```bash
python -m pip install -r requirements.txt
```

If you don't have a `requirements.txt` yet, install the dependencies:

```bash
python -m pip install numpy pandas matplotlib seaborn scikit-learn joblib fastapi uvicorn pydantic
```

### 4. Generate the Model

Open `Student_Mental_health_Predictor.ipynb` in VS Code.

- Select your virtual environment as the Jupyter kernel.
- Run all notebook cells in order.
- Execute the final model-saving cell.

The model is saved as:

```text
Mental_Health_Model.pkl
```

Make sure the model file is in the same directory as `main.py`.

### 5. Start the Backend

```bash
python -m uvicorn main:app --reload
```

The API runs locally at:

```text
http://127.0.0.1:8000
```

### 6. Explore API Documentation

FastAPI automatically generates interactive API documentation.

Open:

```text
http://127.0.0.1:8000/docs
```

The prediction endpoint is:

```text
POST /predict
```

The health-check endpoint is:

```text
GET /health
```

### 7. Run the Frontend

Open `index.html` in your browser using VS Code Live Server or another local static server.

Keep the FastAPI backend running while testing predictions.

---

## 🔮 Future Improvements

- Add more robust model validation and external dataset testing.
- Improve generalization across different student populations.
- Add model explainability using SHAP.
- Introduce prediction confidence and limitations messaging.
- Improve frontend visualizations and user experience.
- Deploy the application using a cloud hosting platform.
- Add automated testing for API inputs and prediction outputs.

---

## ⚠️ Limitations

- The model learns patterns from one dataset and may not generalize to all student populations.
- Relationships in the dataset do not establish causation.
- Predictions are dependent on the quality and representativeness of the training data.
- A predicted score should never be treated as a clinical mental health assessment.

---

## 👨‍💻 Author

**Himanshu Sharma**

Machine Learning | Data Science | Python

---

*Built as an end-to-end machine learning project exploring the intersection of student lifestyle, social media behaviour, and data-driven prediction.*
