# AWS Backup and Disaster Recovery - Restore Testing Report

## 1. Project Overview

This document describes the restore testing performed as part of the AWS Backup and Disaster Recovery project.

The objective was to verify that backed-up AWS resources could be restored successfully during disaster recovery scenarios.

## 2. Restore Testing Environment

| Configuration | Details |
|---|---|
| Primary Region | Mumbai (`ap-south-1`) |
| Disaster Recovery Region | N. Virginia (`us-east-1`) |
| Source Backup Vault | `Project4-Backup-Vault` |
| DR Backup Vault | `Project4-DR-Vault` |

## 3. EC2 Recovery Testing

### Recovery Activities

- Used an available EC2 recovery point.
- Performed EC2 restore testing.
- Verified the restored EC2 instance.
- Checked the instance running status.
- Tested web server availability using its public IP address.

### **Actual Result**

- The restored EC2 instance reached Running status.
- Accessed the recovery web server using its public IP address.
- Verified that the recovery web page was accessible successfully.

## 4. EFS Recovery Testing

### Recovery Activities

- Selected an EFS recovery point.
- Restored the EFS file system.
- Created a new EFS file system.
- Mounted the restored file system on the recovery EC2 instance.
- Verified restored files and their contents.

### Restored Files

- `test.txt`
- `server2.txt`

### **Actual Result**

- Successfully restored the EFS file system.
- Mounted the restored file system on the recovery EC2 instance.
- Verified that `test.txt` and `server2.txt` were accessible.
- Confirmed that the restored files contained the expected data.

## 5. RDS Recovery Testing

### Recovery Activities

- Selected the RDS recovery point.
- Restored the database into a separate DB instance.
- Checked the restored database status.

### **Actual Result**

- Successfully restored the RDS recovery point into a separate DB instance.
- Verified that the restored database instance reached `Available` status.

## 6. S3 Recovery Testing

### Recovery Activities

- Selected the S3 recovery point.
- Restored the backup into a separate destination bucket.
- Destination Bucket: `newbucket-project4recovery`.
- Verified the restore job status.
- Checked the restored bucket and objects.
- Confirmed that the original S3 bucket remained unchanged.

### **Actual Result**

- The S3 restore job completed successfully.
- Verified that `newbucket-project4recovery` was created.
- Confirmed that the restored objects were accessible.
- Verified that the original S3 bucket remained unchanged.

## **7. Restore Testing Summary**

| **AWS Resource** | **Recovery Activity** | **Actual Verification Result** |
|---|---|---|
| EC2 | Restored EC2 instance | Running status and web page accessibility verified |
| EFS | Restored file system | Mounted successfully; `test.txt` and `server2.txt` verified |
| RDS | Restored database | Restored DB instance reached Available status |
| S3 | Restored to new bucket | Restore completed; bucket and objects verified |

## **8. Conclusion**

Restore testing successfully demonstrated the recovery of EC2, EFS, RDS, and S3 resources.

The restored resources were verified through instance status checks, web server accessibility, EFS file verification, RDS availability, and S3 object verification.

These tests demonstrated the importance of regular backups, recovery validation, and disaster recovery planning for maintaining data availability.
