# K-Means Clustering Exercise — PRO-C133

Uses a CSV dataset to plot within-cluster sum of squares across candidate cluster counts, then visualizes three clusters and their centroids.

## Setup and usage

Use Python 3 and run commands from the repository root. A virtual environment keeps the project dependencies isolated.

Keep `Data.csv` beside the script. If a recent Seaborn release rejects positional plotting arguments, use named `x` and `y` arguments.

```sh
python -m pip install pandas matplotlib seaborn scikit-learn
python main.py
```

## Repository contents

- [Data.csv](Data.csv)
- [main.py](main.py)
