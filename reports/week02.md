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
- Ghi nhận **Initial Security Score** chính thức (sau khi Security Hub hoàn tất quét), xác minh findings từ GuardDuty và AWS Config đổ về Security Hub (đặc biệt finding từ **`sechub-demo-sg` mở SSH `::/0`**), đồng thời ghi nhận giới hạn IAM thực tế của AWS Learner Lab.

---

## 2. Kết quả triển khai các thành phần cốt lõi (17/12/2026)

### a) AWS Config Recorder & S3 Bucket Policy (`01-aws-config-enabled.jpg`, `12-s3-config-permissions.jpg`)
- Kiểm chứng thực tế: `LabRole` không có trust policy cho `config.amazonaws.com` nên không hiển thị trong danh sách *Existing roles*; nhóm sử dụng **`Create AWS Config service-linked role`** được AWS Learner Lab cấp phép (`Service linked role created successfully`).
- Cấu hình S3 Bucket Policy cho `sechub-config-945380612572` (giữ `Block all public access: On`, cấp quyền `s3:GetBucketAcl`, `s3:ListBucket`, `s3:PutObject` cho `config.amazonaws.com` với điều kiện `AWS:SourceAccount = 945380612572`).
- Kích hoạt Customer Managed Recorder ở chế độ **Continuous recording** (`Recording is on`, 766 loại tài nguyên mặc định).
- *Ghi chú kỹ thuật về Override:* AWS Config mặc định loại trừ 4 loại tài nguyên IAM toàn cục (`Override settings: 4`, gồm `AWS IAM Policy`, `AWS IAM User`...) để tối ưu chi phí Configuration Items; điều này giải thích cảnh báo `Config.1` trên thanh thông báo của Security Hub và sẽ được cân nhắc khi đánh giá các control IAM ở Tuần 3.

### b) AWS Security Hub CSPM & Initial Security Score (`02-securityhub-enabled.jpg`, `06-initial-security-score.jpg`, `07-finding-sg-ssh.jpg`)
- Kích hoạt **AWS Security Hub CSPM** tại `us-east-1` với 2 bộ chuẩn:
  - **AWS Foundational Security Best Practices v1.0.0**
  - **CIS AWS Foundations Benchmark v1.4.0**
- **Initial Security Score chính thức (chụp lúc `23:47 ngày 17/12/2026`, sau khi hoàn tất quét):**
  - **Tổng điểm (AWS):** **`36%`** (**`18 Passed`** / **`32 Failed`**)
  - **AWS Foundational Security Best Practices v1.0.0:** **`39%`** (`18 Passed` / `28 Failed`)
  - **CIS AWS Foundations Benchmark v1.4.0:** **`18%`** (`2 Passed` / `9 Failed`)
- **Các findings tiêu biểu đã được tổng hợp (chuẩn bị cho Tuần 3 khắc phục ≥ 10 findings):**
  1. `Security groups should only allow unrestricted incoming traffic for authorized ports` — **HIGH / FAILED** trên **`sechub-demo-sg`** (`sg-087a3dd5560f7da37`, do mở `SSH TCP 22` từ `::/0` theo chủ ý từ Tuần 1).
  2. `SSM documents should have the block public sharing setting enabled` — **CRITICAL / FAILED** (`Account 945380612572`).
  3. `EC2 instances should not have a public IPv4 address` — **HIGH / FAILED** trên `sechub-demo-ec2` (`i-0bc7bd287faee0fe0`).
  4. `Attached EBS volumes should be encrypted at-rest` — **MEDIUM / FAILED** trên `vol-0956c24b79238a08f`.
  5. `Ensure IAM password policy requires minimum password length of 14 or greater` — **MEDIUM / FAILED** *(dự kiến bị chặn do giới hạn IAM Learner Lab, sẽ kiểm chứng ở Tuần 3)*.
  6. `VPCs should be configured with an interface endpoint for Systems Manager` — **MEDIUM / FAILED** trên `vpc-0812455e91a008f17` và default VPC `vpc-0cde9bd6082d261f0`.

### c) Amazon GuardDuty & Xác minh tổng hợp Findings về Security Hub (`03-guardduty-findings.jpg`, `04-sechub-integrations.jpg`, `14-guardduty-in-sechub.jpg`)
- Bật **Amazon GuardDuty** tại `us-east-1` và chạy **Generate sample findings** (tạo 479 findings mẫu `Critical`, `High`, `Medium`).
- Xác nhận trong **Security Hub CSPM → Integrations**: **`GuardDuty` (AWS)** ở trạng thái **`Connected`**.
- Xác nhận trực tiếp trong **Security Hub CSPM → Findings** với bộ lọc **`Product name = GuardDuty`**: hiển thị **`20+` threat findings** từ GuardDuty (mức `HIGH`, `MEDIUM`) đã được chuẩn hóa và tổng hợp thành công về Security Hub.

### d) Hoàn thiện VPC, EC2 `t3.micro` & Giới hạn IAM của Amazon Inspector (`05-inspector-iam-limit.jpg`, `08-ec2-running.jpg`, `09-ec2-stopped.jpg`, `11-vpc-resource-map.jpg`, `13-ec2-security-labrole.jpg`)
- Bổ sung Public Subnet `sechub-public-subnet-1` (`subnet-0d71de53c31bcff94`, `10.0.1.0/24`, `us-east-1a`), Internet Gateway `sechub-igw` và route `0.0.0.0/0 → sechub-igw` trên `rtb-0eda16dd505849183` (xác minh qua `11-vpc-resource-map.jpg`).
- Khởi chạy EC2 **`sechub-demo-ec2`** (`i-0bc7bd287faee0fe0`, `t3.micro`, `8 GiB gp3`, `IMDSv2: Required`, gắn **`LabRole`/`LabInstanceProfile`** và `sechub-demo-sg`, xác minh qua `08-ec2-running.jpg` & `13-ec2-security-labrole.jpg`), sau đó **Stop instance (`Stopped`)** cuối buổi (`09-ec2-stopped.jpg`) và kiểm tra ngân sách Learner Lab hiển thị `Used $0 of $50` tại thời điểm kết thúc phiên (`10-lab-budget-end-w2.jpg`).
- **Giới hạn IAM Learner Lab ghi nhận thực tế đối với Amazon Inspector v2:** Khi truy cập trang `Activate Inspector` lúc `13:27 ngày 17/12/2026` (`05-inspector-iam-limit.jpg`), AWS Console báo lỗi thiếu quyền:
  > `Unable to determine account status due to insufficient permissions. Add the following permissions to this account: inspector2:BatchGetAccountStatus`
  - Nhóm tuân thủ quy định không vượt quyền IAM và ghi nhận đây là hạn chế chính thức của AWS Academy Learner Lab; phạm vi tổng hợp findings trong đồ án tập trung vào **AWS Config + Security Hub CSPM (FSBP/CIS) + Amazon GuardDuty**.

---

## 3. Minh chứng thực tế Tuần 2 (`evidence/week2/`)
Chi tiết đầy đủ trong [evidence/week2/README.md](../evidence/week2/README.md) (**14 ảnh minh chứng** thể hiện rõ Account ID `9453-8061-2572`, Region `us-east-1` và thời gian chụp).

---

## 4. Kế hoạch Tuần 3
1. **Xây dựng luồng cảnh báo tự động:** Tạo SNS Topic (xác nhận email) → tạo Security Hub Custom Action (`SendToSNS`) → tạo EventBridge Rule khớp ARN Custom Action trỏ về SNS → test kích hoạt trên finding thật và chụp ảnh email cảnh báo + CloudWatch Metrics của EventBridge/SNS.
2. **Khắc phục (Remediate) tối thiểu 10 findings:** Đóng SSH `::/0` trên `sechub-demo-sg`, xóa rule mặc định của Default Security Group, bật Block Public Access / HTTPS-only / Versioning cho `sechub-demo-945380612572`, bật SSM Block Public Sharing, bật Default EBS Encryption, bật VPC Flow Logs, xử lý workflow status cho sample findings GuardDuty...
3. **Ghi nhận đầy đủ các controls không thể sửa do giới hạn IAM Learner Lab** (IAM Password Policy, Root MFA, Inspector v2...) và chụp **Post-remediation Security Score** so sánh với baseline `36%` (`FSBP 39%`, `CIS 18%`).

---

## 5. Khai báo sử dụng công cụ AI
- **Công cụ đã dùng:** **Gemini (Google Antigravity)** hỗ trợ viết S3 Bucket Policy chuẩn cho AWS Config, phản biện kỹ thuật các lỗ hổng minh chứng Tuần 2 và rà soát trình bày báo cáo.
- **Phần nhóm tự thực hiện:** Trực tiếp thao tác trên AWS Academy Learner Lab (`Account 9453-8061-2572`, `us-east-1`), cấu hình AWS Config, Security Hub CSPM, GuardDuty, VPC/Subnet/IGW/EC2, kiểm chứng giới hạn IAM Inspector v2, chụp đủ 14 ảnh minh chứng thực tế và dừng EC2 cuối buổi.
