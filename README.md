# Diabetes dataset: cleaning and visualization   

What differs between people with and without a diagnosed diabetes? An exploratory analysis of 100,000 people with Python.   

## Main results              

- HbA1c (6.97 vs 5.84, d = 1.89), post-meal glucose (175.9 vs 136.2, d = 1.66) and fasting glucose (116.8 vs 102.6, d = 1.21) separate the two groups most. These large differences are expected, because the diagnosis is closely tied to these measures in this dataset.
- BMI and systolic blood pressure differ only a little (d = 0.20 for both). Alcohol consumption and sleep show no difference.
- Outside the glucose measures, family history of diabetes is the strongest factor: 78.3 % of people with a family history are diagnosed, against 54.9 % without.
- Gender, ethnicity, education, income, employment and smoking change the share of diagnosed people by at most 2.4 percentage points.
- A logistic regression without the glucose measures predicts the diagnosis poorly (AUC 0.664 on test data). With them the AUC is 0.934.

These are associations in an exploratory analysis. They are not medical advice.

![Measures by diabetes stage](diabetes_stages.png)
![Fasting glucose and HbA1c by diagnosis](diabetes_distributions.png)
![Effect sizes](diabetes_effect_sizes.png)
![Model results](diabetes_model.png)

## Questions

1. How do HbA1c, glucose, BMI and blood pressure differ between people with and without a diagnosed diabetes?
2. Which measures separate the two groups most (effect size)?
3. How do lifestyle, medical history and background factors relate to the diagnosis?
4. How does the handling of outliers change the results?
   

## Repository structure

```
diabetes_analysis.ipynb   the full analysis
diabetes_dataset.csv      the data
figures/                  charts (png for static images, html for interactive Plotly charts)          
results/                  result tables as csv
requirements.txt
README.md
```

The interactive charts in `figures/*.html` are not displayed on GitHub. Download a file and open it in a browser.

## How to run

1. Clone the repository or download it as a zip file.
2. Install the requirements: `pip install -r requirements.txt`     
3. Open `diabetes_analysis.ipynb` in JupyterLab, in the same folder as the csv file.
4. Run `Kernel > Restart Kernel and Run All Cells`.

Tested with Python 3.12, pandas 2.3, NumPy 2.3, SciPy 1.16, statsmodels 0.15, Plotly 7.1 and matplotlib 3.10.   

## Data

- File: `diabetes_dataset.csv`, 100,000 rows and 31 columns. No missing values and no duplicate rows.
- Source: [Diabetes Health Indicators Dataset](https://www.kaggle.com/datasets/mohankrishnathalla/diabetes-health-indicators-dataset) by Mohan Krishna Thalla, Kaggle. License: CC0 (Public Domain).
* The data is synthetic and does not contain real patient records. The results do not describe real patients.

## Cleaning decisions

- The first version of this project removed outliers with the IQR rule on every numeric column, including the yes/no columns. It left only 48,012 of 100,000 rows, because every "yes" in the family history, hypertension and cardiovascular columns counted as an outlier. This method was replaced.
- The IQR rule applied only to the 20 measured columns flags 11,395 rows (11.4 %). These are plausible clinical values and removing them changes the effect sizes by at most 0.03, so all 100,000 rows are kept.
- 154 rows have a diastolic blood pressure equal to or above the systolic pressure and 2,595 rows have a post-meal glucose below the fasting glucose. They are kept and reported as a limitation.

## Limitations

- The diagnosis follows from the diabetes stage and from the glucose measures, so group differences in HbA1c and glucose reflect the diagnosis criteria, not independent findings.
- The source of the dataset and the way it was created are not verified. Many values pile up at round limits and the relationships are unusually clean, which suggests synthetic data.
- The units of glucose and insulin are not documented.
- The group "not diagnosed" includes 31,845 people with pre-diabetes.
- The type 1 (122) and gestational (278) groups are too small for a separate analysis.

## Author

Maryam Talebzadeh. Data analytics portfolio: https://github.com/Maryta89
