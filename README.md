# Task 2: Exploratory Data Analysis (EDA)

## Overview

This project performs Exploratory Data Analysis on the Titanic dataset to understand the data using descriptive statistics and visualizations. The goal is to uncover patterns, trends, relationships, and anomalies before any machine learning modeling.

## Objective

- Generate summary statistics for numeric and categorical features.
- Visualize distributions using histograms and boxplots.
- Explore feature relationships using a pairplot and correlation matrix.
- Identify patterns, trends, and anomalies.
- Draw basic feature-level inferences from the visuals.

## Dataset

The Titanic dataset contains information about 891 passengers, including:

- Passenger class
- Name
- Sex
- Age
- Number of siblings/spouses aboard
- Number of parents/children aboard
- Ticket number
- Fare
- Cabin
- Port of embarkation
- Survival status

Target variable:

- `Survived`: 1 = survived, 0 = did not survive

## Tools and libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Plotly (optional interactive charts)

## Analysis workflow

### 1. Data loading and inspection

- Loaded the dataset with Pandas.
- Checked shape, data types, and missing values.
- Reviewed unique values and category counts.

### 2. Summary statistics

- Used `describe()` for count, mean, standard deviation, minimum, maximum, and quartiles.
- Added median and missing-value counts for each numeric column.
- Summarized categorical columns using `describe(include="object")`.

### 3. Distribution analysis

- Created histograms for `Age`, `Fare`, `SibSp`, and `Parch`.
- Created boxplots for the same numeric features.
- Compared `Age` and `Fare` distributions across survival status.

### 4. Relationship analysis

- Built a correlation heatmap for all numeric features.
- Used a pairplot colored by survival status to inspect feature separation.
- Compared survival counts across `Sex`, `Pclass`, and `Embarked`.

### 5. Pattern and anomaly detection

- Detected `Fare` outliers using the IQR method.
- Inspected the highest-fare passengers.
- Analyzed survival rates by family size.
- Compared age distributions across passenger classes.

## Key visualizations

- Histograms of numeric features
- Boxplots of numeric features
- Boxplots of age and fare by survival
- Correlation heatmap
- Pairplot by survival status
- Count plots by sex and passenger class
- Survival rate by family size
- Interactive age histogram with Plotly

## Key insights

- Female passengers had a much higher survival rate than male passengers.
- First-class passengers survived more often than second- and third-class passengers.
- Higher fares are associated with higher survival, largely because fare reflects passenger class.
- Most passengers were between 20 and 40 years old.
- `Fare` is strongly right-skewed and contains many outliers.
- Passengers traveling with small families had better survival rates than those traveling alone or in very large families.
- `Cabin` has the highest number of missing values, followed by `Age`.
- `Fare` and `Pclass` are negatively correlated, which makes sense because first-class tickets cost more.

## Anomalies found

- A small number of passengers paid extremely high fares compared to the rest.
- A few passengers had unusually high ages.
- `Cabin` is missing for roughly 77% of passengers.
- Some passengers traveled with unusually large families.

## Project structure

```text
task2-eda/
├── Titanic.ipynb
├── Titanic-Dataset.csv
├── requirements.txt
├── README.md
└── outputs/
    ├── histograms.png
    ├── boxplots.png
    ├── boxplots_by_survival.png
    ├── correlation_heatmap.png
    ├── pairplot.png
    ├── survival_by_sex.png
    ├── survival_by_class.png
    ├── survival_by_family_size.png
    └── fare_outliers.csv
```

## How to run

1. Install the required libraries:

```bash
pip install -r requirements.txt
```

2. Place `titanic.csv` in the project folder.

3. Run the notebook:

```bash
jupyter notebook Task2_EDA.ipynb
```

4. Or run the script:

```bash
python eda.py
```

## requirements.txt

```text
pandas
numpy
matplotlib
seaborn
plotly
```

## What I learned

- How to summarize data using descriptive statistics.
- How to choose the right chart for numeric and categorical features.
- How to read correlation matrices and pairplots.
- How to detect outliers with boxplots and the IQR method.
- How to turn visual patterns into clear, feature-level insights.

## Author

Shobhish — BCA graduate specializing in AI/ML and Robotics
