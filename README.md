# Chicago Taxi Trips & Weather | AWS ETL Data Pipeline

## Project Overview

This project implements an AWS-based ETL pipeline that extracts Chicago taxi trip and hourly weather data, transforms the raw datasets into a star schema, and stores the processed data in Amazon S3.

The project focuses on implementing an ETL workflow using AWS services and Python, covering data extraction, transformation, dimensional modeling, and storage.

## ETL Pipeline

The data model consists of a taxi trip fact table and five dimensions: weather, company, payment type, date, and community area. Taxi trip records and hourly weather observations are stored in separate daily CSV files in Amazon S3.

A Python notebook demonstrates how the processed data can be consumed for analysis. Using boto3, it retrieves the datasets from Amazon S3, combines the daily files, and joins the fact and dimension tables with pandas to create a unified, analysis-ready dataset.

## Exploratory Data Analysis

The resulting dataset is used to explore taxi trip patterns by weekday and hour, the most active taxi companies, the relationship between trip distance and tips, and the distribution of payment types.

### 1. Taxi Trips by Day of the Week

This chart examines how taxi trip volumes vary across different days of the week.
<img width="869" height="546" alt="image" src="https://github.com/user-attachments/assets/51c0cf25-1400-4c10-a24a-b37d30a1799c" />

### 2. Taxi Trips by Hour

This visualization explores hourly taxi trip volumes to identify peak activity periods.
<img width="869" height="546" alt="image" src="https://github.com/user-attachments/assets/c7b3ea2f-f235-442b-b234-cecb30b303c6" />

### 3. Top 10 Taxi Companies by Number of Trips

This chart ranks the ten most active taxi companies based on their recorded trip counts.
<img width="1211" height="546" alt="image" src="https://github.com/user-attachments/assets/9065cfb1-9328-4822-b111-6e686d6b7642" />

### 4. Trip Distance vs. Tips

This scatter plot explores the relationship between trip distance and tip amount using a random sample of 5,000 taxi trips.
<img width="864" height="546" alt="image" src="https://github.com/user-attachments/assets/dccac6f6-6b50-49a1-a83c-47d42766d403" />

### 5. Payment Type Distribution

This chart shows the distribution of the four most frequently recorded payment types.
<img width="660" height="657" alt="image" src="https://github.com/user-attachments/assets/9117f10b-2e15-4287-afcd-d151dbebc504" />


