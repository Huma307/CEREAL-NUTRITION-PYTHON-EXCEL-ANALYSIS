# 🥣 Cereal Nutrition Analysis Using Python

## 📌 Project Overview

This project focuses on exploring, filtering, analysing, and visualising cereal nutrition data using Python.

The main objective is to understand the nutritional characteristics of different cereals, compare cereals based on their nutritional values, and analyse trends across different cereal manufacturing companies.

The project uses **Pandas** for data manipulation and analysis and **Matplotlib** for data visualisation.

## 🎯 Objectives

- Explore and understand the cereal nutrition dataset.
- Identify missing values and examine dataset structure.
- Filter cereals based on nutritional criteria.
- Find cereals with the highest protein content.
- Calculate sugar ratios for different cereals.
- Compare nutritional values across companies.
- Create visualisations to identify patterns and relationships.

## 🛠️ Technologies Used

- **Python** – Programming language
- **Pandas** – Data cleaning, manipulation and analysis
- **Matplotlib** – Data visualisation
- **Jupyter Notebook** – Development environment

## 📂 Project Structure

```text
Cereal-Nutrition-Analysis/
│
├── cereal_project.ipynb
├── Cereal_Nutrition_Small.csv
├── new cereal analysis.csv
└── README.md
```

## 📊 Project Workflow

### 1. Basic Data Exploration

- Checked the number of cereals in the dataset.
- Examined column names and dataset structure.
- Generated descriptive statistics for numerical columns.
- Checked for missing values.

### 2. Filtering and Sorting

Analysed cereals based on different nutritional conditions:

- Cereals containing more than 140 calories.
- Cereals containing less than 5 grams of sugar.
- Cereals based on fiber content.
- Identified the cereal with the highest protein content.

### 3. Feature Engineering

Created a new column called `sugar_ratio`:

```python
df["sugar_ratio"] = df["sugars"] / df["calories"]
```

This helps compare the sugar content relative to the calorie content of cereals.

Also identified the top 5 cereals with the lowest sugar ratios.

### 4. Grouping and Aggregation

Used Pandas grouping functions to:

- Count the number of cereals produced by each company.
- Calculate the average calorie count per company.
- Calculate average sugar and fiber content per company.

### 5. Data Visualisation

Created four visualisations using Matplotlib:

**Bar Chart:** Average calorie count by company.

**Histogram:** Distribution of sugar content across cereals.

**Scatter Plot:** Relationship between calories and sugar content.

**Pie Chart:** Distribution of cereals across different companies.

## 📈 Key Analysis Techniques

| Technique | Purpose |
|---|---|
| `df.shape` | Check dataset dimensions |
| `df.info()` | Understand dataset structure |
| `df.describe()` | Generate statistical summaries |
| `df.isnull().sum()` | Identify missing values |
| Boolean filtering | Filter cereals based on nutrition |
| `sort_values()` | Sort cereals by nutritional values |
| `groupby()` | Compare data across companies |
| `value_counts()` | Count cereals by company |
| `to_csv()` | Export the analysed dataset |

## 🚀 How to Run the Project

1. Clone this repository:

```bash
git clone https://github.com/your-username/Cereal-Nutrition-Analysis.git
```

2. Navigate to the project folder:

```bash
cd Cereal-Nutrition-Analysis
```

3. Install the required libraries:

```bash
pip install pandas matplotlib jupyter
```

4. Open Jupyter Notebook:

```bash
jupyter notebook
```

5. Open `cereal_project.ipynb` and run the cells.

**Note:** Make sure `Cereal_Nutrition_Small.csv` is available in the project directory before running the notebook.

## 📁 Output

The analysed dataset is exported into a new CSV file:

`new cereal analysis.csv`

This file contains the original dataset along with the newly created `sugar_ratio` column.

## 💡 Learning Outcomes

Through this project, I gained practical experience in:

- Working with datasets using Pandas.
- Performing exploratory data analysis (EDA).
- Filtering and sorting data.
- Applying grouping and aggregation techniques.
- Creating new features from existing columns.
- Visualising data using different chart types.
- Exporting processed datasets into CSV files.

## 👩‍💻 Author

**[Your Name]**

GitHub: [Your GitHub Profile](https://github.com/your-username)

---

⭐ If you find this project interesting, feel free to explore the notebook!
