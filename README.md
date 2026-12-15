# Diabetes Health Analysis
![Python](https://img.shields.io/badge/Python-3.12-blue?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-Numerical%20Computing-013243?logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557C)
![Seaborn](https://img.shields.io/badge/Seaborn-Statistical%20Viz-4C72B0)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)
![License](https://img.shields.io/badge/License-MIT-yellow)

Exploratory Data Analysis (EDA) of 1,500 patients to understand which factors are associated with diabetes diagnosis.

**Dataset:** `health_classification_diabetes.csv` | 1,500 patients

This project does NOT build a prediction model. It focuses on understanding the data, comparing groups, and turning health metrics into clear recommendations.

## Business / Health Question

Which factors are most strongly associated with diabetes, and what should be prioritised for early detection and prevention?

## Tools Used

- Python
- Pandas - data loading, cleaning, groupby, crosstab
- Matplotlib & Seaborn - boxplots and count plots
- Jupyter Notebook

## Methodology

1. Loaded data with Pandas
2. Dropped `patient_id` - it is only an identifier
3. Checked for missing values and duplicates
4. Compared diabetic (1) vs non-diabetic (0) groups using `groupby` and `crosstab`
5. Visualised differences with Seaborn boxplots

## Key Findings

Out of 1,500 patients:
- **81 have diabetes (5.4%), 1,419 do not**

| Factor | Diabetic (Avg) | Non-Diabetic (Avg) | Insight |
| :--- | :--- | :--- | :--- |
| HbA1c | 5.83 | 4.83 | Strongest signal |
| Glucose Level | 114.9 | 96.9 | Clearly higher in diabetic patients |
| BMI | 32.7 | 26.6 | Diabetic patients are on average in obese range |
| Physical Activity | 2.9 hrs/week | 3.7 hrs/week | Diabetic patients exercise less |

Additional findings:
- Patients with family history have a higher rate of diabetes
- Smokers have a higher rate of diabetes than non-smokers

## Visual Analysis

## Visual Analysis

### Figure 1: Diabetes Diagnosis Count
![Diabetes Diagnosis Count](visuals/1_diagnosis_count.png)
Only 81 out of 1,500 patients have diabetes. The dataset is highly imbalanced.

### Figure 2: HbA1c by Diabetes Diagnosis
![HbA1c by Diabetes Diagnosis](visuals/2_hb1ac.png)
Diabetic patients have clearly higher HbA1c (5.83 vs 4.83). This is the strongest signal.

### Figure 3: Glucose by Diabetes Diagnosis
![Glucose by Diabetes Diagnosis](visuals/3_glucose.png)
Diabetic patients have higher glucose (114.9 vs 96.9).

### Figure 4: BMI by Diabetes Diagnosis
![BMI by Diabetes Diagnosis](visuals/4_bmi.png)
Diabetic patients have higher BMI (32.7 vs 26.6) - on average in the obese range.

### Figure 5: Physical Activity by Diabetes Diagnosis
![Physical Activity by Diabetes Diagnosis](visuals/5_physical_activity.png)
Diabetic patients exercise less (2.9 vs 3.7 hours per week).

> All charts are boxplots comparing group 0 (No Diabetes) vs group 1 (Diabetes)

## Recommendations

1. **Prioritise HbA1c screening** - it is the strongest sign of diabetes
2. **Focus on weight management** - higher BMI is linked to diabetes
3. **Promote physical activity** - more exercise is linked to lower risk
4. **Screen patients with family history more frequently**
5. **Include smoking cessation in prevention programmes**

## Impact

This analysis turns raw patient data into actionable screening priorities. Instead of testing everything equally, health workers can prioritise HbA1c and glucose checks, plus lifestyle support for high-BMI, low-activity patients and those with family history.

## Limitations

- This analysis shows **association, not causation**
- Dataset does not include diet, medication, or duration of diabetes

## ▶️ How to Run This Project Locally

1. **Clone the repository**
   ```bash
   git clone https://github.com/<your-username>/diabetes-health-analysis.git
   cd diabetes-health-analysis
   ```

2. **Install dependencies**
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```

3. **Create the images folder** (used to store exported chart images)
   ```bash
   mkdir -p visuals
   ```

4. **Launch the notebook**
   ```bash
   jupyter notebook Diabetes_Analysis.ipynb
   ```

## Project Structure

- diabetes-health-analysis/
    - README.md
    - data/
        - health_classification_diabetes.csv
    - notebooks/
        - Diabetes_Analysis.ipynb
    - visuals/
        - 1_diagnosis_count.png
        - 2_hba1c.png
        - 3_glucose.png
        - 4_bmi.png
        - 5_physical_activity.png
    - Diabetes_Report.docx
    - requirements.txt
  
