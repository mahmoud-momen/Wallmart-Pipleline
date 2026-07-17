## 📊 Walmart Sales ETL Pipeline
Description

An end-to-end ETL pipeline built with Python to extract, transform, validate, and analyze Walmart weekly sales data. The project demonstrates common data engineering practices, including data cleaning, schema validation, logging, exploratory data analysis (EDA), and loading processed data into a structured format.

Features
Extract data from CSV and Parquet files.
Merge datasets using a common key.
Transform data:
Convert dates to datetime.
Create Month feature.
Convert holiday indicator to categorical values.
Remove unnecessary columns.
Remove duplicate records.
Validate data quality:
Unique IDs.
Missing values.
Negative sales detection.
Load cleaned data to CSV or Parquet.
Perform exploratory data analysis using Plotly.
Tech Stack
Python
Pandas
NumPy
Plotly
Logging
Jupyter Notebook
Project Structure
Walmart-ETL/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   └── ETL.ipynb
│
├── images/
│
├── requirements.txt
│
└── README.md
ETL Workflow
Extract
    ↓
Transform
    ↓
Validate
    ↓
Load
    ↓
EDA
Key Insights
Weekly sales exhibit a right-skewed distribution.
High sales values were identified as statistical outliers using the IQR method but were retained because they represent valid business observations.
Seasonal peaks appear around holiday periods.
A noticeable decline at the end of the timeline is caused by missing records rather than an actual decrease in sales.
Future Improvements
Automate the pipeline using Apache Airflow.
Load processed data into PostgreSQL.
Containerize the project with Docker.
Add unit tests and data quality tests using Pandera.
كمان شوية حاجات تخلي الريبو احترافي:
Walmart-ETL/
│
├── data/
│   ├── raw/
│   └── processed/
├── notebooks/
├── src/
│   ├── extract.py
│   ├── transform.py
│   ├── validate.py
│   ├── load.py
│   └── utils.py
├── images/
├── requirements.txt
├── .gitignore
├── LICENSE
└── README.md
