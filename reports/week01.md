# BÁO CÁO TIẾN ĐỘ TUẦN 1

**Đề tài:** Aggregating Security Posture with AWS Security Hub  
**Nhóm chủ đề:** Security & Compliance  
**Môn học:** Cloud Computing – Đợt 2, HK1 2026–2027  
**Giảng viên hướng dẫn:** Huỳnh Xuân Phụng  
**Nhóm thực hiện:** Võ Công Danh (`24110010`) và Lâm Huy Bách (`24110165`)  
**Môi trường triển khai:** AWS Academy Learner Lab — Account ID: `9453-8061-2572`, Region: `us-east-1` (US East - N. Virginia)  
**Thời gian báo cáo:** Tuần 1 (`04/12/2026` – `10/12/2026`)

---

## 1. Mục tiêu và phạm vi đồ án
Mục tiêu của đồ án là dùng **AWS Security Hub CSPM** trên AWS Learner Lab để gom và theo dõi tình trạng bảo mật của tài khoản AWS tại một chỗ duy nhất:
1. Bật **AWS Security Hub** cùng hai bộ chuẩn kiểm tra là **AWS Foundational Security Best Practices (FSBP)** và **CIS AWS Foundations Benchmark**.
2. Gom các cảnh báo bảo mật (findings) từ **AWS Config**, **Amazon GuardDuty** và **Amazon Inspector** về Security Hub theo định dạng chung **ASFF**.
3. Ghi lại điểm bảo mật ban đầu (**Initial Security Score**), tự sửa (**remediate**) ít nhất **10 findings**, đo lại điểm sau khi sửa (**Post-remediation Security Score**) và ghi chú lại những mục không sửa được do giới hạn quyền IAM của Learner Lab.
4. Làm luồng gửi cảnh báo qua email: **Security Hub Custom Action → Amazon EventBridge → Amazon SNS (Email)**.

**Công việc nhóm làm trong Tuần 1:** Tìm hiểu các dịch vụ AWS liên quan, lên kiến trúc dự kiến cho 4 tuần, vẽ sơ đồ kiến trúc, kiểm tra tài khoản Learner Lab & `LabRole`, tạo sẵn hạ tầng cơ bản (VPC, Security Group, 2 S3 buckets), gắn tag `Project` và `Owner`, kiểm tra ngân sách Learner Lab hiển thị `Used $0 of $50` tại thời điểm kết thúc buổi và chụp 7 ảnh minh chứng thực tế.

---

## 2. Yêu cầu và giới hạn của AWS Learner Lab
- **Region:** Chỉ làm trên `us-east-1` (dùng thống nhất cả 4 tuần) hoặc `us-west-2`.
- **IAM:** Không được tự tạo IAM User, Group hay Role mới; chỉ dùng `LabRole` và `LabInstanceProfile` có sẵn.
- **Tài nguyên & Chi phí:** Nếu tạo EC2 chỉ dùng loại từ `nano` tới `large` (tối đa 9 máy / 32 vCPU mỗi Region), ổ EBS `gp2`/`gp3` ≤ 100 GB; gắn tag `Project` và `Owner` cho tài nguyên; nhớ tắt/xóa máy cuối mỗi buổi làm để không bị hết tiền Lab.
- **Minh chứng:** Ảnh chụp màn hình phải thấy rõ Account ID, Region và giờ chụp; không cắt ghép, không để lộ key/mật khẩu lên Git; ghi rõ phần nào có dùng AI hỗ trợ.

---

## 3. Cơ sở lý thuyết ngắn gọn
- **Cloud Security & CSPM:** Bảo mật trên cloud là bảo vệ dữ liệu, tài khoản, mạng và máy chủ chạy trên đám mây. CSPM (*Cloud Security Posture Management*) giúp quét liên tục cấu hình tài nguyên để phát hiện sớm các lỗi cấu hình sai (ví dụ mở port SSH ra toàn internet hoặc để bucket S3 công khai).
- **Mô hình trách nhiệm chung (AWS Shared Responsibility Model):** AWS lo bảo mật phần hạ tầng vật lý và dịch vụ nền (*Security OF the Cloud*), còn sinh viên/người dùng tự chịu trách nhiệm bảo mật cấu hình và dữ liệu trong tài khoản của mình (*Security IN the Cloud*).
- **Một vài khái niệm chính trong Security Hub:**
  - *Security Standard:* Bộ tiêu chuẩn kiểm tra có sẵn (nhóm dự kiến dùng **FSBP v1.0.0** và **CIS AWS Foundations Benchmark**).
  - *Security Control:* Từng tiêu chí kiểm tra nhỏ trong bộ chuẩn (ví dụ kiểm tra Security Group có mở port 22 ra `0.0.0.0/0` hay `::/0` không).
  - *Security Finding:* Cảnh báo trả về khi kiểm tra tài nguyên, có mức độ (`CRITICAL`, `HIGH`, `MEDIUM`, `LOW`, `INFORMATIONAL`) và trạng thái (`NEW`, `NOTIFIED`, `RESOLVED`, `SUPPRESSED`).
  - *ASFF (AWS Security Finding Format):* Định dạng JSON chung để Security Hub đọc được findings từ nhiều dịch vụ khác nhau (Config, GuardDuty, Inspector).
  - *Security Score:* Tỷ lệ phần trăm số control đạt (`PASSED`) trên tổng số control được tính điểm (`PASSED + FAILED + UNKNOWN`; không tính các control `NO DATA`, `NOT AVAILABLE` hoặc bị tắt).
- **Quy trình xử lý:** Quét phát hiện (Detect) → Gom về Security Hub (Aggregate) → Xem mức độ ưu tiên (Triage) → Sửa lỗi hoặc ghi chú nếu Lab chặn quyền (Remediate/Document) → Kiểm tra lại điểm số (Verify).

---

## 4. Tìm hiểu các dịch vụ AWS dùng trong đồ án

| Dịch vụ | Công dụng chính | Lý do nhóm chọn dùng | Lưu ý / Giới hạn trong Learner Lab |
|---|---|---|---|
| **AWS Security Hub (CSPM)** | Gom findings dạng ASFF về một chỗ, chấm điểm theo chuẩn FSBP/CIS và cho phép tạo Custom Action. | Là dịch vụ trung tâm của đề tài; nhận dữ liệu từ Config, GuardDuty, Inspector rồi đẩy sự kiện Custom Action sang EventBridge. | Một số mục liên quan tới Root Account, IAM Password Policy hay Organizations không sửa được do Lab khóa quyền. |
| **AWS Config** | Ghi lại lịch sử thay đổi cấu hình tài nguyên vào S3 và chạy rule kiểm tra tuân thủ. | **Bắt buộc phải bật** thì Security Hub CSPM mới chấm điểm được các control của FSBP & CIS. | Có tính phí theo số lượng thay đổi cấu hình (CI); dự kiến dùng `LabRole` hoặc cơ chế recorder được Lab cho phép (cần xác minh thực tế ở Tuần 2). |
| **Amazon GuardDuty** | Tự đọc CloudTrail, VPC Flow Logs, DNS logs để phát hiện hành vi đáng ngờ (không cần cài agent). | Bổ sung phát hiện mối đe dọa theo thời gian thực và tự gửi finding về Security Hub. | Trong lab ít lưu lượng thật nên tuần 2 sẽ dùng chức năng *Generate sample findings* để test. |
| **Amazon Inspector** | Quét lỗ hổng CVE hệ điều hành/gói phần mềm trên EC2 thông qua SSM Agent. | Kiểm tra bảo mật tầng OS trên EC2 và tự đẩy danh sách lỗ hổng về Security Hub. | EC2 cần ở trạng thái `Running` và gắn `LabInstanceProfile`; nhớ Stop cuối buổi để khỏi tốn tiền. |
| **Amazon EventBridge** | Nhận sự kiện theo luật (Event Pattern) và chuyển tiếp sang dịch vụ đích. | Bắt đúng sự kiện khi mình bấm Custom Action trên Security Hub rồi kích hoạt SNS gửi mail. | Nhớ kiểm tra policy của SNS Topic để cho phép `events.amazonaws.com` gọi `sns:Publish`. |
| **Amazon SNS** | Gửi thông báo cảnh báo về email đã đăng ký. | Làm đầu ra cho luồng Custom Action để nhóm nhận được email chi tiết finding. | Dùng giao thức Email là chính (SMS thường bị giới hạn trong môi trường Lab). |
| **CloudWatch & Hạ tầng nền (VPC, IAM `LabRole`, S3)** | CloudWatch xem log/metric của EventBridge, SNS (Tuần 3); VPC chứa tài nguyên test; `LabRole` cấp quyền; S3 lưu Config và làm bucket test. | Đúng chuẩn kiến trúc AWS và tuân thủ quy định không tạo IAM mới của Learner Lab. | Không tạo NAT Gateway để tránh phát sinh chi phí giờ không cần thiết trong Tuần 1. |

---

## 5. Thiết kế kiến trúc tổng thể & Sơ đồ kiến trúc
- **Cách phân lớp trong sơ đồ:**
  - *Cấp Account (Global):* IAM (`LabRole`, `LabInstanceProfile`) nằm ngoài Region và ngoài VPC.
  - *Cấp Region (`us-east-1`, nằm NGOÀI VPC):* Security Hub CSPM (FSBP + CIS), AWS Config, GuardDuty, Inspector, EventBridge, SNS, CloudWatch và 2 S3 buckets.
  - *Bên trong VPC (`sechub-vpc`, `10.0.0.0/16`):* 1 Public Subnet (`10.0.1.0/24`), Security Group `sechub-demo-sg` và máy EC2 `t3.micro` (sẽ bật khi test ở Tuần 2–3).
- **File nguồn sơ đồ:** `diagrams/architecture_4weeks.drawio` *(vẽ lại bằng Draw.io và xuất ảnh PNG)*.
- ![Kiến trúc tổng thể dự kiến 4 tuần](../diagrams/architecture_4weeks.png)  
  **Hình 1.** *Sơ đồ kiến trúc dự kiến 4 tuần của hệ thống gom cảnh báo bảo mật bằng AWS Security Hub trên AWS Learner Lab.*

---

## 6. Hạ tầng nền tảng đã tạo trong Tuần 1
- **Tag dùng chung cho các tài nguyên:** `Project = SecurityHubPosture` | `Owner = 24110010-24110165`.

| STT | Dịch vụ | Tên / ID tài nguyên | Region | Cấu hình & phạm vi minh chứng hiện tại | Tags | Trạng thái chi phí |
|---|---|---|---|---|---|---|
| 1 | IAM | `LabRole` (`arn:aws:iam::945380612572:role/LabRole`) & `LabInstanceProfile` | Global | Role có sẵn của Learner Lab (7 policies, có `AmazonSSMManagedInstanceCore`) — xác minh qua `02-iam-labrole.png` | Mặc định Lab | Budget hiển thị `Used $0 of $50` lúc `21:58` |
| 2 | VPC | `sechub-vpc` (`vpc-0812455e91a008f17`) | `us-east-1` | CIDR `10.0.0.0/16`, Main RT `rtb-0eda16dd505849183`, **không tạo NAT Gateway** (ảnh `05-vpc-and-tags.jpg` xác nhận VPC Details & Tags; chưa chụp riêng Resource map cho Subnet/IGW) | `Project`, `Owner`, `Name` (đã có ảnh) | Budget hiển thị `Used $0 of $50` lúc `21:58` |
| 3 | Security Group | `sechub-demo-sg` (`sg-087a3dd5560f7da37`) | `us-east-1` | Thuộc `sechub-vpc`; mở Inbound `SSH TCP 22` từ `::/0` để tuần 2 test finding (`06-security-group.jpg`) | Đã nhập khi tạo (chưa chụp riêng tab Tags) | Budget hiển thị `Used $0 of $50` lúc `21:58` |
| 4 | Amazon S3 | `sechub-config-945380612572` | `us-east-1` | General purpose (dự kiến lưu AWS Config ở Tuần 2; ảnh `07-s3-buckets.jpg` mới xác nhận danh sách bucket tại `us-east-1`, sẽ chụp thêm tab Permissions/Tags ở Tuần 2) | Đã nhập khi tạo (chưa chụp riêng tab Properties) | Budget hiển thị `Used $0 of $50` lúc `21:58` |
| 5 | Amazon S3 | `sechub-demo-945380612572` | `us-east-1` | General purpose (bucket mẫu test compliance ở Tuần 2; ảnh `07-s3-buckets.jpg` mới xác nhận danh sách bucket tại `us-east-1`, sẽ chụp thêm tab Permissions/Tags ở Tuần 2) | Đã nhập khi tạo (chưa chụp riêng tab Properties) | Budget hiển thị `Used $0 of $50` lúc `21:58` |

*(Ghi chú chi phí: Số liệu `Used $0 of $50` trong `01-lab-status.jpg` là mức ngân sách hiển thị trên Learner Lab tại thời điểm chụp `21:58 ngày 10/12/2026`, không khẳng định chi phí kế toán tức thời do có thể có độ trễ cập nhật.)*

---

## 7. Minh chứng thực tế Tuần 1 (Thư mục `evidence/week1/`)

| Hình | File minh chứng | Thời gian (UTC+07:00) | Account ID / Region | Nội dung xác nhận |
|---|---|---|---|---|
| **Hình 2** | `evidence/week1/01-lab-status.jpg` | `10/12/2026 21:58` | AWS Academy Learner Lab | Trạng thái Lab xanh **AWS**, chi phí **`Used $0 of $50`**, không lộ credentials |
| **Hình 3** | `evidence/week1/02-iam-labrole.png` | `10/12/2026` *(Created 20:41)* | `9453-8061-2572` / IAM `Global` | Kiểm tra `LabRole` & `LabInstanceProfile` có sẵn với 7 policies |
| **Hình 4** | `evidence/week1/03-securityhub-survey.png` | `10/12/2026 20:57` | `9453-8061-2572` / `us-east-1` | Giao diện Security Hub v2 trước khi bật |
| **Hình 5** | `evidence/week1/04-cspm-before-enable.png` | `10/12/2026 20:59` | `9453-8061-2572` / `us-east-1` | Xác nhận yêu cầu bật AWS Config và các chuẩn **FSBP v1.0.0**, **CIS v1.2.0 / v1.4.0 / v3.0.0 / v5.0.0** |
| **Hình 6** | `evidence/week1/05-vpc-and-tags.jpg` | `10/12/2026 21:29` | `9453-8061-2572` / `us-east-1` | VPC `sechub-vpc` (`vpc-0812455e91a008f17`, `Available`) và tab **Tags** (`Project`, `Owner`) |
| **Hình 7** | `evidence/week1/06-security-group.jpg` | `10/12/2026 21:34` | `9453-8061-2572` / `us-east-1` | Security Group `sechub-demo-sg` (`sg-087a3dd5560f7da37`) có rule Inbound `SSH 22` từ `::/0` |
| **Hình 8** | `evidence/week1/07-s3-buckets.jpg` | `10/12/2026 21:40` | `9453-8061-2572` / `us-east-1` | 2 S3 Buckets (`sechub-config-945380612572` & `sechub-demo-945380612572`) tại `us-east-1` |

---

## 8. Giới hạn của AWS Learner Lab gặp phải ở Tuần 1
- **Hiện tượng ghi nhận thực tế:** Khi mở trang chi tiết `vpc-0812455e91a008f17` (Hình 6, lúc 21:29 ngày 10/12/2026), phần *Route 53 Resolver DNS Firewall rule groups* hiển thị `Failed to load rule groups`. Hiện nhóm chưa xác minh nguyên nhân cụ thể (có thể liên quan giới hạn quyền hoặc dịch vụ không khả dụng trong Learner Lab); hiện tượng này không ảnh hưởng đến phần Security Hub của nhóm và sẽ tiếp tục theo dõi nếu cần.
- Những control không thể sửa khi bật FSBP/CIS (như bật MFA cho Root, đổi IAM Password Policy, Organizations...) nhóm sẽ tiếp tục ghi lại ở Tuần 2–3.

---

## 9. Kế hoạch các tuần tiếp theo
- **Tuần 2:** Kiểm chứng quyền và bật AWS Config Recorder (dự kiến dùng `LabRole` hoặc cơ chế được Learner Lab hỗ trợ + `sechub-config-945380612572`), bật GuardDuty (+ *Generate sample findings*), tạo EC2 `t3.micro` (`LabInstanceProfile`) để bật Inspector, bật Security Hub CSPM (FSBP v1.0.0 + CIS) và chụp lại **Initial Security Score**.
- **Tuần 3:** Tạo luồng **Custom Action → EventBridge Rule → SNS Topic (Email)**, theo dõi CloudWatch Metrics, sửa ít nhất **10 findings** và ghi lại danh sách control bị Learner Lab chặn quyền.
- **Tuần 4:** Chụp lại **Post-remediation Security Score**, kiểm tra lại toàn bộ hệ thống, ghi nhận chi phí cuối kỳ qua Learner Lab Budget (và Cost Explorer nếu được cấp quyền) rồi dọn dẹp tài nguyên, hoàn thiện báo cáo cuối kỳ và quay video demo ≤ 10 phút.

---

## 10. Nhật ký làm việc Tuần 1 (Weekly Worklog)

| Thành viên | Vai trò | Công việc đã làm | Số giờ |
|---|---|---|---:|
| **Lâm Huy Bách** (`24110165`) | Dựng hạ tầng AWS & chụp minh chứng | 1. Đọc kỹ đề bài, tìm hiểu các dịch vụ AWS cần dùng và kiểm tra tài khoản Learner Lab / `LabRole` | 2.0 |
| **Lâm Huy Bách** (`24110165`) | Dựng hạ tầng AWS & chụp minh chứng | 2. Vào Console xem trước Security Hub CSPM (chuẩn FSBP/CIS) và kiểm tra yêu cầu bật AWS Config | 1.5 |
| **Lâm Huy Bách** (`24110165`) | Dựng hạ tầng AWS & chụp minh chứng | 3. Tạo hạ tầng nền tảng trên `us-east-1`: VPC `sechub-vpc`, SG `sechub-demo-sg`, 2 bucket S3 và gắn tag `Project`/`Owner` | 2.5 |
| **Lâm Huy Bách** (`24110165`) | Dựng hạ tầng AWS & chụp minh chứng | 4. Chụp và sắp xếp 7 ảnh minh chứng trong `evidence/week1/`, viết nháp `reports/week01.md` và tạo repo GitHub | 2.0 |
| **Tổng (Lâm Huy Bách)** | | | **8.0** |
| **Võ Công Danh** (`24110010`) | Vẽ sơ đồ kiến trúc & làm báo cáo | 1. Tìm hiểu cách Security Hub gom findings (ASFF), các chuẩn FSBP/CIS và mấy giới hạn của Learner Lab | 2.0 |
| **Võ Công Danh** (`24110010`) | Vẽ sơ đồ kiến trúc & làm báo cáo | 2. Chỉnh lại sơ đồ kiến trúc 4 tuần trên Draw.io (`architecture_4weeks.drawio`), tách rõ IAM ở Global và các dịch vụ vùng ra ngoài VPC, rồi xuất ảnh PNG | 2.5 |
| **Võ Công Danh** (`24110010`) | Vẽ sơ đồ kiến trúc & làm báo cáo | 3. Biên tập và hoàn thiện báo cáo Tuần 1 dạng Markdown (`reports/week01.md`), gắn link sơ đồ kiến trúc và 7 ảnh minh chứng trong `evidence/week1/` | 2.5 |
| **Võ Công Danh** (`24110010`) | Vẽ sơ đồ kiến trúc & làm báo cáo | 4. Dò lại các mục nộp bài theo rubric tuần 1, dọn file không cần thiết trên repo, gộp thay đổi trên Git và nộp bản Markdown lên website | 1.0 |
| **Tổng (Võ Công Danh)** | | | **8.0** |

---

## 11. Khai báo sử dụng công cụ AI
- **Công cụ đã dùng:** **Gemini (Gemini Neon 4)** hỗ trợ tóm tắt tài liệu AWS, gợi ý bố cục file `diagrams/architecture_4weeks.drawio` và rà soát trình bày báo cáo Markdown Tuần 1.
- **Phần nhóm tự làm & kiểm tra:** Tự thao tác trực tiếp trên AWS Academy Learner Lab (`Account 9453-8061-2572`, `us-east-1`), tạo VPC/SG/S3/Tags, chụp 7 ảnh minh chứng thật, kiểm tra lại từng mũi tên/dịch vụ trên sơ đồ, sửa các chi tiết kỹ thuật và đọc kỹ toàn bộ nội dung để có thể tự giải thích khi vấn đáp.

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
