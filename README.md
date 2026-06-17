# A Data-Driven Study of Knee Ligament Injuries and Patient Outcomes

Exploratory data analysis and statistical study of a 5,000-patient knee ligament injury dataset, aimed at identifying the key factors that drive patient recovery time after injury and surgery.

## Project Overview

Knee ligament injuries (ACL, MCL, Meniscus, and multi-ligament cases) often have highly variable recovery timelines depending on injury severity, treatment choices, and patient lifestyle factors. This project analyzes a dataset of 5,000 patients across 46 clinical, demographic, and lifestyle attributes to answer a central question: **what actually determines how fast a patient recovers?**

The analysis moves from data cleaning through descriptive statistics, visualization, hypothesis testing, and predictive modeling to build a complete, evidence-backed picture of recovery drivers.

## Dataset

- **Size:** 5,000 patient records, 46 columns
- **Key fields:** age, gender, BMI, injury type, cause of injury, surgery type and delay, physiotherapy adherence and session frequency, pain levels, smoking/alcohol use, diet quality, mental stress level, and recovery outcomes (full recovery days, recovered fully, reinjury, satisfaction level)
- **File:** `knee_injury_dataset_clean.csv`

## Tools & Libraries

Python, Pandas, NumPy, Matplotlib, Seaborn, SciPy (hypothesis testing), Scikit-learn (regression), Jupyter Notebook

## Methodology

**1. Data Cleaning & Preprocessing**
- Identified and handled missing values using median imputation, formula-based imputation, and group-wise (age-group) imputation
- Detected and treated outliers
- Standardized categorical fields and converted data types (e.g., binary 0/1 columns to Yes/No, date parsing)
- Verified no duplicate records

**2. Exploratory Data Analysis**
- Univariate analysis (histograms, KDE plots, count plots, pie charts) to understand individual variable distributions
- Bivariate analysis (scatter plots, box plots, violin plots) examining relationships such as BMI vs. recovery days, surgery delay vs. recovery days, and physio adherence vs. recovery days
- Multivariate analysis combining numerical and categorical variables to uncover compound effects on recovery
- Groupby, crosstab, and pivot table analysis across surgery type, physio adherence, diet quality, smoking status, age group, and gender

**3. Descriptive & Advanced Statistics**
- Mean, median, mode, standard deviation, variance, percentiles, skewness, and kurtosis for key numerical variables
- Pearson and Spearman correlation analysis to quantify relationships with recovery time

**4. Hypothesis Testing**
- T-tests (smokers vs. non-smokers; surgery required vs. not required)
- ANOVA (recovery days across physiotherapy adherence levels and diet quality groups)
- Chi-square tests (smoking vs. recovery status; surgery requirement vs. recovery status)

**5. Predictive Modeling**
- Simple linear regression to test whether physiotherapy frequency predicts recovery days
- Logistic regression to predict full recovery (Yes/No) from key patient and treatment features
- Feature importance analysis to rank the strongest predictors of recovery duration

## Key Insights

- Full recovery days are right-skewed — most patients recover within a moderate timeframe, but a smaller group takes significantly longer
- Smokers take significantly longer to recover than non-smokers (confirmed via t-test)
- Both physiotherapy adherence level and diet quality have a statistically significant effect on recovery duration (confirmed via ANOVA)
- Smoking status and surgery requirement are both significantly associated with recovery outcomes (confirmed via chi-square test)
- Higher physiotherapy session frequency is associated with fewer recovery days (linear regression)
- Delay in surgery and initial pain level emerged as the strongest predictors of recovery duration (feature importance analysis)
- Logistic regression achieved reasonable accuracy in predicting whether a patient would fully recover

## Repository Contents

```
├── knee_injury_eda_report.ipynb     # Full analysis notebook
├── knee_injury_dataset_clean.csv    # Dataset used for analysis
└── README.md
```

## How to Run

1. Clone this repository
2. Install dependencies: `pip install pandas numpy matplotlib seaborn scipy scikit-learn`
3. Open `knee_injury_eda_report.ipynb` in Jupyter Notebook or JupyterLab and run all cells

## Author

**Illa Sai Varun**
[LinkedIn](https://linkedin.com/in/varunilla) · [GitHub](https://github.com/varunilla15)
