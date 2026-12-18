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
| **Lâm Huy Bách**<br/>(`24110165`) | Triển khai AWS cốt lõi & thu thập minh chứng | 1. Cấu hình S3 Bucket Policy cho `sechub-config-945380612572` và kích hoạt AWS Config Recorder (`Continuous`, Service-Linked Role) tại `us-east-1` | 2.0 |
| **Lâm Huy Bách**<br/>(`24110165`) | Triển khai AWS cốt lõi & thu thập minh chứng | 2. Bật AWS Security Hub CSPM (`FSBP v1.0.0`, `CIS v1.4.0`), bật Amazon GuardDuty (+ 479 sample findings) và xác minh findings tổng hợp về Security Hub | 2.0 |
| **Lâm Huy Bách**<br/>(`24110165`) | Triển khai AWS cốt lõi & thu thập minh chứng | 3. Hoàn thiện `sechub-public-subnet-1` + `sechub-igw`, khởi chạy EC2 `sechub-demo-ec2` (`t3.micro`, `LabInstanceProfile`), kiểm chứng lỗi quyền Amazon Inspector (`inspector2:BatchGetAccountStatus`) và Stop EC2 cuối buổi | 2.5 |
| **Lâm Huy Bách**<br/>(`24110165`) | Triển khai AWS cốt lõi & thu thập minh chứng | 4. Chụp & phân loại 14 ảnh minh chứng trong `evidence/week2/`, ghi nhận Initial Security Score (`36%`), cập nhật báo cáo & đẩy lên GitHub | 1.5 |
| **Tổng Tuần 2 (Lâm Huy Bách)** | | | **8.0** |
| **Võ Công Danh**<br/>(`24110010`) | Phân tích findings, rà soát kỹ thuật & báo cáo | 1. Nghiên cứu chi tiết các controls trong FSBP v1.0.0 & CIS v1.4.0, phân loại nhóm lỗi khắc phục được và nhóm bị giới hạn bởi Learner Lab IAM | 2.5 |
| **Võ Công Danh**<br/>(`24110010`) | Phân tích findings, rà soát kỹ thuật & báo cáo | 2. Đối chiếu kết quả quét thực tế (`36%`: FSBP `39%`, CIS `18%`), lập danh sách mục tiêu ≥ 10 findings cần khắc phục ở Tuần 3 kèm phương án sửa | 2.5 |
| **Võ Công Danh**<br/>(`24110010`) | Phân tích findings, rà soát kỹ thuật & báo cáo | 3. Rà soát bộ 14 ảnh minh chứng (`evidence/week2/`), kiểm tra chéo Account ID / Region / thời gian chụp và tính nhất quán kỹ thuật của `reports/week02.md` | 2.0 |
| **Võ Công Danh**<br/>(`24110010`) | Phân tích findings, rà soát kỹ thuật & báo cáo | 4. Chuẩn bị kịch bản cấu hình Custom Action → EventBridge → SNS cho Tuần 3, tổng hợp `WORKLOG.md` và rà soát bài nộp Markdown trên website | 1.0 |
| **Tổng Tuần 2 (Võ Công Danh)** | | | **8.0** |
