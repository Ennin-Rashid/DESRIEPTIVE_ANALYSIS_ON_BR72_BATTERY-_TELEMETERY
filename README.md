# Descriptive Analysis of BR72 Battery Telemetry

Short project title: Descriptive analysis to verify rider complaints and identify causes in BR72 battery telemetry.

## What this is
This project analyzes BR72 battery telemetry to verify a rider's complaints and identify root causes (e.g., abnormal discharge, state-of-charge drops, temperature effects, or charging issues). It contains the data export, an interactive analysis notebook, and a written report summarizing findings.

## Contents
- BR72_Desc_Analysis (1).ipynb — Jupyter notebook containing the exploratory data analysis, visualizations, and steps to reproduce the analysis.
- battery telemetery query_result_2026-07-30T14_28_48.530606007Z.csv — Raw telemetry data exported for analysis (kept in repo for reproducibility).
- BR72_Battery_Telemetry_Analysis_Report_Desc_Ana (1).pdf — Final written report with conclusions and recommendations.
- LICENSE — MIT License.

## Requirements
- Python 3.9+ recommended
- Jupyter / JupyterLab or VS Code with Jupyter support
- Typical Python libraries used:
  - pandas, numpy
  - matplotlib, seaborn, plotly (optional, for interactive plots)
  - scikit-learn (if any simple models or clustering were used)
  - jupyter

If you want, create a virtual environment and install the basics:

```bash
python -m venv .venv
source .venv/bin/activate     # on macOS / Linux
.\.venv\Scripts\activate      # on Windows
pip install --upgrade pip
pip install pandas numpy matplotlib seaborn jupyter scikit-learn