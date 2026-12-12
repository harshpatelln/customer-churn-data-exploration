# Customer Insight AI – Week 3: Advanced Data Exploration and Visualization

Part of the **AI-Powered Customer Segmentation and Churn Prediction System** project.
This week goes deeper into the cleaned Bank Customer Churn dataset: correlation studies, pattern recognition, advanced visualisations and hypothesis testing.

## Dataset
- Bank Customer Churn Modelling (`Churn_Modelling.csv`, Kaggle), 10,000 customers
- Target column: `Exited` (1 = churned, 0 = stayed)
- Input for this week: the cleaned file from Week 2 (`data/processed/bank_churn_clean.csv`), or the raw CSV in `data/raw/`

## Files
```
week3/
├── week3_advanced_analysis.py   # all analysis code
├── Week3_Report.docx            # full written report
├── figures_week3/               # 10 figures, results table, interactive chart (created by the script)
└── README.md
```

## How to run
```bash
pip install pandas numpy matplotlib seaborn scipy
pip install plotly        # optional, for the interactive chart
python week3_advanced_analysis.py
```

## What the script does
1. **Feature engineering** – `AgeGroup`, `BalanceGroup`, `TenureGroup`, `BalanceSalaryRatio`
2. **Correlation study** – Pearson and Spearman heatmaps, correlation of each feature with churn
3. **Categorical association** – Cramér's V heatmap
4. **Pattern recognition** – churn rate by age group, violin and KDE plots, two-variable churn heatmaps (country × products, age group × activity), balance groups, pair plot
5. **Hypothesis testing** – Welch t-test, Mann-Whitney U and chi-square tests with effect sizes (Cohen's d, Cramér's V); results saved to `figures_week3/hypothesis_test_results.csv`

## Visualisations
| Figure | Description |
|--------|-------------|
| 1–2 | Correlation matrices and correlation with churn |
| 3 | Cramér's V association heatmap |
| 4 | Customers and churn rate by age group |
| 5 | Split violin plot of age by country and churn |
| 6 | KDE density comparison of key features |
| 7–8 | Churn-rate heatmaps (country × products, age group × activity) |
| 9 | Churn rate by balance group |
| 10 | Pair plot coloured by churn |

## Key findings
- Age is the strongest numeric correlate of churn; churn rises sharply from the 40s and peaks in the 50s
- Germany has the highest churn rate; customers with one product, and with three or more, churn more than those with two
- Inactive members churn more than active members
- Credit score and salary barely separate churners from stayers
- Hypothesis tests confirm these differences are statistically significant, except for salary

## Next steps
Customer segmentation with K-means, churn prediction models (Logistic Regression, Decision Tree, Random Forest) and the Streamlit dashboard.
