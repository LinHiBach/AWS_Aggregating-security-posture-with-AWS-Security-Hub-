# Evidence Tuần 1

Mỗi ảnh chụp màn hình cần thấy rõ Account ID (`9453-8061-2572`), Region (`us-east-1` / N. Virginia, hoặc `Global` cho IAM) và thời gian chụp (`UTC+07:00`).

| File | Nội dung | Thời gian | Người chụp |
|---|---|---|---|
| `01-lab-status.jpg` | AWS Academy Learner Lab → chấm xanh **AWS**, Budget `Used $0 of $50` cuối buổi | 10/12/2026 21:58 | 24110165 |
| `02-iam-labrole.png` | IAM → Roles → `LabRole` & `LabInstanceProfile` (7 policies có sẵn) | 10/12/2026 *(Created 20:41)* | 24110165 |
| `03-securityhub-survey.png` | Security Hub v2 → trang tổng quan tại `us-east-1` (trước khi bật) | 10/12/2026 20:57 | 24110165 |
| `04-cspm-before-enable.png` | Security Hub CSPM → yêu cầu bật AWS Config & danh sách standards (`FSBP v1.0.0`, `CIS v1.2.0–v5.0.0`) | 10/12/2026 20:59 | 24110165 |
| `05-vpc-and-tags.jpg` | VPC `sechub-vpc` (`vpc-0812455e91a008f17`, `10.0.0.0/16`) + tab Tags (`Project=SecurityHubPosture`, `Owner=24110010-24110165`) | 10/12/2026 21:29 | 24110165 |
| `06-security-group.jpg` | Security Group `sechub-demo-sg` (`sg-087a3dd5560f7da37`) thuộc `sechub-vpc`, Inbound `SSH TCP 22` từ `::/0` | 10/12/2026 21:34 | 24110165 |
| `07-s3-buckets.jpg` | S3 → danh sách 2 bucket tại `us-east-1`: `sechub-config-945380612572` và `sechub-demo-945380612572` | 10/12/2026 21:40 | 24110165 |
