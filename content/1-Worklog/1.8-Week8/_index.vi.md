---
title: "Worklog Tuần 8"
date: 2026-11-06
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu tuần 8:
* Chốt đề tài Workshop cuối khóa: **"Hệ thống Giám sát Hạ tầng và Tự động Cô lập Sự cố trên AWS"**.
* Phân tích bài toán thực tế, xác định phạm vi kỹ thuật và đối chiếu giải pháp với các trụ cột của **AWS Well-Architected Framework**.
* Lập bảng dự toán chi phí chi tiết bằng công cụ **AWS Pricing Calculator** và hoàn thiện tài liệu **Proposal**.

### Các công việc đã triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :--- | :--- | :--- | :--- | :--- |
| 2 | - Khảo sát các bài toán vận hành thực tế của doanh nghiệp SME trên Cloud; xác định mục tiêu giảm thời gian phản ứng sự cố (MTTR) xuống dưới 60 giây.<br>- Liệt kê danh sách các dịch vụ AWS cốt lõi sẽ tích hợp vào kiến trúc. | 02/11/2026 | 02/11/2026 | <https://aws.amazon.com/architecture/well-architected/> |
| 3 | - Đánh giá thiết kế giải pháp theo 4 trụ cột trọng tâm: **Security** (Zero Public IP, Least Privilege), **Reliability** (Managed Serverless), **Cost Optimization** (VPC Endpoints thay NAT GW) và **Operational Excellence**. | 03/11/2026 | 03/11/2026 | <https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/welcome.html> |
| 4 | - Sử dụng **AWS Pricing Calculator** (Region `ap-southeast-1`) để ước tính chi phí vận hành 30 ngày cho EC2 `t3.micro`, VPC Endpoints, CloudWatch, Lambda và SNS.<br>- Đối chiếu hạn mức AWS Free Tier để tối ưu chi phí thực hành về mức $0.00/tháng. | 04/11/2026 | 04/11/2026 | <https://calculator.aws/> |
| 5 | - Lập kế hoạch triển khai chi tiết theo từng tuần (Timeline) và bảng phân tích rủi ro kỹ thuật kèm phương án giảm thiểu (Risk Mitigation). | 05/11/2026 | 05/11/2026 | Tài liệu hướng dẫn FCAJ |
| 6 | - Biên soạn hoàn chỉnh nội dung **Proposal** song ngữ Anh – Việt, rà soát kỹ thuật ngữ chuyên ngành điện toán đám mây. | 06/11/2026 | 06/11/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Kết quả đạt được tuần 8:
* Xác định rõ phạm vi, tiêu chí đo lường thành công và kiến trúc tổng thể cho Workshop cuối khóa.
* Hoàn thành bảng dự toán ngân sách minh bạch từ AWS Pricing Calculator ($0.00 trong Free Tier và ~$10.27/tháng sau Free Tier).
* Hoàn thiện bản Proposal đạt chuẩn 7 mục bắt buộc của chương trình FCAJ.