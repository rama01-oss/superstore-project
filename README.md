# Superstore Sales & Profit Analysis

**Course:** 2323 CIS – Introduction to Data Science | King Khalid University, College of Computer Science

**Project:** Labs 14–15 – Group Lab Project

## 1. Objective

Which factors (discounts, product category, region, customer segment) affect profit in the Superstore, and where is the store losing money?

Sub-questions:
1. Do higher discounts lead to lower (or negative) profit?
2. Which categories, sub-categories and regions are the most and least profitable?
3. How do sales and profit change over time?

## 2. Data Source

- **Dataset:** Superstore Dataset (Sales & Profits of a Superstore)
- **Source:** Kaggle – https://www.kaggle.com/datasets/vivek468/superstore-dataset-final
- **File:** `archive.zip`, which contains `Sample - Superstore.csv`
- The raw data is **not** stored in this repository. See [`data/README.md`](data/README.md) for how to obtain it.

## 3. Repository Structure

```
superstore-project/
├── README.md
├── .gitignore
├── notebooks/
│   └── analysis.ipynb      # full analysis (all 5 phases)
├── data/
│   └── README.md           # how to get the data
└── outputs/
    └── figures/            # charts saved by the notebook
```

## 4. How to Run

**Option A – Google Colab (recommended)**
1. Open `notebooks/analysis.ipynb` in Google Colab.
2. Download `archive.zip` from the Kaggle link above.
3. Upload `archive.zip` to the Colab Files panel (folder icon on the left), or upload it when the notebook asks.
4. Choose **Runtime → Restart and run all**. The notebook unzips the file and renames it to `superstore.csv` automatically.

**Option B – Local Jupyter**
1. Install the requirements: `pandas`, `numpy`, `matplotlib`, `jupyter`.
2. Place `archive.zip` (or `superstore.csv`) in `notebooks/` or `data/`.
3. Run all cells from the first to the last.

Running the notebook produces `superstore_clean.csv` (the cleaned dataset) and the figures in `outputs/figures/`.

## 5. Methods

| Phase | Work |
|---|---|
| Data understanding | Shape, columns, types, descriptive statistics, missing values, duplicates, outliers |
| Data preparation | Date conversion (time series), Postal Code fix, new columns (Year, Month, Shipping Days, Profit Margin, Discount Band), `groupby` aggregation, pivot table |
| Visualization | 5 charts: profit by sub-category, discount vs profit, monthly sales and profit, profit by region, profit by customer segment |
| Results | Computed in code, followed by recommendations, limitations and CLO mapping |

## 6. Key Findings

All figures below are computed in section 7 of the notebook.

- **Overall:** $2,297,200.86 in sales and $286,397.02 in profit across 5,009 orders (average discount 15.62%). The store is profitable overall, but some products and discount levels lose money.
- **Discounts:** profit falls as discounts rise. No-discount sales earned $320,987.60 and low discounts (up to 20%) earned $100,785.47. Medium discounts (20–50%) lost $58,817.00 and high discounts (over 50%) lost $76,559.05. Average profit per order line is $66.90 with no discount, but negative for the medium (-$109.53) and high (-$89.44) bands.
- **Categories:** Technology is the most profitable ($145,454.95), followed by Office Supplies ($122,490.80). Furniture earns only $18,451.27 on $741,999.80 in sales, so high sales do not guarantee high profit.
- **Sub-categories:** Copiers lead ($55,617.82). Three sub-categories lose money: Tables (-$17,725.48), Bookcases (-$3,472.56) and Supplies (-$1,189.10).
- **Regions:** West ($108,418.45) and East ($91,522.78) are the strongest; South ($46,749.43) and Central ($39,706.36) are weaker. Furniture in the Central region is a loss (-$2,871.05).
- **Segments:** Consumer earns the most ($134,119.21), then Corporate ($91,979.13) and Home Office ($60,298.68).
- **Time:** sales peak in September, November and December. The highest month is November 2017 ($118,447.82), but profit does not rise in proportion to sales.

## 7. Limitations

- Sample data from one US store, covering 2014–2017.
- No cost, inventory or marketing information.
- Outliers were kept because they are genuine transactions.
- The analysis shows association, not proof of cause.

## 8. Team and Contributions

| Phase | Member | Task |
|---|---|---|
| 1 | Yara | Data loading, understanding, data-quality notes |
| 2 | Reef | Cleaning, transformation, aggregation, pivot |
| 3 | Wasan | Visualizations and interpretation |
| 4 | Shaimaa | Results, recommendations, limitations, CLOs |
| 5 | Rama | README, GitHub, reproducibility test, presentation, final review |

### Team review

Each member reviewed one section written by another member (naming, comments, Markdown explanations, chart readability).

| Reviewer | Section reviewed | Status |
|---|---|---|
| Yara | Phase 2 (Reef): cleaning and aggregation | ✅ Reviewed |
| Reef | Phase 3 (Wasan): visualizations | ✅ Reviewed |
| Wasan | Phase 4 (Shaimaa): results and recommendations | ✅ Reviewed |
| Shaimaa | Phase 5 (Rama): README, repository, presentation | ✅ Reviewed |
| Rama | Phase 1 (Yara): data understanding | ✅ Reviewed |

## 9. Reference

Vivek. *Superstore Dataset (Sales & Profits of a Superstore)*. Kaggle. https://www.kaggle.com/datasets/vivek468/superstore-dataset-final
