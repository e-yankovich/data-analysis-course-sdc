# Data Analysis Course — sdc_s5_data_analysis

A collection of labs and a final individual project completed as part of a university data analysis course. The course covers core data analysis techniques using Python (Jupyter Notebooks) and R.

## Labs

### Lab 1 — Exploring the Dataset
Initial exploration of the [Adult Income dataset](https://archive.ics.uci.edu/dataset/2/adult): loading data, inspecting structure, checking data types, handling missing values, computing basic descriptive statistics.

**Tools:** Python, pandas

### Lab 2 — Visual Data Analysis
Exploratory visualization of a cardiovascular dataset: distribution plots, relationships between variables, basic visual patterns.

**Tools:** Python, matplotlib, seaborn

### Lab 3 — Introduction to R
Basic data manipulation and analysis in R, output saved as an HTML report.

**Tools:** R

### Lab 4 — Hypothesis Evaluation
Formulating and testing statistical hypotheses: t-tests, interpretation of p-values and test results.

**Tools:** Python, scipy

### Lab 5 — Multidimensional and Text Analysis
Applied to the Titanic dataset: dimensionality reduction (PCA), clustering, and introductory text analysis techniques.

**Tools:** Python, sklearn, pandas

## Final Project — Individual Research Report

**Title:** Socioeconomic and Lifestyle Profiles Associated with Depressive Symptom Burden in U.S. Adults

**Data source:** NHANES 2017–March 2020 (National Health and Nutrition Examination Survey) — five modules merged by participant ID: demographics, depressive symptoms (PHQ-9), physical activity, sleep, and dietary behavior.

**What was done:**

- Merged and cleaned multiple NHANES `.xpt` files into a single analytical dataset
- Handled NHANES-specific missing value encoding and applied feature engineering (PHQ-9 total score, weighted sleep duration, response completeness indicators)
- Conducted descriptive statistics and exploratory data analysis: distributions, sex-based comparisons, correlation matrix across lifestyle and socioeconomic variables
- Applied PCA for dimensionality reduction and K-Means clustering to identify lifestyle/socioeconomic subgroups
- Tested two statistical hypotheses:
  - Independent t-test: whether sleep duration differs between respondents who visited a doctor for sleep problems and those who did not
  - One-way ANOVA: whether depressive symptom severity differs across education levels
- Visualized findings with Sankey diagram, violin plots, scatter plots, and boxplots

**Key finding:** Depressive symptom severity is associated with a combination of socioeconomic factors (education, income-to-poverty ratio) and sleep-related health indicators rather than any single lifestyle variable.

**Files:**
- `code.ipynb` — full analysis notebook
- `report.pdf` — written report
- `raw_analytics_dataset.csv` — merged analytical dataset
- `P_DBQ.xpt`, `P_DEMO.xpt`, `P_DPQ.xpt`, `P_PAQ.xpt`, `P_SLQ.xpt` — original NHANES source files

**Tools:** Python, pandas, numpy, scipy, sklearn, matplotlib, seaborn
