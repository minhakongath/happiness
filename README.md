# 📊 Data Analysis using Histograms

Data source:https://www.kaggle.com/datasets/ajaypalsinghlo/world-happiness-report-2021?authuser=4
## 📌 Project Overview

This project focuses on analyzing numerical data using histograms. Histograms help to understand the distribution, spread, and patterns of different variables in the dataset.

---

## 📂 Dataset

The dataset contains multiple numerical features such as:

* GDP per Capita
* Life Expectancy
* Social Support
* Happiness Score
* Freedom
* Generosity
* Dystopia + Residual

---

## 🛠️ Tools Used

* Python
* Pandas
* Seaborn
* Matplotlib

---

## 📈 Methodology

* Selected all numerical columns from the dataset
* Used histogram plots to visualize distributions
* Applied KDE (Kernel Density Estimation) for smooth curves
* Analyzed shape, spread, and outliers

---

## 🔍 Key Insights

* GDP shows high inequality with a right-skewed distribution
* Life expectancy is mostly consistent across countries
* Social support values are closely grouped
* Happiness scores are normally distributed
* Some variables show outliers indicating extreme values

---

## 📊 Visualization Code

```python
import seaborn as sns
import matplotlib.pyplot as plt

for col in df.select_dtypes(include='number'):
    plt.figure(figsize=(5,4))
    
    sns.histplot(
        data=df,
        x=col,
        bins=20,
        color="purple",
        kde=True
    )
    
    plt.title(col)
    plt.show()


  
