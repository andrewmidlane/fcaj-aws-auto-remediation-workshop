---
title: "Secure EC2 Management via SSM Session Manager"
date: 2026-11-30
weight: 1
pre: "<b>3.1 </b>"
chapter: false
---

* **Original Post on AWS Study Group:** [View Post on Facebook Group](https://www.facebook.com/groups/awsstudygroupfcj/posts/2354591841972441/?__cft__[0]=AZhfKZKO2nJG7iBjxg-UQ-0yY9E9DB0wDnZ9ivrH6E1dAeTN7LGwpqriun3WaC4E1YFF1-GJz1GQeZu72Q8cKXWDorGFQEPflBf-ykflJmeb_1ryiFbxld2hHObeKcPPtevOGIMa1wx42h85&__tn__=%2CO%2CP-R)

### Replacing Bastion Hosts and Open SSH Ports with AWS Systems Manager Session Manager

![SSM Session Manager Architecture](../../images/3-blogs/blog1-ssm.png)

#### 1. Challenges of Legacy Remote Access
Opening inbound port `22` (SSH) or maintaining a dedicated Bastion Host introduces three key risks:
* **Expanded Attack Surface:** Publicly exposed SSH ports attract continuous automated brute-force scanning.
* **Key Pair Management Overhead:** Distributing and rotating `.pem` private keys increases credential leakage risks.
* **Limited Session Auditing:** Tracking exact OS-level commands executed by individual administrators requires complex logging setups.

#### 2. The AWS Systems Manager Session Manager Approach
**Session Manager** enables interactive browser-based or CLI shell sessions directly into EC2 instances with **zero open inbound ports**, **zero public IP addresses**, and **no SSH key pairs**.

#### 3. Requirements for Isolated Private Subnets
1. **IAM Instance Profile:** Attach the `AmazonSSMManagedInstanceCore` managed policy to the EC2 role.
2. **SSM Agent:** Pre-installed by default on Amazon Linux 2023 and modern Ubuntu AMIs.
3. **VPC Interface Endpoints:** Deploy three PrivateLink endpoints (`ssm`, `ssmmessages`, `ec2messages`) with `Enable DNS hostnames` active on the VPC.