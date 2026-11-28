# Industrial Productivity Analysis

## Project Overview

This project analyzes industrial production data from a beverage bottling line to investigate production efficiency, operational time, and downtime patterns.

Using Python, the project applies data analysis and statistical methods to understand operational performance and identify factors that may influence production efficiency.

## Objectives

- Explore and understand industrial production datasets.
- Evaluate production efficiency and operational performance.
- Analyze operating time, downtime, and production patterns.
- Apply statistical methods to investigate relationships between operational variables.
- Develop practical insights supported by data analysis.

## Dataset Description

The dataset was obtained from **Zenodo** and is provided in an Excel workbook named `production_raw.xlsx`.

It contains four worksheets:

| Dataset | Records | Description |
|---|---:|---|
| `processed_hourly` | 272 | Hourly production data. |
| `daily_operation_summary` | 59 | Daily production and operational indicators. |
| `hourly_operation_breakdown` | 265 | Hourly operating time, downtime, and efficiency. |
| `downtime_event_log` | 1,388 | Individual downtime events and their durations. |

The main reporting period covered by the production datasets is July 2022 to February 2023.

**Source:** David, G. A., Monson, P. M. C., & Soares Junior, C. (2026). *Industrial Production Time-Series Dataset from a Beverage Bottling Line*. Zenodo. https://doi.org/10.5281/zenodo.18146866

**License:** Creative Commons Attribution 4.0 International (CC BY 4.0).

## Project Structure

```text
industrial-productivity-analysis/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   └── 01_data_exploration.ipynb
│
├── reports/
│   └── figures/
│
├── README.md
├── requirements.txt
└── .gitignore
```

## Tools and Technologies

- **Python**
- **Pandas** – Data manipulation and analysis.
- **NumPy** – Numerical operations.
- **Matplotlib** – Data visualization.
- **Seaborn** – Statistical visualization.
- **SciPy** – Statistical analysis.
- **Jupyter Notebook** – Interactive analysis.

## Data Exploration and Validation


The exploratory analysis covered all four datasets and focused on understanding their structure, variables, and operational characteristics.

The following aspects were investigated:

- Dataset dimensions, data types, and missing values.
- Duplicate records and repeated time intervals.
- Daily and hourly production patterns.
- Distribution of monitored, operating, and downtime hours.
- Production efficiency and production rates.
- Downtime event frequency and duration.
- Consistency between daily and hourly operational records.

The exploration revealed relevant characteristics of the production process, including variations in daily downtime, differences in operational time records, and repeated hourly intervals on September 20, 2022.

These findings were documented and considered during data validation. Original records were preserved without unsupported modifications.

## Current Status

### Completed
- Project setup and repository structure.
- Exploratory data analysis across all four datasets.
- Data cleaning and validation.
- Initial investigation of data quality issues.

### Next Steps
- Statistical analysis.
- Investigation of production efficiency and operational performance.
- Statistical evaluation of production and downtime patterns.

## Installation and Usage

1. Clone the repository:

```bash
git clone https://github.com/christianmederos8-wq/industrial-productivity-analysis.git
```

2. Navigate to the project directory:

```bash
cd industrial-productivity-analysis
```

3. Create and activate a virtual environment:

```bash
python -m venv .venv
```

Windows:

```bash
.venv\Scripts\activate
```

4. Install the required packages:

```bash
pip install -r requirements.txt
```

5. Place the source Excel workbook in `data/raw/production_raw.xlsx`.

6. Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open the notebook inside the `notebooks/` directory to explore the analysis.
