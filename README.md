<p align="center">
  <img src="./dataqualipy-banner.png" alt="DataQualiPy banner featuring a magnifier over missing cells and duplicate rows" />
</p>

<h1 align="center">DataQualiPy</h1>

<p align="center"><strong>Inspect dataset quality before analysis or model training.</strong></p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="pandas" />
</p>

<p align="center">
  <a href="#quick-start">Quick start</a> ·
  <a href="#what-you-get">What you get</a> ·
  <a href="#quality-score">Quality score</a> ·
  <a href="#repository-guide">Repository guide</a>
</p>

## Overview

**DataQualiPy** is a lightweight Python library for auditing tabular data. Give it a CSV path or a pandas DataFrame to see how much data is missing, how many rows are duplicates, and which columns need a closer look. It returns dictionaries you can print in a notebook or use in a preprocessing script.

## Quick start

Run the source from a local checkout. The current checkout has an empty `pyproject.toml`, so these commands make `src` available directly.

**Windows PowerShell**

```powershell
git clone https://github.com/devidutta3/DataQualipy.git
cd DataQualipy
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install pandas
$env:PYTHONPATH = "src"
.\.venv\Scripts\python.exe
```

**macOS or Linux**

```bash
git clone https://github.com/devidutta3/DataQualipy.git
cd DataQualipy
python3 -m venv .venv
.venv/bin/python -m pip install pandas
export PYTHONPATH=src
.venv/bin/python
```

Try a dataset with one duplicate row and one missing value.

```python
import pandas as pd
from dataqualipy import DataAudit

df = pd.DataFrame({
    "student": ["Asha", "Asha", "Ravi"],
    "marks": [88, 88, None],
})

audit = DataAudit(df)
print(audit.run())

marks = audit.profile()["column_profiles"]["marks"]
print(marks["missing_percentage"])
```

```text
{'rows': 3, 'columns': 2, 'missing_values': 1, 'duplicates': 1, 'quality_score': 50.0}
33.33
```

For a local CSV, use `DataAudit("students.csv")` with the same methods.

## What you get

| Call | Output |
| --- | --- |
| `DataAudit(data).run()` | Row and column counts, total missing cells, duplicate rows after the first occurrence, and a heuristic score |
| `DataAudit(data).profile()` | Dataset dimensions and per-column types, missing counts and percentages, distinct non-null counts, and numeric statistics |
| `DatasetProfiler(df).profile()` | The same detailed profile when working directly with a pandas DataFrame. Import it from `dataqualipy.profiler`. |

Numeric columns report the mean, median, sample standard deviation, minimum, and maximum when available. Boolean columns receive the regular column profile.

> In the example, only one of six cells is missing, but one third of the `marks` values are missing. Check the column profile before deciding how to handle a feature or target.

## Quality score

The score subtracts the fraction of missing cells and the fraction of duplicate rows from 1, then multiplies by 100. It is floored at zero and rounded to two decimal places. A dataset with zero cells scores `0.0`.

Use the score as a quick signal for missing data and duplicate rows. Check domain rules separately, such as whether marks fall within the allowed range.

## Repository guide

| Path | Role |
| --- | --- |
| [`src/dataqualipy/__init__.py`](src/dataqualipy/__init__.py) | Exposes the public `DataAudit` entry point |
| [`src/dataqualipy/core.py`](src/dataqualipy/core.py) | Loads datasets and calculates the audit summary |
| [`src/dataqualipy/profiler.py`](src/dataqualipy/profiler.py) | Builds the column-level profile |
| [`tests/`](tests) | Tests the profiler and the public audit interface |

To run the tests, first set `PYTHONPATH` as shown above. On Windows:

```powershell
.\.venv\Scripts\python.exe -m pip install pytest
.\.venv\Scripts\python.exe -m pytest -q
```

On macOS or Linux:

```bash
.venv/bin/python -m pip install pytest
.venv/bin/python -m pytest -q
```
