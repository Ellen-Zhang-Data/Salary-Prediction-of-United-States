# 💸 Predicting Whether an Individual Earns More Than $50,000 Annually in the United States

## Project Overview

This project aims to identify the most significant factors that predict whether an individual in the United States earns more than $50,000 per year — a key benchmark for economic security. Using binary logistic regression and various variable selection methods, we analyze demographic and occupational variables to understand income disparities and contribute insights into income inequality.

## Research Motivation

Income inequality is a pressing social challenge that threatens stability and disproportionately affects marginalized groups. This study builds upon existing literature by incorporating a broad set of predictors beyond gender and race, including education, occupation, work hours, and marital status, to develop a predictive model of individual income.

## Data and Methods

- **Data Source:** UCI Adult dataset (30,718 observations, 10 variables)
- **Response Variable:** Binary indicator if annual income > $50,000
- **Model:** Binary Logistic Regression (Generalized Linear Model)
- **Variable Selection Techniques:** AIC, BIC, and LASSO
- **Model Diagnostics:**  
  - Multicollinearity checked via Variance Inflation Factor (VIF)  
  - Influence measured with DFBETAS plots  
  - Calibration plot for accuracy  
  - ROC curve with AUC of 0.82 for discrimination ability

## Key Findings

- Significant predictors of earning >$50,000 include:
  - Age (negative association)
  - Sex (males less likely in this model, suggesting a nuanced gender effect)
  - Education levels (Associates, Bachelors, Masters, etc.)
  - Workclass (notably Self-Employed)
  - Occupation categories
  - Hours worked per week (negative association)

- Variables `Marital Status` and `Relationship` showed high multicollinearity and were removed.

- The final model achieved an AUC of 0.82, indicating good discriminatory power.

## Limitations

- Small sample sizes in categories such as "Workclass: Without-Pay" and "Occupation: Military" affect model stability.
- LASSO variable selection shrunk all coefficients to zero, suggesting possible data or method limitations.
- Further data or alternative modeling approaches may improve variable selection.

## How to Use This Repository

- Contains code for data preprocessing, logistic regression modeling, and model diagnostics.
- Includes plots and tables summarizing model results and diagnostics.
- Suitable for educational purposes or as a basis for income prediction modeling.

## References

- UCI Machine Learning Repository: [Adult Dataset](https://archive.ics.uci.edu/ml/datasets/adult)  
- Cha, Y., & Weeden, K. (2014). Overwork and the Slow Convergence in the Gender Gap in Wages. *American Sociological Review*, 79(3), 457–484.  
- Weinberger, C. (1998). Race and Gender Wage Gaps in the Market for Recent College Graduates. *Industrial Relations*, 37(1), 67–84.  
- Mandel, H., & Semyonov, M. (2014). Gender Pay Gap and Employment Sector: Sources of Earnings Disparities in the United States, 1970–2010. *Demography*, 51(5), 1597–1618.  

