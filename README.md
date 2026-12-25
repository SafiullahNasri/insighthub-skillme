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
└── charts/
    ├── survival_by_class.png
    ├── age_histogram.png
    ├── survival_by_sex.png
    └── correlation_heatmap.png
```

## Roadmap
- [x] Week 1 — Explore a Dataset with Pandas
- [ ] Week 2 — Clean Data and Engineer Features (`titanic_clean.csv`)
- [ ] Week 3 — Train a Prediction Model with scikit-learn
- [ ] Week 4 — Streamlit Dashboard and Write-Up

Technology. Intelligence. Growth.
