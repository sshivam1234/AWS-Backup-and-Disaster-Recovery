# AWS Backup and Disaster Recovery Project

## Project Overview

This project demonstrates an AWS Backup and Disaster Recovery solution designed to protect important AWS resources, automate backups, monitor backup activities, and restore resources during recovery scenarios.

The project uses AWS Backup to protect EC2, EFS, RDS, and S3 resources, with cross-region backup copies for disaster recovery.

## AWS Services Used

- **Amazon EC2:** Application and recovery servers
- **Amazon EFS:** Shared file storage
- **Amazon RDS:** Managed MySQL database
- **Amazon S3:** Object storage and backup data
- **AWS Backup:** Centralized backup management
- **AWS Backup Vault:** Secure backup recovery points
- **AWS Backup Cross-Region Copy:** Disaster recovery in another AWS region
- **Amazon SNS:** Email notifications
- **Amazon EventBridge:** Backup, copy, and restore failure event rules
- **Amazon CloudWatch:** CPU monitoring, alarms, and dashboard
- **AWS IAM:** Permissions and access management

## Project Architecture

```text
                 AWS Region: ap-south-1
                       Mumbai
                          |
          +---------------+---------------+
          |               |               |
        EC2              EFS             RDS
          |               |               |
          +---------------+---------------+
                          |
                       S3 Bucket
                          |
                     AWS Backup
                          |
                  Project4-Backup-Vault
                          |
                 Cross-Region Copy
                          |
              AWS Region: us-east-1
                       N. Virginia
                          |
                  Project4-DR-Vault

Monitoring and Notifications:
CloudWatch + EventBridge
          |
         SNS
          |
    Email Notification
```

## Implementation Steps

### 1. EC2 Setup

- Created EC2 instances for the application and recovery environment.
- Configured the web server.
- Verified application availability through the recovery EC2 instance.

### 2. EFS Setup

- Created an Amazon EFS file system.
- Connected multiple EC2 instances to shared storage.
- Mounted EFS using NFS.
- Verified file sharing between EC2 instances.

### 3. RDS Setup

- Created an Amazon RDS MySQL database.
- Configured AWS Backup protection.
- Restored the database as a separate recovery instance.

### 4. S3 Setup

- Created an S3 bucket named `project4-backup-shivam-2026`.
- Enabled bucket versioning.
- Configured the bucket for AWS Backup protection.

### 5. AWS Backup Configuration

- Created backup vault `Project4-Backup-Vault`.
- Created backup plan `backupplanproject4`.
- Configured daily backups at 12:30 AM IST.
- Configured a retention period of 7 days.
- Added EC2, EFS, RDS, and S3 resources to the backup assignment.

### 6. Cross-Region Backup

- Configured cross-region backup copies.
- Destination region: `us-east-1` (N. Virginia).
- Destination vault: `Project4-DR-Vault`.
- Configured one-week retention for copied recovery points.

### 7. SNS Notifications

- Created SNS topic `Project4-Backup-Notifications`.
- Added and confirmed an email subscription.
- Successfully tested direct SNS email delivery.

### 8. EventBridge Rules

Created three EventBridge rules to detect AWS Backup failures:

- `Project4-Backup-Failure-Rule`
- `Project4-Copy-Failure-Rule`
- `Project4-Restore-Failure-Rule`

Configured all three rules to send matching failure events to the SNS topic.

### 9. CloudWatch Monitoring

Created three CPU utilization alarms:

- `Project4-WebServer-CPU-High`
- `Project4-WebServer2-CPU-High`
- `Project4-Recovery-CPU-High`

**Alarm Configuration:**

- Metric: CPUUtilization
- Statistic: Average
- Period: 5 minutes
- Threshold: Greater than 80%
- Notification: SNS

Created CloudWatch dashboard:

`Project4-Monitoring-Dashboard`

The dashboard displays CPU utilization metrics for all three EC2 instances.

## Disaster Recovery and Restore Testing

### 1. EC2 Recovery

- Verified the recovery EC2 instance was running.
- Tested the web server using its public IP address.
- Confirmed the recovery web page was accessible.

### 2. EFS Recovery

- Restored EFS from an AWS Backup recovery point.
- Created a new EFS file system.
- Mounted the restored file system on the recovery EC2 instance.
- Verified restored files and their contents.

**Restored Files:**
- `test.txt`
- `server2.txt`

### 3. RDS Recovery

- Restored the RDS recovery point into a separate database instance.
- Confirmed the restored database status was Available.

### 4. S3 Recovery

- Restored the S3 backup into a new bucket: `newbucket-project4recovery`.
- Confirmed the restore job completed successfully.
- Verified that the restored bucket and objects were visible.
- Kept the original S3 bucket unchanged.

## Troubleshooting and IAM Permission Fix

During S3 backup and restore testing, permission errors occurred.

### Issue 1: S3 Backup Failure

The initial S3 backup failed because AWS Backup lacked the required S3 backup permissions.

**Resolution:**

- Attached the AWS-managed policy `AWSBackupServiceRolePolicyForS3Backup` to `AWSBackupDefaultServiceRole`.
- Retried the backup.
- Verified that the S3 recovery point reached Completed status.

### Issue 2: S3 Restore Failure

The initial S3 restore failed with an access-denied error for:

`s3:CreateBucket`

**Resolution:**

- Attached the AWS-managed policy `AWSBackupServiceRolePolicyForS3Restore` to `AWSBackupDefaultServiceRole`.
- Retried the restore operation.
- Verified that the restore job completed successfully.
- Confirmed that the destination bucket and restored objects were available.

**Key Learning:** AWS Backup requires appropriate IAM permissions for both backup and restore operations.

## Project Outcomes

- Configured centralized AWS backups.
- Implemented daily backup scheduling.
- Configured cross-region backup copies.
- Restored EC2, EFS, RDS, and S3 resources.
- Configured SNS email notifications.
- Created EventBridge failure-event rules.
- Implemented CloudWatch CPU alarms and monitoring dashboard.
- Troubleshot real-world IAM permission errors.

## Skills Demonstrated

AWS Cloud | AWS Backup | EC2 | EFS | RDS | S3 | IAM | SNS | EventBridge | CloudWatch | Disaster Recovery | Backup Automation | Troubleshooting

## AWS Regions

- **Primary Region:** `ap-south-1` (Mumbai)
- **Disaster Recovery Region:** `us-east-1` (N. Virginia)

## Project Information

- **Project:** AWS Backup and Disaster Recovery
- **Repository:** [AWS-Backup-and-Disaster-Recovery](https://github.com/sshivam1234/AWS-Backup-and-Disaster-Recovery)
