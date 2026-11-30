---
title: "Week 6 Worklog"
date: 2026-10-23
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Week 6 Objectives:
* Master observability with **Amazon CloudWatch**: Metrics, Logs, Alarms, and Dashboards.
* Understand the distinction between hypervisor-level default metrics and OS-level telemetry.
* Install and configure the **Amazon CloudWatch Agent** to collect memory, CPU, and system logs from a private EC2 instance.

### Tasks Implemented This Week:

| Day | Tasks | Start Date | Completion Date | References |
| :--- | :--- | :--- | :--- | :--- |
| Mon | - Studied Amazon CloudWatch concepts: Namespaces, Metrics, Dimensions, and Log Groups/Streams.<br>- Analyzed why OS memory and disk metrics require an in-guest agent rather than hypervisor telemetry. | 19/10/2026 | 19/10/2026 | <https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html> |
| Tue | - Provisioned 2 additional VPC Interface Endpoints (`com.amazonaws.ap-southeast-1.logs` and `com.amazonaws.ap-southeast-1.monitoring`) for private telemetry ingestion.<br>- Verified `CloudWatchAgentServerPolicy` permissions on the EC2 IAM Role. | 20/10/2026 | 20/10/2026 | <https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/cloudwatch-and-interface-VPC.html> |
| Wed | - **CloudWatch Agent Lab:** Installed `amazon-cloudwatch-agent` on Amazon Linux 2023.<br>- Authored a JSON configuration (`config.json`) collecting `mem_used_percent`, `cpu_usage_user`, and `/var/log/messages`. | 21/10/2026 | 21/10/2026 | <https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/create-cloudwatch-agent-configuration-file.html> |
| Thu | - Started the agent via `amazon-cloudwatch-agent-ctl` and verified metric ingestion under the `CWAgent` namespace.<br>- Configured a **7-day Log Retention** policy to optimize CloudWatch Logs storage costs. | 22/10/2026 | 22/10/2026 | <https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/Working-with-log-groups-and-streams.html> |
| Fri | - Built a real-time **CloudWatch Dashboard** visualizing CPU and RAM trends and configured a **CloudWatch Alarm** evaluating a `75%` CPU threshold. | 23/10/2026 | 23/10/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Week 6 Achievements:
* Built a private telemetry pipeline streaming OS-level metrics (CPU, Memory) and system logs to Amazon CloudWatch via VPC Interface Endpoints.
* Created a real-time CloudWatch Dashboard and configured threshold alarms ready for event-driven remediation integration.