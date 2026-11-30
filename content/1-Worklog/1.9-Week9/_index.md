---
title: "Week 9 Worklog"
date: 2026-11-13
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Week 9 Objectives:
* Manually design and draw the complete **AWS Architecture Diagram** using **draw.io**.
* Ensure accurate network boundary representation, official AWS icons, and sequentially numbered data flows.
* Export both high-resolution `.png` images for the website and the source `.xml` file for FCAJ Submission.

### Tasks Implemented This Week:

| Day | Tasks | Start Date | Completion Date | References |
| :--- | :--- | :--- | :--- | :--- |
| Mon | - Loaded the latest **AWS Architecture Icons** library into draw.io (`app.diagrams.net`).<br>- Constructed nested boundary containers: `AWS Cloud` → `Region: ap-southeast-1` → `VPC (10.0.0.0/16)` → `Private Subnet (10.0.1.0/24)`. | 09/11/2026 | 09/11/2026 | <https://aws.amazon.com/architecture/icons/> |
| Tue | - Placed architectural components in accurate logical zones: positioned `Operations Admin` outside `AWS Cloud`, and placed `EC2`, `Security Group`, and `VPC Interface Endpoints` inside the Private Subnet. | 10/11/2026 | 10/11/2026 | <https://docs.aws.amazon.com/whitepapers/latest/aws-vpc-connectivity-options/introduction.html> |
| Wed | - Mapped and numbered data flows from step `0` to `6`: distinguished SSM management access (dashed line), telemetry/event routing (solid dark line), and automated quarantine action (solid red line). | 11/11/2026 | 11/11/2026 | FCAJ Program Guidelines |
| Thu | - Refined visual layout: added a **Legend** box and aligned labels and connectors to prevent text overlap. | 12/11/2026 | 12/11/2026 | FCAJ Program Guidelines |
| Fri | - Exported the editable **`architecture.xml`** source file for FCAJ Submission and high-DPI (200% zoom) `.png` assets for the Proposal and Workshop pages. | 13/11/2026 | 13/11/2026 | <https://www.diagrams.net/doc/> |

### Week 9 Achievements:
* Completed an original, hand-crafted architecture diagram complying strictly with FCAJ's anti-GenAI diagram rules.
* Clearly illustrated remote SSM administration, private telemetry ingestion, and automated Security Group quarantine flows.
* Packaged both `architecture.xml` and high-resolution `.png` diagrams for repository integration.