---
title: "5.4 Testing & Validation"
date: 2026-11-30
weight: 4
pre: "<b>5.4 </b>"
chapter: false
---

### 1. Scenario 1: Simulated Resource Spike (Positive Test)
To validate the system's automated anomaly detection and containment workflow under a CPU overload incident:

Observe CloudWatch Alarm State: Within approximately 60 seconds, cpu_usage_user breaches the 75% threshold and CPU-High-Alert transitions from OK to In alarm.

Verify Automated EC2 Isolation: Inspect the Security tab on fcaj-monitored-server to confirm that the attached Security Group automatically switched from App-Server-SG to Quarantine-SG (blocking 100% of ingress and egress network traffic).

Verify SNS Email Notification: Confirm that the [CRITICAL ALERT] EC2 Incident Auto-Isolated alert email arrived in the administrator's inbox with full incident details.

### 2. Scenario 2: Exception Handling Validation (Negative Test)
To ensure operational resilience against IAM permission misconfigurations:

The AWS Lambda remediation function (AutoIsolateEC2Function) wraps all AWS API calls inside a boto3 try-except ClientError block.

When ec2:ModifyInstanceAttribute is temporarily revoked from Lambda-Remediation-Role and the alarm event is re-triggered, the function cleanly catches AccessDeniedOperation without unhandled runtime crashes.