# Spark Projects

This repository contains three Apache Spark assignments demonstrating various data processing and analysis techniques using PySpark.

## Assignments

### 1. Health Data Analysis (`health_data_assignment.ipynb`)
- Analyzes health metrics from `healthData.csv`
- Demonstrates basic Spark DataFrame operations
- Covers data loading, transformation, and analysis

### 2. International Debt Analysis (`international_debt_assignment.ipynb`)
- Processes international debt data from `internationalDebt.csv`
- Uses advanced Spark SQL functions including aggregation and formatting
- Demonstrates financial data analysis with decimal precision

### 3. RDD Operations (`rdd_spark.ipynb`)
- Focuses on Resilient Distributed Datasets (RDDs)
- Covers fundamental RDD transformations and actions
- Demonstrates parallel processing concepts

## Setup

### Prerequisites
- Python 3.11+
- Apache Spark
- Jupyter Notebook

### Installation
```bash
# Install dependencies using uv
uv sync

# Or install manually
pip install pyspark>=4.0.1 ipykernel>=7.1.0
```

## Usage

Each assignment is a self-contained Jupyter notebook:

1. Launch Jupyter:
```bash
jupyter notebook
```

2. Open and run any of the assignment notebooks:
- `health_data_assignment.ipynb`
- `international_debt_assignment.ipynb`
- `rdd_spark.ipynb`

## Data Files

- `healthData.csv` - Health metrics dataset
- `internationalDebt.csv` - International debt statistics

## Project Structure

```
├── health_data_assignment.ipynb    # Health data analysis
├── international_debt_assignment.ipynb  # Debt data analysis
├── rdd_spark.ipynb                 # RDD operations
├── healthData.csv                  # Health dataset
├── internationalDebt.csv           # Debt dataset
├── main.py                         # Simple Python entry point
├── pyproject.toml                  # Project configuration
└── README.md                       # This file
```

## Dependencies

- **PySpark** (>=4.0.1) - Apache Spark Python API
- **ipykernel** (>=7.1.0) - Jupyter kernel for Python