# AWS Backup and Disaster Recovery - Implementation Guide

## 1. Project Environment

| Configuration | Details |
|---|---|
| Primary AWS Region | Mumbai (`ap-south-1`) |
| Disaster Recovery Region | N. Virginia (`us-east-1`) |
| Source Backup Vault | `Project4-Backup-Vault` |
| Destination Backup Vault | `Project4-DR-Vault` |
| Backup Plan | `Project4-Daily-Backup-Plan` |
| Backup Rule | `backupplanproject4` |

## 2. EC2 Setup

- Created EC2 instances for application hosting and recovery testing.
- Configured web servers.
- Tested application availability using EC2 public IP addresses.
- Created EC2 backups using AWS Backup.

## 3. EFS Setup

- Created an Amazon EFS file system.
- Connected multiple EC2 instances to shared storage.
- Configured NFS mounting.
- Verified file sharing between EC2 instances.

## 4. RDS Setup

- Created an Amazon RDS MySQL database.
- Configured AWS Backup protection.
- Restored the database into a separate recovery instance.
- Verified the restored database status.

## **5. S3 Setup**

- Created S3 bucket `project4-backup-shivam-2026`.
- Enabled bucket versioning.
- Configured separate S3 backup and restore operations.
- Restored S3 backup data into a new recovery bucket named `newbucket-project4recovery`.
- Created lifecycle rule `Project4-S3-Lifecycle-Rule`.
- Verified the S3 restore operation and recovered objects.

## 6. AWS Backup Configuration

### Backup Vault

- Created backup vault `Project4-Backup-Vault`.

### Backup Plan

- Created backup plan `Project4-Daily-Backup-Plan`.
- Configured backup rule `backupplanproject4`.
- Scheduled daily backups at 12:30 AM IST.
- Configured a retention period of 7 days.

### Resource Assignment

Assigned the following resources:

- Amazon EC2
- Amazon EFS
- Amazon RDS

### Backup Verification

- Executed an on-demand EC2 backup.
- Verified successful backup job completion.

## **7. Cross-Region Disaster Recovery**

- Created destination backup vault `Project4-DR-Vault` in N. Virginia.
- Primary Region: `ap-south-1` (Mumbai).
- Destination Region: `us-east-1` (N. Virginia).
- Configured one-week retention for copied recovery points.
- Initiated a manual cross-region copy of an EC2 recovery point.
- Monitored the copy job until it reached Completed status.
- Verified that the copied recovery point was available in the destination backup vault.

## 8. S3 Versioning and Lifecycle Management

- Enabled S3 bucket versioning.
- Created lifecycle rule `Project4-S3-Lifecycle-Rule`.
- Configured deletion of noncurrent versions after 30 days.
- Enabled deletion of expired object delete markers.
- Configured incomplete multipart upload cleanup after 7 days.
- Verified lifecycle rule status as Enabled.

## 9. SNS Notifications

- Created SNS topic `Project4-Backup-Notifications`.
- Added an email subscription.
- Confirmed the email subscription.
- Tested SNS email delivery.

## 10. EventBridge Configuration

Created the following EventBridge rules:

- `Project4-Backup-Failure-Rule`
- `Project4-Copy-Failure-Rule`
- `Project4-Restore-Failure-Rule`

Configured matching failure events to send notifications through SNS.

## 11. CloudWatch Monitoring

Created the following CPU utilization alarms:

- `Project4-WebServer-CPU-High`
- `Project4-WebServer2-CPU-High`
- `Project4-Recovery-CPU-High`

### Alarm Configuration

- Metric: CPUUtilization
- Statistic: Average
- Period: 5 minutes
- Threshold: Greater than 80%
- Notification: SNS

Created dashboard:

`Project4-Monitoring-Dashboard`

## 12. Disaster Recovery Testing

Performed restore testing for:

- EC2 recovery
- EFS recovery
- RDS recovery
- S3 recovery

Verified restored resources and their availability.

## **13. Troubleshooting**

Resolved S3 backup and restore permission errors by attaching the following AWS-managed policies to `AWSBackupDefaultServiceRole`:

- `AWSBackupServiceRolePolicyForS3Backup`
- `AWSBackupServiceRolePolicyForS3Restore`

Successfully retried the backup and restore operations.
Verified that both operations completed successfully.
