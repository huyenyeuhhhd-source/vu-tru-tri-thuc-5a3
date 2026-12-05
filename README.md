# Vũ trụ tri thức 5A3

**Mỗi ngày một bước tiến bộ.**  
Tiểu học Nam An Phụ

## Trạng thái nhánh khôi phục

Đây là bản khôi phục an toàn từ phiên bản ứng dụng học tập cũ. Chưa phải bản phát hành cuối cùng.

### Đã xử lý
- Thay HTML giao diện Grok bằng trang ứng dụng học tập tĩnh.
- Dùng bảng màu thương hiệu: navy `#07141c`, vàng sao `#e8b84a`, giấy ấm `#f4efe4`, xanh teal `#1f6f78`.
- Loại bỏ họ tên học sinh khỏi mã nguồn công khai; dùng mã thay thế HS01–HS31.
- Loại bỏ mật khẩu quản trị nhúng trong JavaScript.
- Loại bỏ kết nối Google Apps Script chưa được xác minh.
- Bổ sung lưu tiến độ cục bộ bằng localStorage.
- Thêm favicon SVG và cấu hình thông tin thương hiệu.

### Giới hạn
- Chỉ có bộ câu hỏi mẫu tuần 1 trong mã nguồn khôi phục. Tuần 2–35 hiện ở trạng thái chờ bổ sung nội dung đã được giáo viên xác nhận; không lặp câu hỏi tuần 1.
- Tiến độ chỉ lưu trên trình duyệt/thiết bị hiện tại; chưa đồng bộ đa thiết bị.
- HS01–HS31 là mã thay thế, không phải tài khoản đã xác thực. Không nhập thông tin cá nhân hoặc mật khẩu.
- Chưa có đăng nhập giáo viên hoặc cơ sở dữ liệu an toàn.
- Chưa có ảnh chia sẻ og.jpg; metadata văn bản đã được khai báo trong HTML.

## Chạy thử
Mở `index.html` trong trình duyệt hoặc bật GitHub Pages cho nhánh này để kiểm tra. Không coi đây là bản chính thức cho học sinh cho đến khi giáo viên kiểm tra nội dung và hệ thống lưu dữ liệu.
