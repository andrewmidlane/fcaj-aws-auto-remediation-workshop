---
title: "OS Telemetry & Automated Incident Isolation"
date: 2026-11-30
weight: 2
pre: "<b>3.2 </b>"
chapter: false
---

* **Original Post on AWS Study Group:** [View Post on Facebook Group](https://www.facebook.com/groups/awsstudygroupfcj/posts/2354591841972441/?__cft__[0]=AZib6mVsbM9wZ567_OjxfswNSJbPBUCjKOVBM9a3yyk_otkC30rsuX8eCGT_6unt-jixghBa9sUrqAuZfsIVtaaQ3O-KzTogsm1xXkvBXuJ0hfbA-tpTagc-9CMlN9Yzdn-EILSpB13QFVyU&__tn__=%2CO%2CP-R)

### Automating Incident Response: From CloudWatch Agent Telemetry to EC2 Isolation in 60 Seconds

![CloudWatch Agent & Auto-Remediation Architecture](../../images/3-blogs/blog2-cloudwatch.png)

#### 1. Why Default CloudWatch Metrics Exclude Memory Usage
Default EC2 metrics (`CPUUtilization`, `NetworkIn`, `DiskReadOps`) are collected at the hypervisor layer. Because AWS enforces strict tenant isolation between the underlying infrastructure and the guest operating system, the hypervisor cannot inspect internal OS memory allocation (`RAM`) or file-system usage.

Installing the **Amazon CloudWatch Agent** inside Amazon Linux 2023 bridges this visibility gap by collecting OS-level metrics (`mem_used_percent`, `disk_used_percent`, `cpu_usage_user`) under the `CWAgent` namespace and streaming `/var/log/messages` centrally to CloudWatch Logs.

#### 2. Event-Driven Auto-Remediation Architecture
Instead of relying on manual intervention after an alert fires, this architecture automates containment in four stages:
* **Telemetry Ingestion:** CloudWatch Agent pushes metrics every 60 seconds through VPC Interface Endpoints (`monitoring` and `logs`) without traversing the public Internet.
* **Anomaly Detection:** A CloudWatch Alarm evaluates `cpu_usage_user` and transitions from `OK` to `IN ALARM` when utilization exceeds `75%`.
* **Event Orchestration:** Amazon EventBridge matches the `CloudWatch Alarm State Change` event and triggers an **AWS Lambda (Python 3.12)** function.
* **Containment & Alerting:** Using a least-privilege IAM execution role (`ec2:ModifyInstanceAttribute`, `sns:Publish`), Lambda swaps the instance's active Security Group with `Quarantine-SG` (blocking 100% of ingress and egress traffic) and dispatches an email alert via **Amazon SNS**.

#### 3. Practical Best Practices
* **Configure Log Retention:** Set CloudWatch Log Group retention to 7 or 14 days in lab environments to prevent unbounded storage charges.
* **Preserve Forensic Evidence:** Isolating the EC2 instance via Security Group replacement cuts off network spread immediately while keeping disk and memory state intact for root-cause analysis.