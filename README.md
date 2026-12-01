# Day 6 – Exploratory Data Visualizations

## 📌 Project Overview

This project performs Exploratory Data Analysis (EDA) on the classic Iris dataset using Python. It uses Pandas, Matplotlib, and Seaborn to visualize feature distributions, compare flower species, and understand relationships between numerical features.

## 🎯 Objectives

- Explore and understand the Iris dataset.
- Generate scatter plots to visualize feature relationships.
- Analyze feature distributions using histograms.
- Compare numerical features using box plots.
- Calculate correlations between numerical features.
- Create a feature correlation heatmap.
- Save visualizations as high-resolution PNG images.

## 🛠️ Technologies Used

- Python
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## 📊 Dataset Information

The Iris dataset contains 150 flower samples and four numerical features.

**Features:**
- Sepal Length (cm)
- Sepal Width (cm)
- Petal Length (cm)
- Petal Width (cm)

**Species:**
- Setosa
- Versicolor
- Virginica

## 🔍 Exploratory Data Analysis

### 1. Dataset Exploration
- Dataset shape
- Column names
- First five records
- Data types
- Statistical summary

### 2. Scatter Plot Visualization

Visualizes relationships between:
- Sepal Length and Sepal Width
- Petal Length and Petal Width

### 3. Distribution Analysis

Uses histograms to explore the distributions of:
- Sepal Length
- Sepal Width
- Petal Length
- Petal Width

### 4. Box Plot Analysis

Compares sepal length and petal length across the three Iris species.

### 5. Correlation Heatmap

Calculates Pearson correlations between numerical features and displays them using a Seaborn heatmap.

## 📁 Project Structure

```text
Day-6-Exploratory-Data-Visualizations/
│
├── README.md
├── iris_exploration.py
├── Dataset_exploration.ipynb
├── iris_exploration.png
└── iris_correlation.png
```

## ⚙️ Installation

Install the required libraries:

```bash
pip install pandas matplotlib seaborn scikit-learn jupyter
```

## ▶️ How to Run

1. Clone the repository:

```bash
git clone YOUR_REPOSITORY_URL
```

2. Navigate to the project directory:

```bash
cd Day-6-Exploratory-Data-Visualizations
```

3. Run the Python script:

```bash
python iris_exploration.py
```

Alternatively, open `Dataset_exploration.ipynb` in Jupyter Notebook and run the cells.

## 📈 Expected Outputs

The project generates two high-resolution visualization files:

**1. iris_exploration.png**

Contains scatter plots, feature histograms, and box plots.

**2. iris_correlation.png**

Contains a feature correlation heatmap showing relationships between numerical features.

Both images are saved at 300 DPI.

## 🎓 Learning Outcomes

- Learned how to perform exploratory data analysis.
- Understood feature distributions and relationships.
- Practiced creating visualizations using Matplotlib and Seaborn.
- Learned how to interpret correlation heatmaps.
- Generated and saved high-resolution charts.

## 👩‍💻 Author

**Aswini R I**

GitHub: [Aswini-ox](https://github.com/Aswini-ox)

## 🙏 Acknowledgement

This project is based on the Iris Dataset Exploration reference implementation. The Iris dataset is provided through Scikit-learn.
