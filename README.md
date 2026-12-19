# Car Depreciation, Resale & Maintenance Analytics

A data analytics project in Python that explains how cars lose value, what they cost to keep, and how imports, fuel type and ownership history change the picture.

## Description

This project analyses an automobile dataset of **2,060 raw records and 31 columns** (brand, model, segment, origin country, import type, fuel type, kilometres driven, owner type, accident history, new and resale price, spare parts, maintenance, insurance and fuel costs, Google trend score and customer rating). The work is done end to end in a Google Colab notebook using pandas, NumPy, Matplotlib, Seaborn and Plotly.

The notebook cleans the data, builds new measures such as depreciation percentage, yearly depreciation, 5-year ownership cost and maintenance cost per 1,000 km, and then answers **15 business questions in 5 analyses**. Every answer is backed by a printed statistic and a chart, and all charts are combined into one dashboard. The aim is to help buyers pick cars with a low cost of ownership, avoid high-depreciation models, plan for spare parts and maintenance costs, and make better buying and selling decisions.

**Project structure**

| Part | What it covers |
|---|---|
| Part 1 | Data loading and overview: shape, columns, head, tail, info, dtypes, describe |
| Part 2 | Pre-processing: missing values, duplicates, data types, derived columns, filtering, aggregation |
| Part 3 | Exploratory data analysis: value counts, correlation, groupby, pivot table, mean, median, mode, std, variance, percentiles, skewness, kurtosis |
| Part 4A | Standard charts: 6 Matplotlib, 6 Seaborn, pair plot, extra-column charts, 4 interactive Plotly charts |
| Part 4B | 5 business analyses with 15 charts and insights |
| Part 4C | Final dashboard combining all 15 charts |
| Part 5 | Summary of findings, recommendations, next steps and interview questions |

**The 5 analyses**

1. Depreciation and resale value
2. Imported vs local cars
3. Total cost of ownership
4. Fuel type and usage
5. Resale price drivers and popularity

**Data cleaning highlights**

* 60 duplicate rows removed (2,060 to 2,000 rows)
* About 3% missing values in 14 columns filled with the median (numbers) or mode (text)
* 11 numeric columns stored as text (for example "Rs. 181,200", "45,000 km", "30%") converted to numbers
* 22 brand spellings reduced to 16 real brands by removing extra spaces
* `Accident_History` restored: pandas reads the word "None" as missing, so it is put back with `fillna("None")`
* 7 cars with a resale price above the new price removed, leaving **1,993 rows** for analysis

**Key findings**

* Luxury brands (Audi, Volvo, Jaguar Land Rover, BMW, Mercedes-Benz) lose 12% to 14% of their price every year; Toyota and Maruti Suzuki lose about 8% to 9%.
* Imported cars (CBU and CKD) lose 8 to 10 percentage points more value than Made in India cars and cost about 3 times more in spare parts.
* Electric cars have the lowest maintenance cost per 1,000 km (about 22% below petrol) and the lowest fuel cost per 100 km.
* New price is the strongest driver of resale price (correlation 0.84); first-owner cars sell for more than second- and third-owner cars.
* Popularity (Google trend score) has only a weak effect on depreciation.

> The dataset is a simulated practice dataset created for learning, so the results show the method, not real market facts.

## Getting Started

### Dependencies

* Google Colab (runs in any modern web browser, so no operating system or install requirements), or Python 3.9+ with Jupyter Notebook
* Libraries: `pandas`, `numpy`, `matplotlib`, `seaborn`, `plotly`, `openpyxl` (needed by pandas to read the Excel file)
* An internet connection, because the dataset is read directly from GitHub

### Installing

* The dataset is loaded straight from GitHub, so nothing needs to be downloaded or changed:
  [Automobile-Depreciation-Resale-Maintenance-Analytics](https://github.com/aarthiangel1705-ask/Automobile-Depreciation-Resale-Maintenance-Analytics)
* On Google Colab the libraries above are normally already installed.
* To run locally, install the libraries first:

```
pip install pandas numpy matplotlib seaborn plotly openpyxl
```

### Executing program

1. Open [Google Colab](https://colab.research.google.com) and click **New notebook**.
2. Copy each INPUT (code) block from the project guide into its own code cell, and each MARKDOWN CELL text into a text cell above it.
3. Run the cells in order from Part 1 to Part 5 (or use **Runtime > Run all**).
4. Run the 15 chart functions in Part 4B (`chart_01` to `chart_15`) **before** the analysis figures and the dashboard, because both call those functions.
5. Read the printed numbers and the Interpretation notes under each step.

The first two code cells load the libraries and the data:

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns

url = "https://github.com/aarthiangel1705-ask/Automobile-Depreciation-Resale-Maintenance-Analytics/raw/refs/heads/main/Automobile%20Depreciation,%20Resale%20&%20Maintenance%20Analytics%20().xlsx"
df = pd.read_excel(url)
print("Rows and columns:", df.shape)   # (2060, 31)
```

## Help

* **`NameError: name 'chart_01' is not defined`**: the Part 4B chart functions have not been run yet. Run those cells first, then the figure and dashboard cells.
* **Dataset does not load**: the URL must be on a single line. When it is copied from a PDF it can break at a line end, so check that there is no space or line break before `raw/refs/heads/main`. As a fallback, download the `.xlsx` file, upload it to Colab and use `pd.read_excel("your_file.xlsx")`.
* **`Missing optional dependency 'openpyxl'`**: install it with `pip install openpyxl`.
* **Accident_History looks 79% empty**: this is expected before Step 2.4. pandas reads "None" as missing, and Step 2.4 puts the word back.
* **Column types show `str` in one place and `object` in another**: newer pandas versions show text columns as `str`, older ones as `object`. Both mean text.
* **Numbers differ from the guide**: restart the session and run all cells from the top so each cleaning step runs once, in order.
* **Save the dashboard as an image**: add this line just before `plt.show()` in the dashboard cell:

```python
plt.savefig("car_ownership_dashboard.png", dpi=150, bbox_inches="tight")
```

To check library versions or read a function's help:

```
!pip list | grep -E "pandas|numpy|matplotlib|seaborn|plotly|openpyxl"
help(pd.read_excel)
```

## Authors

Contributors names and contact info

* [aarthi]
* [@your-github-handle](https://github.com/aarthiangel1705-ask)
Dataset: [aarthiangel1705-ask](https://github.com/aarthiangel1705-ask/Automobile-Depreciation-Resale-Maintenance-Analytics)

## Version History

* 0.2
    * Various bug fixes and optimizations
    * See [commit change](https://github.com/geethag-sys/Python_basic_project/blob/main) or See [release history](https://github.com/geethag-sys/Python_basic_project/blob/main)
* 0.1
    * Initial Release

## License

This project is licensed under the MIT License - see the LICENSE.md file for details

## Acknowledgments

Inspiration, code snippets, etc.

* [Automobile Depreciation, Resale & Maintenance Analytics dataset](https://github.com/aarthiangel1705-ask/Automobile-Depreciation-Resale-Maintenance-Analytics)
* [awesome-readme](https://github.com/matiassingers/awesome-readme)
* [PurpleBooth](https://gist.github.com/PurpleBooth/109311bb0361f32d87a2)
* [dbader](https://github.com/dbader/readme-template)
* [zenorocha](https://gist.github.com/zenorocha/4526327)
* [fvcproductions](https://gist.github.com/fvcproductions/1bfc2d4aecb01a834b46)
