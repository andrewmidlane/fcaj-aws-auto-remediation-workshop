---
title: "Worklog Tuần 3"
date: 2026-10-02
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Mục tiêu tuần 3:
* Nắm vững kiến trúc mạng ảo trên AWS (Amazon VPC): quy hoạch dải IP CIDR, Public/Private Subnets, Route Tables và Internet Gateway.
* Phân biệt cơ chế hoạt động giữa Security Groups (Stateful) và Network ACLs (Stateless).
* Tham gia sự kiện **AWS Cloud and AI Day Watch Party** tại văn phòng AWS Vietnam.

### Các công việc đã triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :--- | :--- | :--- | :--- | :--- |
| 2 | - Nghiên cứu quy hoạch địa chỉ IPv4 CIDR cho VPC và cách chia nhỏ Subnets trên nhiều Availability Zones.<br>- Tìm hiểu bảng định tuyến (Route Tables) và vai trò của Internet Gateway (IGW). | 28/09/2026 | 28/09/2026 | <https://docs.aws.amazon.com/vpc/latest/userguide/configure-your-vpc.html> |
| 3 | - **Tham dự sự kiện chuyên môn:** Tham gia **AWS Cloud and AI Day Watch Party** tại văn phòng AWS Vietnam (Bitexco Financial Tower).<br>- Ghi nhận các kiến thức về kiến trúc Cloud hiện đại, bảo mật hệ thống và tự động hóa. | 29/09/2026 | 29/09/2026 | Sự kiện AWS Vietnam |
| 4 | - So sánh hai lớp tường lửa trong VPC: **Security Groups** (cấp độ Instance, Stateful) và **Network ACLs** (cấp độ Subnet, Stateless).<br>- Thực hành cấu hình quy tắc chặn/mở lưu lượng theo cổng và dải IP nguồn. | 30/09/2026 | 30/09/2026 | <https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Security.html> |
| 5 | - Nghiên cứu giải pháp kết nối nội bộ từ Private Subnet ra dịch vụ AWS thông qua **AWS PrivateLink & VPC Endpoints**.<br>- So sánh chi phí và độ bảo mật giữa NAT Gateway và VPC Endpoints. | 01/10/2026 | 01/10/2026 | <https://docs.aws.amazon.com/vpc/latest/privatelink/concepts.html> |
| 6 | - **Thực hành dựng mạng VPC cô lập:** Khởi tạo VPC `10.0.0.0/16`, tạo Private Subnet `10.0.1.0/24` và thiết lập bộ Security Groups (`App-Server-SG`, `VPCE-SG`, `Quarantine-SG`). | 02/10/2026 | 02/10/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Kết quả đạt được tuần 3:
* Thiết kế và triển khai thành thạo mạng Amazon VPC hoàn chỉnh với sự phân tách rõ ràng giữa mạng công cộng và mạng nội bộ (Private Subnet).
* Nắm vững cơ chế kiểm soát luồng gói tin qua Security Groups và xây dựng được `Quarantine-SG` phục vụ kịch bản cô lập máy chủ khẩn cấp.
* Hoàn thành tham dự và check-in hợp lệ sự kiện đầu tiên (**AWS Cloud and AI Day Watch Party**) trong lộ trình thực tập.