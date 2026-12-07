# AWS Backup and Disaster Recovery Project

## Project Overview

This project demonstrates an AWS Backup and Disaster Recovery solution designed to protect important AWS resources, automate backups, monitor backup activities, and restore resources during recovery scenarios.

The project uses AWS Backup to protect EC2, EFS, and RDS resources, along with S3 backup and restore testing. Cross-region backup copies are configured to support disaster recovery.

## Project Objectives

- Configure automated daily backups using AWS Backup.
- Protect AWS resources from accidental deletion and data loss.
- Configure cross-region backup copies for disaster recovery.
- Enable S3 versioning and lifecycle management.
- Configure backup failure notifications using Amazon SNS.
- Monitor backup activities using Amazon CloudWatch.
- Configure EventBridge rules for backup, copy, and restore failure events.
- Perform restore testing to verify data recovery.

## AWS Services Used

- **Amazon EC2:** Application and recovery servers.
- **Amazon EFS:** Shared file storage.
- **Amazon RDS:** Relational database backup and recovery.
- **Amazon S3:** Object storage, versioning, lifecycle management, and restore testing.
- **AWS Backup:** Centralized backup management.
- **Amazon SNS:** Backup notifications.
- **Amazon EventBridge:** Event-based monitoring and alerts.
- **Amazon CloudWatch:** Monitoring and alarms.

## Project Architecture

### Primary Region

- Region: Asia Pacific (Mumbai) – `ap-south-1`
- Backup Vault: `Project4-Backup-Vault`
- Backup Plan: `Project4-Daily-Backup-Plan`
- Backup Rule: `backupplanproject4`

### Disaster Recovery Region

- Region: US East (N. Virginia) – `us-east-1`
- Destination Backup Vault: `Project4-DR-Vault`

### Architecture Workflow

1. AWS resources are configured in the Mumbai region.
2. AWS Backup protects the selected resources.
3. Daily backups are configured through a backup plan.
4. Backup recovery points are copied to the N. Virginia region.
5. SNS sends notifications for backup-related failures.
6. EventBridge detects backup, copy, and restore failure events.
7. CloudWatch monitors EC2 performance.
8. Restore testing verifies recovery of protected resources.

## EC2 Configuration

### EC2 Instance

- Instance Name: `WebServer-Project`
- Instance ID: `i-025b1644b0409de44`
- Purpose: Application server and backup testing.

### EC2 Backup

- Configured EC2 backup using AWS Backup.
- Created an on-demand backup.
- Verified that the backup job completed successfully.
- Used the recovery point for disaster recovery testing.

## EFS Configuration

- Configured Amazon EFS for shared file storage.
- Mounted EFS on EC2 instances.
- Verified file sharing between EC2 instances.
- Performed EFS restore testing.
- Verified restored files on the recovery instance.

## RDS Configuration

- Configured Amazon RDS database backup.
- Restored the database recovery point into a separate DB instance.
- Verified that the restored database reached Available status.

## AWS Backup Configuration

### Backup Vault

- Vault Name: `Project4-Backup-Vault`
- Region: `ap-south-1`

### Backup Plan

- Backup Plan Name: `Project4-Daily-Backup-Plan`
- Backup Rule: `backupplanproject4`
- Backup Frequency: Daily
- Backup Time: 12:30 AM (Asia/Calcutta)
- Start Window: 8 hours
- Completion Window: 7 days
- Retention Period: 1 week (7 days)
- Cold Storage: Disabled
- Continuous Backup: Disabled

### Resource Assignment

Resource Assignment Name: `Project4-Resources`

Configured resources:

- Amazon EC2
- Amazon EFS
- Amazon RDS

## Cross-Region Disaster Recovery

### Destination Configuration

- Destination Region: `us-east-1`
- Destination Vault: `Project4-DR-Vault`

### Cross-Region Backup Copy

- Configured a cross-region backup copy.
- Selected N. Virginia as the destination region.
- Selected `Project4-DR-Vault` as the destination vault.
- Configured a retention period of 1 week.
- Verified that the copy job completed successfully.
- Verified the destination recovery point in the DR vault.

## Amazon S3 Configuration

### S3 Bucket

- Bucket Name: `project4-backup-shivam-2026`
- Block Public Access: Enabled

### S3 Versioning

- Enabled bucket versioning.
- Versioning helps recover previous versions of objects.
- Protects objects against accidental overwrites and deletions.

### S3 Lifecycle Management

Lifecycle Rule Name: `Project4-S3-Lifecycle-Rule`

Configured lifecycle settings:

- Permanently delete noncurrent object versions after 30 days.
- Delete expired object delete markers.
- Abort incomplete multipart uploads after 7 days.
- Lifecycle rule status: Enabled.

## Amazon SNS Notifications

### SNS Topic

- Topic Name: `Project4-Backup-Notifications`
- Configured an email subscription.
- Confirmed the email subscription.
- Tested direct SNS email notifications.

SNS is used to receive notifications about backup-related failures.

## Amazon EventBridge Rules

Configured the following EventBridge rules:

### Backup Failure Rule

- Rule Name: `Project4-Backup-Failure-Rule`
- Detects backup failure events.

### Copy Failure Rule

- Rule Name: `Project4-Copy-Failure-Rule`
- Detects cross-region copy failure events.

### Restore Failure Rule

- Rule Name: `Project4-Restore-Failure-Rule`
- Detects restore failure events.

All configured rules send matching failure notifications to the SNS topic.

## CloudWatch Monitoring

### CloudWatch Dashboard

- Dashboard Name: `Project4-Monitoring-Dashboard`

### CloudWatch CPU Alarms

Configured the following alarms:

1. `Project4-WebServer-CPU-High`
2. `Project4-WebServer2-CPU-High`
3. `Project4-Recovery-CPU-High`

### Alarm Configuration

- Metric: CPUUtilization
- Statistic: Average
- Period: 5 minutes
- Threshold: Greater than 80%
- Notification: Amazon SNS

## Disaster Recovery and Restore Testing

### EC2 Restore

- Performed EC2 restore testing using an available recovery point.
- Verified the restored EC2 instance.

### EFS Restore

- Restored EFS data.
- Mounted the restored file system on the recovery EC2 instance.
- Verified restored files.

### RDS Restore

- Restored the RDS recovery point into a separate database instance.
- Verified that the restored database became Available.

### S3 Restore

- Restored S3 backup data to a separate destination bucket.
- Destination Bucket: `newbucket-project4recovery`
- Verified restored objects in the destination bucket.
- Confirmed that the original bucket remained unchanged.

## Troubleshooting and IAM Permission Fix

### S3 Backup Failure

**Issue:** S3 backup initially failed because the AWS Backup service role did not have the required S3 backup permissions.

**Solution:**

- Opened IAM.
- Selected `AWSBackupDefaultServiceRole`.
- Attached the AWS managed policy `AWSBackupServiceRolePolicyForS3Backup`.
- Retried the backup job.
- Verified that the backup completed successfully.

### S3 Restore Failure

**Issue:** S3 restore initially failed with an AccessDenied error for `s3:CreateBucket`.

**Solution:**

- Opened IAM.
- Selected `AWSBackupDefaultServiceRole`.
- Attached the AWS managed policy `AWSBackupServiceRolePolicyForS3Restore`.
- Retried the restore job.
- Verified that the restore completed successfully.
- Confirmed that the destination bucket and restored objects were available.

## Project Screenshots

### 01. Backup Configuration

[View Backup Configuration Screenshots](screenshots/01-backup-configuration/)

### 02. Cross-Region Disaster Recovery

[View Cross-Region Disaster Recovery Screenshots](screenshots/02-cross-region-disaster-recovery/)

### 03. S3 Versioning and Lifecycle

[View S3 Screenshots](screenshots/03-s3-versioning-lifecycle/)

### 04. Restore Testing

[View Restore Testing Screenshots](screenshots/04-restore-testing/)

## Project Outcomes

- Successfully configured AWS Backup for selected AWS resources.
- Implemented daily backup scheduling and retention.
- Configured cross-region backup copies.
- Verified backup and copy job completion.
- Enabled S3 versioning and lifecycle management.
- Configured SNS notifications and EventBridge failure rules.
- Created CloudWatch monitoring dashboard and CPU alarms.
- Performed EC2, EFS, RDS, and S3 restore testing.
- Resolved S3 backup and restore permission issues using IAM policies.

## Skills Demonstrated

- AWS Backup and Disaster Recovery
- Amazon EC2 and EFS
- Amazon RDS
- Amazon S3 Versioning and Lifecycle Management
- Cross-Region Backup
- IAM Roles and Policies
- Amazon SNS
- Amazon EventBridge
- Amazon CloudWatch
- Backup Monitoring and Restore Testing
- Troubleshooting and Problem Solving

## AWS Regions

| Purpose | Region |
|---|---|
| Primary Region | Mumbai (`ap-south-1`) |
| Disaster Recovery Region | N. Virginia (`us-east-1`) |

## Repository Information

**Project Name:** AWS Backup and Disaster Recovery

**GitHub Repository:** [AWS-Backup-and-Disaster-Recovery](https://github.com/sshivam1234/AWS-Backup-and-Disaster-Recovery)
