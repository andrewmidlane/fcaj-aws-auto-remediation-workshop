---
title: "Week 1 Worklog"
date: 2026-09-18
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

### Week 1 Objectives:
* Familiarize with workplace regulations at the AWS Vietnam office (Bitexco) and connect with the First Cloud AI Journey (FCAJ) community.
* Understand AWS Global Infrastructure (Regions, Availability Zones), the AWS Shared Responsibility Model, and Root Account security hardening principles.
* Set up a local development environment (AWS CLI v2, PowerShell) and configure billing guardrails (AWS Budgets) prior to hands-on labs.

### Tasks Implemented This Week:

| Day | Tasks | Start Date | Completion Date | References |
| :--- | :--- | :--- | :--- | :--- |
| Mon | - Attended the FCAJ onboarding session at the AWS Vietnam office.<br>- Reviewed internship guidelines, progress reporting workflows on the FCAJ Portal, and the 12-week roadmap. | 14/09/2026 | 14/09/2026 | FCAJ Internal Portal Docs |
| Tue | - Studied AWS Global Infrastructure: Regions, Availability Zones (AZs), and Edge Locations.<br>- Analyzed the AWS Shared Responsibility Model across IaaS, PaaS, and SaaS layers. | 15/09/2026 | 15/09/2026 | <https://aws.amazon.com/compliance/shared-responsibility-model/> |
| Wed | - Provisioned a personal AWS account for hands-on lab environments.<br>- **Account Hardening Lab:** Enabled Multi-Factor Authentication (MFA) on the Root User, avoided Root access keys, and created a dedicated IAM Admin User for daily operations. | 16/09/2026 | 16/09/2026 | <https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html> |
| Thu | - Configured cost control guardrails using **AWS Budgets** with an automated email alert threshold at $1.00.<br>- Installed **AWS CLI v2** on Windows PowerShell and configured named profiles targeting the `ap-southeast-1` (Singapore) region. | 17/09/2026 | 17/09/2026 | <https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html> |
| Fri | - **CLI & Identity Verification Lab:**<br>&emsp;+ Executed identity verification commands (`aws sts get-caller-identity`) and queried available AWS Regions.<br>&emsp;+ Created IAM Groups, attached Managed Policies, and validated IAM User permissions. | 18/09/2026 | 18/09/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Week 1 Achievements:
* Completed onboarding at the AWS Vietnam office and aligned with all evaluation criteria of the First Cloud AI Journey program.
* Clearly distinguished between AWS's infrastructure security obligations (*Security OF the Cloud*) and customer configuration responsibilities (*Security IN the Cloud*).
* Hardened the lab AWS account following best practices: enabled Root MFA, isolated daily administrative tasks via IAM Users, and prevented unexpected billing with AWS Budgets.
* Configured a working AWS CLI v2 environment on Windows PowerShell, seamlessly verifying caller identities (`sts`) and querying account metadata alongside the AWS Management Console.