# AWS Backup and Disaster Recovery - Troubleshooting Guide

## 1. Overview

This document describes the issues encountered during the AWS Backup and Disaster Recovery project and the solutions implemented to resolve them.

## 2. S3 Backup Failure

### Issue

The initial S3 backup job failed because AWS Backup did not have the required S3 backup permissions.

### Error

Insufficient IAM permissions for S3 backup operations.

### Root Cause

The IAM service role used by AWS Backup was missing the required S3 backup policy.

### Solution

1. Opened the AWS IAM console.
2. Selected the role `AWSBackupDefaultServiceRole`.
3. Attached the AWS-managed policy:

   `AWSBackupServiceRolePolicyForS3Backup`

4. Retried the S3 backup job.
5. Verified that the backup job completed successfully.

### Result

The S3 backup was completed successfully and the recovery point became available.

## 3. S3 Restore Failure

### Issue

The initial S3 restore job failed with an AccessDenied error.

### Error

`s3:CreateBucket`

### Root Cause

The AWS Backup service role did not have the required permissions to create the destination S3 bucket during restoration.

### Solution

1. Opened the AWS IAM console.
2. Selected `AWSBackupDefaultServiceRole`.
3. Attached the AWS-managed policy:

   `AWSBackupServiceRolePolicyForS3Restore`

4. Retried the S3 restore operation.
5. Verified that the restore job completed successfully.
6. Confirmed that the destination bucket and restored objects were available.

### Result

The S3 restore operation completed successfully.

## 4. EFS Mounting Troubleshooting

### Issue

During EFS setup, the file system could not initially be mounted on the EC2 instance.

### Troubleshooting Activities

- Installed the Amazon EFS utilities package.
- Verified EFS DNS resolution.
- Checked network connectivity to port 2049.
- Verified the EFS mount target and security group configuration.
- Mounted the file system using NFS.

### **Result**

The EFS file system was successfully mounted on the recovery EC2 instance using NFS. Verified that files could be accessed and shared between EC2 instances.

## 5. Important IAM Policies Used

| IAM Policy | Purpose |
|---|---|
| `AWSBackupServiceRolePolicyForS3Backup` | Provides required S3 backup permissions |
| `AWSBackupServiceRolePolicyForS3Restore` | Provides required S3 restore permissions |

## 6. Key Learnings

- AWS Backup requires appropriate IAM permissions for backup and restore operations.
- Backup and restore failures should be investigated through job details and error messages.
- IAM roles and managed policies play an important role in AWS service integration.
- Network connectivity and security groups are important for EFS mounting.
- Testing restore operations is essential for validating disaster recovery readiness.

## 7. Conclusion

The troubleshooting activities helped resolve S3 backup, S3 restore, and EFS mounting issues.

These practical exercises improved understanding of AWS IAM permissions, storage connectivity, backup operations, and disaster recovery troubleshooting.
