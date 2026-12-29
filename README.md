# Unemployment Analysis in India

## Project Overview

This project explores unemployment trends across different regions of India using Python, data analysis, and visualization techniques.

The analysis focuses on regional unemployment patterns, rural and urban comparisons, and changes in unemployment rates over time.

## Project Objectives

- Analyze unemployment trends across Indian regions.
- Identify regions with relatively high and low unemployment rates.
- Compare rural and urban unemployment patterns.
- Examine monthly unemployment trends.
- Present insights through data visualizations.

## Dataset

The project uses the **Unemployment in India** dataset.

The dataset contains the following attributes:

- Region
- Date
- Frequency
- Estimated Unemployment Rate (%)
- Estimated Employed
- Estimated Labour Participation Rate (%)
- Area

Original Dataset Source: [Add original dataset URL]

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn

## Project Structure

```text
CodeAlpha_Unemployment_Analysis/
├── dataset/
│   ├── Unemployment in India.csv
│   ├── Unemployment_Rate_upto_11_2020.csv
│   ├── cleaned_unemployment_data.csv
│   └── analysis_summary.csv
├── notebook/
│   └── Unemployment_Analysis.ipynb
├── images/
│   ├── unemployment_distribution.png
│   ├── state_unemployment.png
│   ├── rural_urban_comparison.png
│   └── monthly_trend.png
├── .gitignore
└── README.md
```

## Analysis Performed

1. Data loading and inspection.
2. Missing value identification and handling.
3. Duplicate record identification and handling.
4. Statistical analysis of unemployment rates.
5. Region-wise unemployment comparison.
6. Rural versus urban unemployment comparison.
7. Monthly unemployment trend analysis.

## Data Visualizations

### 1. Unemployment Rate Distribution

Displays the distribution of unemployment rates across the observations in the dataset.

![Unemployment Distribution](images/unemployment_distribution.png)

### 2. Region-wise Unemployment

Compares average unemployment rates across different regions.

![Region-wise Unemployment](images/state_unemployment.png)

### 3. Rural vs Urban Comparison

Compares unemployment patterns between rural and urban areas.

![Rural vs Urban](images/rural_urban_comparison.png)

### 4. Monthly Unemployment Trend

Illustrates how unemployment rates change over time.

![Monthly Trend](images/monthly_trend.png)

## Key Findings

Based on the analysis of the unemployment dataset:

- The average unemployment rate across the analyzed observations was **11.79%**.
- **Tripura** recorded the highest unemployment rate at **28.35%**.
- **Meghalaya** recorded the lowest unemployment rate at **4.80%**.
- The difference between the highest and lowest regional unemployment rates was **23.55 percentage points**.

These findings highlight regional variations in unemployment across India.

## How to Run the Project

1. Clone the repository:

```bash
git clone https://github.com/marrisaiteja/CodeAlpha_Unemployment_Analysis.git
```

2. Navigate to the project directory:

```bash
cd CodeAlpha_Unemployment_Analysis
```

3. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

4. Launch Jupyter Notebook:

```bash
jupyter notebook
```

5. Open `notebook/Unemployment_Analysis.ipynb` and execute the cells.

## Conclusion

This project demonstrates the application of Python-based data analysis and visualization techniques to explore unemployment patterns in India.

It provides an overview of regional differences, rural and urban unemployment patterns, and changes in unemployment rates over time.

## Author

**Sai Teja**

**Project:** CodeAlpha Data Science Internship  
**Task:** Unemployment Analysis in India

GitHub: https://github.com/marrisaiteja