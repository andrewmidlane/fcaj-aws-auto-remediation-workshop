---
title: "Week 7 Worklog"
date: 2026-10-30
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Week 7 Objectives:
* Master serverless compute with **AWS Lambda** and **Event-Driven Architecture** design patterns.
* Configure **Amazon EventBridge** rules to route state-change events from CloudWatch Alarms to Lambda.
* Implement multi-channel incident notifications using **Amazon SNS (Simple Notification Service)**.

### Tasks Implemented This Week:

| Day | Tasks | Start Date | Completion Date | References |
| :--- | :--- | :--- | :--- | :--- |
| Mon | - Studied AWS Lambda internals: Python 3.12 runtime, handler structure, execution context, environment variables, and timeout/memory tuning.<br>- Explored the `boto3` SDK for programmatic AWS API interactions. | 26/10/2026 | 26/10/2026 | <https://docs.aws.amazon.com/lambda/latest/dg/python-handler.html> |
| Tue | - Studied **Amazon EventBridge**: default event bus, custom event patterns, and filtering `CloudWatch Alarm State Change` events transitioning to `ALARM`. | 27/10/2026 | 27/10/2026 | <https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-what-is.html> |
| Wed | - Explored **Amazon SNS**: Standard Topics, pub/sub messaging, and Email Subscriptions.<br>- Scoped IAM permissions allowing Lambda to invoke `sns:Publish` on the target Topic ARN. | 28/10/2026 | 28/10/2026 | <https://docs.aws.amazon.com/sns/latest/dg/welcome.html> |
| Thu | - **Lambda Remediation Coding Lab:** Wrote Python code invoking `boto3.client('ec2').modify_instance_attribute()` to replace the active Security Group with `Quarantine-SG` and publish an SNS alert. | 29/10/2026 | 29/10/2026 | <https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/ec2/client/modify_instance_attribute.html> |
| Fri | - Unit-tested the Lambda function using a simulated CloudWatch Alarm JSON test payload; validated execution traces in CloudWatch Logs and confirmed email delivery. | 30/10/2026 | 30/10/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Week 7 Achievements:
* Built a serverless auto-remediation function (`AutoIsolateEC2Function`) in Python/Boto3 with zero idle compute overhead.
* Integrated end-to-end event routing across CloudWatch Alarm → EventBridge → Lambda → SNS.
* Implemented structured exception handling (`ClientError`) for reliable diagnostics in CloudWatch Logs.