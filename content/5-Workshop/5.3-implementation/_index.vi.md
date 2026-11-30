---
title: "5.3 Các bước triển khai"
date: 2026-11-29
weight: 3
pre: "<b>5.3 </b>"
chapter: false
---

### Bước 1: Tạo VPC, Security Groups và VPC Endpoints
1. Mở **VPC Console**, chọn **Create VPC** và thiết lập kiểu **VPC only**. Đặt tên VPC là `fcaj-lab-vpc` và nhập IPv4 CIDR `10.0.0.0/16`. Sau khi tạo xong, vào **Actions → Edit VPC settings** rồi bật **Enable DNS hostnames**.
   ![Tạo VPC](/images/5-workshop/step1-vpc.png)
2. Tiếp theo, mở **Subnets** và tạo một subnet bên trong VPC vừa tạo. Đặt tên là `fcaj-private-subnet`, chọn Availability Zone `ap-southeast-1a` và sử dụng IPv4 CIDR `10.0.1.0/24`.
3. Trong mục **Security Groups**, tạo ba Security Group thuộc VPC `fcaj-lab-vpc` với cấu hình như sau:
   * `App-Server-SG`: Để trống Inbound rules; Outbound cho phép HTTPS (`443`) tới `10.0.0.0/16` và tới S3 Prefix List (`com.amazonaws.ap-southeast-1.s3`).
   * `VPCE-SG`: Inbound cho phép HTTPS (`443`) từ nguồn `10.0.0.0/16`.
   * `Quarantine-SG`: Xóa toàn bộ Inbound và Outbound rules (chặn 100% lưu lượng mạng khi cô lập).
   ![Cấu hình Quarantine SG](/images/5-workshop/step1-quarantine-sg.png)
4. Trong mục **Endpoints**, trước tiên tạo một **S3 Gateway Endpoint** với service name `com.amazonaws.ap-southeast-1.s3`. Chọn Type là **Gateway** và liên kết endpoint này với Route Table của `fcaj-private-subnet`. Endpoint này cho phép EC2 truy cập S3 để tải các gói cần thiết cho Amazon Linux 2023. Sau đó, tạo thêm năm **Interface Endpoints** với VPC `fcaj-lab-vpc`, subnet `fcaj-private-subnet` và Security Group `VPCE-SG`. Nhớ bật **Enable DNS name**.
   * `com.amazonaws.ap-southeast-1.ssm`
   * `com.amazonaws.ap-southeast-1.ssmmessages`
   * `com.amazonaws.ap-southeast-1.ec2messages`
   * `com.amazonaws.ap-southeast-1.logs`
   * `com.amazonaws.ap-southeast-1.monitoring`
   ![Danh sách VPC Endpoints](/images/5-workshop/step1-endpoints.png)

### Bước 2: Tạo và cấu hình IAM Roles
1. Mở **IAM → Roles → Create role** để tạo role dành cho EC2. Ở phần Trusted entity, chọn **AWS service** và chọn **EC2**:
   * Gắn 2 managed policies: `AmazonSSMManagedInstanceCore` và `CloudWatchAgentServerPolicy`.
   * Đặt tên Role: `EC2-Observability-Role`.
   ![IAM Role cho EC2](/images/5-workshop/step2-ec2-role.png)
2. Tiếp tục tạo một role khác dành cho **Lambda**. Ở phần Trusted entity, chọn **Lambda**:
   * Gắn `AWSLambdaBasicExecutionRole`, sau đó thêm **Inline Policy** (`Lambda-AutoRemediation-InlinePolicy`) với nội dung JSON sau:
   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Effect": "Allow",
         "Action": [
           "ec2:DescribeInstances",
           "ec2:ModifyInstanceAttribute"
         ],
         "Resource": "*"
       },
       {
         "Effect": "Allow",
         "Action": "sns:Publish",
         "Resource": "*"
       }
     ]
   }
### Bước 3: Khởi chạy EC2 và cài đặt CloudWatch Agent
1. Mở EC2 Console và chọn Launch instance. Nhập các thông tin cấu hình cho máy chủ như sau:
   - Name: fcaj-monitored-server, AMI: Amazon Linux 2023, Instance type: t3.micro, Key pair: Proceed without a key pair.
   - Network: VPC fcaj-lab-vpc, Subnet fcaj-private-subnet, Auto-assign public IP: Disable, Security Group: App-Server-SG.
   - Advanced details → IAM instance profile: EC2-Observability-Role → Launch instance.
2. Sau khi khởi chạy instance, chờ khoảng hai phút để máy chủ hoàn tất quá trình khởi động. Sau đó chọn instance, mở Connect → Session Manager → Connect để truy cập máy chủ.
3. Trong cửa sổ terminal của Session Manager, chạy các lệnh dưới đây để cập nhật hệ thống và cài đặt CloudWatch Agent cùng công cụ stress :

sudo yum update -y
sudo yum install amazon-cloudwatch-agent stress -y

sudo tee /opt/aws/amazon-cloudwatch-agent/bin/config.json > /dev/null << 'EOF'
{
  "agent": { "metrics_collection_interval": 60, "run_as_root": true },
  "metrics": {
    "append_dimensions": { "InstanceId": "${aws:InstanceId}" },
    "metrics_collected": {
      "mem": { "measurement": ["mem_used_percent"], "metrics_collection_interval": 60 },
      "cpu": { "measurement": ["cpu_usage_user", "cpu_usage_system"], "metrics_collection_interval": 60 }
    }
  },
  "logs": {
    "logs_collected": {
      "files": {
        "collect_list": [
          {
            "file_path": "/var/log/messages",
            "log_group_name": "/aws/ec2/system-logs",
            "log_stream_name": "{instance_id}"
          }
        ]
      }
    }
  }
}
EOF

sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl \
  -a fetch-config -m ec2 -s -c file:/opt/aws/amazon-cloudwatch-agent/bin/config.json

### Bước 4: Triển khai SNS, AWS Lambda & CloudWatch Alarm
Vào Amazon SNS → Topics → Create topic (Type: Standard, Name: Security-Incident-Alerts). Tạo Email Subscription với email cá nhân của bạn và bấm Confirm subscription trong hộp thư.

Vào AWS Lambda → Create function:

Name: AutoIsolateEC2Function, Runtime: Python 3.12, Execution role: Lambda-Remediation-Role.

Dán mã nguồn Python xử lý cô lập sau và bấm Deploy:

Python
import json
import os
import boto3
from botocore.exceptions import ClientError

ec2 = boto3.client('ec2')
sns = boto3.client('sns')

QUARANTINE_SG_ID = os.environ['QUARANTINE_SG_ID']
SNS_TOPIC_ARN = os.environ['SNS_TOPIC_ARN']
TARGET_INSTANCE_ID = os.environ['TARGET_INSTANCE_ID']

def lambda_handler(event, context):
    print("Received Alarm Event:", json.dumps(event))
    try:
        ec2.modify_instance_attribute(
            InstanceId=TARGET_INSTANCE_ID,
            Groups=[QUARANTINE_SG_ID]
        )
        status_msg = f"SUCCESS: Instance {TARGET_INSTANCE_ID} isolated with {QUARANTINE_SG_ID}."
        print(status_msg)

        sns.publish(
            TopicArn=SNS_TOPIC_ARN,
            Subject="[CRITICAL ALERT] EC2 Incident Auto-Isolated",
            Message=f"Incident Detected!\n\nAction: {status_msg}\n\nDetails:\n{json.dumps(event, indent=2)}"
        )
        return {"statusCode": 200, "body": status_msg}
    except ClientError as e:
        print(f"ERROR: {str(e)}")
        raise e
Vào Configuration → Environment variables, thêm 3 biến: QUARANTINE_SG_ID, SNS_TOPIC_ARN, và TARGET_INSTANCE_ID.

Vào CloudWatch → Alarms → Create alarm:

Chọn metric CWAgent → InstanceId → cpu_usage_user của máy chủ fcaj-monitored-server.

Period: 1 minute, Threshold: Greater > 75, Datapoints to Alarm: 1 out of 1. Đặt tên CPU-High-Alert.

Vào Amazon EventBridge → Rules → Create rule:

Event pattern: AWS events → Service: CloudWatch, Event type: CloudWatch Alarm State Change, Specific state: ALARM, Specific alarm name: CPU-High-Alert.

Target: AWS Lambda function → chọn AutoIsolateEC2Function.