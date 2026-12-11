# Task 2: Exploratory Data Analysis (Titanic)

Elevate Labs AI & ML Internship, Task 2.

## Objective
Understand the Titanic dataset using summary statistics and visualizations.

## Tools
Python, Pandas, NumPy, Matplotlib, Seaborn, Plotly

## What I did
1. Loaded the dataset and checked shape, dtypes and missing values.
2. Generated summary statistics (mean, median, std, skew, kurtosis).
3. Plotted histograms and boxplots for the numeric features and counted outliers with the IQR rule.
4. Built a correlation heatmap and a pairplot to look at feature relationships.
5. Looked at survival patterns by sex, class, embarked port and age group.
6. Made interactive Plotly charts (saved as HTML).
7. Checked skewness and tried a log transform on Fare.
8. Wrote down the key findings and answered the interview questions.

## Key findings
- Overall survival rate is about 38%.
- Sex is the strongest factor: females about 74% vs males about 19%.
- Class matters: 1st about 63%, 2nd about 47%, 3rd about 24%.
- Fare is heavily right-skewed (skew about 4.8) and a log transform fixes most of it.
- Age has about 20% missing values and Cabin about 77%.
- Children had a higher survival rate than adults; the oldest group had the lowest.
- No strong multicollinearity among numeric features. Pclass and Fare are moderately correlated (about -0.55).

## Files
| File | Description |
|---|---|
| `EDA_Titanic.ipynb` | Full analysis notebook with outputs |
| `titanic.csv` | Dataset |
| `images/` | Saved plots (PNG) and interactive Plotly charts (HTML) |
| `requirements.txt` | Python libraries needed |

## How to run
```bash
pip install -r requirements.txt
jupyter notebook EDA_Titanic.ipynb
```
