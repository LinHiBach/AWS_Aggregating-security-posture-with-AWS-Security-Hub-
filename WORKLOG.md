# Nhật ký làm việc (Weekly Worklog)

- **Đề tài:** Aggregating Security Posture with AWS Security Hub
- **Nhóm:** Võ Công Danh (`24110010`) và Lâm Huy Bách (`24110165`)

---

## Tuần 1 (04/12/2026 – 10/12/2026) — 8.0 giờ / bạn (16.0 giờ / nhóm)

| Thành viên | Vai trò | Công việc đã làm | Số giờ |
|---|---|---|---:|
| **Lâm Huy Bách**<br/>(`24110165`) | Dựng hạ tầng AWS & chụp minh chứng | 1. Đọc kỹ đề bài, tìm hiểu các dịch vụ AWS cần dùng và kiểm tra tài khoản Learner Lab / `LabRole` | 2.0 |
| **Lâm Huy Bách**<br/>(`24110165`) | Dựng hạ tầng AWS & chụp minh chứng | 2. Vào Console xem trước Security Hub CSPM (chuẩn FSBP/CIS) và kiểm tra yêu cầu bật AWS Config | 1.5 |
| **Lâm Huy Bách**<br/>(`24110165`) | Dựng hạ tầng AWS & chụp minh chứng | 3. Tạo hạ tầng nền tảng trên `us-east-1`: VPC `sechub-vpc`, SG `sechub-demo-sg`, 2 bucket S3 và gắn tag `Project`/`Owner` | 2.5 |
| **Lâm Huy Bách**<br/>(`24110165`) | Dựng hạ tầng AWS & chụp minh chứng | 4. Chụp và sắp xếp 7 ảnh minh chứng trong `evidence/week1/`, viết nháp `reports/week01.md` và tạo repo GitHub | 2.0 |
| **Tổng Tuần 1 (Lâm Huy Bách)** | | | **8.0** |
| **Võ Công Danh**<br/>(`24110010`) | Vẽ sơ đồ kiến trúc & làm báo cáo | 1. Tìm hiểu cách Security Hub gom findings (ASFF), các chuẩn FSBP/CIS và mấy giới hạn của Learner Lab | 2.0 |
| **Võ Công Danh**<br/>(`24110010`) | Vẽ sơ đồ kiến trúc & làm báo cáo | 2. Chỉnh lại sơ đồ kiến trúc 4 tuần trên Draw.io (`architecture_4weeks.drawio`), tách rõ IAM ở Global và các dịch vụ vùng ra ngoài VPC, rồi xuất ảnh PNG | 2.5 |
| **Võ Công Danh**<br/>(`24110010`) | Vẽ sơ đồ kiến trúc & làm báo cáo | 3. Biên tập và hoàn thiện báo cáo Tuần 1 dạng Markdown (`reports/week01.md`), gắn link sơ đồ kiến trúc và 7 ảnh minh chứng trong `evidence/week1/` | 2.5 |
| **Võ Công Danh**<br/>(`24110010`) | Vẽ sơ đồ kiến trúc & làm báo cáo | 4. Dò lại các mục nộp bài theo rubric tuần 1, dọn file không cần thiết trên repo, gộp thay đổi trên Git và nộp bản Markdown lên website | 1.0 |
| **Tổng Tuần 1 (Võ Công Danh)** | | | **8.0** |

---

## Tuần 2 (11/12/2026 – 18/12/2026) — 8.0 giờ / bạn (16.0 giờ / nhóm)

| Thành viên | Vai trò | Công việc đã làm | Số giờ |
|---|---|---|---:|
| **Lâm Huy Bách**<br/>(`24110165`) | Triển khai AWS cốt lõi & chụp minh chứng | 1. Cấu hình S3 Bucket Policy cho `sechub-config-945380612572` và kích hoạt AWS Config Recorder (`Continuous`, Service-Linked Role) tại `us-east-1` (17/12) | 2.0 |
| **Lâm Huy Bách**<br/>(`24110165`) | Triển khai AWS cốt lõi & chụp minh chứng | 2. Bật AWS Security Hub CSPM (`FSBP v1.0.0`, `CIS v1.4.0`), bật Amazon GuardDuty (+ 479 sample findings) và xác minh `20+` findings tổng hợp về Security Hub (17/12) | 2.0 |
| **Lâm Huy Bách**<br/>(`24110165`) | Triển khai AWS cốt lõi & chụp minh chứng | 3. Hoàn thiện `sechub-public-subnet-1` + `sechub-igw`, khởi chạy EC2 `sechub-demo-ec2` (`t3.micro`, `LabInstanceProfile`), kiểm chứng lỗi quyền Amazon Inspector (`inspector2:BatchGetAccountStatus`) và Stop EC2 / End Lab an toàn (17/12) | 2.5 |
| **Lâm Huy Bách**<br/>(`24110165`) | Triển khai AWS cốt lõi & chụp minh chứng | 4. Chụp & phân loại 14 ảnh minh chứng trong `evidence/week2/` (phiên trưa & phiên tối 17/12), ghi nhận Initial Security Score (`36%`: FSBP `39%`, CIS `18%`) và đẩy minh chứng lên GitHub | 1.5 |
| **Tổng Tuần 2 (Lâm Huy Bách)** | | | **8.0** |
| **Võ Công Danh**<br/>(`24110010`) | Phân tích findings, biên tập báo cáo & kế hoạch Tuần 3 | 1. Nghiên cứu chi tiết các controls FSBP v1.0.0 & CIS v1.4.0, đối chiếu kết quả quét thực tế (`36%`: FSBP `39%`, CIS `18%`) và phân loại nhóm lỗi khắc phục được vs. nhóm giới hạn IAM Learner Lab (17/12) | 2.0 |
| **Võ Công Danh**<br/>(`24110010`) | Phân tích findings, biên tập báo cáo & kế hoạch Tuần 3 | 2. Lập bảng kế hoạch khắc phục 10 controls thực tế cho Tuần 3 (tách rõ `S3.1` & `S3.8` cùng `EC2.19`, `SSM.4`, `EC2.2`, `EC2.7`, `EC2.6`, `S3.5`, `S3.14`, `EC2.9`) và kịch bản `Custom Action → EventBridge → SNS` (17/12 – 18/12) | 2.5 |
| **Võ Công Danh**<br/>(`24110010`) | Phân tích findings, biên tập báo cáo & kế hoạch Tuần 3 | 3. Rà soát bộ 14 ảnh minh chứng (`evidence/week2/`), kiểm tra chéo Account ID / Region / timeline 2 phiên (trưa & tối 17/12) và biên tập hoàn thiện `reports/week02.md` cùng `README.md` (18/12) | 2.0 |
| **Võ Công Danh**<br/>(`24110010`) | Phân tích findings, biên tập báo cáo & kế hoạch Tuần 3 | 4. Hoàn thiện và đồng bộ `WORKLOG.md` Tuần 2 (8.0h/thành viên), kiểm tra điều kiện nộp bài Markdown theo rubric và commit cập nhật lên GitHub (18/12) | 1.5 |
| **Tổng Tuần 2 (Võ Công Danh)** | | | **8.0** |

---

## Tuần 3 (19/12/2026 – 25/12/2026) — 8.0 giờ / bạn (16.0 giờ / nhóm)

| Thành viên | Vai trò | Công việc đã làm | Số giờ |
|---|---|---|---:|
| **Lâm Huy Bách**<br/>(`24110165`) | Dựng cảnh báo SNS/EventBridge, Remediation 10 controls & minh chứng | 1. Tạo SNS Topic `sechub-alerts` (confirm email), Security Hub Custom Action `SendToSNS`, EventBridge Rule `sechub-custom-action-to-sns` (dùng resource-based policy né `iam:CreateRole`) và kiểm thử email ASFF + CloudWatch Metrics (24/12) | 2.0 |
| **Lâm Huy Bách**<br/>(`24110165`) | Dựng cảnh báo SNS/EventBridge, Remediation 10 controls & minh chứng | 2. Thực hiện remediation nhóm EC2/VPC: `EC2.19` (đóng SSH `::/0`), `EC2.2` (xóa rules 2 Default SG), `EC2.7` (bật EBS default encryption), `EC2.6` (Flow Logs 2 VPC về S3), `EC2.9` (tắt auto-assign Public IPv4 & Stop EC2) (24/12 – 25/12) | 2.5 |
| **Lâm Huy Bách**<br/>(`24110165`) | Dựng cảnh báo SNS/EventBridge, Remediation 10 controls & minh chứng | 3. Thực hiện remediation nhóm SSM/S3 & kiểm chứng IAM: `SSM.4`, `S3.1`, `S3.8`, `S3.5` (SSL policy 2 buckets), `S3.14` (Versioning 2 buckets), kiểm chứng lỗi `IAM.7` (`iam:UpdateAccountPasswordPolicy`) và Triage GuardDuty (25/12) | 2.0 |
| **Lâm Huy Bách**<br/>(`24110165`) | Dựng cảnh báo SNS/EventBridge, Remediation 10 controls & minh chứng | 4. Chụp & sắp xếp 24 ảnh minh chứng trong `evidence/week3/`, lưu 3 file cấu hình JSON vào `configs/`, đo After Security Score (`83%`), End Lab (`Used $0.3 of $50`) và đẩy lên GitHub (25/12) | 1.5 |
| **Tổng Tuần 3 (Lâm Huy Bách)** | | | **8.0** |
| **Võ Công Danh**<br/>(`24110010`) | Thiết kế policy JSON, phân tích Before/After & hoàn thiện báo cáo Tuần 3 | 1. Soạn cấu hình JSON cho EventBridge Event Pattern (`SendToSNS`) và S3 SSL-only Bucket Policies (`sechub-demo` & `sechub-config`) đảm bảo giữ nguyên quyền AWS Config & Flow Logs (23/12 – 24/12) | 2.0 |
| **Võ Công Danh**<br/>(`24110010`) | Thiết kế policy JSON, phân tích Before/After & hoàn thiện báo cáo Tuần 3 | 2. Đối chiếu kết quả đánh giá 10 controls trên Security Hub (`SSM.4`, `EC2.9`, `S3.8`, `S3.14` đã `Passed` vs. 6 controls chờ periodic rollup) và phân tích kỹ thuật sự thay đổi điểm `36% (18/50)` → `83% (320/376)` (25/12) | 2.5 |
| **Võ Công Danh**<br/>(`24110010`) | Thiết kế policy JSON, phân tích Before/After & hoàn thiện báo cáo Tuần 3 | 3. Rà soát toàn bộ 24 ảnh minh chứng (`evidence/week3/`), biên tập `evidence/week3/README.md`, `reports/week03.md` và cập nhật `README.md` (25/12) | 2.0 |
| **Võ Công Danh**<br/>(`24110010`) | Thiết kế policy JSON, phân tích Before/After & hoàn thiện báo cáo Tuần 3 | 4. Đồng bộ `WORKLOG.md` Tuần 3 (8.0h/thành viên), kiểm tra điều kiện nộp bài Markdown theo rubric và commit cập nhật lên GitHub (25/12) | 1.5 |
| **Tổng Tuần 3 (Võ Công Danh)** | | | **8.0** |
