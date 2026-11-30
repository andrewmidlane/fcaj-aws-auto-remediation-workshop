---
title: "5.6 Sản phẩm Demo thực tế"
date: 2026-11-30
weight: 5
pre: "<b>5.6 </b>"
chapter: false
---

### Video Minh chứng Hệ thống Hoạt động Thực tế

Video dưới đây ghi lại toàn bộ quá trình vận hành end-to-end của hệ thống: từ lúc kiểm tra hạ tầng mạng cô lập trong Private Subnet, chạy lệnh giả lập quá tải `stress` qua SSM Session Manager, quan sát biểu đồ CloudWatch Alarm kích hoạt, cho đến khi AWS Lambda tự động gắn `Quarantine-SG` và gửi email cảnh báo qua Amazon SNS.

* **Link Video Demo (YouTube):** [Xem Video Demo Hệ thống Auto-Remediation trên AWS](https://youtu.be/YaazxQ7k64Y)
* **Repository Mã nguồn & Báo cáo:** [GitHub Repository](https://andrewmidlane.github.io/fcaj-aws-auto-remediation-workshop/)