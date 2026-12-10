# BÁO CÁO TIẾN ĐỘ TUẦN 1

**Đề tài:** Aggregating Security Posture with AWS Security Hub  
**Nhóm chủ đề:** Security & Compliance  
**Môn học:** Cloud Computing – Đợt 2, HK1 2026–2027  
**Giảng viên hướng dẫn:** Huỳnh Xuân Phụng  
**Nhóm thực hiện:** Nhóm 2 thành viên — **Võ Công Danh** (`24110010`) và **Lâm Huy Bách** (`24110165`)  
**Môi trường triển khai:** AWS Academy Learner Lab — Account ID: `9453-8061-2572`, Region: `us-east-1` (US East - N. Virginia)  
**Thời gian báo cáo:** Tuần 1 (`04/12/2026` – `10/12/2026`)

---

## 1. Mục tiêu và phạm vi đồ án
Đồ án xây dựng hệ thống tập trung hóa quản trị tư thế bảo mật (Security Posture Management) trên AWS Learner Lab bằng **AWS Security Hub CSPM**:
1. Kích hoạt **AWS Security Hub** với các chuẩn **AWS Foundational Security Best Practices (FSBP)** và **CIS AWS Foundations Benchmark**.
2. Tổng hợp security findings từ **AWS Config**, **Amazon GuardDuty**, và **Amazon Inspector** về một màn hình trung tâm theo chuẩn **ASFF**.
3. Ghi nhận **Initial Security Score**, khắc phục (**remediate**) **ít nhất 10 findings**, đo lại **Post-remediation Security Score**, và ghi nhận các controls không thể khắc phục do giới hạn IAM của AWS Learner Lab.
4. Xây dựng luồng thông báo cảnh báo: **Security Hub Custom Action → Amazon EventBridge → Amazon SNS (Email)**.

**Phạm vi Tuần 1:** Nghiên cứu dịch vụ, thiết kế kiến trúc tổng thể 4 tuần, vẽ sơ đồ kiến trúc, khảo sát môi trường & `LabRole`, thiết lập hạ tầng nền tảng (VPC, Security Group, S3), gắn tags `Project` và `Owner`, kiểm soát chi phí ($0) và thu thập minh chứng thực tế.

---

## 2. Phân tích yêu cầu & Ràng buộc AWS Learner Lab
- **Region:** Chỉ dùng `us-east-1` (thống nhất xuyên suốt 4 tuần) hoặc `us-west-2`.
- **IAM:** Chỉ sử dụng `LabRole` và `LabInstanceProfile` có sẵn; không tạo IAM User/Role mới.
- **Tài nguyên & Chi phí:** EC2 từ `nano` đến `large` (tối đa 9 instances / 32 vCPU mỗi Region); EBS `gp2`/`gp3` ≤ 100 GB; gắn tags `Project` và `Owner`; dừng/xóa tài nguyên cuối mỗi buổi; báo cáo chi phí cuối kỳ.
- **Minh chứng & Trung thực:** Ảnh Console/CLI thể hiện rõ Account ID, Region, thời gian; không lộ credentials; khai báo rõ phần AI hỗ trợ.

---

## 3. Cơ sở lý thuyết
- **Cloud Security & CSPM:** Cloud Security bảo vệ dữ liệu, danh tính, mạng và workload trên đám mây. CSPM (*Cloud Security Posture Management*) giám sát liên tục cấu hình tài nguyên, phát hiện sai lệch (misconfigurations), xếp hạng rủi ro và theo dõi khắc phục.
- **AWS Shared Responsibility Model:** AWS chịu trách nhiệm bảo mật hạ tầng đám mây (*Security OF the Cloud*); khách hàng/sinh viên chịu trách nhiệm bảo mật cấu hình và dữ liệu trong phạm vi tài khoản được cấp (*Security IN the Cloud*).
- **Security Standard, Control, Finding, ASFF & Security Score:**
  - *Security Standard:* Bộ quy tắc kiểm tra chuẩn hóa (ví dụ **FSBP v1.0.0**, **CIS AWS Foundations Benchmark v1.2.0 / v1.4.0 / v3.0.0 / v5.0.0**).
  - *Security Control:* Một tiêu chí kiểm tra cụ thể (ví dụ chặn SSH `0.0.0.0/0` hoặc `::/0`).
  - *Security Finding:* Bản ghi kết quả kiểm tra/cảnh báo gắn với tài nguyên AWS kèm mức độ nghiêm trọng (`CRITICAL`, `HIGH`, `MEDIUM`, `LOW`, `INFORMATIONAL`) và trạng thái (`NEW`, `NOTIFIED`, `RESOLVED`, `SUPPRESSED`).
  - *ASFF (AWS Security Finding Format):* Định dạng JSON chuẩn hóa findings trong Security Hub từ nhiều nguồn (Config, GuardDuty, Inspector).
  - *Security Score:* Tỷ lệ phần trăm số controls đạt (`PASSED`) trên tổng số controls được bật và đánh giá (`PASSED + FAILED`).
- **Quy trình xử lý findings:** Phát hiện (Detect) → Tổng hợp ASFF (Aggregate) → Đánh giá/Ưu tiên (Triage) → Khắc phục hoặc ghi nhận giới hạn IAM (Remediate/Document) → Xác minh lại điểm số (Verify).

---

## 4. Nghiên cứu các dịch vụ AWS trong đồ án

| Dịch vụ | Vai trò & Nguyên lý hoạt động | Liên hệ & Lý do lựa chọn | Giới hạn Learner Lab có thể gặp |
|---|---|---|---|
| **AWS Security Hub (CSPM)** | Trung tâm gom findings dạng ASFF, đánh giá tài nguyên theo chuẩn FSBP/CIS, tính Security Score và hỗ trợ Custom Actions. | Trung tâm của toàn hệ thống; nhận dữ liệu từ Config, GuardDuty, Inspector và phát sự kiện Custom Action tới EventBridge. | Một số controls cấp Root Account, IAM Password Policy, Organizations không thể remediate do giới hạn quyền Learner Lab. |
| **AWS Config** | Ghi nhận lịch sử cấu hình tài nguyên (Configuration Recorder) vào S3 Delivery Bucket và đánh giá tuân thủ. | **Điều kiện bắt buộc** để Security Hub CSPM chấm điểm controls của FSBP & CIS (đã xác minh trực tiếp trên Console). | Tính phí theo số lượng Configuration Items (CI); cần dùng `LabRole` có sẵn. |
| **Amazon GuardDuty** | Phát hiện mối đe dọa (Threat Detection) dựa trên CloudTrail, VPC Flow Logs, DNS logs bằng học máy (không cần agent). | Bổ sung lớp phát hiện tấn công thời gian thực; tự động đẩy findings ASFF về Security Hub. | Môi trường lab ít lưu lượng thật nên dùng *Generate sample findings* để kiểm thử. |
| **Amazon Inspector** | Quét lỗ hổng phần mềm (CVE) và lộ lọt mạng trên EC2 thông qua SSM Agent. | Hoàn thiện lớp bảo mật tầng OS/ứng dụng; tự động đẩy CVE findings về Security Hub. | Cần EC2 đang `Running` có gắn `LabInstanceProfile` (`AmazonSSMManagedInstanceCore`); cần Stop cuối buổi để tiết kiệm chi phí. |
| **Amazon EventBridge** | Event bus serverless định tuyến sự kiện theo Event Pattern. | Lắng nghe sự kiện `Security Hub Findings - Custom Action` theo ARN của Custom Action và chuyển tiếp sang SNS. | Cần đảm bảo Resource-based policy của SNS Topic cho phép `events.amazonaws.com` gọi `sns:Publish`. |
| **Amazon SNS** | Dịch vụ Publish/Subscribe gửi thông báo cảnh báo tức thời qua Email. | Đầu ra cuối của luồng Custom Action giúp quản trị viên nhận email chi tiết finding. | Chủ yếu dùng giao thức Email (SMS có thể bị hạn chế sandbox). |
| **CloudWatch & Foundation (VPC, IAM `LabRole`, S3)** | CloudWatch giám sát metrics EventBridge/SNS & VPC Flow Logs (Tuần 3); VPC cô lập tài nguyên test; `LabRole` cấp quyền hợp lệ; S3 lưu Config & test compliance. | Đáp ứng đúng chuẩn kiến trúc AWS và ràng buộc không tạo IAM Role/User mới của Learner Lab. | Không dùng NAT Gateway để giữ chi phí nền tảng = `$0`. |

---

## 5. Thiết kế kiến trúc tổng thể & Sơ đồ kiến trúc
- **Phân lớp chuẩn kỹ thuật AWS:**
  - *Cấp Account (Global):* IAM (`LabRole`, `LabInstanceProfile`) đặt ngoài Region và VPC.
  - *Cấp Region (`us-east-1`, nằm NGOÀI VPC):* Security Hub CSPM (FSBP + CIS), AWS Config, GuardDuty, Inspector, EventBridge, SNS, CloudWatch, S3.
  - *Bên trong VPC (`sechub-vpc`, `10.0.0.0/16`):* 1 Public Subnet (`10.0.1.0/24`), Security Group `sechub-demo-sg`, và EC2 `t3.micro` (chỉ chạy khi kiểm thử ở Tuần 2–3).
- **File sơ đồ nguồn:** `diagrams/architecture_4weeks.drawio` *(đã chuẩn hóa phân lớp Global / Region / VPC trên Draw.io và xuất PNG)*.
- ![Kiến trúc tổng thể dự kiến 4 tuần](../diagrams/architecture_4weeks.png)  
  **Hình 1.** *Kiến trúc tổng thể dự kiến (4 tuần) của hệ thống tổng hợp tư thế bảo mật với AWS Security Hub trên AWS Learner Lab.*

---

## 6. Hạ tầng nền tảng & Tagging đã triển khai (Week 1)
- **Quy ước Tags bắt buộc:** `Project = SecurityHubPosture` | `Owner = 24110010-24110165`.

| STT | Dịch vụ | Tên / ID tài nguyên | Region | Cấu hình chính | Tags | Chi phí Week 1 |
|---|---|---|---|---|---|---|
| 1 | IAM | `LabRole` (`arn:aws:iam::945380612572:role/LabRole`) & `LabInstanceProfile` | Global | Role có sẵn của Learner Lab (7 policies, gồm `AmazonSSMManagedInstanceCore`) | Mặc định Lab | $0 |
| 2 | VPC | `sechub-vpc` (`vpc-0812455e91a008f17`) | `us-east-1` | CIDR `10.0.0.0/16`, 1 Public Subnet, IGW, Main RT `rtb-0eda16dd505849183`, **không NAT Gateway** | `Project`, `Owner`, `Name` | $0 |
| 3 | Security Group | `sechub-demo-sg` (`sg-087a3dd5560f7da37`) | `us-east-1` | Thuộc `vpc-0812455e91a008f17`; Inbound rule cố ý mở `SSH TCP 22` từ `::/0` để test Week 2 | `Project`, `Owner` | $0 |
| 4 | Amazon S3 | `sechub-config-945380612572` | `us-east-1` | General purpose, **bật đủ 4 tùy chọn Block Public Access** (lưu AWS Config ở Week 2) | `Project`, `Owner` | $0 |
| 5 | Amazon S3 | `sechub-demo-945380612572` | `us-east-1` | General purpose, cố ý **tắt Block Public Access** để tạo finding S3 ở Week 2 (trống, không chứa dữ liệu nhạy cảm) | `Project`, `Owner` | $0 |

---

## 7. Minh chứng thực tế Week 1 (Thư mục `evidence/week1/`)

| Hình | File minh chứng | Thời gian (UTC+07:00) | Account ID / Region | Kết quả xác minh |
|---|---|---|---|---|
| **Hình 2** | `evidence/week1/01-lab-status.jpg` | `10/12/2026 21:58` | AWS Academy Learner Lab | Chấm xanh **AWS**, Budget **`Used $0 of $50`**, không lộ credentials |
| **Hình 3** | `evidence/week1/02-iam-labrole.png` | Phiên `10/12/2026` *(Created 20:41)* | `9453-8061-2572` / IAM `Global` | Xác nhận `LabRole` & `LabInstanceProfile` có sẵn, 7 policies |
| **Hình 4** | `evidence/week1/03-securityhub-survey.png` | `10/12/2026 20:57` | `9453-8061-2572` / `us-east-1` | Khảo sát trang Security Hub v2 trước khi kích hoạt |
| **Hình 5** | `evidence/week1/04-cspm-before-enable.png` | `10/12/2026 20:59` | `9453-8061-2572` / `us-east-1` | Xác nhận yêu cầu bật AWS Config & standards **FSBP v1.0.0**, **CIS v1.2.0 / v1.4.0 / v3.0.0 / v5.0.0** |
| **Hình 6** | `evidence/week1/05-vpc-and-tags.jpg` | `10/12/2026 21:29` | `9453-8061-2572` / `us-east-1` | `sechub-vpc` (`vpc-0812455e91a008f17`, `Available`) + tab **Tags** (`Project`, `Owner`) |
| **Hình 7** | `evidence/week1/06-security-group.jpg` | `10/12/2026 21:34` | `9453-8061-2572` / `us-east-1` | `sechub-demo-sg` (`sg-087a3dd5560f7da37`) thuộc `sechub-vpc`, Inbound `SSH 22` từ `::/0` |
| **Hình 8** | `evidence/week1/07-s3-buckets.jpg` | `10/12/2026 21:40` | `9453-8061-2572` / `us-east-1` | 2 S3 Buckets (`sechub-config-945380612572` & `sechub-demo-945380612572`) tại `us-east-1` |

---

## 8. Ghi nhận hạn chế của AWS Learner Lab (Week 1)
- **Lỗi thực tế đã gặp:** Tại trang chi tiết `vpc-0812455e91a008f17` (Hình 6, lúc 21:29 ngày 10/12/2026), mục *Route 53 Resolver DNS Firewall rule groups* hiển thị `Failed to load rule groups` do giới hạn quyền IAM của `LabRole`/`voclabs`. Lỗi này không ảnh hưởng đến kiến trúc Security Hub của đồ án.
- Các controls không thể khắc phục khi chấm điểm FSBP/CIS (Root MFA, IAM Password Policy, Organizations...) sẽ tiếp tục được ghi nhận chi tiết ở Tuần 2–3.

---

## 9. Kế hoạch triển khai các tuần tiếp theo
- **Tuần 2:** Bật AWS Config Recorder (`LabRole` + `sechub-config-945380612572`), bật GuardDuty (+ *Generate sample findings*), khởi chạy EC2 `t3.micro` (`LabInstanceProfile`) & bật Inspector, bật Security Hub CSPM (FSBP v1.0.0 + CIS) và ghi nhận **Initial Security Score**.
- **Tuần 3:** Xây dựng **Custom Action → EventBridge Rule → SNS Topic (Email)**, giám sát CloudWatch Metrics, khắc phục **≥ 10 findings**, ghi nhận đầy đủ controls bị Learner Lab giới hạn.
- **Tuần 4:** Ghi nhận **Post-remediation Security Score**, kiểm thử tổng thể, tổng kết chi phí & cleanup toàn bộ tài nguyên, hoàn thiện báo cáo cuối kỳ, Git repo và video demo ≤ 10 phút.

---

## 10. Weekly Worklog (Tuần 1)

| Thành viên | Vai trò | Công việc thực hiện | Số giờ |
|---|---|---|---:|
| **Lâm Huy Bách** (`24110165`) | AWS Foundation & Evidence | 1. Nghiên cứu yêu cầu đề tài, dịch vụ AWS & khảo sát Learner Lab / `LabRole` | 2.0 |
| **Lâm Huy Bách** (`24110165`) | AWS Foundation & Evidence | 2. Khảo sát Security Hub CSPM (FSBP/CIS) và xác minh điều kiện bật AWS Config | 1.5 |
| **Lâm Huy Bách** (`24110165`) | AWS Foundation & Evidence | 3. Triển khai hạ tầng nền tảng (VPC `sechub-vpc`, SG `sechub-demo-sg`, 2 S3 buckets, gắn Tags `Project`/`Owner`) | 2.5 |
| **Lâm Huy Bách** (`24110165`) | AWS Foundation & Evidence | 4. Thu thập 7 ảnh minh chứng (`evidence/week1/`), soạn khung nội dung `reports/week01.md` & khởi tạo Git repo | 2.0 |
| **Tổng (Lâm Huy Bách)** | | | **8.0** |
| **Võ Công Danh** (`24110010`) | Architecture, Diagram & Report | 1. Nghiên cứu kiến trúc bảo mật AWS (CSPM, ASFF, FSBP/CIS) & phân tích ràng buộc Learner Lab | 2.0 |
| **Võ Công Danh** (`24110010`) | Architecture, Diagram & Report | 2. Thiết kế, chuẩn hóa phân lớp Global/Region/VPC và hoàn thiện sơ đồ kiến trúc 4 tuần (`architecture_4weeks.drawio` → `.png`) | 2.5 |
| **Võ Công Danh** (`24110010`) | Architecture, Diagram & Report | 3. Biên tập, dàn trang báo cáo Tuần 1 (`week01.docx`, `week01.pdf`), chèn sơ đồ và 7 ảnh minh chứng | 2.5 |
| **Võ Công Danh** (`24110010`) | Architecture, Diagram & Report | 4. Rà soát đối chiếu Rubric Tuần 1, đồng bộ nhánh Git và kiểm tra nhất quán tài liệu nộp bài | 1.0 |
| **Tổng (Võ Công Danh)** | | | **8.0** |

---

## 11. Khai báo sử dụng công cụ AI
- **Công cụ sử dụng:** Trợ lý AI (Antigravity / LLM) hỗ trợ hệ thống hóa tài liệu AWS chính thức, kiểm tra lỗi cấu hình, tạo file khung sơ đồ `diagrams/architecture_4weeks.drawio` và định dạng báo cáo Week 1.
- **Phần sinh viên tự thực hiện:** Trực tiếp thao tác trên AWS Academy Learner Lab (`Account 9453-8061-2572`, `us-east-1`), thiết lập VPC/SG/S3/Tags, chụp 7 ảnh minh chứng thực tế, hoàn thiện sơ đồ trên Draw.io và nắm vững toàn bộ cấu hình để bảo vệ vấn đáp.

---

## 12. Tài liệu tham khảo chính thức từ AWS
1. AWS Security Hub User Guide — https://docs.aws.amazon.com/securityhub/latest/userguide/what-is-securityhub.html
2. AWS Security Hub Prerequisites & AWS Config — https://docs.aws.amazon.com/securityhub/latest/userguide/securityhub-setup-prereqs.html
3. AWS Security Hub Integrations & ASFF — https://docs.aws.amazon.com/securityhub/latest/userguide/securityhub-internal-providers.html
4. AWS Security Hub Custom Actions & EventBridge — https://docs.aws.amazon.com/securityhub/latest/userguide/securityhub-cwe-custom-actions.html
5. Amazon GuardDuty User Guide — https://docs.aws.amazon.com/guardduty/latest/ug/what-is-guardduty.html
6. Amazon Inspector User Guide — https://docs.aws.amazon.com/inspector/latest/user/what-is-inspector.html
7. Amazon SNS Developer Guide — https://docs.aws.amazon.com/sns/latest/dg/welcome.html
8. AWS Architecture Icons — https://aws.amazon.com/architecture/icons/
