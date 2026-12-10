# Nhật ký hạn chế IAM & Dịch vụ trên AWS Learner Lab

Ghi nhận trung thực các giới hạn thực tế gặp phải trong quá trình triển khai trên Account `9453-8061-2572` (`us-east-1`).

| STT | Thời điểm (UTC+07:00) | Dịch vụ / Chức năng | Hiện tượng / Thông báo lỗi thực tế | Ảnh minh chứng | Đánh giá ảnh hưởng & Phương án xử lý |
|---|---|---|---|---|---|
| 1 | 2026-12-10 21:29 | VPC Details — Route 53 Resolver DNS Firewall rule groups | Hiển thị trạng thái đỏ `Failed to load rule groups` trên trang chi tiết `vpc-0812455e91a008f17` | `evidence/W1-05_foundation-vpc-tags.jpg` | `voclabs`/`LabRole` bị giới hạn quyền đọc Route 53 Resolver DNS Firewall. Không ảnh hưởng đến hạ tầng VPC/Security Hub của đồ án; ghi nhận làm bằng chứng giới hạn IAM Learner Lab. |
| 2 | *(Dự kiến kiểm chứng Week 2–3)* | Root Account / IAM Password Policy / AWS Organizations controls trong Security Hub FSBP & CIS | Learner Lab không cho phép tạo/sửa IAM User/Role hoặc truy cập Root Account | *(Bổ sung Week 2–3)* | Sẽ phân loại vào danh sách controls không thể remediate do giới hạn Learner Lab đúng yêu cầu giảng viên. |
