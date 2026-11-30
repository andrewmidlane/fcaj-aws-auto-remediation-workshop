---
title: "Worklog Tuần 4"
date: 2026-10-09
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Mục tiêu tuần 4:
* Nắm vững dịch vụ tính toán cốt lõi **Amazon EC2** (AMI, Instance Types, EBS Volumes, User Data).
* Triển khai phương thức quản trị máy chủ an toàn không cần mở cổng SSH (Port 22) thông qua **AWS Systems Manager (SSM) Session Manager**.
* Cấu hình thành công bộ VPC Interface Endpoints cho Systems Manager.

### Các công việc đã triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :--- | :--- | :--- | :--- | :--- |
| 2 | - Tìm hiểu các dòng máy chủ EC2 (General Purpose `t3`, Compute/Memory Optimized), vòng đời Instance và ổ đĩa lưu trữ EBS (`gp3`).<br>- Thực hành sử dụng EC2 User Data để tự động hóa cấu hình khi khởi chạy máy chủ. | 05/10/2026 | 05/10/2026 | <https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html> |
| 3 | - Phân tích nhược điểm bảo mật của mô hình Bastion Host và quản lý SSH Key Pair truyền thống.<br>- Nghiên cứu kiến trúc **AWS Systems Manager (SSM)** và yêu cầu của SSM Agent trên Amazon Linux 2023. | 06/10/2026 | 06/10/2026 | <https://docs.aws.amazon.com/systems-manager/latest/userguide/what-is-systems-manager.html> |
| 4 | - Tìm hiểu 3 Interface Endpoints bắt buộc để SSM hoạt động trong Private Subnet: `ssm`, `ssmmessages` và `ec2messages`.<br>- Cấu hình tham số `Enable DNS hostnames` trên VPC và `Private DNS Name` trên Endpoints. | 07/10/2026 | 07/10/2026 | <https://docs.aws.amazon.com/systems-manager/latest/userguide/setup-create-vpc.html> |
| 5 | - **Thực hành kết nối SSM không cần Internet:** Khởi chạy EC2 `t3.micro` trong Private Subnet (tắt Public IP, không tạo Key Pair, gắn `EC2-Observability-Role`).<br>- Tạo 3 SSM Interface Endpoints và kiểm tra trạng thái Managed Node trên Fleet Manager. | 08/10/2026 | 08/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 6 | - Mở phiên kết nối **SSM Session Manager** trực tiếp trên trình duyệt, kiểm tra kết nối nội bộ và ghi nhận lịch sử phiên làm việc trên CloudTrail. | 09/10/2026 | 09/10/2026 | <https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html> |

### Kết quả đạt được tuần 4:
* Khởi chạy và quản trị thành thạo máy chủ EC2 Amazon Linux 2023 nằm hoàn toàn trong Private Subnet.
* Loại bỏ hoàn toàn cổng SSH (22) và Bastion Host bằng giải pháp SSM Session Manager kết hợp VPC Interface Endpoints.
* Nắm vững cách xử lý lỗi kết nối SSM liên quan đến cấu hình DNS nội bộ (`Enable DNS hostnames`) và Security Group cổng HTTPS (443).