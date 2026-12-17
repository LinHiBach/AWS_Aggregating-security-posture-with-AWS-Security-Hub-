# Evidence Tuần 2

Mỗi ảnh chụp màn hình đều thể hiện rõ Account ID (`9453-8061-2572`), Region (`us-east-1` / N. Virginia) và thời gian chụp (`UTC+07:00`).

| File | Nội dung | Thời gian | Người chụp |
|---|---|---|---|
| `01-aws-config-enabled.jpg` | AWS Config → Settings: `Recording is on` (Continuous, 766 loại tài nguyên, 4 override mặc định), delivery bucket `sechub-config-945380612572` | 17/12/2026 12:42 | 24110165 |
| `02-securityhub-enabled.jpg` | Security Hub CSPM → Summary ngay sau khi kích hoạt 2 chuẩn `FSBP v1.0.0` và `CIS v1.4.0` | 17/12/2026 13:05 | 24110165 |
| `03-guardduty-findings.jpg` | Amazon GuardDuty → Findings: đã bật GuardDuty và chạy *Generate sample findings* (479 findings) | 17/12/2026 13:08 | 24110165 |
| `04-sechub-integrations.jpg` | Security Hub CSPM → Integrations: xác nhận tích hợp `GuardDuty` ở trạng thái `Connected` | 17/12/2026 13:33 | 24110165 |
| `05-inspector-iam-limit.jpg` | Amazon Inspector v2 → lỗi giới hạn IAM Learner Lab: thiếu quyền `inspector2:BatchGetAccountStatus` | 17/12/2026 13:27 | 24110165 |
| `06-initial-security-score.jpg` | Security Hub CSPM → Summary (sau khi hoàn tất quét): **Initial Security Score = 36%** (`18 Passed / 32 Failed`), gồm **FSBP v1.0.0 = 39% (`18/28`)** và **CIS v1.4.0 = 18% (`2/9`)** | 17/12/2026 23:47 | 24110165 |
| `07-finding-sg-ssh.jpg` | Security Hub CSPM → Findings: phát hiện finding `HIGH / FAILED` trên **`sechub-demo-sg`** (mở SSH `::/0`) cùng các findings EC2, EBS, SSM, IAM, VPC | 17/12/2026 13:41 | 24110165 |
| `08-ec2-running.jpg` | EC2 → Instances: `sechub-demo-ec2` (`i-0bc7bd287faee0fe0`, `t3.micro`, `us-east-1a`) trạng thái `Running` (`3/3 checks passed`) | 17/12/2026 13:46 | 24110165 |
| `09-ec2-stopped.jpg` | EC2 → Instances: đã dừng `sechub-demo-ec2` (`Stopped`) cuối buổi để tiết kiệm chi phí Learner Lab | 17/12/2026 13:48 | 24110165 |
| `10-lab-budget-end-w2.jpg` | AWS Academy Learner Lab: đã `End Lab` an toàn (`Ended AWS Lab Successfully`), ngân sách hiển thị `Used $0 of $50` | 17/12/2026 13:51 | 24110165 |
| `11-vpc-resource-map.jpg` | VPC `sechub-vpc` (`vpc-0812455e91a008f17`) → Resource map: xác nhận `sechub-public-subnet-1` → `rtb-0eda16dd505849183` → `sechub-igw` | 17/12/2026 23:52 | 24110165 |
| `12-s3-config-permissions.jpg` | S3 `sechub-config-945380612572` → Permissions: xác nhận `Block all public access: On` và Bucket policy cho `config.amazonaws.com` | 17/12/2026 23:53 | 24110165 |
| `13-ec2-security-labrole.jpg` | EC2 `sechub-demo-ec2` → tab Security: xác nhận gắn `LabRole` (`LabInstanceProfile`), `IMDSv2: Required`, `sechub-public-subnet-1` và `sechub-demo-sg` | 17/12/2026 23:55 | 24110165 |
| `14-guardduty-in-sechub.jpg` | Security Hub CSPM → Findings (lọc `Product name = GuardDuty`): xác nhận `20+` threat findings từ GuardDuty đã tổng hợp thành công về Security Hub | 17/12/2026 23:55 | 24110165 |
