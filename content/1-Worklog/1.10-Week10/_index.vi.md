---
title: "Worklog Tuần 10"
date: 2026-11-20
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10:
* Triển khai thực tế toàn bộ hệ thống end-to-end trên AWS Console (Region `ap-southeast-1`) và chụp ảnh minh chứng từng bước.
* Khắc phục các sự cố kỹ thuật phát sinh trong quá trình triển khai trên môi trường Private Subnet cô lập.
* Thực hiện kiểm thử chịu tải (**Positive Test**) và kiểm thử xử lý ngoại lệ (**Negative Test**).

### Các công việc đã triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :--- | :--- | :--- | :--- | :--- |
| 2 | - Khởi tạo `fcaj-lab-vpc`, `fcaj-private-subnet`, 3 Security Groups (`App-Server-SG`, `VPCE-SG`, `Quarantine-SG`) và 5 VPC Interface Endpoints.<br>- Chụp ảnh màn hình từng bước cấu hình phục vụ tài liệu hướng dẫn. | 16/11/2026 | 16/11/2026 | <https://docs.aws.amazon.com/vpc/latest/userguide/> |
| 3 | - Tạo 2 IAM Roles (`EC2-Observability-Role`, `Lambda-Remediation-Role`) và khởi chạy EC2 Amazon Linux 2023 trong Private Subnet.<br>- Kết nối thành công qua **SSM Session Manager**. | 17/11/2026 | 17/11/2026 | <https://docs.aws.amazon.com/systems-manager/latest/userguide/> |
| 4 | - **Xử lý sự cố (Troubleshooting):** Khắc phục lỗi `Curl error (28): Timeout` khi chạy `yum install` trên EC2 bằng cách bổ sung **S3 Gateway Endpoint** (`com.amazonaws.ap-southeast-1.s3`) vào Route Table.<br>- Cài đặt thành công `amazon-cloudwatch-agent` và công cụ `stress`. | 18/11/2026 | 18/11/2026 | <https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html> |
| 5 | - Triển khai SNS Topic `Security-Incident-Alerts`, hàm Lambda `AutoIsolateEC2Function` (Python 3.12), CloudWatch Alarm `CPU-High-Alert` (> 75%) và EventBridge Rule kết nối. | 19/11/2026 | 19/11/2026 | <https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html> |
| 6 | - **Kiểm thử toàn diện (Testing & Validation):** Chạy lệnh `stress --cpu 2 --timeout 180` trên EC2; xác nhận Alarm chuyển đỏ sau ~60s, EC2 tự động đổi sang `Quarantine-SG` và nhận Email cảnh báo tức thì. Thực hiện thêm Negative Test thu hồi quyền IAM để kiểm tra bắt lỗi `ClientError`. | 20/11/2026 | 20/11/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Kết quả đạt được tuần 10:
* Hệ thống vận hành trơn tru end-to-end trên môi trường AWS thực tế, đáp ứng tiêu chí phản ứng và cô lập sự cố trong **< 60 giây**.
* Rút ra bài học thực tiễn quan trọng về việc kết hợp **S3 Gateway Endpoint** với **Interface Endpoints** cho hạ tầng Private Subnet không có NAT Gateway.
* Thu thập đầy đủ bộ ảnh chụp màn hình sắc nét cho toàn bộ các bước triển khai và kiểm thử.