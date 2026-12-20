# ASEAN-5 Logistics Performance Analysis

## Project Overview

This project analyzes logistics performance across five Southeast Asian countries using the World Bank's Logistics Performance Index (LPI) from 2007 to 2023.

The objective is to compare logistics performance across countries, identify historical trends, and evaluate the relationship between individual logistics components and overall LPI scores.

## Countries Analyzed

- Singapore
- Malaysia
- Thailand
- Vietnam
- Indonesia

## Tools and Techniques

- Python
- Pandas and NumPy
- Matplotlib
- Scikit-learn
- Statsmodels and SciPy
- Jupyter Notebook
- Multiple Linear Regression
- Exploratory Data Analysis

## Methodology

1. Imported and combined historical logistics data from multiple Excel worksheets.
2. Cleaned and standardized variables across survey years.
3. Filtered the dataset to include the five selected ASEAN countries.
4. Conducted exploratory data analysis using 35 country-year observations.
5. Developed a standardized multiple linear regression model using 30 observations from 2010–2023.
6. Created visualizations to communicate trends and regression results.

## Logistics Performance Trends

![Country LPI Trends](visualizations/lpi_country_trends.png)

Singapore consistently maintained the highest logistics performance among the five selected countries. Vietnam demonstrated improvement over the study period, while the other countries experienced varying levels of growth and fluctuation.

## Regression Analysis

The model examined six components of logistics performance:

- Customs
- Infrastructure
- International Shipments
- Logistics Competence and Quality
- Tracking and Tracing
- Timeliness

![Regression Coefficients](visualizations/lpi_regression_coefficients.png)

## Key Findings

- Singapore recorded the highest LPI score in 2023 at 4.3.
- Malaysia ranked second among the selected countries in 2023 with a score of 3.6.
- Customs had the largest standardized regression coefficient (0.268), followed by infrastructure (0.182).
- The regression achieved an R-squared of approximately 0.9996.

The high R-squared is expected because the overall LPI score is constructed from the six components included in the model. Therefore, the results describe the relative relationships between the components and overall LPI scores rather than establishing causal effects.

## Business Applications

This analysis demonstrates how international logistics data can support:

- Supply chain benchmarking
- International market assessment
- Logistics performance evaluation
- Infrastructure and operational planning
- Data-driven decision-making

## Data Source

[World Bank – Logistics Performance Index](https://lpi.worldbank.org/)

Historical data covers seven survey editions between 2007 and 2023. The 2023 observations were taken from the selected-countries dataset and verified against the World Bank's published report.

## Python Analysis

[View the Jupyter Notebook](ASEAN_LPI_Analysis.ipynb)

## Project Context

This project was completed as part of the Master of Science in Business Analytics program at Arizona State University.

Originally developed as a group project, I contributed across the project, including data preparation, exploratory analysis, regression modeling, interpretation, and presentation of findings. This portfolio version organizes and documents the collaborative analysis.
