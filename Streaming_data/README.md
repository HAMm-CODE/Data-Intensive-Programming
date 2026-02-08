# Spark ML and Streaming (PySpark)

This folder contains a Databricks-style PySpark notebook script that combines simple machine learning with structured streaming. It trains a linear regression model, evaluates it, and then analyzes retail sales with both static and streaming inputs.

## File

- [Data_streaming.py](Data_streaming.py)

## What it does

- Builds a linear regression model with Spark ML and evaluates it using RMSE.
- Generates predictions for new input values.
- Computes best-selling days from static sales data.
- Sets up a streaming DataFrame and aggregates daily sales and item counts.
- Runs a streaming query that simulates incoming files and reports results.

## Requirements

- Databricks runtime with PySpark
- Access to the course storage paths referenced in the script

## How to run

1. Open [Data_streaming.py](Data_streaming.py) in Databricks.
2. Update `myStreamingIdentifier` to a unique value.
3. Run the cells in order to execute the ML workflow and streaming demo.
