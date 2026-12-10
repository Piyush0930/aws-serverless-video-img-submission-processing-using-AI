# AWS Serverless Submission Processing Architecture

## Overview

This project demonstrates an AWS-based serverless architecture for handling student image and video submissions.

The architecture separates user requests from background processing. Instead of making the application server process every image and video, it uses Amazon S3, SQS, AWS Lambda, and Step Functions to process submissions asynchronously.

This improves scalability, reliability, and workload management.

## Architecture Components

| AWS Service | Purpose |
|---|---|
| Amazon EC2 | Hosts the application API server. |
| Amazon S3 | Stores uploaded images and videos. |
| Amazon RDS (PostgreSQL) | Stores student details, submission records, job status, and processing results. |
| AWS Lambda | Executes background processing tasks. |
| Amazon SQS | Holds and distributes processing jobs. |
| Amazon SQS DLQ | Stores jobs that fail after repeated retries. |
| AWS Step Functions | Coordinates the video-processing workflow. |
| Amazon ECR | Stores container images used by Lambda functions. |
| Amazon ElastiCache (Valkey) | Supports shared rate limits and AI-provider usage budgets. |
| NAT Gateway | Provides outbound internet connectivity to private-subnet workloads. |
| Amazon CloudWatch | Monitors resources and triggers alarms. |
| AWS CloudFormation | Defines and deploys infrastructure using templates. |

## Application Workflow

### 1. Student Submission

- Students upload images and videos through the web application.
- Files are uploaded directly to a private Amazon S3 bucket.
- The application API records submission information and token details in PostgreSQL RDS.

### 2. Job Dispatching

- The Dispatch Lambda receives new processing jobs.
- It identifies the job type.
- It sends the job message to the appropriate SQS queue.

There are three main processing queues:

- Image Queue
- Video Queue
- Effects Queue

### 3. Image Processing

1. An image-processing job enters the Image SQS queue.
2. The Image Lambda receives the job.
3. It retrieves the image from Amazon S3.
4. AI-based image marking is performed using Claude.
5. Processing results are saved in PostgreSQL RDS.

### 4. Video Processing

1. A video-processing job enters the Video SQS queue.
2. The Video Starter Lambda starts the video workflow.
3. AWS Step Functions coordinates the processing stages.
4. Lambda functions perform video-processing tasks, including compression and Gemini-based scoring.
5. The results are saved in PostgreSQL RDS.

Step Functions coordinates the workflow without requiring the application server to wait for the entire video-processing operation.

### 5. Effects Processing

The Effects Lambda handles additional background tasks, including:

- Feedback emails
- Token updates
- Translation
- Student portfolio updates

### 6. Failure Handling and Recovery

The architecture includes retry and recovery mechanisms.

- Failed jobs are retried up to five times.
- Jobs that continue to fail are moved to their respective Dead Letter Queues (DLQs).
- DLQ messages are retained for 14 days.
- The Reconcile Lambda runs periodically to identify and recover eligible stuck image jobs.
- It also handles token recovery when a job finally fails or expires.
- CloudWatch alarms notify the support team about configured issues.

## Development and Production Environments

The architecture maintains separate DEV and PROD environments.

| Component | DEV | PROD |
|---|---|---|
| Frontend | Development application | Production application |
| API Server | Development EC2 | Production EC2 |
| Database | Development RDS | Production RDS |
| S3 | Development buckets | Production buckets |
| Lambda | Separate functions | Separate functions |
| SQS | Separate queues | Separate queues |
| Step Functions | Separate workflows | Separate workflows |

Changes are tested in DEV before being deployed to PROD.

This separation helps prevent development and testing activities from affecting live production workloads.

## Lambda Functions

Each environment contains six main Lambda functions:

| Lambda Function | Responsibility |
|---|---|
| Dispatch | Routes incoming jobs to the appropriate SQS queue. |
| Image | Processes image submissions. |
| Video Starter | Starts the video-processing workflow. |
| Video Stage | Executes video-processing stages. |
| Effects | Handles additional tasks such as emails, tokens, and translations. |
| Reconcile | Checks for eligible stuck jobs and handles recovery. |

## Container Image Management

Amazon ECR stores the container images used by the Lambda functions.

These images contain the application code and its required dependencies.

Lambda functions use the configured ECR image references to run their processing workloads.

## Key Architecture Benefits

- **Scalability:** Background processing can scale independently of the API server.
- **Reliability:** SQS, retries, and DLQs help manage failed jobs.
- **Performance:** Large media files are uploaded directly to S3 instead of passing through the API server.
- **Workflow Management:** Step Functions coordinates multi-stage video processing.
- **Environment Isolation:** DEV and PROD resources are separated.
- **Monitoring:** CloudWatch alarms help identify operational issues.
- **Infrastructure as Code:** CloudFormation supports repeatable infrastructure deployment.

## Technology Stack

- Amazon Web Services (AWS)
- Amazon EC2
- Amazon S3
- Amazon RDS (PostgreSQL)
- AWS Lambda
- Amazon SQS
- AWS Step Functions
- Amazon ECR
- Amazon ElastiCache (Valkey)
- Amazon CloudWatch
- AWS CloudFormation
- Claude AI
- Google Gemini

## Conclusion

This architecture separates application request handling from resource-intensive background processing.

Amazon S3 stores uploaded media, Amazon RDS stores application and submission data, SQS manages processing jobs, and Lambda functions execute background tasks. Step Functions coordinates video processing, while retry and recovery mechanisms improve reliability.

The result is a more scalable and maintainable architecture for handling image and video submissions.
