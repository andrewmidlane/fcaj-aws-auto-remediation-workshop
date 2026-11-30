---
title: "Week 5 Worklog"
date: 2026-10-16
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Week 5 Objectives:
* Master **Amazon S3** object storage fundamentals (Storage Classes, Versioning, Bucket Policies, Lifecycle Management).
* Understand **VPC Gateway Endpoint** routing for Amazon S3 and how to enable OS package updates inside Private Subnets.
* Explore storage and data transfer cost optimization strategies on AWS.

### Tasks Implemented This Week:

| Day | Tasks | Start Date | Completion Date | References |
| :--- | :--- | :--- | :--- | :--- |
| Mon | - Studied Amazon S3 architecture, storage tiers (Standard, IA, Glacier), and 99.999999999% (11 nines) durability.<br>- Reviewed access control via S3 Bucket Policies and Block Public Access settings. | 12/10/2026 | 12/10/2026 | <https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html> |
| Tue | - Practiced configuring **S3 Lifecycle Policies** to automatically transition aging objects to lower-cost tiers or expire them.<br>- Enabled S3 Versioning and tested object version recovery. | 13/10/2026 | 13/10/2026 | <https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html> |
| Wed | - Compared **Gateway Endpoints** (free, route-table based, supporting S3 and DynamoDB) versus **Interface Endpoints**.<br>- Analyzed why Amazon Linux 2023 `yum` repositories require private connectivity to regional S3 buckets. | 14/10/2026 | 14/10/2026 | <https://docs.aws.amazon.com/vpc/latest/privatelink/gateway-endpoints.html> |
| Thu | - **S3 Gateway Endpoint Lab:** Created `com.amazonaws.ap-southeast-1.s3` and associated it with the `fcaj-private-subnet` Route Table.<br>- Verified automatic prefix list (`pl-xxxxxxx`) route injection. | 15/10/2026 | 15/10/2026 | <https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html> |
| Fri | - Verified `sudo yum update -y` execution on the private EC2 instance via the S3 Gateway Endpoint with zero NAT Gateway data processing charges. | 16/10/2026 | 16/10/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Week 5 Achievements:
* Mastered Amazon S3 core features and storage cost optimization through automated Lifecycle rules.
* Deployed a zero-cost **S3 Gateway Endpoint**, solving OS repository access inside isolated Private Subnets without requiring a NAT Gateway.