---
title: "5.3 Step-by-Step Implementation"
date: 2026-11-30
weight: 3
pre: "<b>5.3 </b>"
chapter: false
---

### Step 1: Provision VPC, Security Groups & VPC Endpoints
1. Open **VPC Console → Create VPC** → select **VPC only**, Name: `fcaj-lab-vpc`, IPv4 CIDR: `10.0.0.0/16`. Once created, choose **Actions → Edit VPC settings** and enable **Enable DNS hostnames**.
   ![Create VPC](/images/5-workshop/step1-vpc.png)
2. Go to **Subnets → Create subnet** inside `fcaj-lab-vpc`: Name `fcaj-private-subnet`, Availability Zone `ap-southeast-1a`, IPv4 CIDR `10.0.1.0/24`.
3. Go to **Security Groups** and create 3 Security Groups inside `fcaj-lab-vpc`:
   * `App-Server-SG`: Empty Inbound rules; Outbound allowing HTTPS (`443`) to `10.0.0.0/16` and to the S3 Prefix List (`com.amazonaws.ap-southeast-1.s3`).
   * `VPCE-SG`: Inbound allowing HTTPS (`443`) from `10.0.0.0/16`.
   * `Quarantine-SG`: Remove all Inbound and Outbound rules (100% network traffic isolation).
   ![Quarantine SG](/images/5-workshop/step1-quarantine-sg.png)
4. Go to **Endpoints** → create **01 S3 Gateway Endpoint** (`com.amazonaws.ap-southeast-1.s3`, Type: **Gateway**, associated with the Route Table of `fcaj-private-subnet`) so EC2 can download Amazon Linux 2023 packages from S3, then create **05 Interface Endpoints** (VPC `fcaj-lab-vpc`, Subnet `fcaj-private-subnet`, Security Group `VPCE-SG`, check **Enable DNS name**):
   * `com.amazonaws.ap-southeast-1.ssm`
   * `com.amazonaws.ap-southeast-1.ssmmessages`
   * `com.amazonaws.ap-southeast-1.ec2messages`
   * `com.amazonaws.ap-southeast-1.logs`
   * `com.amazonaws.ap-southeast-1.monitoring`
   ![VPC Endpoints](/images/5-workshop/step1-endpoints.png)

### Step 2: Configure Least-Privilege IAM Roles
1. Go to **IAM → Roles → Create role** (Trusted entity: **EC2**):
   * Attach `AmazonSSMManagedInstanceCore` and `CloudWatchAgentServerPolicy`.
   * Name the role `EC2-Observability-Role`.
   ![EC2 IAM Role](/images/5-workshop/step2-ec2-role.png)
2. Create a second role for **Lambda** (Trusted entity: **Lambda**):
   * Attach `AWSLambdaBasicExecutionRole`, then add an **Inline Policy** (`Lambda-AutoRemediation-InlinePolicy`) using the JSON below:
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

### Step 3: Launch Private EC2 & Configure CloudWatch Agent
Open EC2 Console → Launch instance:

Name: fcaj-monitored-server, AMI: Amazon Linux 2023, Instance type: t3.micro, Key pair: Proceed without a key pair.

Network: VPC fcaj-lab-vpc, Subnet fcaj-private-subnet, Auto-assign public IP: Disable, Security Group: App-Server-SG.

Advanced details → IAM instance profile: EC2-Observability-Role → Launch instance.

Wait 2 minutes, select the instance → Connect → Session Manager → Connect.

Run the following commands to install and start the CloudWatch Agent and stress utility:

Bash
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
### Step 4: Deploy SNS, AWS Lambda & CloudWatch Alarm
Open Amazon SNS → Topics → Create topic (Type: Standard, Name: Security-Incident-Alerts). Create an Email Subscription and confirm it via your inbox.

Open AWS Lambda → Create function:

Name: AutoIsolateEC2Function, Runtime: Python 3.12, Execution role: Lambda-Remediation-Role.

Paste the Python remediation code into the Code tab and click Deploy:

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
Under Configuration → Environment variables, add QUARANTINE_SG_ID, SNS_TOPIC_ARN, and TARGET_INSTANCE_ID.

Open CloudWatch → Alarms → Create alarm:

Select CWAgent → InstanceId → cpu_usage_user for fcaj-monitored-server.

Period: 1 minute, Threshold: Greater than 75, Datapoints to Alarm: 1 out of 1. Name it CPU-High-Alert.

Open Amazon EventBridge → Rules → Create rule:

Event pattern: CloudWatch Alarm State Change, Specific state: ALARM, Specific alarm name: CPU-High-Alert.

Target: AWS Lambda function → AutoIsolateEC2Function.