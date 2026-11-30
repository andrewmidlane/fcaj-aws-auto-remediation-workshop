---
title: "Worklog Tuần 1"
date: 2026-09-18
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

### Mục tiêu tuần 1:
* Nắm bắt quy trình làm việc, nội quy thực tập tại văn phòng AWS Vietnam (Bitexco) và làm quen với cộng đồng First Cloud AI Journey (FCAJ).
* Hiểu rõ hạ tầng toàn cầu của AWS (Regions, Availability Zones), mô hình trách nhiệm chung (Shared Responsibility Model) và các nguyên tắc bảo mật tài khoản gốc (Root Account Hardening).
* Thiết lập môi trường làm việc chuẩn trên máy cá nhân (AWS CLI v2, PowerShell) và cảnh báo ngân sách (AWS Budgets) trước khi thực hành.

### Các công việc đã triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :--- | :--- | :--- | :--- | :--- |
| 2 | - Tham gia buổi định hướng (Onboarding) chương trình FCAJ tại văn phòng AWS Vietnam.<br>- Tìm hiểu quy chế làm việc, cách thức báo cáo tiến độ qua FCAJ Portal và định hướng lộ trình thực tập 12 tuần. | 14/09/2026 | 14/09/2026 | Tài liệu nội bộ FCAJ Portal |
| 3 | - Nghiên cứu kiến trúc hạ tầng toàn cầu AWS: Regions, Availability Zones (AZs) và Edge Locations.<br>- Phân tích mô hình trách nhiệm chung (AWS Shared Responsibility Model) giữa AWS và khách hàng trên từng lớp dịch vụ. | 15/09/2026 | 15/09/2026 | <https://aws.amazon.com/compliance/shared-responsibility-model/> |
| 4 | - Khởi tạo tài khoản AWS cá nhân phục vụ môi trường thực hành.<br>- **Thực hành bảo mật tài khoản:** Bật xác thực đa yếu tố (MFA) cho Root User, không tạo Access Key cho Root, tạo IAM Admin User riêng biệt để thao tác hàng ngày. | 16/09/2026 | 16/09/2026 | <https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html> |
| 5 | - Thiết lập cơ chế kiểm soát chi phí bằng **AWS Budgets** (đặt ngưỡng cảnh báo tự động qua Email ở mức $1.00).<br>- Cài đặt **AWS CLI v2** trên môi trường Windows PowerShell và cấu hình profile làm việc với Region mặc định `ap-southeast-1` (Singapore). | 17/09/2026 | 17/09/2026 | <https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html> |
| 6 | - **Thực hành kiểm thử CLI & Quản lý định danh:**<br>&emsp;+ Chạy các lệnh xác thực phiên làm việc (`aws sts get-caller-identity`) và kiểm tra danh sách Region khả dụng.<br>&emsp;+ Khởi tạo IAM Group, gán Managed Policy và kiểm tra quyền hạn của IAM User. | 18/09/2026 | 18/09/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Kết quả đạt được tuần 1:
* Hoàn tất thủ tục nhập môn tại văn phòng AWS Vietnam và nắm vững tiêu chí đánh giá của chương trình First Cloud AI Journey.
* Phân biệt rõ phạm vi bảo mật thuộc về AWS (*Security OF the Cloud*) và trách nhiệm cấu hình của người dùng (*Security IN the Cloud*).
* Bảo mật thành công tài khoản thực hành theo chuẩn khuyến nghị: kích hoạt MFA trên Root Account, tách biệt quyền quản trị qua IAM User và khóa chặt rủi ro tài chính bằng AWS Budgets.
* Thiết lập thành thạo môi trường dòng lệnh AWS CLI v2 trên Windows PowerShell, thực hiện trơn tru các truy vấn thông tin danh tính (`sts`) và kiểm tra tài nguyên từ terminal song song với giao diện web Console.


