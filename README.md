# Inventory Stock Level Audit 📦

## Overview

The **Inventory Stock Level Audit** project is a Python-based data analysis application designed to help businesses monitor and evaluate inventory stock levels. It automates the process of analyzing stock data, identifying low-stock products, generating inventory summaries, and exporting audit reports. The project uses Python libraries such as **Pandas**, **NumPy**, and **Matplotlib** for efficient data processing and visualization.

## Features

* Import inventory data from a CSV file.
* Clean and preprocess the dataset.
* Handle missing values and duplicate records.
* Generate descriptive statistics.
* Classify products into **Low**, **Medium**, and **High** stock levels.
* Identify products that require immediate restocking.
* Display inventory summaries and stock insights.
* Create visualizations using bar charts and histograms.
* Export inventory audit reports and low-stock reports as CSV files.

## Technologies Used

* Python 3.x
* Pandas
* NumPy
* Matplotlib

## Project Structure

```
Inventory_Stock_Level_Audit/
│
├── Inventory_Stock_Level_Audit.csv
├── inventory_stock_audit.py
├── Inventory_Audit_Report.csv
├── Low_Stock_Report.csv
└── README.md
```

## Installation

1. Clone or download the project.
2. Install the required libraries:

```
pip install pandas numpy matplotlib
```

3. Place the dataset (`Inventory_Stock_Level_Audit.csv`) in the project directory.

## Usage

Run the Python script:

```
python inventory_stock_audit.py
```

The program will:

* Load the inventory dataset.
* Clean and preprocess the data.
* Analyze stock levels.
* Generate charts and reports.
* Save the output files in the project directory.

## Output Files

* **Inventory_Audit_Report.csv** – Complete inventory audit with stock classifications.
* **Low_Stock_Report.csv** – Products identified as low in stock.

## Future Enhancements

* Interactive dashboard using Streamlit or Dash.
* Automated email alerts for low-stock products.
* Database integration (MySQL/PostgreSQL).
* Inventory forecasting using Machine Learning.
* Real-time inventory monitoring.

## Conclusion

This project demonstrates how Python can automate inventory auditing and provide meaningful insights for inventory management. It reduces manual effort, improves stock monitoring, supports timely replenishment decisions, and helps organizations maintain efficient inventory control.

**Author:** Nishant Kumar
**Language:** Python
**License:** MIT License
