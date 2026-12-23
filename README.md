# AI-Powered Predictive Maintenance and Equipment Failure Detection

A machine learning project that analyzes industrial sensor readings to estimate equipment failure risk and support maintenance prioritization.

## Project Overview

This project demonstrates how predictive analytics and machine learning can help identify potential equipment failures before they occur.

The system analyzes simulated industrial sensor data, engineers historical features, trains classification models, evaluates predictive performance, and generates machine-level risk scores.

## Key Features

- Synthetic industrial sensor dataset with 10,800 observations.
- Sensor data preprocessing and feature engineering.
- Time-aware training and testing.
- Random Forest failure prediction.
- Rule-based baseline comparison.
- Failure-risk probability estimation.
- Machine maintenance prioritization.
- Automated model evaluation and testing.

## Technology Stack

- Python
- Pandas
- NumPy
- Scikit-learn
- Pytest

## Project Structure

```text
ai-predictive-maintenance-failure-detection/
├── data/
│   └── machine_sensor_data.csv
├── reports/
├── src/
│   ├── __init__.py
│   ├── generate_data.py
│   ├── modeling.py
│   └── risk_scoring.py
├── tests/
│   └── test_project.py
├── requirements.txt
├── LICENSE
└── README.md
```

## Installation

```bash
git clone https://github.com/Lance-cell-byte/ai-predictive-maintenance-failure-detection.git
cd ai-predictive-maintenance-failure-detection
pip install -r requirements.txt
```

## Run the Project

Generate the dataset:

```bash
python -m src.generate_data
```

Train and evaluate the model:

```bash
python -m src.modeling
```

Generate machine risk scores:

```bash
python -m src.risk_scoring
```

Run automated tests:

```bash
pytest -q
```

## Machine Learning Methodology

The project uses sensor variables including:

- Temperature
- Vibration
- Pressure
- Rotational speed
- Operating hours
- Days since maintenance

A Random Forest classifier estimates the probability of equipment failure within the next 24 hours.

A chronological holdout is used to evaluate performance while reducing temporal leakage.

## Evaluation Metrics

- Precision
- Recall
- F1-score
- ROC-AUC
- Confusion matrix

## Predictive Maintenance and Risk Scoring

The risk-scoring module estimates failure probabilities for the latest available machine observations and ranks machines by estimated risk.

This creates a sample maintenance-priority queue for further investigation.

## Responsible AI and Limitations

The dataset is synthetic and intended only for educational and research purposes.

Predictions are not verified indicators of real equipment failure. Real-world deployment requires validated industrial data, engineering review, monitoring, and safety approval.

## Author

**Lance-cell-byte**

GitHub: https://github.com/Lance-cell-byte
