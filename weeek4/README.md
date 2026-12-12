# Customer Insight AI – Week 4: Comprehensive Project Review and Optimization

Final task of the **Virtual Python Data Exploration** internship, part of the
**AI-Powered Customer Segmentation and Churn Prediction System** project.
This week reviews the work of Weeks 1–3 and tests concrete optimizations.

## Files
```
week4/
├── Week4_Report.docx                    # full review and optimization report
├── week4_optimization_benchmarks.py     # measurable optimization experiments
├── results_week4/                       # result tables (created by the script)
└── README.md
```

## What the report contains
- **Executive summary** – key findings, lessons learned, future action items
- **Project recap** – strategy, execution and outcome of each week
- **Critical evaluation** – strengths and weaknesses of the strategy, cleaning, statistics and visualizations, with examples from Weeks 2 and 3
- **Optimization recommendations** – data handling, automation, visualization and modelling, with comparison tables (Pandas / Polars / DuckDB, CSV / Parquet, Matplotlib / Seaborn / Plotly / Altair, Logistic Regression / Random Forest / Gradient Boosting)
- **Measured experiments** – results from the benchmark script
- **Prioritised roadmap, future developments, lessons learned and conclusion**

## Benchmark experiments
| Experiment | What is compared |
|------------|------------------|
| A. Memory | Default data types vs `category` and downcast types |
| B. Feature creation | `apply()` vs vectorized `pd.cut` |
| C. Loading | CSV vs Parquet (load time and file size) |
| D. Models | Logistic Regression baseline vs engineered features with class weights vs Random Forest vs Gradient Boosting, using 5-fold stratified cross-validation with a leakage-safe pipeline |

## How to run
```bash
pip install pandas numpy scikit-learn
pip install pyarrow        # optional, for the Parquet experiment
python week4_optimization_benchmarks.py
```
Place `Churn_Modelling.csv` in `data/raw/` first. Results are printed and saved to `results_week4/optimization_results.csv` and `results_week4/model_comparison.csv`.

## Project timeline
| Week | Topic |
|------|-------|
| 1 | Project planning and setup |
| 2 | Data acquisition and preliminary analysis |
| 3 | Advanced data exploration and visualization |
| 4 | Project review and optimization |
