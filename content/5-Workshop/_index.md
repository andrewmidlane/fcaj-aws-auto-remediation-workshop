---
title: "Workshop - Automated Monitoring & Remediation"
date: 2026-11-30
weight: 5
pre: "<b>5. </b>"
chapter: true
---

# Technical Workshop
## Automated Infrastructure Monitoring & Incident Remediation System on AWS

In this hands-on workshop, you will build a **Self-Healing Cloud Infrastructure** aligned with the **AWS Well-Architected Framework**. The system continuously monitors OS-level metrics inside a Private Subnet EC2 instance and automatically isolates its Security Group upon detecting resource anomalies.

### Workshop Objectives
* Provision a completely isolated **Private Subnet** network with zero Public IPs and no NAT Gateway by leveraging an **S3 Gateway Endpoint** and **5 VPC Interface Endpoints**.
* Administer an **Amazon Linux 2023** instance securely via **AWS Systems Manager (SSM) Session Manager** without opening inbound SSH ports (Port 22).
* Collect granular OS-level telemetry (CPU, Memory) and system logs using the **Amazon CloudWatch Agent**.
* Implement an **Event-Driven Remediation** pipeline combining **CloudWatch Alarm**, **Amazon EventBridge**, **AWS Lambda (Python/Boto3)**, and **Amazon SNS** to isolate compromised instances with `Quarantine-SG` in under 60 seconds.

### Workshop Modules
1. **5.1 Overview & Detailed Architecture**
2. **5.2 Prerequisites**
3. **5.3 Step-by-Step Implementation**
4. **5.4 Testing & Validation**
5. **5.5 Resource Clean-up**
6. **5.6 Live Product Demo**