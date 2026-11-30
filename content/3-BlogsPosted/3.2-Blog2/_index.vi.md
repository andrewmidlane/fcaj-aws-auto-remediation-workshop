---
title: "Giám sát OS-level & Tự động Cô lập Sự cố"
date: 2026-11-30
weight: 2
pre: "<b>3.2 </b>"
chapter: false
---

* **Link bài đăng gốc trên AWS Study Group:** [Xem bài viết trên Facebook Group](https://www.facebook.com/groups/awsstudygroupfcj/posts/2354591841972441/?__cft__[0]=AZib6mVsbM9wZ567_OjxfswNSJbPBUCjKOVBM9a3yyk_otkC30rsuX8eCGT_6unt-jixghBa9sUrqAuZfsIVtaaQ3O-KzTogsm1xXkvBXuJ0hfbA-tpTagc-9CMlN9Yzdn-EILSpB13QFVyU&__tn__=%2CO%2CP-R)

### Tự động hóa Phản ứng Sự cố: Từ Giám sát RAM/CPU với CloudWatch Agent đến Cô lập EC2 trong 60 Giây

![Kiến trúc Giám sát & Cô lập Sự cố tự động](../../images/3-blogs/blog2-cloudwatch.png)

#### 1. Tại sao CloudWatch mặc định không hiển thị chỉ số RAM?
Các chỉ số giám sát mặc định của EC2 (`CPUUtilization`, `NetworkIn`, `DiskReadOps`) được AWS thu thập từ tầng ảo hóa (Hypervisor). Vì ranh giới bảo mật cô lập tuyệt đối giữa hạ tầng đám mây và hệ điều hành khách, Hypervisor không được phép đọc sâu vào vùng nhớ bên trong OS.

Việc cài đặt **Amazon CloudWatch Agent** lên máy chủ Amazon Linux 2023 giúp thu thập đầy đủ các chỉ số OS-level (`mem_used_percent`, `disk_used_percent`, `cpu_usage_user`) đẩy về Namespace `CWAgent`, đồng thời tập trung nhật ký `/var/log/messages` lên CloudWatch Logs.

#### 2. Kiến trúc tự động cô lập sự cố (Event-Driven Auto-Remediation)
Thay vì chỉ gửi email cảnh báo và chờ con người xử lý thủ công, hệ thống thực hiện phản ứng tự động qua 4 bước:
* **Thu thập dữ liệu:** CloudWatch Agent gửi chỉ số định kỳ 60 giây/lần qua VPC Interface Endpoints (`monitoring` và `logs`), đảm bảo lưu lượng không đi ra Internet.
* **Phát hiện bất thường:** CloudWatch Alarm theo dõi chỉ số `cpu_usage_user` và chuyển sang trạng thái `IN ALARM` ngay khi vượt ngưỡng `75%`.
* **Điều phối sự kiện:** Amazon EventBridge bắt sự kiện `CloudWatch Alarm State Change` và kích hoạt hàm **AWS Lambda (Python 3.12)**.
* **Cô lập & Cảnh báo:** Với IAM Role quyền tối thiểu (`ec2:ModifyInstanceAttribute`, `sns:Publish`), Lambda gỡ bỏ Security Group hiện tại của EC2 và thay thế bằng `Quarantine-SG` (chặn 100% Inbound lẫn Outbound), đồng thời gửi email khẩn cấp qua **Amazon SNS**.

#### 3. Kinh nghiệm triển khai thực tế
* **Thiết lập vòng đời Log (Log Retention):** Nên chỉnh thời gian lưu trữ trên CloudWatch Logs về 7 hoặc 14 ngày cho môi trường lab để tránh phát sinh chi phí lưu trữ ngoài ý muốn.
* **Bảo toàn hiện trường điều tra (Forensics):** Việc cô lập bằng Security Group giúp ngắt kết nối mạng ngay lập tức nhưng vẫn giữ nguyên trạng thái ổ đĩa và bộ nhớ phục vụ phân tích nguyên nhân gốc rễ.