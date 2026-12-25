# Cấu hình JSON Tuần 3

- `eventbridge-custom-action-pattern.json`: Event pattern của EventBridge Rule `sechub-custom-action-to-sns`, bắt sự kiện Custom Action `SendToSNS` từ AWS Security Hub và chuyển tới SNS Topic `sechub-alerts` (dùng resource-based policy để tránh lỗi `iam:CreateRole` trên Learner Lab).
- `s3-demo-ssl-policy.json`: Bucket Policy `AllowSSLRequestsOnly` chặn truy cập non-HTTPS (`aws:SecureTransport = false`) cho bucket `sechub-demo-945380612572` (khắc phục `S3.5`).
- `s3-config-policy.json`: Bucket Policy hoàn chỉnh cho bucket `sechub-config-945380612572`, giữ nguyên quyền ghi của AWS Config & VPC Flow Logs và bổ sung `AllowSSLRequestsOnly` (khắc phục `S3.5`).
