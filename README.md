# Azure Health Analyzer

## Overview

This repository contains a Jupyter Notebook for loading, exploring, and analyzing Azure Health event data and for building a simple event-type predictor using service and region features.

Notebook: `azure-health-events.ipynb`

## Prerequisites

- Python 3.8+
- Install dependencies: `pip install -r requirements.txt` (or at minimum: `pandas`, `scikit-learn`, `matplotlib`)
- Data: example input file `sample-azure-health-events.json`
- Environment: if using APIs, set required env vars in a `.env` file (e.g., `OPENAI_API_KEY`) and load with `python-dotenv`

## How to run

- Jupyter: open the notebook and run cells sequentially in JupyterLab / Jupyter Notebook.
- Optional CLI export: `jupyter nbconvert --to html azure-health-analyzer/azure-health-events.ipynb`

## Notebook workflow

1. Data discovery: walk directories and list JSON files.
2. Load: read JSON into a pandas DataFrame (example uses newline-delimited JSON support).
3. Exploration: `df.info()`, `value_counts()` for `eventType`, `service`, `region`.
4. Visualization: bar charts for event types and top services using `matplotlib`.
5. Summary: build textual summary of counts and top categories.
6. Save results: export analysis (example: writes CSV `azure_health_analysis.csv`).
7. Modeling: encode categorical features, train a `RandomForestClassifier` to predict `eventType`, evaluate accuracy, and show a sample prediction.
8. Predict: example transforms and inverse-transforms to show predicted label.

## Outputs

- Analysis CSV: `azure_health_analysis.csv` (generated when notebook is run)
- Plots: inline bar charts for event distributions
- Model metrics: printed accuracy and example predictions

## Assumptions & notes

- Input format: the notebook expects JSON with keys like `eventType`, `service`, `region`, `startTime`, etc.
- Paths: adjust file paths in the load cell if your workspace layout differs.
- Data quality: minimal preprocessing is included — consider null handling and timestamp parsing for production use.
- Model baseline: the RandomForest is a simple baseline; tune hyperparameters or try other models for better performance.