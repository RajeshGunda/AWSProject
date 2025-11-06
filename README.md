# AWS Data Pipeline and Deployment Project

This project demonstrates how to build an end-to-end **AWS data pipeline** with **ETL processing**, **Lambda automation**, and **Flask application deployment** on EC2.

It covers the complete flow from **data ingestion** to **transformation**, **storage**, and **monitoring**, following best practices for scalability and automation.

## Project Overview

The project uses multiple AWS services to simulate a real-time data engineering workflow:

- **EC2** -> hosts the Flask application
- **DynamoDB** -> stores incoming data
- **Lambda** -> processes and transforms data automatically
- **S3** -> used for data storage (raw and processed)
- **Glue** -> performs large-scale ETL and cataloging
- **CloudWatch** -> monitors logs and performance
- **SNS** -> sends notifications on success or failure
- **Athena** -> queries processed data for insights
- **IAM** -> manages roles and access permissions

## ⚙️ Tech Stack

**Languages & Tools:** Python, Flask, Pandas, Boto3  
**Cloud Platform:** Amazon Web Services (AWS)  
**Core Services:** EC2, Lambda, Glue, S3, CloudWatch, SNS, Athena, DynamoDB  
**Other Tools:** Git, GitHub, Gunicorn, Nginx