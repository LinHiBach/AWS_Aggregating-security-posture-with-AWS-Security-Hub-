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
- `diagrams/`: Sơ đồ kiến trúc hệ thống
- `evidence/week1/`: Ảnh minh chứng thực hành tuần 1
- `WORKLOG.md`: Nhật ký công việc hàng tuần

## Tiến độ Tuần 1
- Kiểm tra `LabRole` và `LabInstanceProfile` trên AWS Learner Lab.
- Khảo sát Security Hub và Security Hub CSPM tại region `us-east-1`.
- Thiết lập hạ tầng nền gồm `sechub-vpc`, `sechub-demo-sg` và 2 S3 buckets (`sechub-config-945380612572`, `sechub-demo-945380612572`), gắn tag `Project` và `Owner`.
- Hoàn thiện sơ đồ kiến trúc và báo cáo tuần 1.
