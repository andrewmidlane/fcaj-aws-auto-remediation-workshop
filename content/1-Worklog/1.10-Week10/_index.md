---
title: "Week 10 Worklog"
date: 2026-11-20
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Week 10 Objectives:
* Deploy the complete end-to-end architecture on the AWS Console (Region `ap-southeast-1`) and capture step-by-step screenshots.
* Troubleshoot technical issues encountered inside an isolated Private Subnet environment.
* Execute both load-based **Positive Testing** and permission-fault **Negative Testing**.

### Tasks Implemented This Week:

| Day | Tasks | Start Date | Completion Date | References |
| :--- | :--- | :--- | :--- | :--- |
| Mon | - Provisioned `fcaj-lab-vpc`, `fcaj-private-subnet`, 3 Security Groups (`App-Server-SG`, `VPCE-SG`, `Quarantine-SG`), and 5 VPC Interface Endpoints.<br>- Captured annotated screenshots for the step-by-step lab guide. | 16/11/2026 | 16/11/2026 | <https://docs.aws.amazon.com/vpc/latest/userguide/> |
| Tue | - Created 2 IAM Roles (`EC2-Observability-Role`, `Lambda-Remediation-Role`) and launched the private Amazon Linux 2023 EC2 instance.<br>- Verified browser-based access via **SSM Session Manager**. | 17/11/2026 | 17/11/2026 | <https://docs.aws.amazon.com/systems-manager/latest/userguide/> |
| Wed | - **Troubleshooting:** Resolved `Curl error (28): Timeout` during `yum install` by attaching an **S3 Gateway Endpoint** (`com.amazonaws.ap-southeast-1.s3`) to the private Route Table.<br>- Installed `amazon-cloudwatch-agent` and `stress`. | 18/11/2026 | 18/11/2026 | <https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html> |
| Thu | - Deployed SNS Topic `Security-Incident-Alerts`, Lambda function `AutoIsolateEC2Function` (Python 3.12), CloudWatch Alarm `CPU-High-Alert` (> 75%), and the linking EventBridge Rule. | 19/11/2026 | 19/11/2026 | <https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html> |
| Fri | - **End-to-End Validation:** Ran `stress --cpu 2 --timeout 180` on EC2; verified alarm breach within ~60s, automatic attachment of `Quarantine-SG`, and SNS email arrival. Executed a Negative Test revoking IAM permissions to verify `ClientError` handling. | 20/11/2026 | 20/11/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Week 10 Achievements:
* Validated full end-to-end system execution on live AWS infrastructure, achieving automated containment in **< 60 seconds**.
* Documented practical troubleshooting insights on pairing **S3 Gateway Endpoints** with **Interface Endpoints** in NAT-free VPCs.
* Collected high-resolution visual evidence covering every implementation and validation step.