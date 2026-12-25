# BÁO CÁO TIẾN ĐỘ TUẦN 3

**Đề tài:** Aggregating Security Posture with AWS Security Hub  
**Nhóm chủ đề:** Security & Compliance  
**Môn học:** Cloud Computing – Đợt 2, HK1 2026–2027  
**Giảng viên hướng dẫn:** Huỳnh Xuân Phụng  
**Nhóm thực hiện:** Võ Công Danh (`24110010`) và Lâm Huy Bách (`24110165`)  
**Môi trường triển khai:** AWS Academy Learner Lab — Account ID: `9453-8061-2572`, Region: `us-east-1` (US East - N. Virginia)  
**Thời gian báo cáo:** Tuần 3 (`19/12/2026` – `25/12/2026`)

---

## 1. Mục tiêu Tuần 3
- Thiết lập luồng cảnh báo tự động: **Security Hub Custom Action (`SendToSNS`) → Amazon EventBridge → Amazon SNS (Email)** kèm kiểm thử gửi email thành công và kiểm tra **CloudWatch Metrics**.
- Thực hiện khắc phục (Remediation) đúng **10 security controls** đã cam kết từ Tuần 2 (`EC2.19`, `SSM.4`, `EC2.2`, `EC2.7`, `EC2.6`, `S3.1`, `S3.8`, `S3.5`, `S3.14`, `EC2.9`) kèm minh chứng Before/After và lưu các file cấu hình JSON vào `configs/`.
- Thực hiện triage GuardDuty findings trong Security Hub và kiểm chứng thực tế giới hạn phân quyền IAM Learner Lab (`IAM.7`).
- Đo lại **Post-remediation Security Score**, phân tích trung thực sự thay đổi so với baseline Tuần 2 (`36%`), **Stop EC2** và `End Lab` kiểm soát ngân sách.

---

## 2. Luồng cảnh báo tự động (Custom Action → EventBridge → SNS Email) & Triage GuardDuty

1. **Amazon SNS (`02-sns-confirmed.jpg`):** Tạo Standard Topic **`sechub-alerts`** tại `us-east-1`, đăng ký Email Subscription tới `24110165@student.hcmute.edu.vn` và xác nhận trạng thái **`Confirmed`**.
2. **Security Hub Custom Action (`03-custom-action.jpg`):** Tạo Custom Action **`Send to SNS`** (`ID: SendToSNS`), ARN: `arn:aws:securityhub:us-east-1:945380612572:action/custom/SendToSNS`.
3. **Amazon EventBridge Rule (`04-eventbridge-rule.jpg`, `configs/eventbridge-custom-action-pattern.json`):**
   - Tạo Rule **`sechub-custom-action-to-sns`** (`Status: Enabled`, Event bus `default`, gắn tags `Project=SecurityHubPosture`, `Owner=24110010-24110165`) với Event pattern khớp `source: aws.securityhub`, `detail-type: Security Hub Findings - Custom Action` và đúng ARN `SendToSNS`, trỏ về Target SNS `sechub-alerts`.
   - *Xử lý giới hạn IAM Learner Lab:* Khi để mặc định *"Use execution role (Create default role)"*, Learner Lab chặn `iam:CreateRole`. Nhóm tắt tùy chọn Execution role để EventBridge sử dụng **resource-based policy** gắn trực tiếp vào SNS Topic — không vượt quyền IAM và hoạt động ổn định.
4. **Kiểm thử cảnh báo, Triage GuardDuty & CloudWatch Metrics (`05-triage-guardduty.jpg`, `06-sns-email-alert.jpg`, `18-eventbridge-monitoring.jpg`):**
   - Lọc findings `Product name = GuardDuty` trong Security Hub CSPM, chọn finding `HIGH` (`A Kubernetes API commonly used in Impact tactics invoked from a Tor exit node IP address.`), kích hoạt **Actions → `Send to SNS`** và chuyển Workflow status sang **`NOTIFIED`**.
   - Hộp thư `24110165@student.hcmute.edu.vn` nhận thành công email **`AWS Notification Message`** lúc `23:48` chứa đầy đủ payload JSON chuẩn ASFF.
   - Tab **Monitoring (CloudWatch Metrics)** của EventBridge Rule xác nhận: **`MatchedEvents = 1`**, **`Invocations = 1`**, **`TriggeredRules = 1`**, **`FailedInvocations = 0`**.

---

## 3. Kết quả khắc phục (Remediation) 10 Security Controls

| STT | Control | Mức độ | Trạng thái Before (Tuần 2) | Hành động Remediation thực tế (Tuần 3) | Minh chứng & Trạng thái đánh giá trên Security Hub (00:35–00:39 25/12) |
|---:|---|---|---|---|---|
| 1 | `EC2.19` | CRITICAL/HIGH | `sechub-demo-sg` (`sg-087a3dd5560f7da37`) mở `SSH TCP 22 ::/0` (`07-finding-sg-ssh.jpg` W2) | Xóa Inbound rule `SSH TCP 22 ::/0` trên `sechub-demo-sg` (còn 0 Inbound rules) | `07-remediate-ec2-19-sg.jpg` — Cấu hình đã sửa xong; chờ chu kỳ periodic rollup cập nhật từ `Failed` sang `Passed` |
| 2 | `SSM.4` | CRITICAL | Chưa bật *Block public sharing* cho SSM Documents | Bật **`Block public sharing setting: On`** trong Systems Manager → Documents → Preferences | `11-remediate-ssm-4.jpg`, `17-control-ssm4-passed.jpg` — Đã chuyển **`PASSED`** (`0 of 1` failed) |
| 3 | `EC2.2` | HIGH | Cả 2 Default SG (`sechub-vpc` & default VPC) còn rules mặc định | Xóa sạch Inbound & Outbound rules về **`0 Permission entries`** trên cả 2 Default SG | `08-remediate-ec2-2-default-sg.jpg` — Cấu hình đã sửa xong; chờ chu kỳ đánh giá lại |
| 4 | `EC2.7` | MEDIUM | EBS default encryption chưa bật tại `us-east-1` | Bật **`Always encrypt new EBS volumes: Enabled`** (KMS `aws/ebs`) trong EC2 Settings | `09-remediate-ec2-7-ebs.jpg` — Cấu hình đã sửa xong; chờ chu kỳ đánh giá lại |
| 5 | `EC2.6` | MEDIUM | Cả 2 VPC chưa có Flow Logs | Tạo `sechub-vpc-flowlog` (`fl-0b38a1bc8c53a9ef8`) và `default-vpc-flowlog` (`fl-052a0c8051eebb461`) filter `All` đẩy về S3 `sechub-config-945380612572` (né `iam:CreateRole`) | `10-remediate-ec2-6-flowlog-sechub.jpg`, `10b-remediate-ec2-6-flowlog-default.jpg` — Đã bật đủ 2/2 VPC; chờ chu kỳ đánh giá lại |
| 6 | `S3.1` | MEDIUM | Chưa bật Account-level Block Public Access | Bật **`Block Public Access settings for this account: On`** (đủ cả 4 tùy chọn) | `12-remediate-s3-1-account-bpa.jpg` — Đã bật; chờ chu kỳ đánh giá lại |
| 7 | `S3.8` | HIGH | Kiểm chứng lại `sechub-demo-945380612572` | Kiểm chứng thực tế `Block all public access: On` trên cả 2 bucket (`sechub-demo` & `sechub-config`) | `01-s3-demo-before.jpg` — **`PASSED`** (`0 matches` trong bộ lọc `FAILED`) |
| 8 | `S3.5` | MEDIUM | Cả 2 buckets chưa có policy chặn non-SSL | Gắn statement `AllowSSLRequestsOnly` (`Deny` khi `aws:SecureTransport = false`) cho cả `sechub-demo` và `sechub-config` (giữ nguyên Config/FlowLogs policy) | `13-remediate-s3-5-demo-ssl.jpg`, `13c-remediate-s3-5-config-ssl.jpg`, `configs/s3-*.json` — Đã áp dụng cả 2/2 bucket; chờ chu kỳ đánh giá lại |
| 9 | `S3.14` | MEDIUM | Cả 2 buckets chưa bật Versioning | Bật **`Bucket Versioning: Enabled`** trên cả `sechub-demo-945380612572` và `sechub-config-945380612572` | `13b-remediate-s3-14-demo-versioning.jpg`, `13d-remediate-s3-14-config-versioning.jpg` — **`PASSED`** (`0 matches` trong `FAILED`) |
| 10 | `EC2.9` | HIGH | `sechub-demo-ec2` có Public IPv4 khi chạy | Tắt **`Auto-assign public IPv4 address: No`** trên `sechub-public-subnet-1` (`subnet-0d71de53c31bcff94`) và **Stop EC2** `sechub-demo-ec2` (giải phóng Public IPv4) | `15-ec2-stopped-w3.jpg`, `19-subnet-no-public-ip.jpg` — **`PASSED`** (`0 matches` trong `FAILED`) |

---

## 4. Kiểm chứng giới hạn IAM Learner Lab & So sánh Security Score (Before vs. After)

### a) Giới hạn IAM Learner Lab đã kiểm chứng thực tế (`14-iam-7-lab-limit.jpg`)
- **Amazon Inspector v2 (Tuần 2):** Bị chặn `inspector2:BatchGetAccountStatus`.
- **`IAM.7` — Account Password Policy (Tuần 3):** Khi thử cập nhật *Minimum password length = 14* tại **IAM → Account settings → Password policy**, AWS trả lỗi:
  > `User: arn:aws:sts::945380612572:assumed-role/voclabs/... is not authorized to perform: iam:UpdateAccountPasswordPolicy on resource: *`
- **EventBridge Execution Role (Tuần 3):** Bị chặn `iam:CreateRole`; khắc phục hợp lệ bằng resource-based policy trên SNS Topic.
- **Bài học xử lý giới hạn IAM trên Learner Lab:**
  - *EventBridge → SNS:* Không dùng Execution role mặc định (`iam:CreateRole` bị chặn), chuyển sang resource-based policy trên SNS Topic (`sechub-alerts`) để EventBridge publish hợp lệ.
  - *VPC Flow Logs (`EC2.6`):* Chọn đích lưu trữ là S3 bucket thay vì CloudWatch Logs để tránh yêu cầu tạo IAM role mới.
  - *Account Password Policy (`IAM.7`):* Bị chặn `iam:UpdateAccountPasswordPolicy`, ghi nhận giới hạn môi trường Lab thay vì cố vượt quyền. Xem chi tiết các file cấu hình JSON tại [configs/README.md](../configs/README.md).

### b) So sánh Security Score (Before Tuần 2 vs. After Tuần 3)

| Chỉ số | Before (Tuần 2 — 17/12 23:47) | After (Tuần 3 — 25/12 00:29) | Biến động |
|---|---:|---:|---:|
| **Tổng Security Score (AWS)** | **`36%`** (`18 Passed / 32 Failed`, 50 controls) | **`83%`** (`320 Passed / 56 Failed`, 376 controls) | **`+47%`** |
| **FSBP v1.0.0** | **`39%`** (`18 Passed / 28 Failed`) | **`87%`** (`319 Passed / 39 Failed`) | **`+48%`** |
| **CIS AWS Foundations Benchmark v1.4.0** | **`18%`** (`2 Passed / 9 Failed`) | **`22%`** (`8 Passed / 25 Failed`) | **`+4%`** |

- **Phân tích kỹ thuật trung thực:** Mức tăng từ `36%` lên `83%` đến từ **2 nguyên nhân đồng thời**:
  1. Các controls nhóm đã khắc phục (`SSM.4`, `EC2.9`, `S3.8`, `S3.14` đã chuyển `Passed` ngay trong phiên; 6 controls còn lại dựa trên AWS Config periodic evaluation như `EC2.19`, `EC2.2`, `EC2.7`, `EC2.6`, `S3.1`, `S3.5` đã sửa xong cấu hình thực tế và đang chờ chu kỳ đồng bộ định kỳ của Security Hub — sẽ kiểm chứng lại ở đầu Tuần 4).
  2. Tổng số controls hoàn tất đánh giá tăng từ `50` (Tuần 2, vài giờ sau khi bật Security Hub) lên `376` (Tuần 3, sau 7 ngày hệ thống quét đủ toàn bộ periodic controls của FSBP & CIS).
- **Quản lý chi phí & dừng tài nguyên (`15-ec2-stopped-w3.jpg`, `20-lab-budget-end-w3.jpg`):** Đã **Stop EC2 `sechub-demo-ec2`** và `End Lab` an toàn; ngân sách Learner Lab hiển thị **`Used $0.3 of $50`** lúc `00:41 ngày 25/12/2026`.

---

## 5. Kế hoạch Tuần 4 (Hoàn thiện, Tổng kết & Chuẩn bị Vấn đáp)
1. **Xác nhận cuối cùng 6 controls periodic:** Mở lại Security Hub CSPM đầu Tuần 4 để chụp xác nhận `EC2.19`, `EC2.2`, `EC2.7`, `EC2.6`, `S3.1`, `S3.5` đã đồng bộ sang `Passed` và ghi nhận **Final Security Score**.
2. **Kiểm tra tổng thể chi phí & dọn dẹp an toàn:** Đảm bảo không phát sinh chi phí ngoài kiểm soát (Stop EC2, không NAT Gateway, duy trì budget gần `$0`).
3. **Hoàn thiện báo cáo tổng kết (`reports/week04.md` / Final Report) & Slide thuyết trình:** Tổng hợp kiến trúc, bảng Before/After toàn đồ án, bảng giới hạn IAM Learner Lab và phân công kịch bản trả lời vấn đáp giữa 2 thành viên.

---

## 6. Nhật ký làm việc Tuần 3 (Weekly Worklog — 8.0 giờ / thành viên)

| Thành viên | Vai trò | Công việc đã làm | Số giờ |
|---|---|---|---:|
| **Lâm Huy Bách** (`24110165`) | Dựng cảnh báo SNS/EventBridge, Remediation 10 controls & minh chứng | 1. Tạo SNS Topic `sechub-alerts` (confirm email), Security Hub Custom Action `SendToSNS`, EventBridge Rule `sechub-custom-action-to-sns` (xử lý lỗi `iam:CreateRole` bằng resource-based policy) và kiểm thử nhận email ASFF + CloudWatch Metrics (2.0h, 24/12)<br>2. Thực hiện remediation nhóm EC2/VPC: `EC2.19`, `EC2.2` (2 Default SG), `EC2.7` (EBS encryption), `EC2.6` (Flow Logs 2 VPC về S3), `EC2.9` (tắt auto-assign Public IPv4 + Stop EC2) (2.5h, 24–25/12)<br>3. Thực hiện remediation nhóm SSM/S3 & kiểm chứng IAM: `SSM.4`, `S3.1`, `S3.8`, `S3.5` (SSL policy 2 buckets), `S3.14` (Versioning 2 buckets), test lỗi `IAM.7` (`iam:UpdateAccountPasswordPolicy`) và Triage GuardDuty (2.0h, 25/12)<br>4. Chụp & sắp xếp 24 ảnh minh chứng `evidence/week3/`, lưu 3 file cấu hình vào `configs/`, đo After Score (`83%`), End Lab (`$0.3/$50`) và push GitHub (1.5h, 25/12) | **8.0** |
| **Võ Công Danh** (`24110010`) | Thiết kế policy JSON, phân tích Before/After & hoàn thiện báo cáo Tuần 3 | 1. Soạn cấu hình JSON cho EventBridge Event Pattern (`SendToSNS`) và S3 SSL-only Bucket Policies (`sechub-demo` & `sechub-config`) đảm bảo giữ nguyên quyền AWS Config & Flow Logs (2.0h, 23–24/12)<br>2. Đối chiếu kết quả đánh giá 10 controls trên Security Hub (`SSM.4`, `EC2.9`, `S3.8`, `S3.14` đã `Passed` vs. 6 controls chờ periodic rollup) và phân tích kỹ thuật sự thay đổi điểm `36% (18/50)` → `83% (320/376)` (2.5h, 25/12)<br>3. Rà soát toàn bộ 24 ảnh trong `evidence/week3/`, biên tập `evidence/week3/README.md`, `reports/week03.md` và cập nhật `README.md` (2.0h, 25/12)<br>4. Đồng bộ `WORKLOG.md` Tuần 3 (8.0h/thành viên), kiểm tra điều kiện nộp bài Markdown theo Rubric và commit cập nhật lên GitHub (1.5h, 25/12) | **8.0** |

---

## 7. Khai báo sử dụng công cụ AI
- **Công cụ & model đã dùng:** **Gemini (Google Antigravity)**.
- **Mục đích sử dụng:** Hỗ trợ xử lý lỗi `iam:CreateRole` khi tạo EventBridge Rule trên Learner Lab (chuyển sang resource-based policy cho SNS), hỗ trợ ghép JSON `AllowSSLRequestsOnly` vào S3 Bucket Policy của `sechub-config-945380612572`, rà soát thiếu sót minh chứng (`EC2.9` Subnet, EventBridge Monitoring, kiểm chứng `Controls` tab) và biên tập báo cáo Markdown.
- **Phần nhóm tự thực hiện & kiểm tra:** Tự thao tác trực tiếp toàn bộ trên AWS Academy Learner Lab (`Account 9453-8061-2572`, `us-east-1`), tự cấu hình SNS/Custom Action/EventBridge, tự khắc phục 10 controls, tự kiểm thử email cảnh báo và lỗi `IAM.7`, tự chụp 24 ảnh minh chứng thực tế, Stop EC2 & End Lab (`$0.3/$50`) và kiểm tra toàn bộ số liệu trong báo cáo.
