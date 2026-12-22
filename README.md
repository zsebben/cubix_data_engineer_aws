# Project Overview
## Chicago Taxi Trips & Weather | AWS ETL Data Pipeline
The goal of this project is to build an AWS-based ETL pipeline that extracts Chicago taxi trip and hourly weather data, transforms the raw datasets into a star schema, and stores the processed fact and dimension tables as CSV files in Amazon S3.

The data model consists of a taxi trip fact table and five dimensions: weather, company, payment type, date, and community area. Taxi trip records are stored in daily fact files, while hourly weather observations are stored in separate daily files.

A Python notebook serves as the data consumption and analytical layer of the pipeline. Using boto3, it retrieves the processed datasets from Amazon S3. Daily fact and weather files are consolidated into pandas DataFrames, then joined with the corresponding dimension tables to create a unified, analysis-ready dataset.

The resulting dataset is used for exploratory data analysis and visualization, examining taxi trip volumes by weekday and hour, the most active taxi companies, the relationship between trip distance and tips, and the distribution of payment types.

<img width="869" height="546" alt="image" src="https://github.com/user-attachments/assets/51c0cf25-1400-4c10-a24a-b37d30a1799c" />

<img width="869" height="546" alt="image" src="https://github.com/user-attachments/assets/c7b3ea2f-f235-442b-b234-cecb30b303c6" />

<img width="1211" height="546" alt="image" src="https://github.com/user-attachments/assets/9065cfb1-9328-4822-b111-6e686d6b7642" />

<img width="864" height="546" alt="image" src="https://github.com/user-attachments/assets/dccac6f6-6b50-49a1-a83c-47d42766d403" />

<img width="660" height="657" alt="image" src="https://github.com/user-attachments/assets/9117f10b-2e15-4287-afcd-d151dbebc504" />


