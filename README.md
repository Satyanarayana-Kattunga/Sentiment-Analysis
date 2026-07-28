# Social Media Sentiment Analysis

![Python](https://img.shields.io/badge/Python-3.8+-blue?style=flat-square&logo=python)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-orange?style=flat-square&logo=scikit-learn)
![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-yellow?style=flat-square&logo=powerbi)

An end-to-end sentiment analysis pipeline for social media posts across five brands (Nike, Apple, Samsung, Amazon, Netflix) — from data generation to ML classification to a Power BI-ready dashboard.

## What It Does

1. Generates a synthetic dataset of 3,000 labeled social media posts
2. Cleans and preprocesses the text (NLP)
3. Trains and compares three ML models on TF-IDF features
4. Exports charts, metrics, and predictions
5. Builds Power BI-ready Excel tables for dashboarding

## Project Structure

```
sentiment_project/
├── dataset/                    # Generated dataset (CSV)
├── scripts/
│   ├── generate_dataset.py     # 1. Create the dataset
│   ├── sentiment_analysis.py   # 2. Train models + generate charts
│   ├── export_dashboard_data.py# 3. Export Power BI tables
│   └── predict.py              # 4. Predict sentiment on new text
├── dashboard/                   # Power BI Excel source + setup guide
├── outputs/                     # Predictions, metrics, model, plots
└── documentation/                # Interview Q&A, resume summary
```

## Tech Stack

Python · Pandas/NumPy · scikit-learn (Logistic Regression, Naive Bayes, Random Forest) · TF-IDF · Matplotlib/Seaborn · Power BI

## Setup

```bash
pip install pandas numpy scikit-learn matplotlib seaborn openpyxl
```

## Usage

```bash
python scripts/generate_dataset.py        # create the dataset
python scripts/sentiment_analysis.py      # train models, save charts + predictions
python scripts/export_dashboard_data.py   # export Power BI tables
python scripts/predict.py "Great product, loved it!"   # predict new text
```

## Results

| Model                  | Test Accuracy | CV Accuracy |
|--------------------------|:---:|:---:|
| Logistic Regression ⭐  | 1.00 | 1.00 |
| Naive Bayes             | 1.00 | 1.00 |
| Random Forest           | 1.00 | 1.00 |

Perfect accuracy is expected on this template-based synthetic dataset. On real-world noisy data, Logistic Regression + TF-IDF typically achieves 75–88% accuracy for 3-class sentiment.

The best model (Logistic Regression) is saved to `outputs/best_model.pkl` for reuse in `predict.py`.

## Outputs

- `outputs/predictions.csv` — dataset with predicted labels
- `outputs/model_metrics.csv` — accuracy comparison
- `outputs/plots/` — 7 charts (sentiment distribution, brand breakdown, monthly trend, platform analysis, model comparison, confusion matrix, engagement by brand)
- `dashboard/PowerBI_Data.xlsx` — multi-sheet Excel source for Power BI (see `PowerBI_Setup_Guide.md`)

## Use Cases

Brand monitoring · crisis detection · campaign impact analysis · competitor benchmarking · platform strategy

## License

Personal/portfolio project — add an MIT license if distributing publicly.
