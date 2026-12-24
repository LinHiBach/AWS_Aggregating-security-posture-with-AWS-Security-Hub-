# Evidence Tuần 3

Mỗi ảnh chụp màn hình đều thể hiện rõ Account ID (`9453-8061-2572`), Region (`us-east-1` / `Global`) và thời gian chụp (`UTC+07:00`).

| File | Nội dung | Thời gian | Người chụp |
|---|---|---|---|
| `01-s3-demo-before.jpg` | S3 `sechub-demo-945380612572` → Permissions (Before): xác nhận `Block all public access: On` (`S3.8` đã đạt), `Bucket policy: No policy to display` (chưa có `S3.5` SSL-only) | 24/12/2026 23:33 | 24110165 |
| `02-sns-confirmed.jpg` | Amazon SNS → Topic `sechub-alerts` → Subscription `24110165@student.hcmute.edu.vn` trạng thái `Confirmed` | 24/12/2026 23:36 | 24110165 |
| `03-custom-action.jpg` | Security Hub CSPM → Custom actions: tạo thành công `Send to SNS` (`arn:aws:securityhub:us-east-1:945380612572:action/custom/SendToSNS`) | 24/12/2026 23:38 | 24110165 |
| `04-eventbridge-rule.jpg` | Amazon EventBridge → Rule `sechub-custom-action-to-sns` (`Enabled`, event pattern khớp ARN Custom Action, target SNS `sechub-alerts`, bỏ Execution role để dùng resource-based policy né `iam:CreateRole`) | 24/12/2026 23:46 | 24110165 |
| `05-triage-guardduty.jpg` | Security Hub CSPM → Findings (`Product name = GuardDuty`): chọn finding `HIGH`, chạy Action `Send to SNS` và cập nhật Workflow status → `NOTIFIED` | 24/12/2026 23:48 | 24110165 |
| `06-sns-email-alert.jpg` | Hộp thư `24110165@student.hcmute.edu.vn`: nhận thành công email `AWS Notification Message` chứa payload JSON ASFF từ `SendToSNS` | 24/12/2026 23:50 | 24110165 |
| `07-remediate-ec2-19-sg.jpg` | Remediate `EC2.19`: xóa Inbound rule `SSH TCP 22 ::/0` khỏi `sechub-demo-sg` (`sg-087a3dd5560f7da37`) | 24/12/2026 23:51 | 24110165 |
| `08-remediate-ec2-2-default-sg.jpg` | Remediate `EC2.2`: xóa sạch Inbound & Outbound rules (`0 Permission entries`) trên cả 2 Default SG (`sechub-vpc` và default VPC) | 25/12/2026 00:02 | 24110165 |
| `09-remediate-ec2-7-ebs.jpg` | Remediate `EC2.7`: bật `Always encrypt new EBS volumes: Enabled` tại `us-east-1` | 25/12/2026 00:06 | 24110165 |
| `10-remediate-ec2-6-flowlog-sechub.jpg` | Remediate `EC2.6`: bật VPC Flow Log `sechub-vpc-flowlog` (`fl-0b38a1bc8c53a9ef8`, `All`, gửi về S3 `sechub-config-945380612572`) cho `sechub-vpc` | 25/12/2026 00:11 | 24110165 |
| `10b-remediate-ec2-6-flowlog-default.jpg` | Remediate `EC2.6`: bật VPC Flow Log `default-vpc-flowlog` (`fl-052a0c8051eebb461`, `All`, gửi về S3 `sechub-config-945380612572`) cho default VPC `vpc-0cde9bd6082d261f0` | 25/12/2026 00:11 | 24110165 |
| `11-remediate-ssm-4.jpg` | Remediate `SSM.4` (CRITICAL): bật `Block public sharing setting: On` trong AWS Systems Manager → Documents → Preferences | 25/12/2026 00:16 | 24110165 |
| `12-remediate-s3-1-account-bpa.jpg` | Remediate `S3.1`: bật `Block Public Access settings for this account` (`On` cả 4 tùy chọn) | 25/12/2026 00:19 | 24110165 |
| `13-remediate-s3-5-demo-ssl.jpg` | Remediate `S3.5`: gắn Bucket Policy `AllowSSLRequestsOnly` (`Deny` khi `aws:SecureTransport = false`) cho `sechub-demo-945380612572` | 25/12/2026 00:21 | 24110165 |
| `13b-remediate-s3-14-demo-versioning.jpg` | Remediate `S3.14`: bật `Bucket Versioning: Enabled` cho `sechub-demo-945380612572` | 25/12/2026 00:22 | 24110165 |
| `13c-remediate-s3-5-config-ssl.jpg` | Remediate `S3.5`: cập nhật thành công Bucket Policy (thêm `AllowSSLRequestsOnly`, giữ nguyên Config & Flow Logs statements) cho `sechub-config-945380612572` (xem đầy đủ trong `configs/s3-config-policy.json`) | 25/12/2026 00:25 | 24110165 |
| `13d-remediate-s3-14-config-versioning.jpg` | Remediate `S3.14`: bật `Bucket Versioning: Enabled` cho `sechub-config-945380612572` | 25/12/2026 00:25 | 24110165 |
| `14-iam-7-lab-limit.jpg` | Kiểm chứng giới hạn IAM Learner Lab đối với `IAM.7`: bị chặn `iam:UpdateAccountPasswordPolicy` khi thử đổi Minimum password length lên 14 | 25/12/2026 00:28 | 24110165 |
| `15-ec2-stopped-w3.jpg` | Remediate `EC2.9` & tiết kiệm budget: `sechub-demo-ec2` (`i-0bc7bd287faee0fe0`) ở trạng thái `Stopped` (không còn Public IPv4) | 25/12/2026 00:29 | 24110165 |
| `16-after-security-score.jpg` | Security Hub CSPM → Summary (After): **Security Score = `83%`** (`320 Passed / 56 Failed`), gồm **FSBP v1.0.0 = `87%`** (`319/39`) và **CIS v1.4.0 = `22%`** (`8/25`) | 25/12/2026 00:29 | 24110165 |
| `17-control-ssm4-passed.jpg` | Security Hub CSPM → Controls: xác nhận `SSM.4` (CRITICAL) đã chuyển trạng thái **`Passed`** (`0 of 1` failed checks) | 25/12/2026 00:37 | 24110165 |
| `18-eventbridge-monitoring.jpg` | Amazon EventBridge → Rule `sechub-custom-action-to-sns` → tab Monitoring (CloudWatch Metrics): `MatchedEvents = 1`, `Invocations = 1`, `TriggeredRules = 1`, `FailedInvocations = 0` | 25/12/2026 00:38 | 24110165 |
| `19-subnet-no-public-ip.jpg` | Remediate `EC2.9`: `sechub-public-subnet-1` (`subnet-0d71de53c31bcff94`) xác nhận `Auto-assign public IPv4 address: No` | 25/12/2026 00:39 | 24110165 |
| `20-lab-budget-end-w3.jpg` | AWS Academy Learner Lab: đã `End Lab` an toàn (đèn đỏ `00:00`), ngân sách hiển thị **`Used $0.3 of $50`** | 25/12/2026 00:41 | 24110165 |
