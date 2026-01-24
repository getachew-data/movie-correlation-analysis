# Movie Correlation Analysis

## Overview

This project explores correlations between movie-related features such as budget, gross revenue, ratings, runtime, and release year using Python. The goal is to understand which factors are most strongly associated with a movie’s financial and critical performance.

The analysis applies multiple correlation methods and visualizations to identify linear and non-linear relationships in the data.

---

## Objectives

* Analyze relationships between numeric movie features
* Compare different correlation methods
* Visualize key relationships using plots
* Practice data cleaning and exploratory data analysis (EDA)

---

## Dataset

The dataset used in this project is the **Movies Dataset** by Daniel Grijalva, available on Kaggle.

**Source:**
[https://www.kaggle.com/datasets/danielgrijalvas/movies](https://www.kaggle.com/datasets/danielgrijalvas/movies)

⚠️ Due to Kaggle’s licensing terms, the dataset is **not included** in this repository.

To run the notebook:

1. Download `movies.csv` from the link above
2. Place it in a local `data/` folder

---

## Tools & Libraries

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn

---

## Methods Used

* Data cleaning and type conversion
* Handling missing values
* Pearson correlation (linear relationships)
* Spearman correlation (rank-based relationships)
* Kendall correlation (ordinal associations)
* Scatter plots and regression plots for visualization

---

## Key Analysis Steps

* Converted non-numeric variables where necessary
* Selected numeric features for correlation analysis
* Computed correlation matrices
* Sorted correlation pairs to identify strongest relationships
* Visualized budget vs gross revenue trends

---

## Results Summary

The analysis shows that:

* Budget has a strong positive correlation with gross revenue
* Votes are positively correlated with gross earnings
* Ratings show weaker correlations with revenue compared to budget and votes

Correlation strength varies depending on the method used (Pearson, Spearman, Kendall).

---

## Repository Structure

```
correlation-project/
├── notebook.ipynb          
├── README.md               
├── data/
│   ├── movies.csv          # raw dataset from Kaggle
│   ├── movies_clean.csv    # cleaned dataset
├── figures/
│   └── correlation_heatmap.jpg

```

---

## Notes

This project is intended for learning and portfolio purposes, focusing on exploratory data analysis and correlation techniques.

---

### Author

Getachew Alebachew
