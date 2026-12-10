# Yêu cầu và phạm vi

## Bắt buộc theo đề bài giảng viên

| ID | Yêu cầu | Giai đoạn |
|---|---|---|
| W1-01 | Nghiên cứu dịch vụ | Week 1 |
| W1-02 | Thiết kế kiến trúc | Week 1 |
| W1-03 | Vẽ sơ đồ | Week 1 |
| W1-04 | Thiết lập nền tảng phù hợp: VPC/IAM LabRole/S3… | Week 1; chọn tài nguyên theo nhu cầu, không mặc định tạo tất cả |
| W1-05 | Áp dụng tags | Week 1 và duy trì |
| F-01 | Bật Security Hub, standards FSBP/CIS và tích hợp | Triển khai lõi Week 2; tích hợp/kiểm thử tiếp Week 3 |
| F-02 | Score ban đầu và sau remediation | Week 2–4 |
| F-03 | Xử lý ít nhất 10 findings | Week 2–4 |
| F-04 | Custom action → EventBridge → SNS | Week 3 |
| F-05 | Ghi controls không sửa được do IAM | Mỗi khi gặp |
| G-01 | Tối đa 2 SV; tối thiểu 8 giờ/người/tuần; worklog | Mỗi tuần |
| G-02 | Thực thi trên Learner Lab; khai báo AI, giải thích được cấu hình | Xuyên suốt |
| G-03 | Region, LabRole, giới hạn EC2/EBS, tags, cleanup và chi phí | Xuyên suốt |
| G-04 | Ảnh Account ID/Region/thời gian, Git, báo cáo/sơ đồ, video ≤10 phút | Thu thập dần, chốt Week 4 |

Giới hạn: EC2 nano–large; ≤9 instances và ≤32 vCPU đang chạy mỗi Region; EBS ≤100 GB gp2/gp3. Không tạo IAM users/roles. Dừng/xóa theo yêu cầu sau mỗi buổi.

## Đề xuất tổ chức, không phải yêu cầu bắt buộc bổ sung

Một Region ban đầu, bảng inventory, quy ước tên file, các file quản lý Markdown, sơ đồ luồng thứ hai, Git remote riêng tư, mã IaC nếu phù hợp. Giảng viên chưa yêu cầu số trang, số ảnh cố định hoặc NAT Gateway/EC2 bắt buộc trong Week 1.

Kiểm tra LabRole/LabInstanceProfile là bước chuẩn bị theo yêu cầu hướng dẫn của sinh viên và ràng buộc dùng role có sẵn. Không suy ra rằng LabRole có đủ quyền cho mọi dịch vụ hoặc cho phép sửa trust policy.
