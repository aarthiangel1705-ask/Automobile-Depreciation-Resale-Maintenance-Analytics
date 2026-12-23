# Automobile Depreciation, Resale & Maintenance Analytics

A Python data analytics project that studies how cars lose value, what they cost to keep, and how import type, fuel type and ownership history affect this.

## Description

Car buyers often compare only the showroom price and overlook depreciation and maintenance. This project analyses **2,060 car records with 31 columns** using pandas, NumPy, Matplotlib, Seaborn and Plotly in Google Colab.

It covers data cleaning, exploratory analysis, **5 analyses with 15 charts**, a simple resale price prediction, sell-or-keep advice and two dashboards.

### Objectives

1. **Depreciation and resale value:** which brands and models keep their value best
2. **Imported vs local cars:** depreciation, spare parts and maintenance across Made in India, CKD and CBU cars
3. **Total cost of ownership:** purchase price against 5-year ownership cost
4. **Fuel type and usage:** fuel type share, running cost and effect of kilometres driven
5. **Resale price drivers:** new price, age, kilometres, owner type and popularity

## Dataset

| Item | Details |
|---|---|
| Domain | Automobile analytics |
| Format | Excel (.xlsx) |
| Size | 2,060 records (including 60 duplicates), 31 columns |
| Period | Manufactured 2012 to 2023, sold 2013 to 2026 |
| Source | Synthetic dataset created for academic analysis |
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
| 2. Pre-processing | Cleaning, type conversion, derived columns, filtering, aggregation |
| 3. EDA | Value counts, correlation, groupby, pivot table, statistics, skewness, kurtosis |
| 4. Visualization | Matplotlib, Seaborn, pair plot and interactive Plotly charts |
| 5. Business analysis | 5 analyses with 15 charts, combined into one dashboard |
| 6. Prediction and advice | Price estimate, value forecast, sell-or-keep, best cars under 10 lakh |
| 7. Final dashboard | Descriptive, diagnostic, predictive and prescriptive views |

## Data Cleaning

* Removed 60 duplicate rows (2,060 to 2,000)
* Converted numbers stored as text into numeric columns
* Removed extra spaces from text, reducing 22 brand spellings to 16 brands
* Restored `None` in `Accident_History`, which pandas had read as missing
* Filled missing values with the median (numeric) or mode (text)
* Removed 7 cars with resale price above new price, leaving **1,993 rows**

**New columns:** `Car_Age`, `Depreciation_Pct`, `Yearly_Depreciation_Pct`, `Ownership_Cost_5yr_Lakh`, `Parts_to_Price_Ratio`, `Kms_Per_Year`, `Maintenance_per_1000km`

`Ownership_Cost_5yr_Lakh` is calculated as the value lost so far plus 5 years of maintenance. Fuel and insurance are not included.

## Key Findings

* The average car is 4.7 years old, has run 51,723 km and has lost 42.3% of its new price.
* Audi loses value fastest (13.6% a year). Toyota (8.2%) and Maruti Suzuki (8.8%) lose the least.
* CBU and CKD cars lose about 48% to 49% of their value, against 39.9% for Made in India cars. Their spare parts cost about 2.6 to 3 times more.
* Electric cars have about 78% lower fuel cost per 100 km than petrol, and about 22% lower maintenance per 1,000 km.
* New price is the strongest driver of resale price (correlation 0.84).
* The median resale price of first-owner cars is about 27% higher than that of second-owner cars.
* Popularity has almost no link with depreciation (correlation -0.07).

## Prediction and Recommendations

The price estimate uses the average depreciation for each segment and car age, learned from 80% of the data and tested on the other 20%.

* Average error: 0.91 lakh
* Median error: 0.46 lakh

| Segment | Value of a 10 lakh car after 3 years | Advice at 3 years |
|---|---|---|
| Economy | 6.89 lakh | Keep 1 more year |
| Mid | 6.67 lakh | Keep 1 more year |
| Premium | 6.15 lakh | Sell now |
| Luxury | 5.61 lakh | Sell now |

"Sell now" means the car is expected to lose more than 12% of its value in the next year.

**Lowest 5-year cost among models under 10 lakh:** Brezza, Baleno, Swift, Dzire and Ertiga.

> This is a simulated dataset, so the results show the method and are not real market advice.

## Getting Started

### Dependencies

* Google Colab, or Python 3.9+ with Jupyter Notebook
* `pandas`, `numpy`, `matplotlib`, `seaborn`, `plotly`, `openpyxl`
* Internet connection (the dataset is read from GitHub)

### Installing

```bash
git clone https://github.com/aarthiangel1705-ask/Automobile-Depreciation-Resale-Maintenance-Analytics.git
pip install pandas numpy matplotlib seaborn plotly openpyxl notebook
```

Google Colab usually has these libraries already installed.

### Executing Program

1. Open the project notebook (`.ipynb`) in [Google Colab](https://colab.research.google.com) or Jupyter.
2. Select **Runtime > Run all** (Colab) or **Run > Run All Cells** (Jupyter).
3. The dashboards are saved as `car_ownership_dashboard.png` and `final_dashboard.png`.

## Help

* **`NameError: name 'chart_01' is not defined`:** run the chart function cells before the dashboard cells.
* **`No module named 'google.colab'`:** outside Colab, delete the lines `from google.colab import files` and `files.download(...)`.
* **`Missing optional dependency 'openpyxl'`:** run `pip install openpyxl`.
* **Numbers look different:** restart the session and run all cells from the top.

## Future Scope

* Predict resale price with a regression model
* Include fuel and insurance in the 5-year ownership cost

## Author

**Aarthi** ([@aarthiangel1705-ask](https://github.com/aarthiangel1705-ask))

## Version History

* 0.1: Initial release

## Acknowledgments

* Vehicle Dataset from CarDekho (Kaggle), used as a real-world reference
* [awesome-readme](https://github.com/matiassingers/awesome-readme) for README ideas
