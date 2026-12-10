# Bước 1 — Kiểm tra Learner Lab, Account, Region và budget

## 1. Mục tiêu

Xác nhận vào đúng môi trường, nhận diện Account/Region và ngân sách hiển thị. Chưa tạo tài nguyên hoặc enable dịch vụ bảo mật.

## 2. Yêu cầu tương ứng

Chuẩn bị nền tảng Week 1; triển khai thật trên Learner Lab; chỉ us-east-1/us-west-2; kiểm soát chi phí và lưu bằng chứng.

## 3. Kiến thức cần hiểu

Account là ranh giới tài khoản. Region là khu vực triển khai phần lớn tài nguyên. Learner Lab cung cấp phiên truy cập tạm thời; không cần tạo IAM user. Budget hiển thị có thể cập nhật trễ, không coi là chi phí thời gian thực.

## 4. Thao tác

1. Đăng nhập cổng lớp học AWS Academy của môn, mở khóa học rồi mở bài Learner Lab.
2. Đọc hướng dẫn/cảnh báo của Lab. Nếu chưa chạy, chọn Start Lab một lần; chờ trạng thái sẵn sàng theo giao diện thực tế. Không mở mục chứa credentials để chụp ảnh.
3. Ghi lại thời gian phiên và budget/credit hiển thị. Nếu không thấy, ghi “chưa quan sát được”, không suy ra bằng 0.
4. Chọn liên kết AWS để mở Management Console. Nếu trình duyệt chặn cửa sổ, chỉ cho phép cửa sổ của cổng Lab.
5. Mở menu tài khoản trên Console để quan sát Account ID và danh tính phiên. Không gửi token hoặc thông tin đăng nhập.
6. Chọn Region US East (N. Virginia), mã us-east-1, làm phương án khảo sát ban đầu. Nếu bị chặn, lưu lỗi; chưa tự đổi tài khoản hoặc tạo tài nguyên.
7. Chụp bằng chứng theo mục 8, rồi dừng và gửi ảnh/xác nhận. Chưa enable Security Hub, Config, GuardDuty hay Inspector.

Tên nút trong cổng AWS Academy có thể thay đổi theo lớp; chưa có ảnh môi trường của sinh viên để xác minh giao diện chính xác. Nếu khác hướng dẫn, gửi ảnh trang hiện tại đã che bí mật.

## 5. Lý do lựa chọn

Một Region giúp giảm nhầm lẫn và hạn chế triển khai trùng. us-east-1 thuộc danh sách cho phép; đây chưa phải kết luận mọi dịch vụ đều được IAM cho phép.

## 6–7. Kết quả mong đợi và kiểm tra

Vào được Console bằng phiên Learner Lab, thấy Account ID, Region us-east-1 và trạng thái/budget Lab. Chưa kết luận quyền dịch vụ hoặc role chỉ từ việc vào Console.

## 8. Minh chứng

- `W1-01_lab-status.png`: trạng thái Lab, budget và thời gian. Tên hình: Trạng thái AWS Learner Lab đầu phiên.
- `W1-02_console-region.png`: menu Account ID, Region và đồng hồ hệ thống có ngày giờ. Tên hình: Xác định tài khoản và Region sử dụng.
- Ảnh rõ chữ, không chứa credentials. Nếu không thể có đủ thông tin trong một ảnh, giữ bộ ảnh cùng phiên và ghi mối liên hệ, không sửa ảnh để giả dữ liệu.

## 9. Nội dung báo cáo

“Ngày [thật], sinh viên truy cập Learner Lab và quan sát tài khoản [thật] tại Region [thật]. Budget hiển thị [thật/chưa quan sát được]. Chưa bật các dịch vụ bảo mật trong bước khảo sát.”

## 10. Chi phí và giới hạn

Không coi Start/End Lab là cơ chế đảm bảo mọi tài nguyên ngừng tính phí. Không sửa/xóa tài nguyên sẵn có. Nếu hết phiên hoặc không truy cập được, lưu thông báo và thời điểm. Dừng ở đây để kiểm tra kết quả cùng người hướng dẫn.
