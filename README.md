# NYC For-Hire Vehicle Big Data ML Project

This project applies machine learning to NYC For-Hire Vehicle (FHV) trip data published by the NYC Taxi and Limousine Commission. The aim is to analyse large scale urban transport patterns using PySpark, MLlib and Tableau.

## What this project covers

The TLC publishes monthly FHV trip records for app-based services like Uber, Lyft and Via operating across New York City. The dataset covers dispatch company, pickup and dropoff location IDs, timestamps and shared ride flags. We process this data through a medallion pipeline in Databricks and apply four machine learning techniques to understand demand patterns and trip behaviour.

## Why FHV and not Yellow Taxi

The NYC Yellow Taxi dataset was the dataset used in the module labs. The assignment brief states clearly that lab datasets cannot be reused. Submitting work on Yellow Taxi would not demonstrate any independent ability to find and work with new data.

FHV data is fundamentally different from Yellow Taxi even though both come from TLC. Yellow Taxi operates on street hail with metered fares and covers Manhattan heavily. FHV trips are app dispatched, cover all five boroughs much more evenly and include a shared ride dimension that Yellow Taxi does not have at this scale. The demand patterns are driven by different factors including app surge pricing, shared ride matching and borough level service gaps. These create distinct modelling problems around demand forecasting, spatial clustering and ride sharing behaviour that have no equivalent in the Yellow Taxi labs.

The dataset is available at https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page and covers monthly records from 2022 and 2023. Combined it exceeds 50 million rows and is well above the 1GB threshold required by the brief.

## Dataset

Source: NYC TLC For-Hire Vehicle Trip Records (public domain)
Years used: 2022 and 2023
Rows: over 50 million trips
Features: dispatching base number, pickup datetime, dropoff datetime, PULocationID, DOLocationID, SR flag (shared ride), affiliated base number

## ML Algorithms Used

KMeans clustering via PySpark MLlib to identify spatial demand zones across NYC boroughs

Logistic Regression to classify whether a trip is likely to be a shared ride based on location and time features

Random Forest for the same classification task with feature importance to understand what drives shared ride uptake

Gradient Boosted Trees as a third classifier for direct comparison against Random Forest

## Tech Stack

PySpark and MLlib for distributed processing and model training

Databricks for cluster compute

Tableau Public for interactive dashboard visualisation

Parquet format across bronze, silver and gold data layers

## Repository Structure

notebooks/ holds the pipeline notebooks in order: data ingestion, feature engineering, model training and evaluation

scripts/ contains environment setup and pipeline runner

config/ holds spark and tableau config files

tests/ has a basic pipeline integrity test

## How to run

Clone this repo and open the notebooks inside Databricks. Run them in order starting from 1_data_ingestion.ipynb. You will need to upload the FHV parquet files from the TLC website to your DBFS volume first. Instructions for that are inside the notebook.

## Tableau

The Tableau Public workbook link will be added here once the dashboards are complete.

## Notes

This project was completed as part of the 7006SCN Machine Learning and Big Data module at Coventry University. All code is original. AI tools were used for grammar checking and some code comments, which are declared in the report submission.
