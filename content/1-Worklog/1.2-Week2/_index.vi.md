---
title: "Worklog Tuần 2"
date: 2026-09-25
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Mục tiêu tuần 2:
* Nắm vững cơ chế phân quyền của AWS IAM (Users, Groups, Roles, Policies) và nguyên tắc đặc quyền tối thiểu (Least Privilege).
* Hiểu cách thức cấp quyền tạm thời thông qua AWS Security Token Service (STS) thay thế cho Access Key tĩnh.
* Thực hành viết Custom IAM Policy định dạng JSON và kiểm thử phân quyền bằng IAM Policy Simulator.

### Các công việc đã triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :--- | :--- | :--- | :--- | :--- |
| 2 | - Nghiên cứu cấu trúc JSON của IAM Policy: Effect, Principal, Action, Resource và Condition.<br>- Phân biệt sự khác nhau giữa AWS Managed Policy, Customer Managed Policy và Inline Policy. | 21/09/2026 | 21/09/2026 | <https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies.html> |
| 3 | - Tìm hiểu cơ chế IAM Roles và Trust Policy (AssumeRole) cho các dịch vụ AWS (EC2, Lambda).<br>- Phân tích rủi ro bảo mật khi lưu trữ Access Key/Secret Key trực tiếp trong mã nguồn hoặc máy chủ. | 22/09/2026 | 22/09/2026 | <https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html> |
| 4 | - **Thực hành viết Custom Policy:** Xây dựng bộ quyền giới hạn chỉ cho phép thao tác đọc/ghi trên một tài nguyên chỉ định theo ARN.<br>- Sử dụng **IAM Policy Simulator** để kiểm tra các trường hợp được phép (Allowed) và bị từ chối (Explicit Deny). | 23/09/2026 | 23/09/2026 | <https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_testing-policies.html> |
| 5 | - Tìm hiểu cơ chế giám sát hành vi gọi API bằng **AWS CloudTrail**.<br>- Kiểm tra lịch sử các sự kiện `AssumeRole` và thay đổi quyền IAM trong mục Event History. | 24/09/2026 | 24/09/2026 | <https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html> |
| 6 | - **Thực hành tổng hợp:** Tạo cặp IAM Role tách biệt chuẩn bị cho kiến trúc dự án (`EC2-Observability-Role` và `Lambda-Remediation-Role`) tuân thủ nguyên tắc Least Privilege. | 25/09/2026 | 25/09/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Kết quả đạt được tuần 2:
* Hiểu rõ luồng đánh giá phân quyền (Policy Evaluation Logic) của AWS IAM và lý do *Explicit Deny* luôn được ưu tiên cao nhất.
* Tự viết và kiểm thử thành công các file JSON Policy giới hạn phạm vi hành động (`Action`) và tài nguyên (`Resource`).
* Nắm vững phương pháp dùng IAM Instance Profile và Execution Role để loại bỏ hoàn toàn việc hard-code thông tin xác thực.