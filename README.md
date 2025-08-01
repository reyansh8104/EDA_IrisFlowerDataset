# Iris Flower Dataset - Exploratory Data Analysis

This project contains a basic exploratory data analysis (EDA) of the Iris Flower Dataset using Python.

## About the Dataset

The Iris dataset has 150 rows with 4 features:
- Sepal length
- Sepal width
- Petal length
- Petal width

Each row belongs to one of three species:
- Setosa
- Versicolor
- Virginica

## What’s Included

- Basic data inspection
- Null value check
- Distribution plots
- Boxplots and violin plots
- Pairplot for feature comparison
- Correlation heatmap
- Species-wise analysis

## Tools Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn

## How to Run

1. Open the notebook: `1.1. Exploratory Data Analysis.ipynb`
2. Run it in Jupyter Notebook or Google Colab

## Notes

Dataset is loaded using Seaborn:
```python
import seaborn as sns
iris = sns.load_dataset("iris")
