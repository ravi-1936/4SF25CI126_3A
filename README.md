# Milestone-2: Exploratory Data Analysis (EDA) and Feature Engineering

## Project Overview
A simple, beginner-friendly EDA and Feature Engineering project on the **Google Play Store Apps** dataset using only core **Pandas**, **NumPy**, and basic **Matplotlib**.

## Dataset Source
- **File:** `googleplaystore.csv` (automatically downloaded by the notebook on first run)
- **URL:** https://raw.githubusercontent.com/krishnaik06/playstore-Dataset/main/googleplaystore.csv
- **Raw Size:** 10,841 rows x 13 columns

## Files Included
- `playstore_analysis.ipynb` — Complete notebook covering Tasks 1 to 5
- `README.md` — Project overview and run instructions
- `requirements.txt` — Required Python libraries
- `googleplaystore.csv` — Auto-downloaded when you run the notebook (place it in this folder before uploading to GitHub)
- `googleplaystore_processed.csv` — Created automatically when you run the notebook

## How to Run
1. Install packages:
   ```bash
   pip install -r requirements.txt
   ```
2. Open and run all cells in `playstore_analysis.ipynb`:
   ```bash
   jupyter notebook playstore_analysis.ipynb
   ```

## What the Notebook Does
1. **Task 1:** Loads `googleplaystore.csv`, checks shape, memory usage, columns, data types, and summary statistics.
2. **Task 2:** Drops exact duplicates and invalid shifted rows, parses `Reviews`, `Installs`, `Price`, `Size_MB`, and `Last Updated`, deduplicates apps by keeping the highest `Reviews` count, imputes missing values, and detects outliers using IQR.
3. **Task 3:** Plots 8 basic Matplotlib charts inline (no saved image files) and prints 10 observations directly from the data.
4. **Task 4:** Creates 16 engineered features (date/time, math/log transforms, revenue proxy, genre parsing, binning, and category aggregations) and validates their nulls and data types.
5. **Task 5:** Compares original vs. processed shapes and exports `googleplaystore_processed.csv`.

## Submission Checklist
- Rename your **public** GitHub repository to `USN_SECTION` (for example, `4SF35CI223_3C`).
- Run the notebook once so `googleplaystore.csv` and `googleplaystore_processed.csv` are created.
- Upload `playstore_analysis.ipynb`, `googleplaystore.csv`, `googleplaystore_processed.csv`, `README.md`, and `requirements.txt`.
