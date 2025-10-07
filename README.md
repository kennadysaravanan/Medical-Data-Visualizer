# Medical Data Visualizer

This project visualizes and makes calculations from medical examination data using matplotlib, seaborn, and pandas.

## Description

The dataset values were collected during medical examinations. The rows represent patients and the columns represent information like body measurements, results from various blood tests, and lifestyle choices.

## Features

- **Categorical Plot**: Shows the counts of good and bad outcomes for cholesterol, glucose, alcohol intake, physical activity, and smoking variables for patients with and without cardiovascular disease.

- **Heat Map**: Displays the correlation matrix of the medical examination data after cleaning outliers.

## Data Description

The dataset includes the following features:

- Age (days)
- Height (cm)
- Weight (kg)
- Gender (categorical)
- Systolic blood pressure
- Diastolic blood pressure
- Cholesterol (1: normal, 2: above normal, 3: well above normal)
- Glucose (1: normal, 2: above normal, 3: well above normal)
- Smoking (binary)
- Alcohol intake (binary)
- Physical activity (binary)
- Cardiovascular disease (binary target variable)

## Installation

```bash
pip install pandas matplotlib seaborn numpy
```

## Usage

Run the main script:

```bash
python main.py
```

This will generate two visualizations:
- `catplot.png`: Categorical plot showing feature distributions
- `heatmap.png`: Correlation heatmap of medical features

## Requirements

- pandas
- matplotlib
- seaborn
- numpy
