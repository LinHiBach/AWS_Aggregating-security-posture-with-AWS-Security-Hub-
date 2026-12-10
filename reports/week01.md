# BÁO CÁO TIẾN ĐỘ TUẦN 1

**Đề tài:** Aggregating Security Posture with AWS Security Hub  
**Nhóm chủ đề:** Security & Compliance  
**Môn học:** Cloud Computing – Đợt 2, HK1 2026–2027  
**Giảng viên hướng dẫn:** Huỳnh Xuân Phụng  
**Sinh viên thực hiện:** Nhóm 2 thành viên — MSSV: `24110010` và `24110165` *(điền thêm Họ tên đầy đủ)*  
**Môi trường triển khai:** AWS Academy Learner Lab — Account ID: `9453-8061-2572`, Region: `us-east-1` (N. Virginia)  
**Thời gian báo cáo:** Tuần 1 (`[Ngày bắt đầu]` – `10/12/2026`)

---

## 1. Mục tiêu và phạm vi đồ án
Đồ án xây dựng một hệ thống tập trung hóa công tác quản trị tư thế bảo mật (Security Posture Management) trên AWS Learner Lab thông qua **AWS Security Hub CSPM**. Cụ thể, hệ thống:
1. Kích hoạt **AWS Security Hub** với các bộ tiêu chuẩn **AWS Foundational Security Best Practices (FSBP)** và **CIS AWS Foundations Benchmark**.
2. Tổng hợp các phát hiện bảo mật (**security findings**) từ **AWS Config**, **Amazon GuardDuty**, và **Amazon Inspector** về một màn hình trung tâm theo chuẩn **ASFF**.
3. Đo lường **Security Score ban đầu (Initial Score)**, thực hiện khắc phục (**remediate**) **ít nhất 10 findings**, đo lại **Security Score sau khắc phục (Post-remediation Score)**, đồng thời ghi nhận đầy đủ các controls không thể khắc phục do giới hạn IAM của AWS Learner Lab.
4. Xây dựng luồng thông báo cảnh báo thông qua **Security Hub Custom Action → Amazon EventBridge → Amazon SNS (Email)**.

Trong phạm vi **Tuần 1**, sinh viên tập trung hoàn thành đúng kế hoạch giảng viên: nghiên cứu dịch vụ, thiết kế kiến trúc tổng thể 4 tuần, vẽ sơ đồ kiến trúc, khảo sát môi trường & `LabRole`, thiết lập hạ tầng nền tảng (VPC, Security Group, S3) và áp dụng tagging (`Project`, `Owner`).

---

## 2. Phân tích yêu cầu & Ràng buộc AWS Learner Lab
Đối chiếu yêu cầu môn học (chi tiết tại `PROJECT_REQUIREMENTS.md`):
- **Phân tách lộ trình:** Tuần 1 không bắt buộc bật toàn bộ dịch vụ tính phí hay có sẵn Security Score/10 findings đã sửa (thuộc Tuần 2–3), nhưng phải hoàn thành nền tảng, tagging, thiết kế kiến trúc, sơ đồ và lý thuyết.
- **Ràng buộc kỹ thuật bắt buộc:**
  - Chỉ sử dụng Region `us-east-1` (đã chọn thống nhất cho toàn bộ đồ án) hoặc `us-west-2`.
  - Sử dụng sẵn `LabRole` và `LabInstanceProfile`; **không tạo** IAM User hoặc IAM Role mới.
  - EC2 chỉ từ `nano` đến `large` (tối đa 9 instances / 32 vCPU mỗi Region); EBS `gp2`/`gp3` ≤ 100 GB.
  - Gắn tags `Project` và `Owner` cho mọi tài nguyên hỗ trợ; dừng/xóa tài nguyên cuối mỗi buổi; báo cáo chi phí cuối kỳ.
  - Mọi minh chứng Console/CLI thể hiện rõ **Account ID**, **Region**, **thời gian** và không để lộ credentials.

---

## 3. Cơ sở lý thuyết

### 3.1. Cloud Security và Security Posture Management (CSPM)
- **Cloud Security** là tập hợp các chính sách, công nghệ và cơ chế kiểm soát nhằm bảo vệ dữ liệu, danh tính, mạng và khối lượng công việc vận hành trên hạ tầng đám mây.
- **Cloud Security Posture Management (CSPM)** là quá trình giám sát liên tục cấu hình tài nguyên đám mây, tự động phát hiện các sai lệch cấu hình (misconfigurations) hoặc vi phạm chuẩn tuân thủ (compliance violations), xếp hạng mức độ rủi ro và theo dõi quá trình khắc phục.

### 3.2. AWS Shared Responsibility Model
Theo mô hình trách nhiệm chung của AWS:
- **AWS chịu trách nhiệm "Security OF the Cloud":** bảo mật hạ tầng vật lý, trung tâm dữ liệu, phần cứng, lớp ảo hóa và hạ tầng mạng lõi.
- **Khách hàng (sinh viên trong Learner Lab) chịu trách nhiệm "Security IN the Cloud":** cấu hình mạng VPC/Security Group, quyền truy cập S3/dữ liệu, mã hóa EBS, hệ điều hành/bản vá trên EC2, và bật/giám sát các dịch vụ bảo mật được cấp phép.

### 3.3. Security Standards, Controls, Findings, ASFF và Security Score
- **Security Standard (Tiêu chuẩn bảo mật):** Bộ tập hợp các quy tắc kiểm tra chuẩn hóa (ví dụ **FSBP v1.0.0** do AWS phát hành và **CIS AWS Foundations Benchmark v1.2.0 / v1.4.0 / v3.0.0 / v5.0.0**).
- **Security Control (Kiểm soát bảo mật):** Một hạng mục kiểm tra cụ thể thuộc một hoặc nhiều standard (ví dụ: kiểm tra Security Group có mở port 22 ra `0.0.0.0/0` hay không).
- **Security Finding (Phát hiện bảo mật):** Bản ghi chi tiết về kết quả kiểm tra control hoặc cảnh báo mối đe dọa/lỗ hổng gắn với một tài nguyên AWS cụ thể, kèm mức độ nghiêm trọng (`CRITICAL`, `HIGH`, `MEDIUM`, `LOW`, `INFORMATIONAL`) và trạng thái xử lý (`NEW`, `NOTIFIED`, `RESOLVED`, `SUPPRESSED`).
- **AWS Security Finding Format (ASFF):** Định dạng JSON thống nhất do AWS Security Hub quy định để chuẩn hóa findings từ nhiều nguồn khác nhau (Config, GuardDuty, Inspector...) giúp tìm kiếm, lọc và tự động hóa đồng nhất.
- **Security Score:** Chỉ số phần trăm phản ánh tỷ lệ các controls đạt yêu cầu (`PASSED`) trên tổng số controls đang được kích hoạt và đánh giá (`PASSED + FAILED`) trong từng standard. Security Score là thước đo tiến độ khắc phục, không đồng nghĩa với an toàn tuyệt đối.
- **Quy trình xử lý findings:** Phát hiện (Detect) → Tổng hợp & chuẩn hóa ASFF (Aggregate) → Đánh giá & ưu tiên theo Severity (Triage) → Khắc phục hoặc ghi nhận ngoại lệ/giới hạn IAM (Remediate/Document) → Xác minh lại điểm số (Verify).

---

## 4. Nghiên cứu các dịch vụ AWS trong đồ án

### 4.1. AWS Security Hub (CSPM)
- **Khái niệm & Chức năng:** Dịch vụ quản lý tư thế bảo mật tập trung, tự động đánh giá tài nguyên theo các security standards và gom findings từ nhiều dịch vụ bảo mật AWS về một nơi.
- **Nguyên lý hoạt động:** Dựa vào dữ liệu cấu hình từ AWS Config để chạy các security controls (FSBP, CIS) và nhận findings dạng ASFF từ các dịch vụ tích hợp (GuardDuty, Inspector). Hỗ trợ tạo **Custom Actions** phát sự kiện sang EventBridge.
- **Vai trò & Liên hệ:** Là trung tâm (hub) của toàn bộ kiến trúc; nhận dữ liệu từ Config, GuardDuty, Inspector và kết nối đầu ra với EventBridge.
- **Lý do lựa chọn:** Yêu cầu cốt lõi của đề tài; giúp nhìn toàn cảnh rủi ro bảo mật thay vì kiểm tra rời rạc từng dịch vụ.
- **Giới hạn Learner Lab có thể gặp:** Một số controls cấp Root Account, IAM Password Policy, Organizations không thể sửa do SCP/giới hạn quyền của `LabRole`/`voclabs`.
- **Tài liệu chính thức:** https://docs.aws.amazon.com/securityhub/latest/userguide/what-is-securityhub.html

### 4.2. AWS Config
- **Khái niệm & Chức năng:** Dịch vụ ghi nhận, theo dõi lịch sử cấu hình tài nguyên AWS và đánh giá mức độ tuân thủ theo các Config Rules.
- **Nguyên lý hoạt động:** Configuration Recorder ghi lại thay đổi cấu hình tài nguyên và lưu snapshot/history vào S3 Delivery Bucket thông qua IAM Role (`LabRole`).
- **Vai trò & Liên hệ:** Là **điều kiện bắt buộc** để Security Hub CSPM đánh giá các controls của FSBP và CIS (đã xác minh trực tiếp trên giao diện Console ở Hình 4).
- **Lý do lựa chọn:** Không thể chấm điểm compliance controls trên Security Hub nếu thiếu AWS Config.
- **Giới hạn Learner Lab có thể gặp:** Chi phí tính theo số lượng Configuration Items (CI) ghi nhận; cần dùng `LabRole` sẵn có thay vì tạo Service-Linked Role nếu bị hạn chế quyền.
- **Tài liệu chính thức:** https://docs.aws.amazon.com/securityhub/latest/userguide/securityhub-setup-prereqs.html

### 4.3. Amazon GuardDuty
- **Khái niệm & Chức năng:** Dịch vụ phát hiện mối đe dọa thông minh (Threat Detection) liên tục phân tích hành vi bất thường trong tài khoản AWS.
- **Nguyên lý hoạt động:** Sử dụng học máy và nguồn dữ liệu tình báo mối đe dọa để phân tích VPC Flow Logs, AWS CloudTrail management events và DNS logs mà không cần cài agent lên EC2.
- **Vai trò & Liên hệ:** Cung cấp lớp phát hiện tấn công/hành vi đáng ngờ (ví dụ SSH brute-force, crypto-mining) và tự động đẩy findings dạng ASFF về Security Hub.
- **Lý do lựa chọn:** Bổ sung góc nhìn *mối đe dọa đang diễn ra* mà AWS Config (chỉ kiểm tra cấu hình tĩnh) không phát hiện được.
- **Giới hạn Learner Lab có thể gặp:** Trong môi trường lab ít lưu lượng thật, cần dùng tính năng *Generate sample findings* để kiểm thử luồng tích hợp về Security Hub.
- **Tài liệu chính thức:** https://docs.aws.amazon.com/guardduty/latest/ug/what-is-guardduty.html

### 4.4. Amazon Inspector
- **Khái niệm & Chức năng:** Dịch vụ quản lý lỗ hổng bảo mật tự động, liên tục quét lỗ hổng phần mềm (CVE) và khả năng lộ lọt mạng ngoài ý muốn.
- **Nguyên lý hoạt động:** Quét các EC2 instances thông qua AWS Systems Manager (SSM Agent) và đối chiếu các gói phần mềm với cơ sở dữ liệu CVE, sau đó đẩy findings về Security Hub.
- **Vai trò & Liên hệ:** Cung cấp lớp bảo mật ở tầng hệ điều hành/ứng dụng trên EC2 mẫu (sẽ gắn `LabInstanceProfile` có sẵn policy `AmazonSSMManagedInstanceCore`).
- **Lý do lựa chọn:** Hoàn thiện bộ 3 nguồn dữ liệu bảo mật bổ trợ lẫn nhau: Cấu hình (Config) + Mối đe dọa (GuardDuty) + Lỗ hổng phần mềm (Inspector).
- **Giới hạn Learner Lab có thể gặp:** Cần EC2 đang ở trạng thái `Running` và kết nối được SSM để quét; cần dừng EC2 cuối buổi để tiết kiệm ngân sách.
- **Tài liệu chính thức:** https://docs.aws.amazon.com/inspector/latest/user/what-is-inspector.html

### 4.5. Amazon EventBridge
- **Khái niệm & Chức năng:** Dịch vụ event bus serverless cho phép định tuyến sự kiện giữa các dịch vụ AWS theo mẫu (Event Pattern).
- **Nguyên lý hoạt động:** Khi người dùng chọn finding trong Security Hub và kích hoạt Custom Action, Security Hub gửi sự kiện `Security Hub Findings - Custom Action` tới default event bus; EventBridge Rule khớp đúng ARN của Custom Action sẽ chuyển payload tới đích (Target).
- **Vai trò & Liên hệ:** Cầu nối sự kiện giữa Security Hub Custom Action và SNS Topic.
- **Lý do lựa chọn:** Tích hợp gốc với Security Hub, không cần máy chủ trung gian, dễ mở rộng thêm tự động hóa.
- **Giới hạn Learner Lab có thể gặp:** Cần đảm bảo Resource-based policy của SNS Topic cho phép EventBridge (`events.amazonaws.com`) thực hiện `sns:Publish`.
- **Tài liệu chính thức:** https://docs.aws.amazon.com/securityhub/latest/userguide/securityhub-cwe-custom-actions.html

### 4.6. Amazon SNS (Simple Notification Service)
- **Khái niệm & Chức năng:** Dịch vụ truyền thông điệp theo mô hình Publish/Subscribe, hỗ trợ gửi cảnh báo qua Email, SMS, HTTPS, Lambda...
- **Nguyên lý hoạt động:** EventBridge đóng vai trò Publisher đẩy JSON finding vào SNS Topic; SNS tự động gửi email đến các địa chỉ đã xác nhận đăng ký (*Confirmed Subscription*).
- **Vai trò & Liên hệ:** Kênh nhận cảnh báo tức thời cho quản trị viên ở bước cuối của luồng Custom Action.
- **Lý do lựa chọn:** Đơn giản, chi phí cực thấp (gần như miễn phí với lượng email lab), đáp ứng trực tiếp yêu cầu sản phẩm của giảng viên.
- **Giới hạn Learner Lab có thể gặp:** Chỉ hỗ trợ tốt giao thức Email trong môi trường học tập (SMS có thể bị giới hạn sandbox).
- **Tài liệu chính thức:** https://docs.aws.amazon.com/sns/latest/dg/welcome.html

### 4.7. Amazon CloudWatch và các tài nguyên nền tảng (VPC, IAM `LabRole`, S3)
- **Amazon CloudWatch:** Dùng ở Tuần 3 để giám sát các chỉ số vận hành (`Invocations`, `FailedInvocations` của EventBridge Rule; số thông báo xuất bản của SNS) và lưu VPC Flow Logs khi thực hiện remediation.
- **VPC (`sechub-vpc`):** Tạo vùng mạng cô lập cho tài nguyên kiểm thử (Public Subnet, Security Group `sechub-demo-sg`, và EC2 `t3.micro` ở Tuần 2–3), không dùng NAT Gateway để tiết kiệm chi phí.
- **IAM `LabRole` & `LabInstanceProfile`:** Cung cấp quyền thực thi hợp lệ cho AWS Config và SSM Agent trên EC2 mà không cần tạo mới IAM Role/User.
- **Amazon S3:** Phục vụ 2 mục đích tách biệt — lưu trữ lịch sử cấu hình cho AWS Config (bật chặn public) và 1 bucket kiểm thử compliance (cố ý tạo sai cấu hình ban đầu để Security Hub phát hiện và khắc phục ở Tuần 2–3).

---

## 5. Thiết kế kiến trúc tổng thể & Sơ đồ kiến trúc
- **Nguyên tắc phân lớp:**
  - *Cấp Account (Global):* AWS IAM (`LabRole`, `LabInstanceProfile`) nằm ngoài khung Region và VPC.
  - *Cấp Region (`us-east-1` — nằm NGOÀI VPC):* Security Hub CSPM (FSBP + CIS), AWS Config, GuardDuty, Inspector, EventBridge, SNS, CloudWatch, S3.
  - *Bên trong VPC (`sechub-vpc`, `10.0.0.0/16`):* 1 Public Subnet (`10.0.1.0/24`), Security Group `sechub-demo-sg`, và EC2 `t3.micro` (chỉ chạy khi test ở Tuần 2–3).
- **File sơ đồ nguồn:** `diagrams/architecture_4weeks.drawio` *(mở bằng Draw.io / app.diagrams.net để xuất PNG)*.
- `[Chèn ảnh xuất diagrams/architecture_4weeks.png tại đây]`  
  **Hình 1.** *Kiến trúc tổng thể dự kiến (4 tuần) của hệ thống tổng hợp tư thế bảo mật với AWS Security Hub trên AWS Learner Lab.*
- **Thuyết minh kiến trúc:** Các tài nguyên nền tảng (VPC, Security Group, S3, và EC2 ở Tuần 2–3) được giám sát bởi 3 lớp: AWS Config (cấu hình & compliance), GuardDuty (mối đe dọa) và Inspector (lỗ hổng CVE). Dữ liệu và findings (ASFF) được tổng hợp về AWS Security Hub CSPM để chấm điểm theo chuẩn FSBP/CIS. Khi phát hiện vấn đề cần xử lý gấp, quản trị viên kích hoạt Custom Action trên Security Hub, phát sự kiện qua EventBridge Rule đến SNS Topic để gửi email cảnh báo.

---

## 6. Quy ước đặt tên, Tagging & Thiết lập hạ tầng nền tảng (Week 1)
- **Quy ước đặt tên:** `sechub-<mục-đích>` (ví dụ: `sechub-vpc`, `sechub-demo-sg`, `sechub-config-945380612572`, `sechub-demo-945380612572`).
- **Quy ước Tagging bắt buộc:**
  - `Project` = `SecurityHubPosture`
  - `Owner` = `24110010-24110165`
- **Kết quả thiết lập hạ tầng nền tảng thực tế (chi tiết tại `RESOURCE_INVENTORY.md`):**
  - Đã xác minh Account `9453-8061-2572`, Region `us-east-1`, `LabRole` & `LabInstanceProfile` (7 policies, bao gồm `AmazonSSMManagedInstanceCore`).
  - Đã khảo sát trang Security Hub v2 và Security Hub CSPM trước khi bật (xác nhận yêu cầu AWS Config và danh sách phiên bản FSBP/CIS).
  - Đã tạo VPC **`sechub-vpc`** (`vpc-0812455e91a008f17`, CIDR `10.0.0.0/16`, `Available`, không dùng NAT Gateway) kèm tags `Project=SecurityHubPosture`, `Owner=24110010-24110165`.
  - Đã tạo Security Group **`sechub-demo-sg`** (`sg-087a3dd5560f7da37`) thuộc `vpc-0812455e91a008f17`, cấu hình Inbound rule mở `SSH TCP 22` từ `::/0` phục vụ kiểm thử compliance ở Tuần 2, gắn đủ 2 tag.
  - Đã tạo 2 S3 Buckets tại `us-east-1`: **`sechub-config-945380612572`** (bật đủ Block Public Access cho AWS Config) và **`sechub-demo-945380612572`** (tắt Block Public Access để test S3 finding ở Tuần 2), gắn đủ 2 tag.
  - Chưa chạy EC2 và chưa bật các dịch vụ bảo mật tính phí (Config Recorder/GuardDuty/Inspector/Security Hub) trong Week 1 để tối ưu ngân sách Learner Lab.

---

## 7. Kết quả thực hành & Minh chứng Week 1
*(Đối chiếu chi tiết tại `EVIDENCE_LOG.md`)*

- **Hình 2 (W1-01):** `evidence/W1-01_lab-status.jpg` — *Tại 21:58 ngày 10/12/2026 (UTC+07:00), trạng thái AWS Academy Learner Lab chấm xanh sẵn sàng, ngân sách hiển thị `Used $0 of $50` sau khi hoàn tất toàn bộ Foundation Week 1 (không chạy EC2/NAT/dịch vụ tính phí).*
- **Hình 3 (W1-02):** `evidence/W1-03_labrole-profile.png` — *Quan sát `LabRole` (`arn:aws:iam::945380612572:role/LabRole`) và `LabInstanceProfile` với 7 managed policies sẵn có tại Account `9453-8061-2572` (IAM Global). Đáp ứng yêu cầu sử dụng `LabRole`, không tạo IAM Role mới.*
- **Hình 4 (W1-03):** `evidence/W1-04_securityhub-survey.png` — *Tại 20:57 ngày 10/12/2026 (UTC+07:00), khảo sát trang Security Hub v2 tại Account `9453-8061-2572`, Region `us-east-1` trước khi kích hoạt.*
- **Hình 5 (W1-04):** `evidence/W1-06_cspm-before-enable.png` — *Tại 20:59 ngày 10/12/2026 (UTC+07:00), khảo sát trang `Enable AWS Security Hub CSPM` tại `us-east-1`: xác nhận điều kiện bắt buộc bật AWS Config và sự sẵn sàng của chuẩn FSBP v1.0.0 cùng CIS v1.2.0 / v1.4.0 / v3.0.0 / v5.0.0.*
- **Hình 6 (W1-05):** `evidence/W1-05_foundation-vpc-tags.jpg` — *Tại 21:29 ngày 10/12/2026 (UTC+07:00), hoàn tất tạo `sechub-vpc` (`vpc-0812455e91a008f17`, `10.0.0.0/16`, `Available`) tại `us-east-1` và gắn đủ tags `Project=SecurityHubPosture`, `Owner=24110010-24110165`. Đồng thời ghi nhận hạn chế IAM đối với `Route 53 Resolver DNS Firewall rule groups`.*
- **Hình 7 (W1-06):** `evidence/W1-07_foundation-sg.jpg` — *Tại 21:34 ngày 10/12/2026 (UTC+07:00), hoàn tất tạo `sechub-demo-sg` (`sg-087a3dd5560f7da37`) thuộc `vpc-0812455e91a008f17` với Inbound rule `SSH TCP 22` từ `::/0` chuẩn bị cho kịch bản test compliance Tuần 2.*
- **Hình 8 (W1-07):** `evidence/W1-08_foundation-s3.jpg` — *Tại 21:40 ngày 10/12/2026 (UTC+07:00), hoàn tất tạo 2 S3 Buckets tại `us-east-1`: `sechub-config-945380612572` và `sechub-demo-945380612572`.*

---

## 8. Ghi nhận hạn chế của AWS Learner Lab (Cập nhật Week 1)
- Trong quá trình triển khai Foundation Week 1 tại Account `9453-8061-2572` (`us-east-1`), các trang IAM `LabRole`, Security Hub v2, Security Hub CSPM, VPC, Security Group và S3 đều hoạt động bình thường.
- **Hạn chế IAM thực tế đã ghi nhận trong Week 1 (`IAM_LIMITATIONS.md`):** Tại trang chi tiết `vpc-0812455e91a008f17` (Hình 6), mục *Route 53 Resolver DNS Firewall rule groups* báo lỗi `Failed to load rule groups` do giới hạn quyền `LabRole`/`voclabs`. Lỗi này không ảnh hưởng đến luồng Security Hub của đồ án.
- Các hạn chế phát sinh khi bật dịch vụ hoặc khắc phục controls (Root MFA, IAM Password Policy, Organizations...) sẽ tiếp tục được ghi nhận ở Tuần 2–3.

---

## 9. Kế hoạch triển khai các tuần tiếp theo
- **Tuần 2:** Kích hoạt AWS Config Recorder (dùng `LabRole` + S3 Config bucket), bật Amazon GuardDuty (+ *Generate sample findings*), bật Amazon Inspector (trên EC2 `t3.micro` gắn `LabInstanceProfile`), bật AWS Security Hub CSPM (FSBP v1.0.0 + CIS), xác minh tích hợp và ghi nhận **Initial Security Score**.
- **Tuần 3:** Xây dựng Custom Action → EventBridge Rule → SNS Topic (Email), giám sát CloudWatch Metrics, thực hiện remediate **≥ 10 findings**, cập nhật bảng các controls không thể sửa do giới hạn IAM.
- **Tuần 4:** Ghi nhận **Post-remediation Security Score**, kiểm thử tổng thể, tổng hợp chi phí & cleanup toàn bộ tài nguyên, hoàn thiện báo cáo tổng kết, Git repo và video demo ≤ 10 phút.

---

## 10. Weekly Worklog (Tuần 1)
`[Bổ sung số giờ thực tế đã làm của từng thành viên từ WORKLOG.md — đảm bảo tối thiểu 8 giờ/tuần/sinh viên]`

---

## 11. Khai báo sử dụng công cụ AI
- **Công cụ sử dụng:** Trợ lý AI hỗ trợ hệ thống hóa lý thuyết các dịch vụ AWS, đối chiếu tài liệu chính thức AWS, phác thảo file nguồn sơ đồ kiến trúc `diagrams/architecture_4weeks.drawio` và định dạng cấu trúc báo cáo Week 1.
- **Phần sinh viên tự thực hiện & chịu trách nhiệm:** Trực tiếp thao tác trên AWS Learner Lab (`9453-8061-2572`), thu thập ảnh minh chứng thực tế, kiểm tra trực quan và hiệu chỉnh sơ đồ trên Draw.io, đọc hiểu toàn bộ khái niệm/cấu hình để phục vụ triển khai Tuần 2–4 và trả lời vấn đáp.

---

## 12. Tài liệu tham khảo chính thức từ AWS
1. AWS Security Hub User Guide — *What is AWS Security Hub?* (https://docs.aws.amazon.com/securityhub/latest/userguide/what-is-securityhub.html)
2. AWS Security Hub User Guide — *Prerequisites for setting up Security Hub & AWS Config* (https://docs.aws.amazon.com/securityhub/latest/userguide/securityhub-setup-prereqs.html)
3. AWS Security Hub User Guide — *AWS service integrations & ASFF* (https://docs.aws.amazon.com/securityhub/latest/userguide/securityhub-internal-providers.html)
4. AWS Security Hub User Guide — *Custom actions & EventBridge integration* (https://docs.aws.amazon.com/securityhub/latest/userguide/securityhub-cwe-custom-actions.html)
5. Amazon GuardDuty User Guide (https://docs.aws.amazon.com/guardduty/latest/ug/what-is-guardduty.html)
6. Amazon Inspector User Guide (https://docs.aws.amazon.com/inspector/latest/user/what-is-inspector.html)
7. Amazon SNS Developer Guide (https://docs.aws.amazon.com/sns/latest/dg/welcome.html)
8. AWS Architecture Icons (https://aws.amazon.com/architecture/icons/)
