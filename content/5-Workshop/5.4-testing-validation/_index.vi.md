---
title: "5.4 Kiểm thử & Đo lường"
date: 2026-11-30
weight: 4
pre: "<b>5.4 </b>"
chapter: false
---

### 1. Kịch bản 1: Giả lập quá tải tài nguyên (Positive Test)
Để kiểm tra khả năng phát hiện và phản ứng tự động của hệ thống khi máy chủ gặp sự cố quá tải CPU:

Quan sát trạng thái CloudWatch Alarm: Sau khoảng 60 giây, chỉ số cpu_usage_user vượt ngưỡng 75% và Alarm CPU-High-Alert chuyển từ trạng thái OK sang trạng thái đỏ In alarm.

Xác minh cô lập tự động trên EC2 Console: Kiểm tra tab Security của máy chủ fcaj-monitored-server, Security Group đã tự động chuyển từ App-Server-SG sang Quarantine-SG (loại bỏ toàn bộ Inbound/Outbound rules để ngăn chặn hoàn toàn lưu lượng mạng ra/vào).

Xác minh thông báo Email từ Amazon SNS: Hộp thư quản trị viên nhận được email cảnh báo khẩn cấp với tiêu đề [CRITICAL ALERT] EC2 Incident Auto-Isolated kèm đầy đủ thông tin sự cố.

### hugo server -D2. Kịch bản 2: Kiểm thử độ tin cậy & Xử lý ngoại lệ (Negative Test)
Để đảm bảo tính ổn định của hệ thống khi xảy ra lỗi phân quyền hoặc cấu hình sai:

Mã nguồn hàm AWS Lambda (AutoIsolateEC2Function) được tích hợp khối xử lý ngoại lệ try-except ClientError của thư viện boto3.

Khi tạm thời thu hồi quyền ec2:ModifyInstanceAttribute trên Lambda-Remediation-Role và kích hoạt lại sự kiện, hàm Lambda bắt ngoại lệ AccessDeniedOperation an toàn, ngăn chặn tình trạng treo tiến trình thực thi và không làm gián đoạn luồng vận hành của hệ thống.