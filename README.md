# Do Richer Countries Have Lower Unemployment?

An analysis of the relationship between GDP per capita and unemployment rates across 215 countries using R.

## Research Question

Do richer countries tend to have lower unemployment rates?

## Key Findings

- **Weak negative relationship**: Richer countries tend to have slightly lower unemployment, but GDP per capita alone explains only ~4% of the variation
- **Income group matters more**: When controlling for income groups, GDP per capita becomes statistically insignificant
- **Upper-middle-income anomaly**: Upper-middle-income countries have ~3.8 percentage points higher unemployment than low-income countries
- **Other factors dominate**: Institutional, regional, and country-specific factors likely play a larger role than GDP alone

## Visualizations

### GDP Per Capita vs. Unemployment
![GDP vs Unemployment](unemployment_gdp.png)

### By Region
![By Region](unemployment_gdp_income_region.png)

### By Income Group
![By Income](unemployment_gdp_income.png)

## Data

- **Source**: World Bank Open Data
- **Year**: 2019
- **Countries**: 215
- **Variables**: GDP per capita (USD), unemployment rate (% of labor force), region, income group

## Methods

1. Data cleaning (removed missing values, filtered relevant columns)
2. Summary statistics by income group and region
3. Simple linear regression: `unemployment ~ gdp_per_capita`
4. Multiple regression: `unemployment ~ gdp_per_capita + income`

## Results Summary

| Model | R² | GDP per capita significant? |
|-------|-----|---------------------------|
| Model 1: Unemployment ~ GDP | 3.9% | Yes (p < 0.05) |
| Model 2: Unemployment ~ GDP + Income | 8.5% | No |

## Files

| File | Description |
|------|-------------|
| `Final_Project_in_R.Rmd` | Full R Markdown analysis |
| `wdi.csv` | World Bank data |
| `unemployment_gdp.png` | Main regression plot |
| `unemployment_gdp_income_region.png` | Faceted scatter plot by region |
| `unemployment_gdp_income.png` | Bar chart by income group |
| `*_coefficients.csv` | Regression output tables |

## How to Run

1. Open `Final_Project_in_R.Rmd` in RStudio
2. Install required packages:
   ```r
   install.packages(c("readr", "tidyverse", "ggplot2", "stargazer", "broom", "dplyr"))
   ```
3. Update the file path in `setwd()` and `read_csv()` to your local directory
4. Knit the document

## Skills Demonstrated

- Data cleaning and wrangling (dplyr)
- Data visualization (ggplot2)
- Linear regression analysis
- R Markdown reporting
