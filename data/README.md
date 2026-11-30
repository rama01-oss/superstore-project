# Data

The raw data file is not committed to this repository. Please download it yourself:

1. Go to https://www.kaggle.com/datasets/vivek468/superstore-dataset-final (a free Kaggle account is required).
2. Download the dataset. You will get `archive.zip`, which contains `Sample - Superstore.csv`.
3. Do one of the following:
   - **Colab:** upload `archive.zip` to the Files panel (the notebook unzips it and creates `superstore.csv`).
   - **Local:** put `archive.zip` or `superstore.csv` in `notebooks/` or in this `data/` folder.

## Files created by the notebook

| File | Description |
|---|---|
| `superstore.csv` | Copy of `Sample - Superstore.csv`, renamed by the notebook |
| `superstore_clean.csv` | Cleaned data with the new columns (Year, Month, Shipping Days, Profit Margin, Discount Band) |

## About the dataset

Sales and profit records of a US superstore, 2014–2017, with order, shipping, customer, product, region, discount and profit information. The CSV may not be UTF-8, so the notebook tries several encodings when loading it.
