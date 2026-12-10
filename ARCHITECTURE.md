# Kiến trúc dự kiến 4 tuần

Trạng thái: chưa triển khai, chưa xác minh IAM. Một AWS Account Learner Lab, một Region dự kiến us-east-1; chỉ chốt sau khảo sát. Không cần Organizations hoặc cross-Region aggregation để tổng hợp nhiều nguồn dịch vụ trong cùng Region.

## Thành phần và luồng

1. Tài nguyên EC2/S3/network chỉ tạo theo nhu cầu kiểm thử. EC2 nếu dùng nằm trong subnet/VPC; các dịch vụ quản lý cấp Region nằm ngoài khung VPC.
2. GuardDuty/Inspector → Security Hub CSPM: findings từ tích hợp dịch vụ.
3. Config recorder → dữ liệu cấu hình → đánh giá controls của Security Hub CSPM → control findings. Không coi recorder là bộ dò mối đe dọa.
4. Tách biệt luồng trên với tích hợp kết quả Config rules → EventBridge → Security Hub CSPM nếu triển khai theo hỗ trợ hiện hành. Cần kiểm chứng thực tế quyền và dữ liệu; không mặc định mọi rule tự xuất hiện.
5. FSBP/CIS là standards trong Security Hub CSPM, không phải máy chủ hoặc dịch vụ trong VPC.
6. Sinh viên đánh giá/ưu tiên findings → sửa tài nguyên bằng quyền hiện có → chờ kiểm tra lại → lưu bằng chứng và score.
7. Người dùng chọn finding, chạy custom action → EventBridge rule khớp action ARN → SNS topic → email đã xác nhận. Đây là thông báo, không phải tự remediation.
8. CloudWatch theo dõi chỉ số rule/target nếu phù hợp; không tự giả định có log nội dung sự kiện nếu chưa cấu hình đích log.
9. LabRole là quyền có sẵn. LabInstanceProfile chỉ gắn EC2 khi cần và được phép. Không tạo hoặc sửa role/trust policy để né giới hạn.
10. S3 chỉ tạo nếu cơ chế Config đang dùng cần delivery bucket hoặc có nhu cầu lưu trữ xác định. Không đưa secrets vào bucket; bật chặn public cho bucket nội bộ.

## Điểm cần kiểm tra trước khi bật

Tài liệu hiện hành phân biệt Security Hub và Security Hub CSPM. Nếu bật cả hai, có cơ chế service-linked configuration recorder; nếu chỉ CSPM, có thể cần cấu hình Config recorder thủ công. Không áp dụng máy móc hướng dẫn cũ, không bật thêm sản phẩm chỉ để tránh thiết lập Config. Kiểm tra Console thực tế, IAM, tính phí và lựa chọn được cấp phép trước khi quyết định. FSBP/CIS/score thuộc phạm vi CSPM trong đồ án.

Nguồn: https://docs.aws.amazon.com/securityhub/latest/userguide/securityhub-setup-prereqs.html

## Phân kỳ

| Tuần | Thành phần dự kiến |
|---|---|
| 1 | Khảo sát Lab/role/hiện trạng, nền tảng cần thiết, tags; thiết kế và sơ đồ |
| 2 | Config/recording phù hợp, CSPM standards, GuardDuty/Inspector, kiểm thử và baseline |
| 3 | Remediation, custom action/EventBridge/SNS, CloudWatch, IaC nếu phù hợp |
| 4 | Kiểm thử tổng thể, score sau sửa, chi phí/cleanup, báo cáo/video |

Hiện chưa có tài nguyên Week 1 được xác nhận. Không vẽ kiến trúc dự kiến như ảnh chụp hạ tầng đã chạy.

## Hướng dẫn vẽ Draw.io

Sơ đồ chính cần cho Week 1: kiến trúc tổng thể dự kiến. Sơ đồ trình tự remediation là bổ sung, không bắt buộc thành hình riêng.

1. Mở diagrams.net, tạo Blank Diagram và lưu file `.drawio` vào `diagrams/`.
2. Mở More Shapes, tìm thư viện AWS đang có; dùng các biểu tượng đúng tên dịch vụ. Đối chiếu bộ chính thức: https://aws.amazon.com/architecture/icons/ . Nếu thư viện thiếu, nhập SVG từ gói chính thức thay vì dùng biểu tượng bất kỳ.
3. Vẽ khung AWS Account; bên trong là khung Region `us-east-1 — dự kiến`. Ghi Account ID là `[chưa xác minh]`, không tự điền.
4. Trái: VPC/Subnet/EC2 (tùy chọn); S3 đặt ngoài VPC. Phía trên ghi IAM LabRole có sẵn như quan hệ quyền, không vẽ như nguồn findings.
5. Giữa: AWS Config, Amazon GuardDuty, Amazon Inspector. Bên phải: AWS Security Hub, chú thích CSPM và FSBP/CIS.
6. Dưới Security Hub: Custom action → Amazon EventBridge → Amazon SNS → Email. Đường Config-rule integration qua EventBridge phải tách và ghi nhãn riêng để tránh nhầm với custom action.
7. Nối theo luồng đánh số ở trên; mũi tên liền cho dữ liệu/sự kiện, nét đứt cho quyền hoặc thao tác thủ công. Thêm chú giải. CloudWatch là ô giám sát tùy chọn ngoài VPC.
8. Kiểm tra vị trí icon, nhãn chiều dữ liệu và phân biệt dự kiến/đã triển khai. Xuất PNG/SVG kèm bản .drawio sau khi sinh viên kiểm tra.

Tên hình: **Hình 1. Kiến trúc tổng thể dự kiến của hệ thống tổng hợp tình trạng bảo mật trên AWS Learner Lab.**

Thuyết minh: Hệ thống sử dụng Security Hub CSPM để theo dõi standards và tập trung findings. AWS Config cung cấp dữ liệu phục vụ đánh giá cấu hình; GuardDuty và Inspector cung cấp các phát hiện trong phạm vi hỗ trợ. Custom action chuyển finding được chọn đến EventBridge và SNS để thông báo. Kiến trúc sẽ điều chỉnh sau khi xác minh quyền Learner Lab.
