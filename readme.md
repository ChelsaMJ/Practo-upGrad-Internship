# Practo–upGrad Business Analytics Internship

This repository contains the work completed by **Chelsa Mariam John** during a business analytics internship under Practo and upGrad. The project explores cardiovascular health indicators and uses exploratory data analysis (EDA) to identify factors associated with heart disease or heart attacks.

## Project Overview

The analysis uses a heart-disease health-indicators dataset with 229,781 observations and examines demographic, lifestyle, and medical variables. The work covers:

- Data collection and description
- Data cleaning and validation
- Univariate and bivariate analysis
- Correlation analysis
- Presentation of findings and research conclusions
- Planning and progress documentation

## Key Findings

- Approximately **10.32%** of the population has experienced heart disease or a heart attack.
- **High blood pressure** and **high cholesterol** show the strongest relationships with heart disease in the analysis.
- Heart-disease prevalence increases with age, ranging from **0.5%** in the youngest category to **24.55%** in the oldest category.
- Mean BMI is **28.69**, placing the overall population in the overweight range.
- Mental and physical health-day variables are heavily right-skewed, with many respondents reporting zero unhealthy days.
- The dataset is class-imbalanced, with no-heart-disease observations making up most of the population.

These findings are exploratory associations and do not establish causation.

## Repository Contents

| File | Description |
| --- | --- |
| `EDA Analysis_by_ChelsaMariamJohn.ipynb` | Main exploratory data analysis notebook |
| `EDA Analysis Notebook_by_ChelsaMariamJohn.ipynb` | Alternate or cleaned copy of the EDA notebook |
| `Component 4_by_ChelsaMariamJohn.ipynb` | Component 4 analysis notebook |
| `EDA Findings_by_ChelsaMariamJohn.pptx` | Presentation summarizing the EDA findings |
| `Component 2 Research Report_by_ChelsaMariamJohn.pdf` | Research report for component 2 |
| `Component 5 Final Report_by_ChelsaMariamJohn.pdf` | Final project report |
| `Work Plan_by_ChelsaMariamJohn.xlsx` | Project work plan |

## Tools and Libraries

The notebooks use Python and the following libraries:

- pandas
- NumPy
- Matplotlib
- Seaborn
- scikit-learn

Jupyter Notebook or JupyterLab is required to open and run the `.ipynb` files.

## Getting Started

1. Clone the repository:

   ```bash
   git clone https://github.com/ChelsaMJ/Practo-upGrad-Internship.git
   cd Practo-upGrad-Internship
   ```

2. Create and activate a Python environment:

   ```bash
   python -m venv .venv
   source .venv/bin/activate
   ```

3. Install the required packages:

   ```bash
   pip install jupyter pandas numpy matplotlib seaborn scikit-learn
   ```

4. Start Jupyter:

   ```bash
   jupyter notebook
   ```

5. Open an analysis notebook and place the dataset referenced as `heart_disease_health_indicators.csv` in the project directory if it is not already available.

## Dataset

The notebooks reference a file named `heart_disease_health_indicators.csv`. The CSV is not included in this repository, so update the `pd.read_csv(...)` path in the notebook to match the location of the dataset on your system.

## Author

**Chelsa Mariam John**
