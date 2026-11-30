---
title: "5.5 Dọn dẹp tài nguyên"
date: 2026-11-30
weight: 5
pre: "<b>5.5 </b>"
chapter: false
---

Để tránh phát sinh chi phí ngoài ý muốn sau khi hoàn thành bài thực hành, hãy xóa toàn bộ tài nguyên theo đúng thứ tự dưới đây:

1. **Xóa EventBridge Rule & CloudWatch Alarm:**
   * Truy cập **Amazon EventBridge** → **Rules** → chọn rule kích hoạt Lambda và bấm **Delete**.
   * Truy cập **CloudWatch** → **Alarms** → chọn alarm `CPU-High-Alert` → **Actions** → **Delete**.
   * Vào **Log groups** → xóa các log group `/aws/ec2/system-logs` và `/aws/lambda/AutoIsolateEC2Function`.
2. **Xóa AWS Lambda & Amazon SNS:**
   * Truy cập **AWS Lambda** → chọn `AutoIsolateEC2Function` → **Actions** → **Delete**.
   * Truy cập **Amazon SNS** → xóa **Subscriptions** trước, sau đó xóa **Topic** `Security-Incident-Alerts`.
3. **Terminate EC2 Instance:**
   * Truy cập **EC2 Console** → chọn `fcaj-monitored-server` → **Instance state** → **Terminate instance** (đợi trạng thái chuyển sang `Terminated`).
4. **Xóa VPC Endpoints & VPC:**
   * Truy cập **VPC Console** → **Endpoints** → chọn toàn bộ 6 VPC Endpoints (01 S3 Gateway + 05 Interface Endpoints) → **Actions** → **Delete VPC endpoints** (đợi khoảng 2 phút để các Network Interfaces được giải phóng hoàn toàn).
   * Vào **Your VPCs** → chọn `fcaj-lab-vpc` → **Actions** → **Delete VPC** (hệ thống sẽ tự động xóa kèm Subnets, Route Tables và Security Groups).