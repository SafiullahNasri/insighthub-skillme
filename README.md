# InsightHub: Interactive Data Intelligence & ML Dashboard

**SkillMe Data Science Internship — Safiullah Nasri**

A 4-week project exploring the Titanic dataset end to end:
Week 1 explore with Pandas → Week 2 clean & engineer features → Week 3 train scikit-learn models → Week 4 Streamlit dashboard.

## Week 1 — Explore a Dataset with Pandas ✅

Notebook: [`week1_titanic_exploration.ipynb`](week1_titanic_exploration.ipynb)

What it does:
- Loads the Titanic dataset with `seaborn.load_dataset('titanic')` (891 passengers, 15 columns)
- Inspects it with `.head()`, `.info()` and `.describe()`
- Finds missing values with `.isnull().sum()` — `deck`: 688 missing, `age`: 177, `embarked`/`embark_town`: 2 each
- Compares survival with `.groupby()` by passenger class and by sex
- Charts (in [`charts/`](charts/)): survival rate by class, age histogram, survival rate by sex, correlation heatmap (stretch goal)
- Written summary of findings in the final markdown cell

### Key findings
- Overall survival: **38.4%** (342 of 891)
- By class: 1st **63.0%**, 2nd **47.3%**, 3rd **24.2%**
- By sex: female **74.2%**, male **18.9%** — first-class women highest at **96.8%**
- Age (714 known): mean **29.7 years**, median 28

## Week 2 — Clean Data and Engineer Features ✅

Notebook: [`week2_titanic_cleaning_features.ipynb`](week2_titanic_cleaning_features.ipynb) · Cleaned dataset: [`titanic_clean.csv`](titanic_clean.csv) · Chart: [`charts/week2_survival_features.png`](charts/week2_survival_features.png)

What it does:
- Drops columns that leak the answer or duplicate others (`deck` 77% missing, `alive`, `class`, `embark_town`, `who`, `adult_male`, `alone`)
- Fills missing age with the median for each passenger class + sex group (not one global median), keeping an `age_was_missing` flag; fills missing embarked with the mode
- Engineers `family_size`, `is_alone`, `fare_per_person`, `is_child` and age groups, then one-hot encodes sex, embarked and age group
- Saves a model-ready dataset: **891 rows × 20 columns, zero missing values** — no passengers thrown away

### Key findings
- Travelling alone: **30.4%** survived vs **50.6%** with family — but families of 6+: just **14.9%**
- Families of 2–3 survived best at **56.3%**
- Children: **58.0%** · Seniors: **22.7%**

## How to open and run

### Option A — Jupyter locally
```bash
pip install -r requirements.txt
jupyter notebook week1_titanic_exploration.ipynb
```
Then run all cells top to bottom (Kernel → Restart & Run All). Charts are saved into `charts/`.

### Option B — Google Colab
Upload `week1_titanic_exploration.ipynb` to [Google Colab](https://colab.research.google.com), then Runtime → Run all. Pandas, seaborn and matplotlib are pre-installed there.

> Note: `seaborn.load_dataset('titanic')` downloads the dataset on first run, so an internet connection is needed once.

## Project structure
```
insighthub/
├── README.md
├── requirements.txt
├── week1_titanic_exploration.ipynb
├── week2_titanic_cleaning_features.ipynb
├── titanic_clean.csv
└── charts/
    ├── survival_by_class.png
    ├── age_histogram.png
    ├── survival_by_sex.png
    ├── correlation_heatmap.png
    └── week2_survival_features.png
```

## Roadmap
- [x] Week 1 — Explore a Dataset with Pandas
- [x] Week 2 — Clean Data and Engineer Features (`titanic_clean.csv`)
- [ ] Week 3 — Train a Prediction Model with scikit-learn
- [ ] Week 4 — Streamlit Dashboard and Write-Up

Technology. Intelligence. Growth.
