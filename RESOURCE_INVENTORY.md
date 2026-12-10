# Danh mục tài nguyên AWS (Resource Inventory)

**AWS Account ID:** `9453-8061-2572`  
**AWS Region:** `us-east-1` (US East - N. Virginia)  
**Quy ước Tags bắt buộc:** `Project = SecurityHubPosture`, `Owner = 24110010-24110165`

| STT | Dịch vụ | Tên / Định danh tài nguyên | Region | Cấu hình chính | Tags đã gắn | Trạng thái & Chi phí dự kiến | Tuần tạo |
|---|---|---|---|---|---|---|---|
| 1 | IAM | `LabRole` (`arn:aws:iam::945380612572:role/LabRole`) & `LabInstanceProfile` | Global | Có sẵn của AWS Learner Lab (7 managed policies, gồm `AmazonSSMManagedInstanceCore`) | Mặc định Lab | Có sẵn / $0 | Pre-existing |
| 2 | VPC | `sechub-vpc` (`vpc-0812455e91a008f17`) | `us-east-1` | CIDR `10.0.0.0/16`, 1 Public Subnet, IGW, Main RT `rtb-0eda16dd505849183`, **không tạo NAT Gateway** | `Project=SecurityHubPosture`, `Owner=24110010-24110165`, `Name=sechub-vpc` | Available / $0 | Week 1 |
| 3 | EC2 / Security Group | `sechub-demo-sg` (`sg-087a3dd5560f7da37`) | `us-east-1` | Thuộc `vpc-0812455e91a008f17`; Inbound rule cố ý mở `SSH TCP 22` từ `::/0` để test compliance Week 2 | `Project=SecurityHubPosture`, `Owner=24110010-24110165` | Active / $0 | Week 1 |
| 4 | Amazon S3 | `sechub-config-945380612572` | `us-east-1` | General purpose, **bật đủ 4 tùy chọn Block Public Access** (dự kiến làm delivery bucket cho AWS Config ở Week 2) | `Project=SecurityHubPosture`, `Owner=24110010-24110165` | Active (trống) / $0 | Week 1 |
| 5 | Amazon S3 | `sechub-demo-945380612572` | `us-east-1` | General purpose, cố ý **tắt Block Public Access** để tạo finding S3 ở Week 2 (không lưu dữ liệu nhạy cảm) | `Project=SecurityHubPosture`, `Owner=24110010-24110165` | Active (trống) / $0 | Week 1 |
