---
title: "Workshop - Giám sát & Tự động Cô lập Sự cố"
date: 2026-11-30
weight: 5
pre: "<b>5. </b>"
chapter: true
---

# Workshop Kỹ thuật
## Hệ thống Giám sát Hạ tầng và Tự động Cô lập Sự cố trên AWS

Trong bài thực hành này, bạn sẽ xây dựng một hệ thống phòng thủ và ứng cứu tự động (**Self-healing Cloud Infrastructure**) tuân thủ các nguyên tắc của **AWS Well-Architected Framework**. Hệ thống giám sát liên tục các chỉ số ở tầng hệ điều hành (OS-level) bên trong máy chủ đặt tại Private Subnet và tự động cô lập Security Group ngay khi phát hiện dấu hiệu quá tải tài nguyên.

### Mục tiêu bài thực hành
* Thiết lập hạ tầng mạng cô lập hoàn toàn trong **Private Subnet** không cần IP Public hay NAT Gateway thông qua **S3 Gateway Endpoint** và **5 VPC Interface Endpoints**.
* Quản trị máy chủ **Amazon Linux 2023** an toàn qua **AWS Systems Manager (SSM) Session Manager** mà không mở cổng SSH (Port 22).
* Thu thập chỉ số chuyên sâu (CPU, RAM) và nhật ký hệ thống bằng **Amazon CloudWatch Agent**.
* Xây dựng luồng tự động hóa hướng sự kiện (**Event-driven Remediation**) kết hợp **CloudWatch Alarm**, **Amazon EventBridge**, **AWS Lambda (Python/Boto3)** và **Amazon SNS** để cô lập máy chủ bằng `Quarantine-SG` trong dưới 60 giây.

### Cấu trúc nội dung thực hành
1. **5.1 Tổng quan & Kiến trúc chi tiết**
2. **5.2 Điều kiện tiên quyết (Prerequisites)**
3. **5.3 Các bước triển khai thực hành (Step-by-step)**
4. **5.4 Kiểm thử & Đo lường (Testing & Validation)**
5. **5.5 Dọn dẹp tài nguyên (Clean-up)**
6. **5.6 Sản phẩm Demo thực tế**