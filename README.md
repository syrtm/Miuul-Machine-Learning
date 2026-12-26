# Miuul Machine Learning Camp

Exercises I completed during the Miuul Machine Learning camp (2024).

| Folder | What is inside |
|---|---|
| `Feature Engineering` | Preparing the diabetes dataset for a model |
| `Python Programming for Data Science` | Python basics, list comprehensions and Pandas exercises |
| `datasets` | The two CSV files used in the exercises |

## Diabetes data preparation

[`Diabetes_Feature_Engineering.py`](Feature%20Engineering/Diabetes_Feature_Engineering.py) goes through these steps:

1. Separate numerical and categorical columns and summarize them.
2. Compare each column with the outcome.
3. Limit outliers with the interquartile range.
4. Treat impossible zeros as missing values (a blood pressure of 0, for example) and fill them with the median.
5. Draw a correlation matrix.

It stops before training a model.

## Run it

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
python "Feature Engineering/Diabetes_Feature_Engineering.py"
```

Run it from the project root, because the file paths start there.

---

Built by [Selay Yırtımcı](https://syrtm.github.io)
