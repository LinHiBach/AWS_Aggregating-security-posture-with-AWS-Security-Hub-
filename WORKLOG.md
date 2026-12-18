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
