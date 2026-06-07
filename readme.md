# Automated Access Log Monitoring and Archival using Jenkins & AWS S3

## Project Description

This project automates the monitoring and archival of log files using Jenkins, Shell Scripting, Cron Jobs, and Amazon S3.

A monitoring script continuously checks the size of a log file. When the file exceeds a predefined threshold (1 GB), it automatically triggers a Jenkins Pipeline through the Jenkins REST API.

The Jenkins Pipeline uploads the log file to an Amazon S3 bucket, verifies the upload, and clears the original log file to prevent disk space exhaustion.

---

## Architecture

![](./img/architure.png)

## Tech Stack

### DevOps Tools

* Jenkins
* Cron Jobs
* Shell Scripting

### AWS Services

* Amazon S3
* IAM

### Operating System

* Ubuntu Linux

### Utilities

* AWS CLI
* Curl

---

## Features

* Automatic log file monitoring
* Jenkins Pipeline automation
* Amazon S3 backup and archival
* Upload verification
* Automatic log cleanup
* Scheduled execution using Cron
* REST API integration with Jenkins
* Centralized log storage

---

## Prerequisites

### Install Jenkins

```bash
sudo apt update
sudo apt install jenkins -y
```

Verify:

```bash
sudo systemctl status jenkins
```

### Install AWS CLI

```bash
sudo apt install awscli -y
```

Verify:

```bash
aws --version
```

---

## AWS Configuration

Switch to Jenkins user:

```bash
sudo su - jenkins
```

Configure AWS credentials:

```bash
aws configure
```

Provide:

```text
AWS Access Key ID
AWS Secret Access Key
Region: us-east-1
Output Format: json
```

Verify configuration:

```bash
aws sts get-caller-identity
```

---
![](./img/aws-cli.png)
![](./img/aws%20configurew.png)

## Create S3 Bucket

Create an S3 bucket:

```text
company-access-log-backup
```

---
![](./img/Screenshot%202026-06-07%20142804.png)
## Project Structure

```text
project/
│
├── check_log_size.sh
├── Jenkinsfile
├── README.md
│
└── log_monitor.log
```

---

## Monitoring Script

Create:

```bash
/opt/log-monitor/check_log_size.sh
```

Responsibilities:

* Monitor log file size
* Trigger Jenkins job
* Maintain monitoring logs

Make executable:

```bash
chmod +x /opt/log-monitor/check_log_size.sh
```
![](./img/chmod.png)
---

## Jenkins Pipeline Workflow

### Stage 1: Check Log File

* Verify file exists
* Verify file size
* Validate Jenkins access

### Stage 2: Check AWS CLI

* Validate AWS CLI installation

### Stage 3: Upload Log to S3

Upload log file to:

```text
s3://company-access-log-backup
```

### Stage 4: Verify Upload

Verify uploaded object exists in S3 bucket.

### Stage 5: Clear Original Log

Clear the original log file after successful upload.

---
![](./img/pipeline.png)


## Cron Configuration

Edit crontab:

```bash
crontab -e
```

Add:

```cron
*/5 * * * * /opt/log-monitor/check_log_size.sh
```

This executes the monitoring script every 5 minutes.

Verify:

```bash
crontab -l
```

---
![](./img/cronb.png)


## Verification

### Check Jenkins Build

Navigate to:

```text
Jenkins Dashboard
→ Upload-Access-Logs
→ Build History
→ Console Output
```
![](./img/uplaod-success.png)

Expected stages:

```text
Check Log File
Check AWS CLI
Upload To S3
Verify Upload
Clear Original Log
```

### Verify Upload in S3

```bash
aws s3 ls s3://company-access-log-backup
```

Expected:

```text
log-monitor-YYYYMMDD-HHMMSS.log
```

---
![](./img/output.png)

## Workflow Summary

1. Cron executes monitoring script every 5 minutes.
2. Script checks log file size.
3. If size exceeds threshold:

   * Jenkins Pipeline is triggered.
4. Jenkins uploads log file to S3.
5. Upload is verified.
6. Original log file is cleared.
7. Monitoring continues automatically.

---

## Benefits

* Prevents server disk exhaustion
* Automated log archival
* Centralized log storage
* Reduced manual intervention
* Improved operational reliability
* Cost-effective log retention solution

---

## Future Enhancements

* Email notifications using Amazon SES
* Slack/MS Teams alerts
* Log compression before upload
* CloudWatch integration
* S3 lifecycle policies
* Multi-server log aggregation

---

## Author

**Sarvesh Ghag**

DevOps | Cloud | AWS | Jenkins | Linux
