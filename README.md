# Milestone 2: EDA and Feature Engineering – Google Play Store Apps

## 1. Overview
Exploratory Data Analysis (EDA) and feature engineering on the Google Play Store apps dataset.
The goal is to understand what a Play Store listing looks like, fix its data quality problems, find patterns
(especially around user **Rating**) and build validated date-based features.

## 2. Dataset
- **Source:** <https://raw.githubusercontent.com/krishnaik06/playstore-Dataset/main/googleplaystore.csv>
- **File:** `googleplaystore.csv` (original, unchanged)
- **Size:** 10,841 rows × 13 columns, about 1.1 MB in memory
- **Columns:** App, Category, Rating, Reviews, Size, Installs, Type, Price, Content Rating, Genres, Last Updated, Current Ver, Android Ver
- **Snapshot date:** listings up to August 2018

## 3. Objectives
1. Load and inspect the data with pandas.
2. Find and fix missing values, duplicates, wrong data types and invalid records.
3. Perform univariate, bivariate and multivariate analysis with suitable plots.
4. Engineer meaningful features and validate them (including a data-leakage check).
5. Document findings, limitations and save the processed dataset.

## 4. Methodology
| Step | What was done |
|---|---|
| Understanding | Shape, columns, dtypes, missing values, `describe()`, duplicate and invalid-value checks |
| Cleaning | Removed 1 corrupted, column-shifted row (`Rating = 19`), 483 exact duplicates, 698 repeated app listings and 2 rows with missing `Android Ver`; converted `Reviews`, `Installs` and `Price` to numbers; converted `Size` to `Size_MB`; derived `Type` from `Price`; dropped `Current Ver`; kept missing `Rating` (1,463 apps, 15.1%) and `Size_MB` (1,227 apps, "Varies with device") as NaN |
| Outliers | Box plots + 1.5×IQR rule; real extreme values (huge apps, 400 USD "I am Rich" novelty apps) were all kept |
| EDA | Bar, histogram with KDE, pie, box, scatter, correlation heatmap and pairplot; 11 observations (plus 3 from the engineered features) |
| Feature engineering | 4 date features parsed from `Last Updated`, with validation and a leakage check |
| Output | `googleplaystore_cleaned.csv` |

**Result:** 10,841 × 13 → **9,657 × 15** (12 cleaned columns + 4 engineered features − 1 dropped raw date column).

## 5. Key findings
- A few categories dominate: FAMILY, GAME and TOOLS hold 37.5% of apps.
- 92.2% of apps are free; ratings are high and compressed (mean 4.17, median 4.3; 76.7% of rated apps have 4.0 or more).
- Popularity is extremely skewed (median 967 reviews vs mean 216,637).
- Reviews and installs are correlated (r = 0.63), but Rating is almost uncorrelated with reviews, installs, price and size (|r| ≤ 0.063).
- Average rating varies by category (3.97 DATING to 4.44 EVENTS).
- Paid apps are rated slightly higher than free apps (4.26 vs 4.17), but the gap is small.
- Recently updated apps tend to be rated higher (`Days_Since_Update` r = −0.13 with `Rating`). 65.1% of apps were last updated in 2018, and only 13.7% of updates happen on weekends.

## 6. Engineered features
| Feature | Logic |
|---|---|
| `Update_Year` | Year parsed from `Last Updated` |
| `Update_Month` | Month number parsed from `Last Updated` |
| `Update_Weekday` | Weekday of the update (0 = Monday … 6 = Sunday), computed from the date |
| `Days_Since_Update` | Days between the app's update and the newest update in the data (8 Aug 2018) |

Validation: correct dtypes, no missing values, sensible value ranges, category frequencies and a spot-check against the original date text.
The leakage check (target = `Rating`) is documented in the notebook: none of the engineered features uses `Rating`.
The weak signal of these features (|r| ≤ 0.13 with `Rating`) means `Rating` is not an easy prediction target.

## 7. Repository structure
```
├── Milestone_2.ipynb                  # complete, executed notebook
├── googleplaystore.csv                # original dataset
├── googleplaystore_cleaned.csv        # cleaned data + engineered features (9,657 × 15)
└── README.md
```

## 8. How to run
```bash
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook Milestone_2.ipynb
```
Keep `googleplaystore.csv` in the same folder as the notebook and run all cells (Kernel → Restart & Run All).
The notebook writes `googleplaystore_cleaned.csv` in that folder.
Developed and tested with pandas 3.x, seaborn 0.13 and matplotlib 3.x.

## 9. Limitations
- Data is a 2018 snapshot, so recency features are relative to 8 Aug 2018; installs are buckets, so exact install counts are unknown.
- The first listing is kept for repeated app names (not necessarily the newest one), and apps listed under two categories keep only one.
- 1,463 ratings and 1,227 sizes remain missing on purpose; models must handle NaN or use an imputer fitted on the training split only.
- Correlations are Pearson on skewed data; group differences were not tested for significance, and small groups (Adults-only apps, years before 2013) are unreliable.
- `Days_Since_Update` uses the newest date in the data as reference; for deployment, use the scoring date instead.
- Only functions and methods from the provided reference notebooks were used (plus basic Python), except `to_csv`, which is needed to save the output.
