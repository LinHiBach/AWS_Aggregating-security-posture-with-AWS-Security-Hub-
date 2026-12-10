# Aggregating Security Posture with AWS Security Hub

- **Nhóm chủ đề:** Security & Compliance  
- **Môn học:** Cloud Computing – Đợt 2, HK1 2026–2027  
- **Giảng viên hướng dẫn:** Huỳnh Xuân Phụng  
- **Nhóm thực hiện:** `24110010` – `24110165` *(nhóm 2 sinh viên)*  
- **Môi trường:** AWS Academy Learner Lab (`Account ID: 9453-8061-2572`, Region: `us-east-1`)

---

## Mục tiêu đồ án (4 tuần)
Kích hoạt **AWS Security Hub CSPM** với các bộ tiêu chuẩn **FSBP** và **CIS**, tổng hợp findings từ **AWS Config**, **Amazon GuardDuty** và **Amazon Inspector** theo chuẩn **ASFF**, khắc phục tối thiểu **10 findings** (so sánh Security Score trước và sau), xây dựng **Custom Action → EventBridge → SNS (Email)**, đồng thời ghi nhận các controls không thể khắc phục do giới hạn IAM của AWS Learner Lab.

---

## Cấu trúc thư mục (Gọn nhẹ – Chuẩn nộp bài)
```text
project_aws/
├── README.md                          # Tổng quan dự án
├── WORKLOG.md                         # Nhật ký giờ làm việc hàng tuần (≥ 8h/tuần/SV)
├── reports/
│   └── week01.md                      # Báo cáo Week 1 đầy đủ (Lý thuyết, Kiến trúc, Tài nguyên, Minh chứng, IAM, AI)
├── diagrams/
│   └── architecture_4weeks.drawio     # Sơ đồ kiến trúc AWS (mở bằng app.diagrams.net để xuất PNG)
└── evidence/
    └── week1/                         # 7 ảnh minh chứng Week 1 + README.md tóm tắt minh chứng
```

---

## Tiến độ hiện tại — Week 1
- **Hạ tầng nền tảng (`us-east-1`):**
  - IAM: Xác minh `LabRole` & `LabInstanceProfile` có sẵn (không tạo IAM mới).
  - VPC: `sechub-vpc` (`vpc-0812455e91a008f17`, `10.0.0.0/16`, không NAT Gateway).
  - Security Group: `sechub-demo-sg` (`sg-087a3dd5560f7da37`, Inbound `SSH 22` từ `::/0` chuẩn bị test Week 2).
  - Amazon S3: `sechub-config-945380612572` (chặn public) & `sechub-demo-945380612572` (tắt chặn public để test).
  - Tags bắt buộc đã áp dụng: `Project=SecurityHubPosture`, `Owner=24110010-24110165`.
- **Chi phí cuối buổi Week 1:** `Used $0 of $50` (xác minh lúc `21:58 10/12/2026`).
- **Xem chi tiết báo cáo:** [reports/week01.md](reports/week01.md) | **Nhật ký làm việc:** [WORKLOG.md](WORKLOG.md)
