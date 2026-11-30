---
title: "Worklog Tuần 5"
date: 2026-10-16
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu tuần 5:
* Nắm vững dịch vụ lưu trữ đối tượng **Amazon S3** (Storage Classes, Versioning, Bucket Policy, Lifecycle Management).
* Hiểu cơ chế định tuyến của **VPC Gateway Endpoint** cho Amazon S3 và cách khắc phục lỗi tải gói cài đặt OS trong Private Subnet.
* Tìm hiểu các giải pháp tối ưu chi phí lưu trữ và truyền tải dữ liệu trên AWS.

### Các công việc đã triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :--- | :--- | :--- | :--- | :--- |
| 2 | - Nghiên cứu cấu trúc lưu trữ của Amazon S3, các lớp lưu trữ (Standard, IA, Glacier) và tính bền vững dữ liệu 99.999999999% (11 số 9).<br>- Tìm hiểu cơ chế phân quyền qua S3 Bucket Policy và Block Public Access. | 12/10/2026 | 12/10/2026 | <https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html> |
| 3 | - Thực hành thiết lập **S3 Lifecycle Policies** tự động chuyển dữ liệu cũ sang lớp lưu trữ tiết kiệm chi phí hoặc xóa bỏ sau thời hạn quy định.<br>- Bật S3 Versioning và kiểm thử khôi phục phiên bản tệp tin. | 13/10/2026 | 13/10/2026 | <https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html> |
| 4 | - Tìm hiểu sự khác biệt giữa **Gateway Endpoint** (miễn phí, hỗ trợ S3 và DynamoDB, hoạt động qua Route Table) và **Interface Endpoint**.<br>- Phân tích lý do kho gói cài đặt (`yum` repository) của Amazon Linux 2023 cần kết nối tới S3 Regional Endpoint. | 14/10/2026 | 14/10/2026 | <https://docs.aws.amazon.com/vpc/latest/privatelink/gateway-endpoints.html> |
| 5 | - **Thực hành cấu hình S3 Gateway Endpoint:** Tạo endpoint `com.amazonaws.ap-southeast-1.s3` gắn vào Route Table của `fcaj-private-subnet`.<br>- Kiểm tra bản ghi định tuyến tiền tố (`pl-xxxxxxx`) tự động cập nhật trong Route Table. | 15/10/2026 | 15/10/2026 | <https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html> |
| 6 | - Kiểm thử chạy lệnh `sudo yum update -y` trên EC2 trong Private Subnet sau khi có S3 Gateway Endpoint; xác nhận tốc độ tải gói nhanh và không phát sinh phí truyền tải. | 16/10/2026 | 16/10/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Kết quả đạt được tuần 5:
* Thành thạo các tính năng cốt lõi của Amazon S3 và kỹ thuật tối ưu chi phí lưu trữ bằng Lifecycle Policy.
* Triển khai thành công **S3 Gateway Endpoint** miễn phí, giải quyết triệt để bài toán cập nhật hệ điều hành và cài đặt phần mềm cho máy chủ trong Private Subnet mà không cần NAT Gateway.