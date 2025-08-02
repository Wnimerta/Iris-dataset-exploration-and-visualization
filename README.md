# 🌸 Iris Dataset Exploration & Visualization

Welcome to the **Iris Dataset EDA Project**! In this project, I performed a detailed exploratory analysis and visualization of one of the most classic datasets in machine learning — the Iris dataset.

---

## 📂 Dataset Overview

* **Source**: UCI Machine Learning Repository
* **Samples**: 150
* **Features**: Sepal Length, Sepal Width, Petal Length, Petal Width
* **Target Classes**:

  * Iris Setosa
  * Iris Versicolor
  * Iris Virginica

---

## 🎯 Objectives

* Load and understand the structure of the dataset
* Perform univariate and multivariate visualizations
* Identify trends, correlations, and separability of classes

---

## 🧰 Technologies Used

* Python 🐍
* Pandas
* Matplotlib & Seaborn
* Jupyter Notebook

---

## 🧪 Steps Performed

### 1️⃣ Load the Dataset

```python
import seaborn as sns
import pandas as pd
import matplotlib.pyplot as plt

iris = sns.load_dataset('iris')
```

### 2️⃣ Explore the Data

```python
iris.head()
iris.describe()
iris.info()
```

### 3️⃣ Visualize Features

#### 🔹 Pairplot

```python
sns.pairplot(iris, hue='species')
```

#### 🔹 Heatmap (Correlation)

```python
sns.heatmap(iris.corr(), annot=True, cmap='coolwarm')
```

#### 🔹 Boxplot by Species

```python
sns.boxplot(x='species', y='sepal_length', data=iris)
```

#### 🔹 Violin Plot

```python
sns.violinplot(x='species', y='petal_length', data=iris)
```

---

## 🧠 Key Insights

* **Petal length** and **petal width** are highly effective in distinguishing species
* **Setosa** is clearly separable, while **Versicolor** and **Virginica** slightly overlap
* Sepal dimensions show less separability than petal features

---

## 📊 Sample Visuals

* `📸 pairplot`, `📸 boxplot`, `📸 heatmap`

> <img width="943" height="624" alt="image" src="https://github.com/user-attachments/assets/42fd4bef-dcff-4f66-b953-fc727b087e7a" />
<img width="1284" height="844" alt="image" src="https://github.com/user-attachments/assets/9a642160-d6bc-4678-ba05-2ee7b9711884" />
<img width="1177" height="706" alt="image" src="https://github.com/user-attachments/assets/b33d700f-35f4-4f35-94cd-c23bdf973c95" />




---

## 🔗 Resources

* [Iris Dataset on UCI](https://archive.ics.uci.edu/ml/datasets/iris)
* [Seaborn Documentation](https://seaborn.pydata.org/)

---

## 🧑‍💻 Author

**Nimerta Wadhwani**
💼 AI/ML Intern
🔗 [LinkedIn](https://www.linkedin.com/in/nimerta-wadhwani-816362253)

---

## ✅ License

This project is for educational purposes only. Attribution appreciated!
