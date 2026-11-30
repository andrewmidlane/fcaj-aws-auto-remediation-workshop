---
title: "Week 2 Worklog"
date: 2026-09-25
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Week 2 Objectives:
* Master AWS IAM authorization mechanisms (Users, Groups, Roles, Policies) and the Principle of Least Privilege.
* Understand temporary credential delegation via AWS Security Token Service (STS) instead of static Access Keys.
* Practice authoring custom JSON IAM Policies and validating permissions with the IAM Policy Simulator.

### Tasks Implemented This Week:

| Day | Tasks | Start Date | Completion Date | References |
| :--- | :--- | :--- | :--- | :--- |
| Mon | - Studied IAM Policy JSON anatomy: Effect, Principal, Action, Resource, and Condition elements.<br>- Differentiated between AWS Managed Policies, Customer Managed Policies, and Inline Policies. | 21/09/2026 | 21/09/2026 | <https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies.html> |
| Tue | - Explored IAM Roles and Trust Policies (`AssumeRole`) for AWS compute services (EC2, Lambda).<br>- Analyzed security risks associated with embedding static Access Keys inside application code or instances. | 22/09/2026 | 22/09/2026 | <https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html> |
| Wed | - **Custom Policy Lab:** Authored least-privilege JSON policies restricting read/write actions to specific resource ARNs.<br>- Validated `Allowed` and `Explicit Deny` outcomes using the **IAM Policy Simulator**. | 23/09/2026 | 23/09/2026 | <https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_testing-policies.html> |
| Thu | - Studied API activity auditing with **AWS CloudTrail**.<br>- Inspected `AssumeRole` calls and IAM permission modifications inside CloudTrail Event History. | 24/09/2026 | 24/09/2026 | <https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html> |
| Fri | - **Capstone Identity Lab:** Designed two dedicated, least-privilege IAM Roles (`EC2-Observability-Role` and `Lambda-Remediation-Role`) for upcoming infrastructure automation labs. | 25/09/2026 | 25/09/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Week 2 Achievements:
* Mastered AWS IAM policy evaluation logic and why an *Explicit Deny* overrides any allow statement.
* Authored and validated custom JSON policies scoped down to exact required actions and resource ARNs.
* Established secure credential-free authentication workflows using IAM Instance Profiles and Lambda Execution Roles.