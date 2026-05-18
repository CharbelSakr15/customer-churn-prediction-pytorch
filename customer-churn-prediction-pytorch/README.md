# Customer Churn Prediction & Retention Analytics with PyTorch

This project builds an end-to-end customer churn prediction workflow using Python and PyTorch.

The goal is to predict which telecom customers are likely to leave and translate the predictions into business-friendly risk segments and retention actions.

## Project Highlights

- Data cleaning and exploratory data analysis
- Feature preprocessing with scaling and one-hot encoding
- Logistic Regression baseline
- Random Forest baseline
- PyTorch neural network classifier
- Evaluation with Accuracy, Precision, Recall, F1-score, and ROC-AUC
- Customer risk segmentation based on predicted churn probability
- Exported risk table for business use

## Repository Structure

```text
customer-churn-prediction-pytorch/
│
├── data/
│   └── telco_customer_churn.csv
│
├── notebooks/
│   └── 01_customer_churn_prediction_pytorch.ipynb
│
├── outputs/
│   ├── customer_churn_risk_segments.csv
│   ├── model_comparison.csv
│   └── pytorch_churn_model.pt
│
├── requirements.txt
├── .gitignore
└── README.md
```

## Dataset

The notebook uses the public IBM Telco Customer Churn dataset.

If the dataset is not found locally in the `data/` folder, the notebook tries to load it automatically from IBM's public GitHub CSV URL and saves a local copy.

## How to Run

Create and activate an environment:

```bash
conda create -n churn-pytorch python=3.11 -y
conda activate churn-pytorch
```

Install dependencies:

```bash
python -m pip install -r requirements.txt
```

Start Jupyter:

```bash
jupyter notebook
```

Open:

```text
notebooks/01_customer_churn_prediction_pytorch.ipynb
```

Then run the notebook from top to bottom.

## CV Bullet

Built an end-to-end customer churn prediction project in Python using PyTorch, including EDA, feature engineering, neural network training, model evaluation, and business-oriented customer risk segmentation.
