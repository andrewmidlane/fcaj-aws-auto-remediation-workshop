---
title: "Week 4 Worklog"
date: 2026-10-09
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Week 4 Objectives:
* Master core compute concepts on **Amazon EC2** (AMIs, Instance Types, EBS Volumes, User Data).
* Implement secure remote server administration without open SSH ports (Port 22) via **AWS Systems Manager (SSM) Session Manager**.
* Configure VPC Interface Endpoints required for private Systems Manager connectivity.

### Tasks Implemented This Week:

| Day | Tasks | Start Date | Completion Date | References |
| :--- | :--- | :--- | :--- | :--- |
| Mon | - Studied EC2 instance families (General Purpose `t3`), instance lifecycle states, and EBS `gp3` storage volumes.<br>- Practiced automating bootstrap configurations using EC2 User Data scripts. | 05/10/2026 | 05/10/2026 | <https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html> |
| Tue | - Analyzed security drawbacks of traditional Bastion Hosts and static SSH key pair management.<br>- Studied **AWS Systems Manager (SSM)** architecture and SSM Agent requirements on Amazon Linux 2023. | 06/10/2026 | 06/10/2026 | <https://docs.aws.amazon.com/systems-manager/latest/userguide/what-is-systems-manager.html> |
| Wed | - Identified the 3 mandatory Interface Endpoints for private SSM connectivity: `ssm`, `ssmmessages`, and `ec2messages`.<br>- Enabled `DNS hostnames` on the VPC and `Private DNS Name` on each endpoint. | 07/10/2026 | 07/10/2026 | <https://docs.aws.amazon.com/systems-manager/latest/userguide/setup-create-vpc.html> |
| Thu | - **Zero-Internet SSM Lab:** Launched a `t3.micro` EC2 instance in a Private Subnet (no Public IP, no Key Pair, attached `EC2-Observability-Role`).<br>- Provisioned the 3 SSM Interface Endpoints and verified node registration in Fleet Manager. | 08/10/2026 | 08/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| Fri | - Connected to the private EC2 instance via browser-based **SSM Session Manager** and verified session logging in CloudTrail. | 09/10/2026 | 09/10/2026 | <https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html> |

### Week 4 Achievements:
* Provisioned and administered an Amazon Linux 2023 EC2 instance isolated inside a Private Subnet.
* Eliminated open SSH ports (22) and Bastion Hosts using SSM Session Manager over VPC Interface Endpoints.
* Gained hands-on troubleshooting experience with VPC DNS resolution and HTTPS (443) Security Group rules for AWS PrivateLink.