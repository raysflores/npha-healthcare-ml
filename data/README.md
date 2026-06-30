# Data

The dataset used in this project is the **National Poll on Healthy Aging (NPHA)** from the University of Michigan, hosted on the UCI Machine Learning Repository.

**Download:** https://archive.ics.uci.edu/dataset/936/national+poll+on+healthy+aging+(npha)

After downloading, place `NPHA-data.csv` in this `data/` directory and update the path in the notebook:

```python
data_path = "data/NPHA-data.csv"
```

The dataset is not included in this repository due to licensing terms. Please download it directly from UCI.

## Dataset Summary

| Property | Value |
|---|---|
| Observations | 714 |
| Features | 14 (all categorical) |
| Target | Number of Doctors Visited (binned: 0–1, 2–3, 4+) |
| Population | U.S. adults aged 65–80 |
| Source | University of Michigan NPHA Survey, 2017 |
| Missing values | None |
