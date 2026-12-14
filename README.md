# Credit Risk Prediction

A Flask-based machine learning application that uses applicant information to classify a record as **Good Customer** or **Bad Customer**. This repository demonstrates preprocessing, class balancing, feature scaling, model inference, and web deployment.

> **Educational project:** This model is not a validated credit-underwriting system and must not be used to make real lending decisions.

## Features

- Collects applicant attributes through an HTML form.
- Converts submitted values into the feature order expected by the model.
- Applies the saved feature scaler before prediction.
- Loads the trained classifier and scaler from serialized files.
- Displays a Good Customer / Bad Customer result.
- Includes basic exception handling for prediction requests.

## Technology

| Area | Tools |
|---|---|
| Language | Python |
| Data handling | Pandas, NumPy |
| Machine learning | Scikit-learn, imbalanced-learn, XGBoost |
| Class balancing | SMOTE |
| Web application | Flask |
| UI | HTML, CSS |
| Deployment | Render |

## Model workflow

```text
Applicant dataset
      |
Data cleaning and encoding
      |
Feature selection
      |
Train / test split
      |
SMOTE on training data
      |
Feature scaling
      |
Model training and evaluation
      |
Save model and scaler
      |
Flask prediction interface
```

The repository includes the trained model and scaler used by the web application. The exact estimator and evaluation scores should be taken from the training experiment; no unverified accuracy figure is claimed here.

## Run locally

1. Clone the repository:

   ```bash
   git clone https://github.com/reddy575-alt/creditcard.git
   cd creditcard
   ```

2. Create and activate a virtual environment:

   ```bash
   python -m venv .venv
   ```

   Windows:

   ```bash
   .venv\Scripts\activate
   ```

3. Install dependencies and start Flask:

   ```bash
   pip install -r requirements.txt
   python app.py
   ```

4. Open http://127.0.0.1:5000 in your browser.

## Repository structure

```text
creditcard/
├── app.py
├── Credit_card_Model.pkl
├── scaled_model.pkl
├── requirements.txt
├── templates/
│   └── index.html
└── README.md
```

## Live demo

[Open the deployed Credit Risk Prediction application](https://creditcard-1ne1.onrender.com/)

## Limitations

- Predictions depend on the training data and preprocessing used to create the saved artifacts.
- The app does not establish that the model is fair, calibrated, or suitable for real-world credit decisions.
- Validate data quality, feature order, model performance, and fairness before any production use.

## Author

**Macha G. R. P. Himavantha Reddy**  
Computer Science | Python | Machine Learning
