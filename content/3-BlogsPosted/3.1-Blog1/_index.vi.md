---
title: "Quản trị EC2 an toàn với SSM Session Manager"
date: 2026-11-30
weight: 1
pre: "<b>3.1 </b>"
chapter: false
---

* **Link bài đăng gốc trên AWS Study Group:** [Xem bài viết trên Facebook Group](https://www.facebook.com/groups/awsstudygroupfcj/posts/2354588518639440/?__cft__[0]=AZhqQE5YnZjGQ-Jlszkl1L04Icqoed9VIqMy3ryBkv-dxNd4e2iLJltIE1S8H1IUKrS01l7U17um_fyWMDZxCkCYmju6E4xH547pXWbVmqdYqmrHSQmzFLMLUXp3p1Hp8IhTnTMkaXNioJMX&__tn__=%2CO%2CP-R)

### Thay thế Bastion Host và Cổng SSH Truyền thống bằng AWS Systems Manager Session Manager

![Kiến trúc SSM Session Manager trong Private Subnet](../../images/3-blogs/blog1-ssm.png)

#### 1. Vấn đề của mô hình quản trị truyền thống
Khi triển khai máy chủ EC2 trên AWS, việc mở cổng `22` (SSH) ra Internet hoặc dựng thêm Bastion Host trung gian tồn tại 3 nhược điểm lớn:
* **Tăng bề mặt tấn công (Attack Surface):** Các bot quét IP tự động liên tục dò cổng 22 để thực hiện tấn công Brute-force.
* **Rủi ro quản lý Key Pair:** Lưu trữ và chia sẻ tệp `.pem` dễ dẫn đến lộ lọt khóa truy cập.
* **Khó khăn trong kiểm toán (Auditing):** Khó truy vết chính xác người dùng nào đã chạy câu lệnh gì bên trong hệ điều hành.

#### 2. Giải pháp với AWS Systems Manager (SSM) Session Manager
**Session Manager** cho phép mở phiên dòng lệnh (Shell) trực tiếp từ trình duyệt hoặc AWS CLI vào máy chủ EC2 mà **không cần mở cổng Inbound**, **không cần IP Public** và **không cần SSH Key**.

#### 3. Các điều kiện để vận hành trong Private Subnet
1. **IAM Instance Profile:** Gắn chính sách `AmazonSSMManagedInstanceCore` cho EC2 Role.
2. **SSM Agent:** Được cài đặt sẵn trên các AMI hiện đại như Amazon Linux 2023.
3. **VPC Interface Endpoints:** Khởi tạo 3 endpoints nội bộ (`ssm`, `ssmmessages`, `ec2messages`) và bật `Enable DNS hostnames` trên VPC.