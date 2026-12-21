
The goal of this project is to build an ETL pipeline on AWS that extracts Chicago taxi trip and hourly weather data,
transforms it into an analysis-ready star schema, and loads it into Amazon S3. Daily trip fact files are linked to weather,
company, payment type, date and community area dimensions, providing a structured and consistent basis for analysis.
A Python notebook serves as the consumption layer of the pipeline. It reads the tables from S3 with boto3, combines the daily files,
and joins the fact and dimension tables with pandas. The resulting dataset is used to explore trip patterns by weekday and hour,
the largest taxi companies, the relationship between trip distance and tips, and the most common payment types. 
