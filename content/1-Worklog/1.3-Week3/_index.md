---
title: "Week 3 Worklog"
date: 2026-10-02
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Week 3 Objectives:
* Master virtual networking on AWS (Amazon VPC): CIDR block planning, Public/Private Subnets, Route Tables, and Internet Gateways.
* Differentiate between stateful Security Groups and stateless Network ACLs.
* Attend the **AWS Cloud and AI Day Watch Party** event at the AWS Vietnam office.

### Tasks Implemented This Week:

| Day | Tasks | Start Date | Completion Date | References |
| :--- | :--- | :--- | :--- | :--- |
| Mon | - Studied IPv4 CIDR planning for VPCs and subnetting across Availability Zones.<br>- Explored Route Tables and the function of Internet Gateways (IGW). | 28/09/2026 | 28/09/2026 | <https://docs.aws.amazon.com/vpc/latest/userguide/configure-your-vpc.html> |
| Tue | - **Community Event Participation:** Attended the **AWS Cloud and AI Day Watch Party** at the AWS Vietnam office (Bitexco Financial Tower).<br>- Took notes on modern cloud architecture patterns, security best practices, and automation. | 29/09/2026 | 29/09/2026 | AWS Vietnam Event |
| Wed | - Compared two VPC firewall layers: **Security Groups** (instance-level, stateful) and **Network ACLs** (subnet-level, stateless).<br>- Practiced configuring ingress/egress rules by port and source CIDR. | 30/09/2026 | 30/09/2026 | <https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Security.html> |
| Thu | - Studied private AWS API connectivity from Private Subnets using **AWS PrivateLink & VPC Endpoints**.<br>- Evaluated cost and security trade-offs between NAT Gateways and VPC Endpoints. | 01/10/2026 | 01/10/2026 | <https://docs.aws.amazon.com/vpc/latest/privatelink/concepts.html> |
| Fri | - **Isolated VPC Lab:** Provisioned a `10.0.0.0/16` VPC with a `10.0.1.0/24` Private Subnet and configured `App-Server-SG`, `VPCE-SG`, and `Quarantine-SG`. | 02/10/2026 | 02/10/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Week 3 Achievements:
* Designed and provisioned a multi-tier Amazon VPC separating public and private network boundaries.
* Mastered Security Group traffic filtering and created an empty `Quarantine-SG` for emergency instance isolation.
* Attended and verified check-in for the first mandatory community event (**AWS Cloud and AI Day Watch Party**).