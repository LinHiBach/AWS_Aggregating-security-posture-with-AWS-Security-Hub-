# BÁO CÁO TIẾN ĐỘ TUẦN 2

**Đề tài:** Aggregating Security Posture with AWS Security Hub  
**Nhóm chủ đề:** Security & Compliance  
**Môn học:** Cloud Computing – Đợt 2, HK1 2026–2027  
**Giảng viên hướng dẫn:** Huỳnh Xuân Phụng  
**Nhóm thực hiện:** Võ Công Danh (`24110010`) và Lâm Huy Bách (`24110165`)  
**Môi trường triển khai:** AWS Academy Learner Lab — Account ID: `9453-8061-2572`, Region: `us-east-1` (US East - N. Virginia)  
**Thời gian báo cáo:** Tuần 2 (`11/12/2026` – `17/12/2026`)

---

## 1. Mục tiêu Tuần 2
- Hoàn thiện phần mạng Public Subnet + Internet Gateway cho `sechub-vpc` và khởi chạy EC2 `t3.micro` mẫu gắn `LabInstanceProfile` (dừng EC2 cuối buổi).
- Kích hoạt các dịch vụ cốt lõi tại `us-east-1`: **AWS Config**, **AWS Security Hub CSPM** (`FSBP v1.0.0` + `CIS AWS Foundations Benchmark v1.4.0`), **Amazon GuardDuty**, và kiểm chứng **Amazon Inspector**.
- Ghi nhận **Initial Security Score**, các findings đầu tiên (đặc biệt finding từ **`sechub-demo-sg` mở SSH `::/0`**) và các giới hạn IAM thực tế trên AWS Learner Lab.

---

## 2. Kết quả triển khai các thành phần cốt lõi (17/12/2026)

### a) AWS Config Recorder & S3 Bucket Policy (`01-aws-config-enabled.jpg`)
- Kiểm chứng thực tế: `LabRole` không có trust policy cho `config.amazonaws.com` nên không hiện trong mục *Existing roles*; nhóm sử dụng tùy chọn **`Create AWS Config service-linked role`** được AWS Learner Lab hỗ trợ (`Service linked role created successfully`).
- Bổ sung S3 Bucket Policy cho `sechub-config-945380612572` (cho phép `config.amazonaws.com` thực hiện `s3:GetBucketAcl`, `s3:ListBucket`, `s3:PutObject` với điều kiện `AWS:SourceAccount = 945380612572`).
- Kích hoạt thành công Customer Managed Recorder ở chế độ **Continuous recording** (`Recording is on`, 766 loại tài nguyên mặc định).

### b) AWS Security Hub CSPM & Initial Security Score (`02-securityhub-enabled.jpg`, `06-initial-security-score.jpg`, `07-finding-sg-ssh.jpg`)
- Kích hoạt **AWS Security Hub CSPM** tại `us-east-1` với 2 chuẩn:
  - **AWS Foundational Security Best Practices v1.0.0**
  - **CIS AWS Foundations Benchmark v1.4.0**
- **Initial Security Score ghi nhận lúc `13:42 ngày 17/12/2026`:** **`36%`** (**`18 Passed`** / **`32 Failed`**).
- **Các findings tiêu biểu đã được tổng hợp (chuẩn bị cho Tuần 3 khắc phục ≥ 10 findings):**
  1. `Security groups should only allow unrestricted incoming traffic for authorized ports` — **HIGH / FAILED** trên **`sechub-demo-sg`** (`sg-087a3dd5560f7da37`, do mở `SSH TCP 22` từ `::/0` theo chủ ý từ Tuần 1).
  2. `SSM documents should have the block public sharing setting enabled` — **CRITICAL / FAILED** (`Account 945380612572`).
  3. `EC2 instances should not have a public IPv4 address` — **HIGH / FAILED** trên `sechub-demo-ec2` (`i-0bc7bd287faee0fe0`).
  4. `Attached EBS volumes should be encrypted at-rest` — **MEDIUM / FAILED** trên `vol-0956c24b79238a08f`.
  5. `Ensure IAM password policy requires minimum password length of 14 or greater` — **MEDIUM / FAILED** *(dự kiến bị chặn do giới hạn IAM Learner Lab, sẽ kiểm chứng ở Tuần 3)*.
  6. `VPCs should be configured with an interface endpoint for Systems Manager` — **MEDIUM / FAILED** trên `vpc-0812455e91a008f17` và default VPC `vpc-0cde9bd6082d261f0`.

### c) Amazon GuardDuty & Tích hợp Security Hub (`03-guardduty-findings.jpg`, `04-sechub-integrations.jpg`)
- Bật **Amazon GuardDuty** tại `us-east-1` và chạy **Generate sample findings** tạo ra **479 findings mẫu** (`Critical`, `High`, `Medium`).
- Xác nhận trong **Security Hub CSPM → Integrations**: **`GuardDuty` (AWS)** ở trạng thái **`Connected`**, và detector GuardDuty đã xuất hiện trong bảng tài nguyên có findings trên Security Hub Summary.

### d) Hạ tầng EC2 `t3.micro` & Giới hạn IAM của Amazon Inspector (`05-inspector-iam-limit.jpg`, `08-ec2-running.jpg`, `09-ec2-stopped.jpg`)
- Bổ sung Public Subnet `sechub-public-subnet-1` (`10.0.1.0/24`, `us-east-1a`), Internet Gateway `sechub-igw` gắn vào `sechub-vpc` và route `0.0.0.0/0 → sechub-igw` trên `rtb-0eda16dd505849183`.
- Khởi chạy EC2 **`sechub-demo-ec2`** (`i-0bc7bd287faee0fe0`, `t3.micro`, `8 GiB gp3`, gắn `sechub-demo-sg` và `LabInstanceProfile`, tags `Project=SecurityHubPosture`, `Owner=24110010-24110165`), kiểm tra `Running` (`3/3 checks passed`), sau đó **Stop instance (`Stopped`)** cuối buổi lúc `13:48` để tiết kiệm ngân sách.
- **Giới hạn IAM Learner Lab ghi nhận thực tế đối với Amazon Inspector v2:** Khi truy cập trang `Activate Inspector` lúc `13:27 ngày 17/12/2026`, AWS Console báo lỗi thiếu quyền:
  > `Unable to determine account status due to insufficient permissions. Add the following permissions to this account: inspector2:BatchGetAccountStatus`
  - Nhóm tuân thủ quy định không vượt quyền IAM và ghi nhận đây là hạn chế chính thức của AWS Academy Learner Lab; phạm vi tổng hợp findings trong đồ án tập trung vào **AWS Config + Security Hub CSPM (FSBP/CIS) + Amazon GuardDuty**.

---

## 3. Minh chứng thực tế Tuần 2 (`evidence/week2/`)
Chi tiết đầy đủ trong [evidence/week2/README.md](../evidence/week2/README.md):
1. `evidence/week2/01-aws-config-enabled.jpg` — AWS Config `Recording is on`, bucket `sechub-config-945380612572` (`17/12/2026 12:42`)
2. `evidence/week2/02-securityhub-enabled.jpg` — Security Hub CSPM sau khi bật `FSBP v1.0.0` & `CIS v1.4.0` (`17/12/2026 13:05`)
3. `evidence/week2/03-guardduty-findings.jpg` — GuardDuty bật & 479 sample findings (`17/12/2026 13:08`)
4. `evidence/week2/04-sechub-integrations.jpg` — Security Hub Integrations: `GuardDuty — Connected` (`17/12/2026 13:33`)
5. `evidence/week2/05-inspector-iam-limit.jpg` — Lỗi giới hạn IAM `inspector2:BatchGetAccountStatus` (`17/12/2026 13:27`)
6. `evidence/week2/06-initial-security-score.jpg` — **Initial Security Score = 36%** (`18 Passed / 32 Failed`, `17/12/2026 13:42`)
7. `evidence/week2/07-finding-sg-ssh.jpg` — Finding `HIGH / FAILED` trên `sechub-demo-sg` (SSH `::/0`) & các findings đầu tiên (`17/12/2026 13:41`)
8. `evidence/week2/08-ec2-running.jpg` — EC2 `sechub-demo-ec2` (`i-0bc7bd287faee0fe0`, `t3.micro`) `Running` (`17/12/2026 13:46`)
9. `evidence/week2/09-ec2-stopped.jpg` — EC2 `sechub-demo-ec2` đã `Stopped` cuối buổi (`17/12/2026 13:48`)
10. `evidence/week2/10-lab-budget-end-w2.jpg` — Đã `End Lab` cuối buổi (`Ended AWS Lab Successfully`), ngân sách Learner Lab hiển thị `Used $0 of $50` tại thời điểm chụp (`17/12/2026 13:51`)

---

## 4. Kế hoạch Tuần 3
1. **Xây dựng luồng cảnh báo tự động:** Tạo SNS Topic (xác nhận email) → tạo Security Hub Custom Action (`SendToSNS`) → tạo EventBridge Rule khớp ARN Custom Action trỏ về SNS → test kích hoạt trên finding thật và chụp ảnh email cảnh báo + CloudWatch Metrics của EventBridge/SNS.
2. **Khắc phục (Remediate) tối thiểu 10 findings:** Đóng SSH `::/0` trên `sechub-demo-sg`, xóa rule mặc định của Default Security Group, bật Block Public Access / HTTPS-only / Versioning cho `sechub-demo-945380612572`, bật SSM Block Public Sharing, bật Default EBS Encryption, bật VPC Flow Logs, bật IMDSv2 cho EC2, xử lý workflow status cho sample findings GuardDuty...
3. **Ghi nhận đầy đủ các controls không thể sửa do giới hạn IAM Learner Lab** (IAM Password Policy, Root MFA, Inspector v2...) và chụp **Post-remediation Security Score** so sánh với baseline `36%`.

---

## 5. Khai báo sử dụng công cụ AI
- **Công cụ đã dùng:** **Gemini (Google Antigravity)** hỗ trợ viết S3 Bucket Policy chuẩn cho AWS Config, hướng dẫn các bước cấu hình và rà soát trình bày báo cáo Tuần 2.
- **Phần nhóm tự thực hiện:** Trực tiếp thao tác trên AWS Academy Learner Lab (`Account 9453-8061-2572`, `us-east-1`), cấu hình AWS Config, Security Hub CSPM, GuardDuty, VPC/Subnet/IGW/EC2, kiểm chứng giới hạn IAM Inspector v2, chụp đủ 9 ảnh minh chứng thực tế và dừng EC2 cuối buổi.
