---
title: "Tối ưu chi phí mạng với VPC Endpoints"
date: 2026-11-30
weight: 3
pre: "<b>3.3 </b>"
chapter: false
---

* **Link bài đăng gốc trên AWS Study Group:** [Xem bài viết trên Facebook Group](https://www.facebook.com/groups/660548818043427/pending_posts/2354594671972158/?__cft__[0]=AZjkdgne3gma4X1WG1WLyBAHsCEHJxHnPdCRZH3aPFScIeZMokdeOG43-_1aSg5FLrP0NeS25dQwFiwiv4sltPrLQ5Ngzs-Q76dOGqXRoYKinSaaP9tUOoTNHBQHX5WZHILvjTPvfaeAseTR&__tn__=%2CO%2CP-R)

### Tối ưu hóa Chi phí Mạng trên AWS: Sử dụng VPC Endpoints Thay cho NAT Gateway

![So sánh VPC Endpoints và NAT Gateway](../../images/3-blogs/blog3-vpce.png)

#### 1. Bài toán chi phí của NAT Gateway
Khi đặt các máy chủ EC2 trong Private Subnet để cách ly khỏi Internet, giải pháp phổ biến thường được nghĩ tới là dựng một NAT Gateway ở Public Subnet. Tuy nhiên, tại Region Singapore (`ap-southeast-1`), một NAT Gateway tiêu tốn khoảng `$0.045/giờ` (~`$32.40/tháng` chi phí cố định, chưa bao gồm `$0.045/GB` lưu lượng xử lý), gây lãng phí lớn cho các môi trường lab hoặc hệ thống quy mô vừa và nhỏ.

#### 2. Giải pháp thay thế với AWS VPC Endpoints
VPC Endpoints cho phép kết nối trực tiếp từ Private Subnet tới các dịch vụ AWS thông qua mạng xương sống nội bộ mà không cần đi qua Internet công cộng:

* **Gateway Endpoints (Hoàn toàn miễn phí `$0.00`):** Hỗ trợ **Amazon S3** và **Amazon DynamoDB** thông qua cơ chế tự động thêm bản ghi định tuyến (Prefix List) vào Route Table. Do kho gói phần mềm (`yum`/`dnf`) của Amazon Linux 2023 được lưu trữ trên S3 theo từng Region, chỉ cần gắn S3 Gateway Endpoint miễn phí là EC2 trong Private Subnet có thể chạy `sudo yum update -y` mượt mà mà không tốn phí mạng.
* **Interface Endpoints (AWS PrivateLink):** Khởi tạo các card mạng nội bộ (ENI) mang IP riêng ngay trong Private Subnet cho các dịch vụ như Systems Manager (`ssm`, `ssmmessages`, `ec2messages`) và CloudWatch (`monitoring`, `logs`).

#### 3. Nguyên tắc lựa chọn trong thực tế
* **Dùng VPC Endpoints** khi máy chủ chỉ cần giao tiếp nội bộ với một số dịch vụ AWS cố định hoặc hệ thống yêu cầu tuân thủ bảo mật nghiêm ngặt (dữ liệu không đi qua Internet).
* **Dùng NAT Gateway** khi ứng dụng trong Private Subnet bắt buộc phải gọi ra các API bên thứ ba ngoài Internet (như cổng thanh toán, webhook, GitHub/DockerHub công cộng).