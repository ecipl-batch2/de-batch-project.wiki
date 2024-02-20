# Project Name: ELT Implementation


## Title: Data Extraction and Upload Automation Pipeline Documentation

### 1. Introduction:
This document provides an overview and detailed explanation of a Python script designed for automating the extraction of data from a SQL Server database and uploading it to Amazon S3. The script utilizes various libraries and services to accomplish these tasks efficiently.

### 2. Purpose:
The purpose of this script is to streamline the process of extracting data from a database and uploading it to cloud storage. Script can handle both full and incremental data loads, ensuring data integrity and efficiency in data pipeline operations.

### 3. Components:
The script consists of two main classes:

**DataFetcher**: This class handles the extraction of data from the SQL Server database. It establishes a connection to the database using SQLAlchemy and executes SQL queries to fetch data. Additionally, it provides functionality to retrieve the latest runtime for each table from an audit log stored in a CSV file.

**S3Uploader**: This class manages the uploading of data to Amazon S3. It interacts with the AWS SDK for Python (Boto3) to create an S3 client and upload DataFrame objects to S3 buckets. It also includes methods for deleting objects in a specified S3 folder for historical load.

### 4. Workflow:

Script read configuration parameters from environment variables and YAML configuration files.
Initialize instances of the DataFetcher and S3Uploader classes.
Retrieve the current timestamp for audit logging purposes.
Iterate over tables specified in the configuration.
For each table:
Determine the load type (full or incremental).
Fetch the latest runtime from the audit log.Execute SQL queries for data extraction based on the load type.
Upload extracted data to Amazon S3.
Update the audit log with information about the extraction process.

### 5. Error Handling:
The script includes error handling mechanisms to deal with potential issues during data extraction and upload processes. It catches exceptions and prints informative error messages while continuing execution to ensure the pipeline's robustness.

### 6. Dependencies:
The script relies on several external libraries and services, including:
pandas: For data manipulation and analysis.
sqlalchemy: For database connection and query execution.
boto3: For interaction with Amazon S3.
pyodbc: For database connectivity.
dotenv: For loading environment variables from a .env file.
YAML: For reading configuration files in YAML format.


### 7. Usage:
To use the script, follow these steps:
Ensure that the required dependencies are installed.
Set up the environment variables and configuration files according to the provided template.
Execute the script, specifying the path to the configuration file as an argument.


