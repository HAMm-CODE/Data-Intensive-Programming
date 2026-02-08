# Delta Data Formats (PySpark)

This folder contains a Databricks-style PySpark notebook script that explores CSV, Parquet, and Delta Lake using a course-provided accident dataset. The focus is on how schema inference and schema evolution behave across formats, and how Delta enables reliable updates and merges.

## File

- [Delta_data_formats.py](Delta_data_formats.py)

## What it does

- Reads the same dataset from CSV and Parquet and compares schema and storage size.
- Appends new rows and shows how schema mismatches impact CSV and Parquet.
- Uses Delta Lake to append with schema evolution enabled.
- Demonstrates Delta merges, updates, deletes, and vacuuming on a small sample table.

## Requirements

- Databricks runtime with PySpark
- Delta Lake available (Databricks built-in)
- Access to the course storage paths referenced in the script

## How to run

1. Open [Delta_data_formats.py](Delta_data_formats.py) in Databricks.
2. Update `student_name` near the top to a unique value.
3. Run the cells in order.
