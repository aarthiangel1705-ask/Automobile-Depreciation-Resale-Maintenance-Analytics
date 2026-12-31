
# Automobile Depreciation, Resale & Maintenance Analytics

A Python data analytics project that studies how cars lose value, what they cost to keep, and how import type, fuel type and ownership history affect this.

## Dashboard

![Power BI dashboard](dashboard.png)

## Project Files

| File | What it is |
|---|---|
| `MAIN_PROJECT_ Automobile-Depreciation-Resale-Maintenance-Analytics.ipynb` | Python analysis notebook |
| `Automobile Depreciation, Resale & Maintenance Analytics ().xlsx` | Raw dataset (used by the notebook) |
| `Automobile_Depreciation_Resale_Maintenance_Analytics.csv` | Raw dataset in CSV |
| `main project ppi.pbix` / `.pdf` | Power BI dashboard and its PDF export |
| `Automobile_Analytics_Project_Report.docx` | Project report |

## Description

Car buyers often compare only the showroom price and overlook depreciation and maintenance. This project analyses 2,060 car records with 31 columns using pandas, NumPy, Matplotlib, Seaborn and Plotly in Google Colab.

It covers data cleaning, exploratory analysis, 5 insight sets with 15 charts, a simple resale price prediction, sell-or-keep advice an insights dashboard and a one-page Power BI dashboard.

## Objectives

- **Depreciation and resale value:** which brands and models keep their value best
- **Imported vs local cars:** depreciation, spare parts and maintenance across Made in India, CKD and CBU cars
- **Total cost of ownership:** purchase price against 5-year ownership cost
- **Fuel type and usage:** fuel type share, running cost and effect of kilometres driven
- **Resale price drivers:** new price, age, kilometres, owner type and popularity

## Dataset

| Item | Details |
|---|---|
| Domain | Automobile analytics |
| Format | Excel (.xlsx) |
| Size | 2,060 records (including 60 duplicates), 31 columns |
| Period | Manufactured 2012 to 2023, sold 2013 to 2026 |
| Source | Simulated dataset prepared for academic analysis |
| Real-world reference | Vehicle Dataset from CarDekho (Kaggle) |

| Group | Columns |
|---|---|
| Car details | Car_ID, Brand, Model, Segment, Body_Type, Fuel_Type, Transmission, Engine_CC, Color, City |
| Import details | Origin_Country, Import_Type, Import_Duty_Percent |
| Usage and history | Manufacture_Year, Sale_Year, Sale_Month, Kms_Driven, Owner_Type, Accident_History |
| Price and cost | New_Price_Lakh, Resale_Price_Lakh, Avg_Spare_Parts_Cost_INR, Annual_Maintenance_Cost_INR, Insurance_Cost_INR, Fuel_Cost_Per_100km_INR |
| Service and market | Days_To_Sell, Service_Visits_Per_Year, Warranty_Years, Units_Sold_Last_Year, Google_Trend_Score, Customer_Rating |

## Project Workflow

| Step | What it covers |
|---|---|
| 1. Data overview | head, info, shape, dtypes, describe, missing values |
| 2. Pre-processing | Cleaning, type conversion, derived columns, outlier check, log transformation, filtering, aggregation |
| 3. EDA | Value counts, correlation, groupby, pivot table, statistics, skewness, kurtosis |
| 4. Visualization | Univariate, bivariate and multivariate charts with interpretation |
| 5. Analysis types | Descriptive, diagnostic, predictive and prescriptive |
| 6. Insights | 5 insight sets with 15 charts, combined into one dashboard |

## Data Cleaning

- Removed 60 duplicate rows (2,060 to 2,000)
- Removed 60 rows without a resale price, leaving 1,940 rows
- Converted numbers stored as text into numeric columns
- Removed extra spaces from text, giving 16 clean brand names
- Restored `None` in Accident_History, which pandas had read as missing
- Filled other missing values with the median (numeric) or mode (text)
- Set Engine_CC to 0 for electric cars
- Counted outliers with the IQR method and kept them as valid records
- Applied a log transform to resale price (skewness 3.08 to 0.80)

New columns: Car_Age, Depreciation_Pct, Yearly_Depreciation_Pct, Ownership_Cost_5yr_Lakh, Parts_to_Price_Ratio, Kms_Per_Year, Maintenance_per_1000km, Resale_Log

Ownership_Cost_5yr_Lakh is the value lost so far plus 5 years of maintenance. Fuel and insurance are not included.

## Key Findings

- The average car is 4.7 years old, has run 51,854 km and has lost 42.3% of its new price.
- Jaguar Land Rover loses value fastest (12.7% a year), followed by Audi (12.5%). Toyota (8.2%) and Maruti Suzuki (8.9%) lose the least.
- CBU and CKD cars lose about 48% to 49% of their value, against 40.0% for Made in India cars. Their spare parts cost about 2.6 to 3 times more.
- Luxury cars lose 53.8% of their value, against 39.1% for Economy cars.
- Electric cars have about 78% lower fuel cost per 100 km than petrol, and about 21% lower median maintenance per 1,000 km.
- New price has the strongest link with resale price (correlation 0.85).
- The median resale price of first-owner cars is about 33% higher than that of second-owner cars.
- Popularity has almost no link with depreciation (correlation -0.06).

## Prediction and Recommendations

The price estimate uses the average depreciation for each segment and car age, learned from 80% of the data and tested on the other 20%.

- **Average error:** 0.88 lakh

| Segment | Value of a 10 lakh car after 3 years | Advice at 3 years |
|---|---|---|
| Economy | 6.91 lakh | Keep 1 more year |
| Mid | 6.82 lakh | Keep 1 more year |
| Premium | 6.35 lakh | Sell now |
| Luxury | 5.74 lakh | Sell now |

"Sell now" means the car is expected to lose more than 12% of its value in the next year. The 12% limit is an assumption, and Mid (11.95%) is very close to it.

Lowest 5-year cost among models under 10 lakh: Brezza, Swift, Baleno, Dzire and Ertiga.

The analysis is based on a simulated academic dataset, so the findings demonstrate the method and should not be used as market advice.<img width="1305" height="735" alt="Screenshot 2026-12-29 030459" src="https://github.com/user-attachments/assets/f8e0b67a-dd7d-45c4-94eb-cce118a9f001" />


## Getting Started

### Dependencies

- Google Colab, or Python 3.9+ with Jupyter Notebook
- pandas, numpy, matplotlib, seaborn, plotly, openpyxl
- Power BI Desktop (to open the `.pbix` file)
- Internet connection (the dataset is read from GitHub)

### Installing

```bash
git clone https://github.com/aarthiangel1705-ask/Automobile-Depreciation-Resale-Maintenance-Analytics.git
pip install pandas numpy matplotlib seaborn plotly openpyxl notebook
```

Google Colab usually has these libraries already installed.

### Executing Program

1. Open the project notebook (.ipynb) in [Google Colab](https://colab.research.google.com/) or Jupyter.
2. Select **Runtime > Run all** (Colab) or **Run > Run All Cells** (Jupyter).
3. The insights dashboard is saved as `Automobile-Depreciation-Resale-Maintenance-Analytics.png`.

## Help

- `NameError: name 'chart_01' is not defined`: run the chart function cells before the dashboard cell.
- `No module named 'google.colab'`: outside Colab, delete the lines `from google.colab import files` and `files.download(...)`.
- `Missing optional dependency 'openpyxl'`: run `pip install openpyxl`.
- Numbers look different: restart the session and run all cells from the top.

## Future Scope

- Extend the analysis with larger and more recent market data from multiple sources
- Apply regression and other machine learning models and compare their prediction error
- Include fuel and insurance costs in the ownership cost calculation
- Build a web app to estimate the resale value of a car

## Author

Aarthi ([@aarthiangel1705-ask](https://github.com/aarthiangel1705-ask))

## Version History

- 0.1: Initial release

## Acknowledgments

- Vehicle Dataset from CarDekho (Kaggle), used as a real-world reference
- [awesome-readme](https://github.com/matiassingers/awesome-readme) for README ideas
