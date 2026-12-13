# Fresh Today, Wasted Tomorrow: Predicting Household Food Waste

## Project Information

- **Author:** Tejashwi Gurung
- **Institution:** Wentworth Institute of Technology
- **Course:** DATA 3125 – Data Science Fundamentals
- **Semester:** Fall 2026
- **Project Type:** Individual Project
- **Project Status:** Completed

## Project Access

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tejashwigurung/Household-Food-Waste-Prediction/blob/main/Codes/Household_Food_Waste_Prediction.ipynb)

- [Jupyter Notebook](Codes/Household_Food_Waste_Prediction.ipynb)
- [Final Report (PDF)](Tejashwi_Gurung_DATA3125_Final_Report.pdf)
- [Final Report (Word)](Tejashwi_Gurung_DATA3125_Final_Report.docx)
- [Dataset](Data/)
- [Graphs and Visualizations](Graph/)

## Project Overview

Household food waste is an important environmental and economic issue. Understanding everyday household habits and their relationship with food waste can help identify practical ways to reduce waste and encourage more sustainable consumption.

This project investigates household food waste patterns, identifies the most commonly wasted food categories, and examines how grocery shopping frequency, meal preparation habits, and household characteristics are related to food waste. Ridge Regression is used to evaluate whether these factors can predict the amount of household food waste.

## Research Questions

1. Which food categories contribute the most to household food waste?
2. How is grocery shopping frequency related to the amount of food households waste?
3. How is the percentage of meals prepared at home related to household food waste?
4. Can grocery shopping frequency, meal preparation habits, and household characteristics help predict the amount of household food waste?

## Dataset

This project uses the U.S. Household Food Waste Tracking Data (2021–2025), obtained from the Environmental Data Initiative (EDI).

- **Dataset Creator:** Brian Roe, The Ohio State University
- **Dataset Size:** 9,899 records and 84 columns
- **Geographic Coverage:** United States
- **Data Collection Period:** February 2021 – July 2025
- **Dataset Version:** 3

The dataset contains information about household food waste, grocery shopping frequency, meal preparation habits, and household characteristics.

Data quality and potential representation bias were examined before conducting the analysis.

**Data Source:** [Environmental Data Initiative (EDI)](https://portal.edirepository.org/nis/mapbrowse?packageid=edi.1388.3)

## Methodology

- Data exploration and preparation
- Data quality and potential bias assessment
- Data cleaning and feature selection
- Exploratory data analysis (EDA)
- Statistical analysis and data visualization
- Predictive modeling using Ridge Regression
- Model training, testing, and evaluation
- Hyperparameter tuning using five-fold cross-validation
- Model bias assessment
- Interpretation of findings and recommendations

The machine learning component follows all eight steps of Scikit-Learn's consistent workflow. The expanded Ridge Regression model uses 13 behavioral and household predictors.

## Tools and Technologies

- Python
- Google Colab
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-Learn
- GitHub

## Key Findings

- Fresh vegetables, fruit, and bread contributed the most to household food waste, accounting for approximately 43.31% of the waste across individual food categories.
- Households shopping more than once per week recorded the highest average food waste.
- The relationship between meal preparation at home and household food waste was not consistently linear.
- Adding household predictors modestly improved Ridge Regression performance.
- Hyperparameter tuning produced almost no additional improvement.
- The model tended to underestimate unusually high household food waste amounts.

## Model Evaluation

Model performance was evaluated using Mean Absolute Error (MAE), Root Mean Squared Error (RMSE), and R² score.

| Model | MAE (g) | RMSE (g) | R² |
|---|---:|---:|---:|
| Baseline | 697.17 | 1039.75 | 0.000 |
| Initial Ridge Regression | 661.68 | 1001.61 | 0.072 |
| Expanded Ridge Regression | 657.29 | 995.62 | 0.083 |
| Tuned Ridge Regression | 657.27 | 995.62 | 0.083 |

The tuned Ridge Regression model reduced MAE by approximately 5.72% and RMSE by 4.24% compared with the baseline. However, it explained only approximately 8.3% of the variation in household food waste, indicating limited predictive ability.

## How to Run the Notebook

1. Click the **Open in Colab** button at the top of this README.
2. Sign in to Google if required.
3. Select **Runtime → Run all**.

The dataset is loaded directly from GitHub. No manual dataset upload is required while the dataset remains publicly accessible.

The notebook contains the complete data preparation, analysis, visualizations, model implementation, evaluation, and interpretation of results.

## Limitations and Future Work

The dataset relies on self-reported survey responses and contains potential demographic representation imbalances. Additionally, the selected predictors explain only a limited portion of household food waste variation.

Future research could incorporate additional information about food purchasing quantities, storage practices, and meal planning habits. Using more representative datasets could also improve the reliability and generalizability of the findings.

## Repository Structure

- `Data/` – Original dataset.
- `Graph/` – Final data visualizations and model evaluation graphs.
- `Codes/` – Complete Jupyter Notebook with code, analysis, and results.
- `Tejashwi_Gurung_DATA3125_Final_Report.pdf` – Final project report in PDF format.
- `Tejashwi_Gurung_DATA3125_Final_Report.docx` – Final project report in Word format.
- `README.md` – Project overview, documentation, and execution instructions.

## References

- Roe, B. (2026). *U.S. household food waste tracking data 2021–2025* (Version 3). Environmental Data Initiative. https://doi.org/10.6073/pasta/0709368e532bbb00a5da318251f959d7
- [U.S. Census Bureau – 2023 American Community Survey, Table S1901](https://data.census.gov/table/ACSST1Y2023.S1901)
- [Scikit-Learn – Ridge Regression](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.Ridge.html)
- [Scikit-Learn – Model Evaluation](https://scikit-learn.org/stable/modules/model_evaluation.html)

Additional research references are included in the final project report.

## Project Status

Completed. The final notebook, dataset, visualizations, and project reports are available in this repository.
