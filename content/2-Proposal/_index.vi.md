---
title: "Proposal - Đề xuất Giải pháp"
date: 2026-11-28
weight: 2
pre: "<b>2. </b>"
chapter: false
---

### 1. Tổng quan bài toán & Giải pháp

Khi vận hành máy chủ trên AWS, các doanh nghiệp vừa và nhỏ (SMEs) có thể gặp một số vấn đề như CPU, RAM tăng cao bất thường hoặc máy chủ liên tục nhận các yêu cầu đăng nhập sai do bị dò mật khẩu (Brute-force). Những sự cố này có thể xảy ra vào bất kỳ thời điểm nào, kể cả ngoài giờ hành chính.

Nếu chỉ kiểm tra máy chủ bằng cách thủ công, quản trị viên có thể không phát hiện được sự cố ngay khi nó xảy ra. Điều này làm chậm quá trình xử lý và có thể ảnh hưởng đến hoạt động của hệ thống.

Vì vậy, nhóm đề xuất xây dựng một hệ thống giám sát và tự động xử lý sự cố trên AWS (Automated Infrastructure Monitoring & Incident Remediation System).

Hệ thống sẽ theo dõi tình trạng hoạt động của máy chủ, bao gồm CPU, RAM và nhật ký đăng nhập. Khi phát hiện dấu hiệu bất thường vượt quá ngưỡng đã cài đặt, hệ thống sẽ tự động thay đổi Security Group để cô lập máy chủ và gửi email thông báo cho quản trị viên.

### 2. Mục tiêu & Phạm vi

**Mục tiêu kỹ thuật:**

- Không sử dụng Public IP cho máy chủ và không mở cổng SSH (port 22) trực tiếp ra Internet.
- Sử dụng AWS Systems Manager (SSM) Session Manager để truy cập và quản trị máy chủ.
- Thu thập các chỉ số CPU, Memory và nhật ký đăng nhập từ file `/var/log/secure`.
- Cấu hình CloudWatch để theo dõi tình trạng máy chủ và phát hiện các dấu hiệu bất thường.
- Sử dụng AWS Lambda để tự động thay Security Group của máy chủ bị ảnh hưởng bằng `Quarantine-SG`, nhằm chặn các kết nối mạng khi xảy ra sự cố.
- Sử dụng Amazon SNS để gửi email thông báo cho quản trị viên.

**Tiêu chí hoàn thành:**

- Hệ thống phát hiện được tình trạng bất thường thông qua các chỉ số giám sát.
- Lambda thực hiện được việc thay đổi Security Group để cô lập máy chủ.
- Email cảnh báo được gửi đến quản trị viên.
- Thời gian phản hồi mục tiêu dưới 60 giây kể từ khi kích hoạt kịch bản kiểm thử.

### 3. Vấn đề cần giải quyết

**1. Rủi ro khi mở cổng quản trị máy chủ**

Việc mở port 22 (SSH) trực tiếp ra Internet khiến máy chủ có thể trở thành mục tiêu của các cuộc tấn công dò mật khẩu. Ngoài ra, nếu lưu Access Key trực tiếp trên máy chủ thì thông tin này có thể bị lộ khi máy chủ bị xâm nhập.

**2. Khó phát hiện sự cố kịp thời**

Các vấn đề như CPU tăng cao, đăng nhập thất bại nhiều lần có thể xảy ra ngoài giờ làm việc. Quản trị viên không thể liên tục theo dõi máy chủ 24/7 để xử lý ngay khi có vấn đề. Vì vậy, cần có cơ chế giám sát và xử lý tự động.

**3. Chi phí sử dụng hạ tầng**

Khi đặt máy chủ trong Private Subnet, việc kết nối đến các dịch vụ bên ngoài thường cần sử dụng NAT Gateway. Chi phí của dịch vụ này có thể khá cao đối với một dự án nhỏ hoặc môi trường chỉ dùng để thực hành. Nhóm sẽ sử dụng VPC Interface Endpoints để kết nối đến các dịch vụ AWS cần thiết mà không phải triển khai NAT Gateway.

### 4. Kiến trúc giải pháp sơ bộ

Hệ thống dự kiến triển khai tại Region Singapore (`ap-southeast-1`) và sử dụng 5 nhóm dịch vụ AWS chính:

- **Amazon VPC:**
  - Tạo VPC và Private Subnet để đặt máy chủ EC2.
  - Cấu hình VPC Interface Endpoints để kết nối đến các dịch vụ AWS.
  - Sử dụng các Endpoint cho SSM, CloudWatch Logs và CloudWatch Monitoring để không cần NAT Gateway.

- **Amazon EC2 & AWS Systems Manager (SSM):**
  - EC2 được sử dụng làm máy chủ chạy ứng dụng và là đối tượng cần giám sát.
  - Sử dụng SSM Session Manager để truy cập và quản trị máy chủ.
  - Không cần mở cổng SSH trực tiếp ra Internet.

- **Amazon CloudWatch:**
  - Cài đặt CloudWatch Agent trên EC2 để thu thập CPU, Memory và nhật ký hệ điều hành.
  - Gửi dữ liệu về CloudWatch Metrics và CloudWatch Logs.
  - Tạo CloudWatch Alarm để phát hiện khi các chỉ số vượt quá ngưỡng đã thiết lập.

- **AWS Lambda:**
  - Viết hàm xử lý bằng Python và sử dụng thư viện `boto3`.
  - Nhận sự kiện khi CloudWatch Alarm chuyển sang trạng thái `ALARM`.
  - Thực hiện thay đổi Security Group của máy chủ sang `Quarantine-SG`.

- **Amazon SNS:**
  - Tạo SNS Topic để nhận thông báo từ quy trình xử lý.
  - Gửi email cảnh báo đến địa chỉ email của quản trị viên.

![Sơ đồ kiến trúc sơ bộ](../../images/2-Proposal/architecture-orverview.png)

### 5. Kế hoạch & Timeline thực hiện

Dự án dự kiến thực hiện trong 6 tuần, chia thành 4 giai đoạn:

**Giai đoạn 1: Khảo sát và thiết kế kiến trúc (Tuần 7 – 8)**

- Tìm hiểu yêu cầu và xác định các vấn đề cần giải quyết.
- Tìm hiểu các dịch vụ AWS sẽ sử dụng.
- Thiết kế mô hình mạng và kiến trúc tổng thể.
- Vẽ sơ đồ hệ thống bằng draw.io.
- Kết quả: Bản Proposal và file `architecture.xml`.

**Giai đoạn 2: Xây dựng hạ tầng và cấu hình giám sát (Tuần 9)**

- Tạo VPC và Private Subnet.
- Cấu hình các VPC Endpoints cần thiết.
- Tạo IAM Roles và phân quyền cho các dịch vụ.
- Khởi tạo EC2 và cấu hình SSM.
- Cài đặt CloudWatch Agent để thu thập dữ liệu.
- Kết quả: Hạ tầng AWS và chức năng giám sát cơ bản.

**Giai đoạn 3: Xây dựng chức năng tự động xử lý sự cố (Tuần 10)**

- Viết hàm AWS Lambda bằng Python.
- Tạo SNS Topic và cấu hình email nhận thông báo.
- Thiết lập CloudWatch Alarm.
- Kết nối Alarm với Lambda để thực hiện cô lập máy chủ.
- Kiểm tra hoạt động của từng thành phần.
- Kết quả: Chức năng tự động cô lập máy chủ và gửi email cảnh báo.

**Giai đoạn 4: Kiểm thử và hoàn thiện dự án (Tuần 11 – 12)**

- Tạo tình huống giả lập quá tải CPU.
- Kiểm tra khả năng phát hiện các lần đăng nhập SSH thất bại.
- Kiểm tra chức năng thay đổi Security Group.
- Đo thời gian từ lúc phát hiện sự cố đến khi gửi cảnh báo.
- Quay video demo hệ thống.
- Viết 03 bài Blog và hoàn thiện báo cáo song ngữ.
- Kết quả: Website Workshop, video demo và báo cáo hoàn chỉnh.

### 6. Dự toán ngân sách & chi phí (Cost Estimation)

Nhóm dự kiến sử dụng các dịch vụ AWS trong 30 ngày tại Region Singapore (`ap-southeast-1`). Chi phí được ước tính dựa trên cấu hình dự kiến và tham khảo từ AWS Pricing Calculator.

**1. Amazon EC2**

- Số lượng: 1 máy chủ `t3.micro`.
- Thời gian sử dụng: 730 giờ/tháng.
- Dung lượng ổ đĩa: 8GB EBS gp3.
- Chi phí Free Tier dự kiến: $0.00 (nếu đủ điều kiện và nằm trong hạn mức).
- Chi phí sau Free Tier theo dự toán ban đầu: $8.47/tháng.

**2. Amazon VPC**

- Sử dụng 1 VPC cùng các Subnet và Security Group.
- Không triển khai NAT Gateway.
- Chi phí cho các thành phần VPC cơ bản: $0.00/tháng.
- VPC Interface Endpoints có thể phát sinh thêm chi phí tùy số lượng và thời gian sử dụng.

**3. Amazon CloudWatch**

- Sử dụng 5 Custom Metrics.
- Tạo 1 CloudWatch Alarm.
- Dung lượng log dự kiến: 1GB/tháng.
- Chi phí Free Tier dự kiến: $0.00 nếu nằm trong hạn mức.
- Chi phí sau Free Tier theo dự toán ban đầu: $1.80/tháng.

**4. AWS Lambda**

- Số lần thực thi dự kiến: 100 lần/tháng.
- Bộ nhớ cấu hình: 128MB.
- Thời gian chạy dự kiến: 1 giây/lần.
- Chi phí dự kiến: $0.00/tháng nếu nằm trong hạn mức miễn phí.

**5. Amazon SNS**

- Số lượng email thông báo dự kiến: 100 email/tháng.
- Chi phí dự kiến: $0.00/tháng theo hạn mức miễn phí được giả định.

**Tổng chi phí dự kiến:**

- Khi sử dụng Free Tier: Khoảng $0.00/tháng theo dự toán ban đầu.
- Khi không sử dụng Free Tier: Khoảng $10.27/tháng theo dự toán ban đầu.

Nhóm sẽ theo dõi chi phí trong quá trình triển khai và xóa những tài nguyên không còn sử dụng sau khi hoàn thành kiểm thử.

### 7. Rủi ro & Phương án giảm thiểu

**1. EC2 trong Private Subnet không gửi được dữ liệu lên CloudWatch**

- Mức độ ảnh hưởng: Cao.
- Nguyên nhân: Cấu hình thiếu VPC Endpoints, sai Security Group hoặc IAM Role chưa được cấp đủ quyền.
- Phương án xử lý:
  - Kiểm tra các VPC Endpoints cần thiết gồm `monitoring`, `logs`, `ssm`, `ssmmessages`, `ec2messages`.
  - Bật `Private DNS Name` cho các Endpoint.
  - Kiểm tra Security Group của EC2 và các Endpoint.
  - Kiểm tra IAM Role được gắn với EC2.
  - Kiểm tra trạng thái hoạt động của CloudWatch Agent.

**2. Cảnh báo sai dẫn đến cô lập nhầm máy chủ (False Positive)**

- Mức độ ảnh hưởng: Trung bình.
- Nguyên nhân: Ngưỡng cảnh báo được đặt quá thấp hoặc CPU tăng cao trong thời gian ngắn do hoạt động bình thường của máy chủ.
- Phương án xử lý:
  - Điều chỉnh ngưỡng cảnh báo dựa trên mức sử dụng tài nguyên thực tế.
  - Cấu hình `Datapoints to Alarm` là `2 out of 2` để yêu cầu hai chu kỳ liên tiếp ghi nhận bất thường.
  - Kiểm thử nhiều tình huống trước khi bật chức năng cô lập tự động.

**3. Phát sinh chi phí ngoài dự kiến**

- Mức độ ảnh hưởng: Thấp.
- Nguyên nhân: Các dịch vụ vẫn hoạt động sau khi kết thúc kiểm thử hoặc có những khoản phí chưa được tính trong dự toán.
- Phương án xử lý:
  - Thiết lập AWS Budgets với mức cảnh báo 1 USD.
  - Kiểm tra chi phí thường xuyên trong AWS Billing.
  - Xóa EC2, VPC Endpoints và các tài nguyên không còn sử dụng sau khi demo.
  - Kiểm tra lại các dịch vụ đang hoạt động để tránh tiếp tục phát sinh chi phí.