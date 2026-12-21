
The goal of this project is to build an ETL pipeline on AWS that extracts Chicago taxi trip and hourly weather data,
transforms it into an analysis-ready star schema, and loads it into Amazon S3. Daily trip fact files are linked to weather,
company, payment type, date and community area dimensions, providing a structured and consistent basis for analysis.

A Python notebook serves as the consumption layer of the pipeline. It reads the tables from S3 with boto3, combines the daily files,
and joins the fact and dimension tables with pandas. The resulting dataset is used to explore trip patterns by weekday and hour,
the largest taxi companies, the relationship between trip distance and tips, and the most common payment types. 

<img width="869" height="546" alt="image" src="https://github.com/user-attachments/assets/51c0cf25-1400-4c10-a24a-b37d30a1799c" />

<img width="869" height="546" alt="image" src="https://github.com/user-attachments/assets/c7b3ea2f-f235-442b-b234-cecb30b303c6" />

<img width="1211" height="546" alt="image" src="https://github.com/user-attachments/assets/9065cfb1-9328-4822-b111-6e686d6b7642" />

<img width="864" height="546" alt="image" src="https://github.com/user-attachments/assets/dccac6f6-6b50-49a1-a83c-47d42766d403" />

<img width="660" height="657" alt="image" src="https://github.com/user-attachments/assets/9117f10b-2e15-4287-afcd-d151dbebc504" />


