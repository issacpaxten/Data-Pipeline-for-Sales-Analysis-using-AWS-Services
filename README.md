# 📊 Data Pipeline for Sales Analysis using AWS Services

## Project Overview

This project implements a **full data pipeline** for a retail company, demonstrating the complete Data Engineering Lifecycle. The pipeline extracts data from a **MySQL database** hosted on **Amazon RDS**, transforms it for analytics, and loads it into **Amazon S3** in Parquet format. **Amazon Athena** is used to query the processed data, enabling interactive analysis with **Jupyter Lab**. The infrastructure is provisioned and managed using **Terraform** as Infrastructure-as-Code (IaC).

---

### Business Context

The retail company sells **scale models of classic cars** and stores historical sales, customer, and product data in a relational database. The marketing team needs to analyze historical sales data efficiently without impacting the production database.

**Goal:** Build an ETL pipeline that enables efficient querying and reporting of historical sales data.

---

## 🏗 Architecture

### Pipeline Components

1. **Source Database**

   * MySQL database hosted on **Amazon RDS**
   * Tables: `customers`, `products`, `productlines`, `orders`, `orderdetails`, `payments`, `employees`, `offices`

2. **ETL with AWS Glue**

   * **Extraction:** Pull data from the source RDS MySQL database
   * **Transformation:** Convert data into a **star schema** for efficient querying
   * **Load:** Store transformed data in **S3** in **Parquet** format

3. **Serving Layer with Amazon Athena**

   * Query transformed data in S3 using **SQL-like syntax**
   * Provides analysts access without impacting production systems

---

### Architecture Diagram

![ETL Architecture Diagram](images/ETL.drawio.png)

---

## 🔹 Step-by-Step Workflow

1. **Explore the Source System**

   * Retrieve the RDS MySQL endpoint using AWS CLI
   * Connect using MySQL client and inspect tables and sample data

2. **Build Infrastructure with Terraform**

   ```bash
   terraform init    # Initialize Terraform
   terraform plan    # Generate execution plan
   terraform apply   # Provision resources
   ```

   * Creates S3 bucket, RDS instance, and Glue jobs

3. **Run the ETL Job with AWS Glue**

   ```bash
   aws glue start-job-run --job-name <job-name> | jq -r '.JobRunId'
   aws glue get-job-run --job-name <job-name> --run-id <JobRunID> --output text --query "JobRun.JobRunState"
   ```

   * Extracts, transforms, and loads data into S3

4. **Query Transformed Data with Athena**

   * Connect **Jupyter Notebook** to Athena
   * Perform analytics and generate visualizations without affecting production DB

---

## 🛠 Technologies Used

* **Amazon RDS (MySQL)** – Source data storage
* **AWS Glue** – ETL processing
* **Amazon S3** – Stores transformed data in Parquet format
* **Amazon Athena** – Querying transformed data
* **Terraform** – Infrastructure as Code
* **Jupyter Notebook** – Analysis and dashboard visualization

---

## Prerequisites

* Basic knowledge of AWS services (RDS, Glue, S3, Athena)
* Experience with Terraform
* Familiarity with MySQL and SQL

---

## 📁 Directory Structure

```bash
.
├── data
│   └── mysqlsampledatabase.sql   # SQL script to populate MySQL database
├── images
│   ├── ETL.drawio.png            # Architecture diagram
│   ├── schema_after_ETL.png      # Star schema after transformation
│   └── show_tables.png           # Screenshot of MySQL tables
├── infrastructure
│   ├── terraform
│   │   ├── main.tf               # Main Terraform configuration
│   │   ├── variables.tf          # Terraform variables
│   │   ├── outputs.tf            # Terraform outputs
│   │   └── assets
│   │       └── glue_job.py       # Glue job Python script
├── README.md                     # Project documentation
```

---

## ✅ Conclusion

This project demonstrates a **complete AWS-based data pipeline** for sales analysis:

* Extracts data from **RDS MySQL**
* Transforms it into a **star schema** for analytics
* Loads it into **S3 in Parquet format**
* Provides **Athena querying** for efficient analysis
* Uses **Terraform** to manage infrastructure as code

The pipeline enables marketing analysts to perform data analysis efficiently, without impacting production systems, while maintaining an automated and repeatable deployment process.

---
