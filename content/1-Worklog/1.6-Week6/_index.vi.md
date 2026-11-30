---
title: "Worklog Tuần 6"
date: 2026-10-23
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu tuần 6:
* Nắm vững hệ thống giám sát và quan sát (**Amazon CloudWatch**): Metrics, Logs, Alarms và Dashboards.
* Hiểu sự khác biệt giữa chỉ số mặc định của Hypervisor và chỉ số chuyên sâu bên trong hệ điều hành (OS-level Metrics).
* Cài đặt và cấu hình thành công **Amazon CloudWatch Agent** thu thập RAM, CPU và Log hệ thống từ EC2 trong Private Subnet.

### Các công việc đã triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :--- | :--- | :--- | :--- | :--- |
| 2 | - Tìm hiểu kiến trúc Amazon CloudWatch: Namespace, Metric, Dimension, Resolution và cơ chế lưu trữ Log Groups / Log Streams.<br>- Phân tích lý do AWS không tự động thu thập chỉ số RAM/Disk của EC2 nếu không cài Agent. | 19/10/2026 | 19/10/2026 | <https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html> |
| 3 | - Tạo thêm 2 VPC Interface Endpoints (`com.amazonaws.ap-southeast-1.logs` và `com.amazonaws.ap-southeast-1.monitoring`) để EC2 đẩy dữ liệu giám sát nội bộ.<br>- Kiểm tra quyền của `CloudWatchAgentServerPolicy` trên IAM Role. | 20/10/2026 | 20/10/2026 | <https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/cloudwatch-and-interface-VPC.html> |
| 4 | - **Thực hành cài đặt CloudWatch Agent:** Cài đặt gói `amazon-cloudwatch-agent` trên Amazon Linux 2023.<br>- Biên soạn tệp cấu hình JSON (`config.json`) thu thập `mem_used_percent`, `cpu_usage_user` và tệp nhật ký `/var/log/messages`. | 21/10/2026 | 21/10/2026 | <https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/create-cloudwatch-agent-configuration-file.html> |
| 5 | - Khởi chạy CloudWatch Agent bằng lệnh `amazon-cloudwatch-agent-ctl` và kiểm tra dữ liệu đổ về trên CloudWatch Console (Namespace `CWAgent`).<br>- Thiết lập chính sách giữ log (Log Retention) **7 ngày** để tối ưu chi phí lưu trữ. | 22/10/2026 | 22/10/2026 | <https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/Working-with-log-groups-and-streams.html> |
| 6 | - Xây dựng **CloudWatch Dashboard** trực quan hiển thị biểu đồ CPU, RAM theo thời gian thực và thiết lập thử nghiệm **CloudWatch Alarm** theo dõi ngưỡng CPU > 75%. | 23/10/2026 | 23/10/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Kết quả đạt được tuần 6:
* Triển khai thành công pipeline thu thập chỉ số OS-level (CPU, Memory) và System Logs từ máy chủ trong Private Subnet lên Amazon CloudWatch qua VPC Endpoints.
* Thiết lập được hệ thống trực quan hóa trên CloudWatch Dashboard và cấu hình các ngưỡng cảnh báo (Alarms) sẵn sàng tích hợp tự động hóa ở giai đoạn tiếp theo.