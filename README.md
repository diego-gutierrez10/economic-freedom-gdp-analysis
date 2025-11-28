# Economic Freedom and GDP Analysis

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange.svg)](https://jupyter.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

## 📊 Overview

Statistical analysis exploring the correlation between the **Index of Economic Freedom** and **GDP PPP Per Capita** across different countries. This project uses multiple linear regression models to understand how economic freedom indicators relate to national wealth.

## 🎯 Objectives

- Analyze the relationship between economic freedom dimensions and GDP
- Build multiple linear regression models
- Compare full and restricted models
- Apply dimensionality reduction techniques (PCA)
- Conduct statistical validation tests

## 📁 Project Structure

```
├── main.ipynb                              # Main analysis notebook
├── imf-gdp-ppp-percapita-2024.csv         # IMF GDP data
├── indexofeconomicfreedom.csv             # Heritage Foundation index data
├── Análisis_de_correlación_del_Index_of_Economic_Freedom_FINAL.pdf  # Final report
└── README.md                               # This file
```

## 🔬 Methodology

### Data Sources
- **GDP PPP Per Capita**: International Monetary Fund (2024)
- **Index of Economic Freedom**: The Heritage Foundation (2024)

### Analysis Workflow
1. **Data Transformation**: Logarithmic transformation of GDP values
2. **Exploratory Data Analysis**: Correlation analysis and visualization
3. **Model Building**: Multiple linear regression with 12 predictors
4. **Model Selection**: AIC/BIC criteria and forward selection
5. **Validation**: QQ-plots, Jarque-Bera test, residual analysis
6. **Time Series Analysis**: Autocorrelation analysis

## 📈 Key Findings

The analysis evaluates four dimensions of economic freedom:
- **Rule of Law**: Property Rights, Judicial Effectiveness, Government Integrity
- **Government Size**: Tax Burden, Government Spending, Fiscal Health
- **Regulatory Efficiency**: Business Freedom, Labor Freedom, Monetary Freedom
- **Market Openness**: Trade Freedom, Investment Freedom, Financial Freedom

## 🛠️ Technologies Used

- **Python 3.8+**
- **pandas** - Data manipulation
- **NumPy** - Numerical computing
- **statsmodels** - Statistical modeling
- **scikit-learn** - Machine learning (PCA)
- **matplotlib** - Plotting
- **seaborn** - Statistical visualization

## 🚀 Getting Started

### Prerequisites

```bash
pip install pandas numpy statsmodels scikit-learn matplotlib seaborn
```

### Running the Analysis

1. Clone the repository:
```bash
git clone https://github.com/diego-gutierrez10/economic-freedom-gdp-analysis.git
cd economic-freedom-gdp-analysis
```

2. Open the Jupyter notebook:
```bash
jupyter notebook main.ipynb
```

3. Run all cells to reproduce the analysis

## 📊 Results

The restricted model with 4 predictors achieved similar performance to the full model:
- Adjusted R²: ~0.65
- Key predictors: Property Rights, Judicial Effectiveness, Government Spending, Business Freedom

## 👨‍💻 Author

**Diego A. Gutiérrez**
- GitHub: [@diego-gutierrez10](https://github.com/diego-gutierrez10)
- LinkedIn: [diego-a-gutierrez](https://linkedin.com/in/diego-a-gutierrez)

## 📝 License

This project is licensed under the MIT License.

## 🙏 Acknowledgments

- International Monetary Fund for GDP data
- The Heritage Foundation for the Index of Economic Freedom
- Universidad Autónoma de Baja California

---

*Project developed as part of the Regression and Correlation Analysis course, 5th semester Data Science program.*
