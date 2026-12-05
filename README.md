# Heart Disease Risk Prediction

An end-to-end machine learning web application built with **Python**, **scikit-learn**, and **Streamlit** to analyze cardiovascular health indicators and predict heart disease risk in real time.

## Overview

Cardiovascular diseases remain one of the leading causes of mortality worldwide. This project explores key clinical and demographic indicators from patient records, trains a **Logistic Regression** classification model with standardized feature scaling, and deploys an interactive **Streamlit** dashboard for accessible risk assessment.

### Key Features
- **Exploratory Data Analysis (EDA):** Statistical summaries, correlation analysis, and distribution visualizations in Jupyter Notebook (`heart.ipynb`).
- **Preprocessing Pipeline:** Consistent feature scaling via `StandardScaler` (`scaler.pkl`) to ensure reliable inference on unseen inputs.
- **Predictive Modeling:** Binary classification using a trained `LogisticRegression` model (`LogisticRegression.pkl`).
- **Interactive Web Interface:** Real-time user input form and instant risk prediction built with Streamlit (`app.py`).

## Dataset

The model is trained on `heart.csv`, which contains standard clinical attributes used to evaluate cardiovascular health:

| Feature | Description |
| :--- | :--- |
| **Age** | Age of the patient (in years) |
| **Sex** | Biological sex (`M` / `F` or binary encoded) |
| **ChestPainType** | Type of chest pain experienced (e.g., Typical Angina, Atypical Angina, Non-Anginal, Asymptomatic) |
| **RestingBP** | Resting blood pressure (in mm Hg) |
| **Cholesterol** | Serum cholesterol level (in mg/dl) |
| **FastingBS** | Fasting blood sugar > 120 mg/dl (`1` = true, `0` = false) |
| **RestingECG** | Resting electrocardiogram results |
| **MaxHR** | Maximum heart rate achieved |
| **ExerciseAngina** | Exercise-induced angina (`Y` / `N`) |
| **Oldpeak** | ST depression induced by exercise relative to rest |
| **ST_Slope** | Slope of the peak exercise ST segment |
| **HeartDisease** | Target variable (`1` = Heart Disease, `0` = Normal) |

*(Note: Verify column names against your `heart.csv` header if using the UCI Cleveland 13-feature variant such as `cp`, `trestbps`, `thalach`, `exang`, `ca`, `thal`.)*

## Tech Stack

- **Language:** Python 3.9+
- **Data Manipulation & Analysis:** pandas, NumPy
- **Visualization:** Matplotlib, Seaborn
- **Machine Learning:** scikit-learn (`LogisticRegression`, `StandardScaler`)
- **Web Framework:** Streamlit
- **Model Serialization:** `joblib` / `pickle`

## Project Structure

```text
HeartDiseaseAnalysis/
├── app.py                   # Streamlit web application for real-time predictions
├── heart.ipynb              # Jupyter Notebook with EDA, preprocessing, and model training
├── heart.csv                # Dataset used for training and evaluation
├── LogisticRegression.pkl   # Serialized Logistic Regression model
├── scaler.pkl               # Serialized StandardScaler object
└── README.md                # Project documentation
Setup & Local Installation
Clone the repository

Bash
git clone [https://github.com/samitshrestha/HeartDiseaseAnalysis.git](https://github.com/samitshrestha/HeartDiseaseAnalysis.git)
cd HeartDiseaseAnalysis
Create and activate a virtual environment (recommended)

Bash
python -m venv venv
# Windows
venv\Scripts\activate
# macOS / Linux
source venv/bin/activate
Install dependencies

Bash
pip install streamlit pandas numpy scikit-learn matplotlib seaborn
(If you have a requirements.txt file, run pip install -r requirements.txt instead.)

Run the Streamlit application

Bash
streamlit run app.py
The app will open automatically in your browser at http://localhost:8501.

Disclaimer
This application is developed for educational and portfolio purposes only. It is not a certified medical diagnostic tool and should not replace professional medical advice, diagnosis, or treatment.


<ElicitationsGroup message="Need anything else for this repo?">
  <Elicitation label="Generate a requirements.txt file for this project" query="Generate a clean requirements.txt file for my HeartDiseaseAnalysis repository based on app.py and heart.ipynb."/>
  <Elicitation label="Write 3 resume bullet points for this project" query="Write 3 concise, impact-focused resume bullet points for my HeartDiseaseAnalysis machine learning project."/>
</ElicitationsGroup>
