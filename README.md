# crystal-databricks-data-engineering-demo


# Banking Transaction ETL Pipeline

## Project Overview

This project demonstrates an end-to-end banking transaction data engineering pipeline using Databricks, PySpark, Spark SQL and Delta Lake.

The project simulates the ingestion and processing of daily banking transactions from a fictional core banking system.

## Business Objectives

- Ingest banking transaction records.
- Preserve original source data.
- Identify duplicate transaction records.
- Validate customer information and transaction amounts.
- Transform raw data into structured datasets.
- Prepare business-ready transaction analytics.

## Technologies

- Databricks Free Edition
- Python
- PySpark
- Spark SQL
- Delta Lake
- GitHub

## Project Architecture

The pipeline follows the Medallion Architecture:

1. Bronze: Raw banking transaction ingestion.
2. Silver: Data cleansing, validation and deduplication.
3. Gold: Aggregated datasets for reporting and analytics.

## Structure

Catalog : bankingdemo

Schemas : bronze, silver, rejected, gold

Delta tables :
- bankingdemo.bronze.transaction
- bankingdemo.silver.transaction
- bankingdemo.rejected.transaction
- bankingdemo.gold.daily_transaction_summary
- bankingdemo.gold.customer_summary
- bankingdemo.gold.transaction_types_summary
- bankingdemo.gold.high_amt_transactions

## Content

- Databricks environment setup.
- Synthetic banking transaction dataset creation.
- PySpark DataFrame creation.
- Initial data profiling.
- Bronze Delta table ingestion.
- Bronze record count and data preservation validation.
- Silver data cleansing and transformation.
- Invalid transaction identification and rejection handling.
- Data quality testing.

### Bronze Layer
1. Ingest the raw 20 records of transaction records into bronze table

### Silver Layer
1. Transform the 20 records of transaction records from bronze table into silver table
2. Validate and separate erroneous data into rejected table
3. Perform reconciliation check on transaction records

### Gold Layer
1. Daily Transaction Summary : aggregation of transaction counts, unique customer, total transactions
2. Transaction Type Summary : aggregated transaction by transaction type
3. Customer Transaction Summary : aggregated transaction by customer
4. High Value Transaction Monitoring : identified transactions exceeding certain threshold

## Data Disclaimer

All transaction records are synthetically generated for educational and portfolio demonstration purposes. No actual customer or banking information is used.
