---
title: "Các bài Blogs đã đăng"
date: 2026-11-30
weight: 3
pre: "<b>3. </b>"
chapter: false
---

Trong quá trình thực tập tại chương trình **AWS First Cloud AI Journey (FCAJ)**, mình đã viết và chia sẻ chuỗi 03 bài viết kỹ thuật chuyên sâu trên cộng đồng **AWS Study Group**. Nội dung các bài viết tổng hợp lại kinh nghiệm thực tế về bảo mật hạ tầng, giám sát hệ thống và tối ưu hóa chi phí mạng được áp dụng trực tiếp trong bài Workshop cuối khóa.

### Danh sách các bài viết đã chia sẻ

| STT | Tiêu đề bài viết | Dịch vụ AWS trọng tâm | Nội dung cốt lõi |
| :--- | :--- | :--- | :--- |
| **3.1** | [Quản trị EC2 an toàn với SSM Session Manager](3.1-blog1/) | AWS Systems Manager, IAM, VPC Interface Endpoints | Loại bỏ IP Public, Bastion Host và đóng hoàn toàn cổng SSH `22` |
| **3.2** | [Giám sát OS-level & Tự động Cô lập Sự cố](3.2-blog2/) | CloudWatch Agent, EventBridge, AWS Lambda, SNS | Thu thập chỉ số RAM/CPU bên trong OS và tự động cách ly EC2 trong `< 60 giây` |
| **3.3** | [Tối ưu chi phí mạng với VPC Endpoints](3.3-blog3/) | Amazon VPC, S3 Gateway Endpoint, PrivateLink | Thay thế NAT Gateway tốn kém bằng Gateway Endpoint miễn phí và kết nối nội bộ |

### Giá trị chia sẻ tới cộng đồng
* **Đối tượng hướng tới:** Các bạn sinh viên, thực tập sinh và kỹ sư hệ thống đang tìm hiểu về kiến trúc AWS chuẩn **Well-Architected Framework**.
* **Tài nguyên đính kèm:** Mỗi bài đăng đều đi kèm sơ đồ kiến trúc Dark Mode vẽ bằng draw.io, các bước cấu hình thực tế và lưu ý xử lý lỗi trong quá trình triển khai tại Region Singapore (`ap-southeast-1`).