 This project demonstrates an end-to-end real-time data pipeline built using AWS services, PostgreSQL, and Apache Kafka to process Spotify data efficiently. 
 The pipeline begins by extracting raw data from the Spotify API using an AWS Lambda function, which stores the data in an Amazon S3 bucket.
 A second Lambda function performs data transformation and uploads the cleaned data back to S3 for further processing. 
 The transformed data is then loaded into an AWS RDS PostgreSQL database, enabling structured storage and analysis.
 To capture real-time updates, Change Data Capture (CDC) is implemented using Kafka, where any changes in the PostgreSQLdatabase are streamed into Kafka
 topics and later stored in S3 as a backup and analytics layer.This project showcases the integration of cloud-based data engineering tools to achieve automated, scalable, and real-time data processing.

 Spotify → Lambda (Extract) → S3 (Raw)
             ↓
        Lambda (Transform)
             ↓
          S3 (Processed)
             ↓
       RDS PostgreSQL
             ↓
     CDC → Kafka Topics
             ↓
           S3 (Sink)
