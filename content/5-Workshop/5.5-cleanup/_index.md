---
title: "5.5 Resource Clean-up"
date: 2026-11-30
weight: 5
pre: "<b>5.5 </b>"
chapter: false
---

To avoid ongoing charges after completing this lab, delete all provisioned resources in the exact reverse order below:

1. **Delete EventBridge Rule & CloudWatch Alarm:**
   * Open **Amazon EventBridge → Rules**, select the alarm rule, and click **Delete**.
   * Open **CloudWatch → Alarms**, delete `CPU-High-Alert`, and remove `/aws/ec2/system-logs` and `/aws/lambda/AutoIsolateEC2Function` under **Log groups**.
2. **Delete AWS Lambda & Amazon SNS:**
   * Open **AWS Lambda**, select `AutoIsolateEC2Function`, and click **Actions → Delete**.
   * Open **Amazon SNS**, delete the **Subscriptions** first, then delete the `Security-Incident-Alerts` **Topic**.
3. **Terminate EC2 Instance:**
   * Open **EC2 Console**, select `fcaj-monitored-server`, and choose **Instance state → Terminate instance**.
4. **Delete VPC Endpoints & VPC:**
   * Open **VPC Console → Endpoints**, select all 6 VPC Endpoints (01 S3 Gateway + 05 Interface Endpoints), and choose **Actions → Delete VPC endpoints** (wait ~2 minutes for ENIs to detach).
   * Go to **Your VPCs**, select `fcaj-lab-vpc`, and choose **Actions → Delete VPC**.
5. **Delete IAM Roles:**
   * Open **IAM → Roles** and delete `EC2-Observability-Role` and `Lambda-Remediation-Role`.