# Pharmaceutical Cold-Chain Thermal Excursion Prediction

## 1. Project Overview

This project develops an end-to-end MLOps pipeline to predict thermal excursions in pharmaceutical cold-chain transportation.

Pharmaceutical products must be maintained within a safe temperature range during transportation. Temperature excursions can reduce product quality and safety. This project uses machine learning to identify transportation conditions that may lead to a thermal excursion.

The system predicts whether the transportation conditions indicate:

- **Excursion Risk**
- **Conditions Acceptable**

## 2. Objectives

- Generate synthetic cold-chain transportation datasets.
- Build and preprocess Version 1 and Version 2 datasets.
- Perform feature engineering.
- Train and compare multiple machine learning models.
- Select the best model using validation Macro F1-score.
- Track experiments using MLflow.
- Automate the ML pipeline using Prefect.
- Develop a prediction API using FastAPI.
- Validate the project using automated tests and GitHub Actions.
- Provide command-line predictions using a CSV input file.

## 3. Dataset Description

The project uses two synthetic datasets.

| Dataset | Records | Random Seed |
|---|---:|---:|
| Version 1 | 800 | 42 |
| Version 2 | 400 | 43 |

### Input Features

- Initial Temperature
- Ambient Temperature
- Route Duration
- Planned Door Openings
- Insulation Efficiency
- Compressor Efficiency
- Vehicle Load
- Traffic Alert

**Target variable:** Thermal excursion (0 or 1).

`record_id` is used only as an identifier and is not included as a model feature.

## 4. Feature Engineering

Additional features are derived from the original transportation data to improve model performance.

The feature engineering process is reusable for both model training and inference.

## 5. Machine Learning Models

The following models are trained and compared:

- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier

Hyperparameter tuning is performed on the selected model candidate.

### Evaluation Metrics

- Macro F1-score
- Precision
- Recall
- Accuracy
- Confusion Matrix

The best model is selected using validation Macro F1-score.

## 6. MLOps Tools and Technologies

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Pandas, NumPy | Data processing |
| Scikit-learn | Machine learning |
| MLflow | Experiment tracking and model registration |
| Prefect | Workflow orchestration |
| FastAPI | Prediction API |
| Pytest | Automated testing |
| GitHub Actions | Continuous integration |
| Google Colab | Development environment |

## 7. Model Evaluation

The selected model and baseline are evaluated on:

1. Version 1 test dataset
2. Version 2 test dataset
3. Combined pooled test dataset

The final test results are recorded in the project report.

## 8. API Endpoints

### Health Check

`GET /health`

Checks whether the API is running.

### Prediction

`POST /predict`

Accepts cold-chain transportation details and returns a prediction.

Possible responses:

- `Excursion Risk`
- `Conditions Acceptable`

Invalid input values are rejected through request validation.

## 9. Command-Line Prediction

The project includes `predict.py` for making predictions from a CSV file.

Example:

```bash
python predict.py --input data/input.csv --output reports/predictions.csv
```

## 10. Automated Testing

Pytest is used to validate:

- API health endpoint
- Valid prediction requests
- Negative route duration rejection
- Compressor efficiency above 100% rejection

GitHub Actions automatically runs the tests when code is pushed to the repository.

## 11. Project Structure

```text
cold-chain-mlops/
│
├── data/
│   ├── v1.csv
│   ├── v2.csv
│   └── processed/
│
├── models/
│   └── final_model.pkl
│
├── reports/
│   ├── evaluation_results.csv
│   └── project_report.pdf
│
├── src/
│   ├── __init__.py
│   ├── api.py
│   └── pipeline.py
│
├── tests/
│   └── test_api.py
│
├── .github/
│   └── workflows/
│       └── ci.yml
│
├── predict.py
├── requirements.txt
└── README.md
```

## 12. Installation and Execution

### Step 1: Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
cd YOUR_REPOSITORY
```

### Step 2: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 3: Run the API

```bash
uvicorn src.api:app --reload
```

### Step 4: Run Tests

```bash
pytest -v
```

### Step 5: Generate Predictions

```bash
python predict.py --input data/input.csv --output reports/predictions.csv
```

## 13. Expected Outcome

The project provides an automated machine learning solution for identifying potential thermal excursions during pharmaceutical transportation.

It combines machine learning, experiment tracking, workflow orchestration, API deployment, automated testing, and continuous integration in a single MLOps workflow.

## 14. Author

**Tejaswini Polamreddy**

B.Tech Computer Science and Engineering

**Project:** Pharmaceutical Cold-Chain Thermal Excursion Prediction
