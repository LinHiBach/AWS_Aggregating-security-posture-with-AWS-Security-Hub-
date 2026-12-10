# Nhật ký minh chứng (Evidence Log)

**Account ID:** `9453-8061-2572` | **Region:** `us-east-1` (N. Virginia) | **Múi giờ:** `UTC+07:00`  
**Thư mục lưu ảnh chuẩn:** `evidence/`

## Bảng tổng hợp minh chứng thực tế Week 1

| Mã ảnh | File trong `evidence/` | Thời gian chụp (UTC+07:00) | Account ID / Region | Nội dung xác minh thực tế | Đáp ứng yêu cầu | Trạng thái |
|---|---|---|---|---|---|---|
| **W1-01** | `evidence/W1-01_lab-status.jpg` | `2026-12-10 21:58` | AWS Academy Learner Lab | Chấm xanh **AWS**, Budget **`Used $0 of $50`**, còn `02:43` phiên, không lộ credentials | Môi trường / chi phí cuối buổi | ✅ Đạt 10/10 |
| **W1-02** | `evidence/W1-03_labrole-profile.png` | Chưa có taskbar *(Role created 20:41)* | `9453-8061-2572` / IAM `Global` | `LabRole` (`arn:aws:iam::945380612572:role/LabRole`), `LabInstanceProfile`, 7 managed policies | W1-04 (IAM LabRole) | ✅ Đã xem *(nên chụp lại có taskbar)* |
| **W1-03** | `evidence/W1-04_securityhub-survey.png` | `2026-12-10 20:57` | `9453-8061-2572` / `us-east-1` | Khảo sát Security Hub v2 landing page (chưa bật) | Khảo sát dịch vụ | ✅ Đạt 10/10 |
| **W1-04** | `evidence/W1-06_cspm-before-enable.png` | `2026-12-10 20:59` | `9453-8061-2572` / `us-east-1` | Khảo sát `Enable AWS Security Hub CSPM`: xác nhận điều kiện bật AWS Config & standards **FSBP v1.0.0**, **CIS v1.2.0 / v1.4.0 / v3.0.0 / v5.0.0** | W1-01 / W1-02 | ✅ Đạt 10/10 |
| **W1-05** | `evidence/W1-05_foundation-vpc-tags.jpg` | `2026-12-10 21:29` | `9453-8061-2572` / `us-east-1` | VPC `sechub-vpc` (`vpc-0812455e91a008f17`, `10.0.0.0/16`, `Available`) + **tab Tags** (`Project=SecurityHubPosture`, `Owner=24110010-24110165`) + ghi nhận lỗi quyền `Route 53 Resolver DNS Firewall` | W1-04 (VPC) & W1-05 (Tags) | ✅ Đạt 10/10 |
| **W1-06** | `evidence/W1-07_foundation-sg.jpg` | `2026-12-10 21:34` | `9453-8061-2572` / `us-east-1` | Security Group `sechub-demo-sg` (`sg-087a3dd5560f7da37`) thuộc `vpc-0812455e91a008f17`, Inbound `SSH TCP 22` từ `::/0` | W1-04 (Networking) | ✅ Đạt 10/10 |
| **W1-07** | `evidence/W1-08_foundation-s3.jpg` | `2026-12-10 21:40` | `9453-8061-2572` / `us-east-1` | 2 S3 Buckets tại `us-east-1`: `sechub-config-945380612572` (tạo 21:38:04) và `sechub-demo-945380612572` (tạo 21:39:55) | W1-04 (S3) | ✅ Đạt 10/10 |
