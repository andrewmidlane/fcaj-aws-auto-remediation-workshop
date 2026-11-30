---
title: "Worklog Tuần 7"
date: 2026-10-30
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7:
* Nắm vững kiến trúc điện toán phi máy chủ (**AWS Lambda**) và mô hình xử lý hướng sự kiện (**Event-driven Architecture**).
* Thành thạo cách tích hợp **Amazon EventBridge** làm cầu nối điều phối sự kiện từ CloudWatch Alarm sang Lambda.
* Triển khai dịch vụ gửi thông báo đa kênh **Amazon SNS (Simple Notification Service)**.

### Các công việc đã triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :--- | :--- | :--- | :--- | :--- |
| 2 | - Nghiên cứu cơ chế vận hành của AWS Lambda: Runtime Python 3.12, Handler, Execution Context, biến môi trường (Environment Variables) và giới hạn Timeout/Memory.<br>- Tìm hiểu thư viện `boto3` để tương tác với các dịch vụ AWS bằng Python. | 26/10/2026 | 26/10/2026 | <https://docs.aws.amazon.com/lambda/latest/dg/python-handler.html> |
| 3 | - Tìm hiểu kiến trúc **Amazon EventBridge**: Event Bus mặc định, Event Pattern và cách lọc sự kiện `CloudWatch Alarm State Change` khi chuyển sang trạng thái `ALARM`. | 27/10/2026 | 27/10/2026 | <https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-what-is.html> |
| 4 | - Nghiên cứu **Amazon SNS**: Standard Topic, cơ chế Pub/Sub và cấu hình Email Subscription.<br>- Phân quyền cho hàm Lambda được phép gọi hành động `sns:Publish` tới Topic ARN chỉ định. | 28/10/2026 | 28/10/2026 | <https://docs.aws.amazon.com/sns/latest/dg/welcome.html> |
| 5 | - **Thực hành lập trình Lambda Remediation:** Viết mã nguồn Python sử dụng `boto3.client('ec2').modify_instance_attribute()` để thay thế Security Group hiện tại bằng `Quarantine-SG` và gửi thông báo qua SNS. | 29/10/2026 | 29/10/2026 | <https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/ec2/client/modify_instance_attribute.html> |
| 6 | - Kiểm thử độc lập hàm Lambda bằng Test Event giả lập cấu trúc JSON của CloudWatch Alarm; kiểm tra log thực thi trên CloudWatch Logs và xác nhận nhận email thành công. | 30/10/2026 | 30/10/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Kết quả đạt được tuần 7:
* Xây dựng thành công hàm xử lý sự cố tự động (`AutoIsolateEC2Function`) bằng Python/Boto3 tuân thủ mô hình Serverless, không phát sinh chi phí chờ 24/7.
* Kết nối thông suốt luồng sự kiện từ CloudWatch Alarm → EventBridge → Lambda → SNS.
* Hoàn thiện cơ chế bắt lỗi (`try-except ClientError`) đảm bảo tính ổn định và dễ truy vết trên CloudWatch Logs.