---
title: "Proposal - Solution Architecture"
date: 2026-11-28
weight: 2
pre: "<b>2. </b>"
chapter: false
---

### 1. Problem Statement & Proposed Solution

When running servers on AWS, small and medium-sized enterprises (SMEs) may face problems such as high CPU or Memory usage, as well as repeated failed login attempts caused by brute-force attacks. These issues can happen at any time, including outside normal working hours.

If administrators only rely on manual monitoring, they may not notice a problem as soon as it happens. This can delay the response and affect the availability of services.

To address these issues, the project proposes building an **Automated Infrastructure Monitoring & Incident Remediation System on AWS**.

The system will monitor server resources, including CPU and Memory usage, and collect authentication logs from the operating system. When an abnormal condition is detected, the system will automatically change the instance's Security Group to isolate it from network traffic and send an email notification to the administrator.

### 2. Objectives & Scope

**Technical Objectives:**

- Avoid assigning a Public IP address to the server and do not expose SSH port 22 directly to the Internet.
- Use AWS Systems Manager (SSM) Session Manager to access and manage the EC2 instance.
- Collect CPU, Memory metrics and authentication logs from `/var/log/secure`.
- Configure CloudWatch to monitor the server and detect unusual activities.
- Use AWS Lambda to replace the affected instance's Security Group with `Quarantine-SG` when an incident is detected.
- Use Amazon SNS to send email notifications to the administrator.

**Success Criteria:**

- The system can detect abnormal conditions through the collected monitoring data.
- AWS Lambda can successfully change the instance's Security Group to isolate it.
- An alert email is delivered to the administrator.
- The target response time is under 60 seconds after starting the test scenario.

### 3. Key Challenges Addressed

**1. Security Risks from Direct Server Access**

Opening SSH port 22 to the Internet can make the server a target for brute-force attacks. Storing static IAM Access Keys directly on an instance also creates security risks, especially if the server is compromised.

**2. Delayed Incident Response**

Problems such as high CPU usage or repeated failed login attempts can happen outside working hours. Administrators cannot always monitor the server 24/7 and respond immediately. An automated monitoring and response process is therefore needed.

**3. Infrastructure Costs**

When running an instance inside a Private Subnet, a NAT Gateway is commonly used to provide outbound Internet access. However, its monthly cost can be quite high for a small project or testing environment.

The project will use VPC Interface Endpoints to connect the EC2 instance to the required AWS services without deploying a NAT Gateway.

### 4. Preliminary Solution Architecture

The system will be deployed in the Singapore Region (`ap-southeast-1`) and will use five main AWS service groups:

- **Amazon VPC:**
  - Create a VPC and Private Subnet to host the EC2 instance.
  - Configure VPC Interface Endpoints to connect to the required AWS services.
  - Use endpoints for SSM, CloudWatch Logs and CloudWatch Monitoring to avoid using a NAT Gateway.

- **Amazon EC2 & AWS Systems Manager (SSM):**
  - EC2 will run the application and serve as the instance monitored by the system.
  - SSM Session Manager will be used to access and manage the instance.
  - SSH access will not be exposed directly to the Internet.

- **Amazon CloudWatch:**
  - Install CloudWatch Agent on EC2 to collect CPU, Memory and operating system logs.
  - Send the collected data to CloudWatch Metrics and CloudWatch Logs.
  - Configure CloudWatch Alarm to detect when monitored values exceed the defined thresholds.

- **AWS Lambda:**
  - Develop the function using Python and the `boto3` library.
  - Receive events when CloudWatch Alarm changes to the `ALARM` state.
  - Change the instance's Security Group to `Quarantine-SG` to isolate it.

- **Amazon SNS:**
  - Create an SNS Topic to receive notifications from the incident response process.
  - Send email alerts to the administrator.

![Preliminary Architecture Diagram](../images/2-Proposal/architecture-orverview.png)

### 5. Implementation Plan & Timeline

The project is planned to take six weeks and will be divided into four phases:

**Phase 1: Research and Architecture Design (Week 7 – 8)**

- Study the problem and identify the system requirements.
- Research the AWS services needed for the project.
- Design the network model and overall system architecture.
- Create the architecture diagram using draw.io.
- Output: Proposal document and `architecture.xml` file.

**Phase 2: Infrastructure Setup and Monitoring Configuration (Week 9)**

- Create the VPC and Private Subnet.
- Configure the required VPC Endpoints.
- Create IAM Roles and assign permissions to the AWS services.
- Launch the EC2 instance and configure SSM.
- Install CloudWatch Agent to collect system data.
- Output: AWS infrastructure and basic monitoring functionality.

**Phase 3: Automated Incident Response Development (Week 10)**

- Develop the AWS Lambda function using Python.
- Create an SNS Topic and configure the email subscription.
- Set up CloudWatch Alarms.
- Connect CloudWatch Alarm to Lambda to automate instance isolation.
- Test each component to make sure the process works correctly.
- Output: Automated instance isolation and email notification functionality.

**Phase 4: Testing and Project Completion (Week 11 – 12)**

- Simulate high CPU usage on the EC2 instance.
- Test the detection of repeated failed SSH login attempts.
- Check whether the Security Group is changed correctly.
- Measure the time between incident detection and email notification.
- Record a video showing the system in operation.
- Write 03 technical blog posts and complete the bilingual report.
- Output: Workshop website, demo video and final project report.

### 6. Cost Estimation

The project estimates the cost of running AWS services for 30 days in the Singapore Region (`ap-southeast-1`). The estimated prices are based on the planned configuration and the AWS Pricing Calculator.

**1. Amazon EC2**

- Instance: 1x `t3.micro`.
- Running time: 730 hours/month.
- Storage: 8GB EBS gp3.
- Estimated Free Tier cost: $0.00 (if eligible and within the usage limit).
- Estimated cost after Free Tier: $8.47/month.

**2. Amazon VPC**

- Configuration: 1 VPC, Subnets and Security Groups.
- No NAT Gateway will be deployed.
- Estimated cost for basic VPC components: $0.00/month.
- VPC Interface Endpoints may incur additional charges depending on the number of endpoints and usage time.

**3. Amazon CloudWatch**

- Configuration: 5 Custom Metrics.
- Number of alarms: 1 CloudWatch Alarm.
- Expected log ingestion: 1GB/month.
- Estimated Free Tier cost: $0.00 if within the free usage limit.
- Estimated cost after Free Tier: $1.80/month.

**4. AWS Lambda**

- Expected executions: Around 100 invocations/month.
- Memory allocation: 128MB.
- Expected execution time: 1 second per invocation.
- Estimated cost: $0.00/month if within the free usage limit.

**5. Amazon SNS**

- Expected notifications: Around 100 emails/month.
- Estimated cost: $0.00/month based on the assumed free usage allowance.

**Estimated Total Cost:**

- With Free Tier benefits: Approximately $0.00/month based on the initial estimate.
- Without Free Tier benefits: Approximately $10.27/month based on the initial estimate.

The project will monitor AWS usage during implementation. Unused resources will be deleted after testing to avoid unnecessary charges.

### 7. Risks & Mitigation Strategies

**1. EC2 in Private Subnet Cannot Send Data to CloudWatch**

- Impact: High.
- Possible causes: Missing VPC Endpoints, incorrect Security Group rules or insufficient IAM permissions.
- Mitigation:
  - Check the required VPC Endpoints, including `monitoring`, `logs`, `ssm`, `ssmmessages` and `ec2messages`.
  - Enable `Private DNS Name` for the endpoints.
  - Check the Security Groups attached to EC2 and the endpoints.
  - Verify the IAM Role attached to the EC2 instance.
  - Check whether CloudWatch Agent is running correctly.

**2. False Positive Alarms Isolate Healthy Instances**

- Impact: Medium.
- Possible causes: Monitoring thresholds are set too low, or CPU usage increases temporarily during normal server operations.
- Mitigation:
  - Adjust alarm thresholds based on normal resource usage.
  - Set `Datapoints to Alarm` to `2 out of 2` so that two consecutive evaluation periods must detect an abnormal condition.
  - Test different scenarios before enabling automatic isolation.

**3. Unexpected AWS Charges After Testing**

- Impact: Low.
- Possible causes: AWS resources continue running after testing, or some service charges were not included in the initial cost estimate.
- Mitigation:
  - Set up AWS Budgets with an alert threshold of $1.00.
  - Check usage costs regularly through AWS Billing.
  - Delete EC2 instances, VPC Endpoints and other unused resources after the demo.
  - Review active services to make sure they are no longer generating unnecessary charges.