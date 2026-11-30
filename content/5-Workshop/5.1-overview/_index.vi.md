---
title: "Tổng quan & Kiến trúc"
date: 2026-11-29
weight: 1
pre: "<b>5.1 </b>"
chapter: false
---

### 1. Sơ đồ kiến trúc và luồng dữ liệu (Data Flow)

![Sơ đồ kiến trúc chi tiết](../../../images/5-workshop/architecture-detail.png)

1. **Thu thập dữ liệu (Telemetry Collection):** CloudWatch Agent được cài đặt trên EC2 trong Private Subnet để thu thập các thông số như CPU, RAM và log hệ thống sau mỗi 60 giây. Dữ liệu được gửi đến CloudWatch thông qua VPC Interface Endpoints (`monitoring`, `logs`), không cần đi qua Internet.

2. **Đánh giá ngưỡng (Threshold Evaluation):** CloudWatch Alarm theo dõi liên tục chỉ số `cpu_usage_user`. Khi giá trị CPU vượt quá ngưỡng 75%, hệ thống sẽ tự động chuyển trạng thái cảnh báo từ `OK` sang `In alarm`.

3. **Kích hoạt sự kiện (Event Routing):** Khi trạng thái của Alarm thay đổi, Amazon EventBridge sẽ nhận sự kiện và kích hoạt hàm AWS Lambda có tên `AutoIsolateEC2Function` để xử lý.

4. **Cô lập máy chủ (Automated Quarantine):** Lambda sử dụng EC2 API (`ModifyInstanceAttribute`) để thay đổi Security Group của máy chủ. Security Group hiện tại được thay bằng `Quarantine-SG`, giúp ngăn chặn các kết nối mạng đến và đi từ EC2.

5. **Gửi thông báo (Incident Notification):** Sau khi thực hiện cô lập, Lambda gửi thông tin sự cố thông qua Amazon SNS đến email của đội ngũ quản trị để họ kịp thời kiểm tra và xử lý.

### 2. Lý do lựa chọn các dịch vụ AWS

**Amazon VPC và VPC Endpoints**

Được sử dụng để xây dựng môi trường mạng riêng biệt, hạn chế việc máy chủ tiếp xúc trực tiếp với Internet. Việc sử dụng VPC Endpoints cũng giúp giảm chi phí so với NAT Gateway. Ngoài ra, S3 Gateway Endpoint được sử dụng để tải các gói cài đặt cần thiết mà không phát sinh phí sử dụng endpoint.

**AWS Systems Manager**

Hỗ trợ quản trị EC2 từ xa mà không cần mở cổng SSH (22) hoặc triển khai Bastion Host. Các phiên làm việc có thể được ghi lại và theo dõi, giúp việc kiểm tra hoạt động quản trị trở nên thuận tiện hơn.

**Amazon CloudWatch**

Đảm nhiệm việc thu thập và giám sát các chỉ số hoạt động của máy chủ. Khi kết hợp với CloudWatch Agent, hệ thống có thể theo dõi thêm các thông số bên trong hệ điều hành như RAM và Disk, thay vì chỉ dựa vào những chỉ số mặc định từ hạ tầng.

**AWS Lambda**

Được sử dụng để tự động xử lý khi phát hiện sự cố. Lambda chỉ thực thi khi được kích hoạt, do đó không cần duy trì một máy chủ chạy liên tục để chờ xử lý sự kiện.

**Amazon SNS**

Đóng vai trò gửi thông báo đến đội ngũ vận hành khi có sự cố xảy ra. Dịch vụ hỗ trợ nhiều hình thức nhận thông báo như Email, SMS và có thể tích hợp với các nền tảng chat phục vụ công việc.

### 3. Khả năng đáp ứng AWS Well-Architected Framework

- **Security (Bảo mật):** Hệ thống áp dụng nguyên tắc Least Privilege cho IAM Roles, chỉ cấp những quyền thực sự cần thiết cho từng dịch vụ. Không sử dụng Access Key cố định và hạn chế tối đa các kết nối trực tiếp từ Internet.

- **Reliability (Độ tin cậy):** Kiến trúc sử dụng các dịch vụ được AWS quản lý như CloudWatch, EventBridge, Lambda và SNS. Nhờ đó, hệ thống giảm bớt công việc quản trị hạ tầng và tận dụng được khả năng vận hành ổn định của các dịch vụ này.

- **Cost Optimization (Tối ưu chi phí):** CloudWatch Logs được thiết lập thời gian lưu trữ trong 7 ngày để tránh phát sinh chi phí không cần thiết. Bên cạnh đó, VPC Endpoints được sử dụng thay cho NAT Gateway nhằm tối ưu chi phí mạng.

- **Operational Excellence (Vận hành xuất sắc):** Quy trình phát hiện và xử lý sự cố được tự động hóa thông qua CloudWatch Alarm, EventBridge và Lambda. Điều này giúp giảm thời gian phản ứng của đội ngũ vận hành và hạn chế việc phải xử lý thủ công khi máy chủ gặp sự cố.