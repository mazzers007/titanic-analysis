# Titanic Survival Analysis

## Overview

This project analyzes the Titanic dataset from [Kaggle](https://www.kaggle.com/c/titanic) to explore factors influencing passenger survival. Using Python, pandas, SQLite, and visualization libraries, we preprocess the data, calculate descriptive statistics, query the dataset, and visualize survival patterns. The analysis is conducted in a Jupyter notebook, and a 200-word summary of findings is included in the notebook output. The project is hosted on GitHub.

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/your-username/titanic-analysis.git
cd titanic-analysis
```

### 2. Install dependencies

Ensure Python 3.8+ is installed. Then install the required packages:

```bash
pip install -r requirements.txt
```

### Requirements (`requirements.txt`)

```
pandas==2.2.2
numpy==1.26.4
matplotlib==3.9.2
seaborn==0.13.2
jupyter==1.0.0
sqlite3
```

## Dataset

The dataset (`train.csv`) is sourced from [Kaggle’s Titanic dataset](https://www.kaggle.com/c/titanic).

### Key features:

- `Pclass`: Passenger class (1, 2, 3)  
- `Sex`: Gender  
- `Age`: Age  
- `Fare`: Ticket fare  
- `Survived`: Survival status (0 = No, 1 = Yes)

📥 **Download `train.csv` from Kaggle and place it in your working directory.**

## Usage

Run the Jupyter notebook to perform the analysis, including data preprocessing, SQLite queries, statistical analysis, and visualizations:

```bash
jupyter notebook "Titanic Data Analysis - Project 1.ipynb"
```

## Methodology

### 🔧 Data Preprocessing

- Imputed missing `Age` values with the median.
- Dropped `Cabin` due to excessive missing data.
- Loaded data into a pandas DataFrame.

### 🗄️ SQLite Queries

Example query:

```sql
SELECT AVG(Age) FROM titanic WHERE Survived = 1;
```

- Stored data in a local SQLite database for querying.

### 📊 Statistical Analysis

- Calculated mean `Fare` by `Pclass`.
- Analyzed survival rates by:
  - `Sex`
  - `Pclass`
  - `Age` groups

### 📈 Visualizations

- **Bar plot**: Survival rate by Sex  
- **Histogram**: Age distribution  
- **Boxplot**: Fare distribution by Pclass

## Summary

A 200-word summary of key findings is included as markdown output in the final notebook cell.

## Results

- **Mean Fare by Class**:
  - 1st Class: ~$84
  - 2nd Class: ~$20
  - 3rd Class: ~$13

- **Survival Insights**:
  - Females had a higher survival rate (~74%) compared to males (~19%)
  - 1st-class passengers had the highest survival rate (~63%)
  - Younger passengers (<15 years) exhibited higher survival rates

📝 All plots and output are shown in the `Titanic Data Analysis - Project 1.ipynb` notebook.

## Contributing

Want to contribute? Follow these steps:

1. **Fork** the repository  
2. **Create a new branch**  
   ```bash
   git checkout -b feature/your-feature
   ```
3. **Commit your changes**  
   ```bash
   git commit -m "Add feature"
   ```
4. **Push to your branch**  
   ```bash
   git push origin feature/your-feature
   ```
5. **Open a pull request**

---

🧊 Thank you for checking out this project!
