---
title: "Overview & Architecture"
date: 2026-11-29
weight: 1
pre: "<b>5.1 </b>"
chapter: false
---

### 1. Architecture Diagram and Data Flow

![Architecture Diagram](../../images/5-Workshop/architecture-detail.png)

1. **Telemetry Collection:** CloudWatch Agent is installed on the EC2 instance inside the Private Subnet. It collects system metrics such as CPU usage, memory, and system logs every 60 seconds. The collected data is sent to CloudWatch through VPC Interface Endpoints (`monitoring`, `logs`) without requiring direct Internet access.

2. **Threshold Evaluation:** CloudWatch Alarm continuously monitors the `cpu_usage_user` metric. When CPU usage exceeds the configured threshold of 75%, the alarm automatically changes its state from `OK` to `In alarm`.

3. **Event Routing:** Once the alarm state changes, Amazon EventBridge captures the event and triggers the AWS Lambda function named `AutoIsolateEC2Function` to handle the incident.

4. **Automated Quarantine:** Lambda uses the EC2 API (`ModifyInstanceAttribute`) to update the Security Groups attached to the instance. The existing Security Group is replaced with `Quarantine-SG` to block incoming and outgoing network traffic.

5. **Incident Notification:** After isolating the instance, Lambda sends an incident notification through Amazon SNS to the administrator's email address so the operations team can investigate and take further action.

### 2. AWS Service Selection Rationale

**Amazon VPC and VPC Endpoints**

These services provide an isolated network environment and reduce the need for direct Internet connectivity. Using VPC Endpoints also helps lower networking costs compared to deploying a NAT Gateway. In addition, the S3 Gateway Endpoint allows the instance to download required OS packages without additional endpoint charges.

**AWS Systems Manager**

Systems Manager provides remote access and management for EC2 instances without opening SSH port 22 or deploying a Bastion Host. Session activities can also be recorded and monitored, making administrative operations easier to audit.

**Amazon CloudWatch**

CloudWatch is responsible for collecting and monitoring system metrics. With the CloudWatch Agent installed, it can gather additional OS-level information such as memory and disk usage, providing better visibility into the instance's actual performance.

**AWS Lambda**

Lambda handles the automated response when an incident is detected. Since the function only runs when triggered, there is no need to maintain a dedicated server running continuously to wait for incoming events.

**Amazon SNS**

SNS is used to deliver incident notifications to the operations team. It supports multiple notification channels, including Email and SMS, and can also be integrated with chat platforms used for team communication.

### 3. AWS Well-Architected Framework Alignment

- **Security:** The architecture follows the Least Privilege principle when configuring IAM Roles, ensuring that each service only receives the permissions it needs. It also avoids static Access Keys and minimizes direct connections from the public Internet.

- **Reliability:** The solution relies on AWS managed services such as CloudWatch, EventBridge, Lambda, and SNS. This reduces infrastructure management overhead while taking advantage of the reliability and availability provided by AWS.

- **Cost Optimization:** CloudWatch Logs retention is configured for 7 days to avoid unnecessary storage costs. VPC Endpoints are also used instead of a NAT Gateway to reduce networking expenses.

- **Operational Excellence:** Incident detection and response are automated through CloudWatch Alarm, EventBridge, and Lambda. This reduces manual intervention and helps the operations team respond to server issues more quickly.