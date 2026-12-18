# Aggregating Security Posture with AWS Security Hub

- **Môn học:** Cloud Computing – Đợt 2, HK1 2026–2027
- **Nhóm chủ đề:** Security & Compliance
- **GVHD:** Huỳnh Xuân Phụng
- **Thành viên:**
  - Lâm Huy Bách – 24110165
  - Võ Công Danh – 24110010
- **Môi trường:** AWS Learner Lab (`us-east-1`)

## Giới thiệu
Đồ án sử dụng AWS Security Hub kết hợp với AWS Config, Amazon GuardDuty và Amazon Inspector để tổng hợp và đánh giá tình trạng bảo mật theo chuẩn FSBP và CIS. Sau khi ghi nhận điểm bảo mật ban đầu, nhóm thực hiện khắc phục tối thiểu 10 findings, cấu hình Custom Action gửi cảnh báo qua EventBridge đến SNS và ghi nhận các giới hạn IAM trên AWS Learner Lab.

## Cấu trúc thư mục
- `reports/week01.md`: Báo cáo tiến độ tuần 1
- `reports/week02.md`: Báo cáo tiến độ tuần 2
- `diagrams/`: Sơ đồ kiến trúc hệ thống
- `evidence/week1/`: Ảnh minh chứng thực hành tuần 1 (7 ảnh)
- `evidence/week2/`: Ảnh minh chứng thực hành tuần 2 (14 ảnh)
- `WORKLOG.md`: Nhật ký công việc hàng tuần

## Tiến độ thực hiện
- **Tuần 1 (Đã duyệt):** Kiểm tra `LabRole`/`LabInstanceProfile`, khảo sát Security Hub CSPM, dựng hạ tầng nền (`sechub-vpc`, `sechub-demo-sg`, 2 S3 buckets, Tags `Project`/`Owner`), hoàn thiện sơ đồ kiến trúc và báo cáo tuần 1.
- **Tuần 2:** Bật AWS Config Recorder (`sechub-config-945380612572`), bật Security Hub CSPM (`FSBP v1.0.0`, `CIS v1.4.0`), bật GuardDuty và xác minh `20+` findings đổ về Security Hub, hoàn thiện Public Subnet/IGW + EC2 `sechub-demo-ec2` (`t3.micro`, đã Stop cuối buổi), ghi nhận **Initial Security Score = 36%** (`FSBP 39%`, `CIS 18%`) và giới hạn IAM Amazon Inspector (`inspector2:BatchGetAccountStatus`).
