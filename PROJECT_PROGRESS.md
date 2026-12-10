# Tiến độ đồ án (Project Progress)

*Cập nhật lần cuối: 2026-12-10 21:15 (UTC+07:00)*

## Đã hoàn thành / đã xác minh thực tế
- **Khởi tạo bộ tài liệu quản lý dự án** (`README.md`, `PROJECT_CONTEXT.md`, `PROJECT_REQUIREMENTS.md`, `ARCHITECTURE.md`, `WEEK01_CHECKLIST.md`, `EVIDENCE_LOG.md`, `IAM_LIMITATIONS.md`, `WORKLOG.md`, `AI_USAGE.md`, `reports/week01.md`).
- **Xác minh môi trường AWS Learner Lab:** Account ID `9453-8061-2572`, Region `us-east-1` (US East - N. Virginia), User `voclabs/user5750019=24110165@student.hcmute.edu.vn`.
- **Xác minh IAM (`W1-03_labrole-profile.png.png`):** Tồn tại sẵn `LabRole` và `LabInstanceProfile` với 7 policies gắn kèm (cần chụp lại có đồng hồ taskbar Windows để đủ trường thời gian).
- **Khảo sát Security Hub & Security Hub CSPM (`W1-04_securityhub-survey.png.png`, `W1-06_cspm-before-enable.png.png`):** Đã chụp đủ Account ID, Region `us-east-1`, thời gian (`20:57` & `20:59 12/10/2026`). Xác nhận Console yêu cầu bật **AWS Config** trước và hỗ trợ **FSBP v1.0.0**, **CIS v1.2.0 / v1.4.0 / v3.0.0 / v5.0.0**.
- **Tạo file sơ đồ kiến trúc Draw.io:** `diagrams/architecture_4weeks.drawio` (dùng AWS Architecture Icons 4, tách đúng Account / Region `us-east-1` / VPC; sinh viên cần mở trên `app.diagrams.net` kiểm tra trực quan và xuất PNG).
- **Nâng cấp nội dung lý thuyết & nghiên cứu 6 dịch vụ trong `reports/week01.md`.**

## Chưa hoàn thành (Cần chốt trước deadline Week 1)
- [ ] Lưu ảnh `W1-01_lab-status.png` (trạng thái Learner Lab + budget + giờ) vào thư mục `project_aws`.
- [ ] Chụp lại `W1-03_labrole-profile.png` có hiển thị đồng hồ taskbar Windows (và đổi bỏ đuôi `.png.png` thừa trên 3 ảnh cũ).
- [ ] **Bước 2 thực hành AWS:** Tạo hạ tầng nền tảng tại `us-east-1` (`sechub-vpc`, `sechub-demo-sg`, S3 bucket nền tảng) và gắn tags `Project=SecurityHubPosture`, `Owner=24110165`.
- [ ] Chụp các ảnh minh chứng Foundation (`W1-05_foundation-vpc-sg.png`, `W1-07_foundation-s3.png`, `W1-08_tags.png`) và ảnh kiểm tra cuối buổi (`W1-09_end-session.png`).
- [ ] Mở `diagrams/architecture_4weeks.drawio` trên `app.diagrams.net`, rà soát và xuất file `diagrams/architecture_4weeks.png` để chèn vào báo cáo.
- [ ] Điền thông tin thành viên, giờ thực tế (≥ 8h/SV) vào `WORKLOG.md` và hoàn thiện bản nộp cuối của `reports/week01.md`.
- [ ] Khởi tạo Git repository và commit toàn bộ hồ sơ Week 1 (kiểm tra không lộ credentials).

## Việc tiếp theo ngay lúc này
Thực hiện **Bước 2 trên AWS Console (`us-east-1`)**: Tạo VPC `sechub-vpc`, Security Group `sechub-demo-sg`, S3 bucket nền tảng và gắn tags `Project` & `Owner`, sau đó chụp ảnh gửi kiểm tra.
