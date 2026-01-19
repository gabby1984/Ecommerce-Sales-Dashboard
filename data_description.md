# Dataset Description

This project uses the **Online Retail Dataset** sourced from Kaggle.

Due to file size considerations, the full raw and cleaned datasets are not included in this repository.

## Data Cleaning Summary
- Removed records with missing Customer IDs
- Excluded cancelled transactions (InvoiceNo starting with "C")
- Removed negative or zero quantities and prices
- Cleaned product descriptions
- Created Total Sales (Quantity × Unit Price)
- Extracted date features (year, month, day, hour)
- Removed duplicates using business keys in Power Query

## Access to Full Dataset
The original dataset is publicly available on Kaggle:
https://www.kaggle.com/datasets/carrie1/ecommerce-data
