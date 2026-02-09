🚀 Automated Data Loading: AWS S3 to Snowflake
This project demonstrates a robust, automated pipeline to ingest data from an Amazon S3 bucket into Snowflake Data Warehouse using Snowpipe. This setup ensures that as soon as a new file lands in S3, it is automatically loaded into Snowflake tables.

📌 Project Overview
The goal is to eliminate manual data loading. We use a "Continuous Ingestion" approach where S3 event notifications trigger Snowflake's Snowpipe.

🛠 Tech Stack
Storage: Amazon S3 (CSV/JSON/Parquet files)

Data Warehouse: Snowflake

Automation: Snowpipe & S3 Event Notifications (SQS)

Security: IAM Roles & Policies (Least Privilege)

🏗 Architecture Workflow
S3 Bucket: Raw data files arrive in a specific S3 folder.

IAM Role: A secure connection is established between AWS and Snowflake.

External Stage: Snowflake points to the S3 location.

Snowpipe: A pipe is created with a COPY INTO statement.

Event Notification: S3 sends a message to Snowpipe via SQS to trigger the load.

🚀 Step-by-Step Implementation
1. Setup AWS S3
Create an S3 bucket (e.g., my-snowflake-bucket).

Create an IAM Policy and Role to allow Snowflake to access the bucket.

2. Configure Snowflake
Create Database & Table: Define the schema for incoming data.

Create Storage Integration: ```sql CREATE STORAGE INTEGRATION s3_int TYPE = EXTERNAL_STAGE STORAGE_PROVIDER = S3 ENABLED = TRUE STORAGE_ALLOWED_LOCATIONS = ('s3://my-snowflake-bucket/');

Create External Stage:

SQL
CREATE STAGE my_s3_stage
  STORAGE_INTEGRATION = s3_int
  URL = 's3://my-snowflake-bucket/';
3. Automate with Snowpipe
Create the Pipe:

SQL
CREATE PIPE my_db.public.my_snowpipe
  AUTO_INGEST = TRUE
  AS
  COPY INTO my_table
  FROM @my_s3_stage;
Configure S3 Event: Copy the notification_channel (SQS ARN) from Snowflake and paste it into the S3 bucket's "Event Notifications".

📊 Monitoring
To check if the pipe is running correctly, use:

SQL
SELECT system$pipe_status('my_snowpipe');
✨ Key Features
✅ Real-time Ingestion: No manual intervention needed.

✅ Scalable: Handles large volumes of data seamlessly.

✅ Cost-Efficient: Snowpipe charges only for the data loaded.
