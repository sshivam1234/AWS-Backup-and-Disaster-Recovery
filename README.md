# AWS Backup and Disaster Recovery Project

## **Project Overview**

This project demonstrates an AWS Backup and Disaster Recovery solution designed to protect critical AWS resources, automate backup operations, monitor backup activities, and restore resources during disaster recovery scenarios.

The project implements centralized backup management for EC2, EFS, and RDS resources, scheduled daily backups, manual cross-region backup copying, separate S3 backup and restore operations, S3 versioning, lifecycle management, monitoring, and failure notifications.

The primary AWS Region is Mumbai (`ap-south-1`), with disaster recovery backup copies stored in N. Virginia (`us-east-1`).

## Project Objectives

- Implement centralized AWS backup management.
- Configure automated daily backups.
- Protect EC2, EFS, and RDS through the configured AWS Backup plan, and protect S3 data through separate backup and versioning workflows.
- Implement cross-region disaster recovery.
- Configure S3 versioning and lifecycle management.
- Monitor backup activities and failures.
- Configure email notifications.
- Perform backup restoration and recovery testing.
- Troubleshoot IAM permission issues.

## **AWS Services Used**

| **AWS Service** | **Purpose** |
|---|---|
| Amazon EC2 | Application and recovery servers |
| Amazon EFS | Shared file storage |
| Amazon RDS | Managed MySQL database |
| Amazon S3 | Object storage, backup data, and versioning |
| AWS Backup | Centralized backup management and cross-region copy |
| AWS Backup Vault | Secure backup recovery points |
| Amazon SNS | Email notifications |
| Amazon EventBridge | Backup, copy, and restore failure events |
| Amazon CloudWatch | Monitoring, alarms, and dashboards |
| AWS IAM | Permissions and access management |


## Project Architecture



The following diagram illustrates the AWS backup and disaster recovery architecture.

```mermaid
flowchart TB

    subgraph PRIMARY["Primary AWS Region - Mumbai (ap-south-1)"]
        EC2["Amazon EC2"]
        EFS["Amazon EFS"]
        RDS["Amazon RDS"]

        BACKUP["AWS Backup"]
        VAULT["Project4-Backup-Vault"]

        EC2 --> BACKUP
        EFS --> BACKUP
        RDS --> BACKUP
        BACKUP --> VAULT

        S3["Amazon S3"]
        S3BACKUP["Separate S3 Backup and Restore Workflow"]
        S3 --> S3BACKUP
    end

    subgraph DR["Disaster Recovery Region - N. Virginia (us-east-1)"]
        DRVAULT["Project4-DR-Vault"]
        RECOVERY["EC2 Recovery from Copied Recovery Point"]
        DRVAULT --> RECOVERY
    end

    VAULT -->|"Manual EC2 Recovery Point Copy"| DRVAULT

    subgraph MONITORING["Monitoring and Notifications"]
        CW["Amazon CloudWatch"]
        EB["Amazon EventBridge"]
        SNS["Amazon SNS"]
        EMAIL["Email Alerts"]

        CW --> SNS
        EB --> SNS
        SNS --> EMAIL
    end
```



## Implementation Steps

### 1. EC2 Setup

- Created EC2 instances for application hosting and recovery testing.
- Configured web servers.
- Tested application availability through EC2 public IP addresses.

### 2. EFS Setup

- Created an Amazon EFS file system.
- Connected multiple EC2 instances to shared storage.
- Mounted EFS using NFS.
- Verified file sharing between EC2 instances.

### 3. RDS Setup

- Created an Amazon RDS MySQL database.
- Configured AWS Backup protection.
- Restored the database into a separate recovery instance.

### **4. S3 Setup**

- Created an S3 bucket named `project4-backup-shivam-2026`.
- Enabled bucket versioning.
- Configured separate S3 backup and restore operations.
- Restored S3 backup data into a new recovery bucket named `newbucket-project4recovery`.
- Created an S3 lifecycle rule to manage noncurrent object versions and incomplete multipart uploads.
- Verified the S3 restore operation and recovered objects.

### 5. AWS Backup Configuration

- Created backup vault `Project4-Backup-Vault`.
- Created backup plan `Project4-Daily-Backup-Plan`.
- Configured backup rule `backupplanproject4`.
- Scheduled daily backups at 12:30 AM IST.
- Configured a retention period of 7 days.
- Configured resource assignments for EC2, EFS, and RDS.
- Executed an on-demand EC2 backup.
- Verified successful backup completion.

### 6. Cross-Region Backup

- Created destination backup vault `Project4-DR-Vault` in N. Virginia.
- Primary Region: `ap-south-1` (Mumbai).
- Destination Region: `us-east-1` (N. Virginia).
- Configured one-week retention for copied recovery points.
- Initiated a manual cross-region copy of an EC2 recovery point.
- Monitored the copy job until it reached Completed status.
- Verified that the copied recovery point was available in the destination backup vault.

### 7. S3 Versioning and Lifecycle Management

- Enabled S3 bucket versioning.
- Created lifecycle rule `Project4-S3-Lifecycle-Rule`.
- Configured permanent deletion of noncurrent versions after 30 days.
- Enabled deletion of expired object delete markers.
- Configured incomplete multipart upload cleanup after 7 days.
- Verified that the lifecycle rule was enabled.

### 8. SNS Notifications

- Created SNS topic `Project4-Backup-Notifications`.
- Added and confirmed an email subscription.
- Successfully tested direct SNS email delivery.

### 9. EventBridge Rules

Created three EventBridge rules to detect AWS Backup failures:

- `Project4-Backup-Failure-Rule`
- `Project4-Copy-Failure-Rule`
- `Project4-Restore-Failure-Rule`

Configured all three rules to send matching failure events to the SNS topic.

### 10. CloudWatch Monitoring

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

## **Disaster Recovery and Restore Testing**

### **1. EC2 Recovery**

- Verified that the recovery EC2 instance was running.
- Accessed the recovery web server using its public IP address.
- Confirmed that the recovery web page was accessible successfully.

### **2. EFS Recovery**

- Restored EFS from an AWS Backup recovery point.
- Created a new EFS file system for recovery.
- Mounted the restored EFS file system on the recovery EC2 instance.
- Verified that the restored files were accessible and their contents were correct.

**Restored Files:**

- `test.txt`
- `server2.txt`

### **3. RDS Recovery**

- Restored the RDS recovery point into a separate database instance.
- Verified that the restored database instance reached Available status.

### **4. S3 Recovery**

- Restored the S3 backup into a new bucket named `newbucket-project4recovery`.
- Verified that the restore job completed successfully.
- Confirmed that the restored bucket and objects were accessible.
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

## **Project Screenshots**

Implementation screenshots are organized into the following folders.

### **1. Backup Configuration**

Contains AWS Backup dashboard, backup plan, daily backup rule, retention policy, resource assignment, backup vault, and completed backup job.

[View Backup Configuration Screenshots](https://github.com/sshivam1234/AWS-Backup-and-Disaster-Recovery/tree/main/screenshots/01-backup-configuration)

### **2. Cross-Region Disaster Recovery**

Contains destination vault, cross-region copy configuration, completed copy job, and destination recovery point.

[View Cross-Region Disaster Recovery Screenshots](https://github.com/sshivam1234/AWS-Backup-and-Disaster-Recovery/tree/main/screenshots/02-cross-region-disaster-recovery)

### **3. S3 Versioning and Lifecycle Management**

Contains S3 bucket overview, versioning configuration, lifecycle configuration, and enabled lifecycle rule.

[View S3 Screenshots](https://github.com/sshivam1234/AWS-Backup-and-Disaster-Recovery/tree/main/screenshots/03-s3-versioning-lifecycle)

### **4. Restore Testing**

Contains restore job, restored EC2 instance, application verification, and EFS recovery evidence where applicable.

[View Restore Testing Screenshots](https://github.com/sshivam1234/AWS-Backup-and-Disaster-Recovery/tree/main/screenshots/04-restore-testing)

## **Project Outcomes**

- Implemented centralized AWS backup management.
- Configured scheduled daily backups for EC2, EFS, and RDS.
- Implemented manual cross-region backup copying.
- Protected EC2, EFS, and RDS through AWS Backup.
- Configured separate S3 backup and restore operations.
- Implemented S3 versioning and lifecycle management.
- Successfully restored EC2, EFS, RDS, and S3 resources.
- Configured SNS email notifications.
- Created EventBridge failure-event rules.
- Implemented CloudWatch CPU alarms and monitoring dashboard.
- Troubleshot real-world IAM permission errors.


## Skills Demonstrated

AWS Cloud | AWS Backup | EC2 | EFS | RDS | S3 | IAM | SNS | EventBridge | CloudWatch | Disaster Recovery | Backup Management | Monitoring | Troubleshooting

## AWS Regions

- **Primary Region:** `ap-south-1` (Mumbai)
- **Disaster Recovery Region:** `us-east-1` (N. Virginia)

## Project Information

- **Project:** AWS Backup and Disaster Recovery
- **Repository:** [AWS-Backup-and-Disaster-Recovery](https://github.com/sshivam1234/AWS-Backup-and-Disaster-Recovery)
- **Platform:** Amazon Web Services (AWS)
