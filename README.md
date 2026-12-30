# Cosy Cardio Lakehouse 🍵🫀

A small learning project with Databricks Free Edition, PySpark and GitHub.

## Pipeline
1. `01_bronze`: loads the raw file as text, with source file and load time
2. `02_silver`: converts types, turns missing values into NULL, adds `has_disease`
3. `03_gold`: disease percentage and patient count by age band and sex

The three notebooks run in order as a Databricks job.

## Data
[UCI Heart Disease](https://archive.ics.uci.edu/dataset/45/heart-disease), Cleveland subset (303 records), CC BY 4.0.
Janosi, Steinbrunn, Pfisterer and Detrano.

## Limitations
Small, old clinical sample. Some groups have very few patients. Not clinical advice.

## To run it
Create the schema and volume (first cell of `01_bronze`), upload the dataset zip to the volume, unzip it, then run the job.
