---
title: "Worklog Tuần 9"
date: 2026-11-13
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9:
* Tự tay thiết kế và vẽ hoàn chỉnh **Sơ đồ kiến trúc (Architecture Diagram)** chuẩn AWS bằng công cụ **draw.io**.
* Đảm bảo sơ đồ thể hiện chính xác ranh giới mạng, bộ icon chính thức và luồng dữ liệu được đánh số thứ tự rõ ràng.
* Xuất đầy đủ các định dạng tệp tin phục vụ cả Website báo cáo (`.png`) và cổng nộp bài FCAJ Submission (`.xml`).

### Các công việc đã triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :--- | :--- | :--- | :--- | :--- |
| 2 | - Tải và tích hợp bộ **AWS Architecture Icons** mới nhất vào công cụ draw.io (`app.diagrams.net`).<br>- Dựng các khung phân vùng chuẩn: `AWS Cloud` → `Region: ap-southeast-1` → `VPC (10.0.0.0/16)` → `Private Subnet (10.0.1.0/24)`. | 09/11/2026 | 09/11/2026 | <https://aws.amazon.com/architecture/icons/> |
| 3 | - Bố trí các thành phần dịch vụ đúng vị trí vật lý: đặt `Operations Admin` bên ngoài AWS Cloud; đặt `EC2`, `Security Group` và `VPC Interface Endpoints` bên trong Private Subnet. | 10/11/2026 | 10/11/2026 | <https://docs.aws.amazon.com/whitepapers/latest/aws-vpc-connectivity-options/introduction.html> |
| 4 | - Thiết kế và đánh số luồng dữ liệu từ bước `0` đến bước `6`: phân biệt rõ luồng quản trị qua SSM (nét đứt), luồng giám sát/kích hoạt sự kiện (nét liền đen) và luồng cô lập Security Group (mũi tên đỏ). | 11/11/2026 | 11/11/2026 | Tài liệu hướng dẫn FCAJ |
| 5 | - Rà soát và tinh chỉnh bố cục thẩm mỹ: bổ sung bảng chú thích **Legend**, căn chỉnh khoảng cách chữ và đường nối tránh chồng chéo. | 12/11/2026 | 12/11/2026 | Tài liệu hướng dẫn FCAJ |
| 6 | - Xuất tệp nguồn gốc **`architecture.xml`** lưu trữ cho FCAJ Submission và xuất ảnh độ phân giải cao (Zoom 200%) định dạng `.png` chèn vào mục Proposal và Workshop. | 13/11/2026 | 13/11/2026 | <https://www.diagrams.net/doc/> |

### Kết quả đạt được tuần 9:
* Hoàn thành 100% sơ đồ kiến trúc tự thiết kế, tuân thủ nghiêm ngặt quy định không sử dụng GenAI tạo sơ đồ của chương trình.
* Thể hiện trực quan, chính xác toàn bộ luồng dữ liệu giám sát, quản trị từ xa và hành động tự động cô lập bảo mật.
* Lưu trữ đầy đủ bộ tệp `architecture.xml` và các bản `.png` sắc nét sẵn sàng tích hợp vào website.