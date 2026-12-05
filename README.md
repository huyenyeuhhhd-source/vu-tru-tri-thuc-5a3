# Vũ trụ tri thức 5A3

**Mỗi ngày một bước tiến bộ.**  
Tiểu học Nam An Phụ

## Trạng thái nhánh khôi phục

Nhánh này khôi phục ứng dụng lớn hơn từ repository cũ và đưa nó về đúng vị trí `index.html` để chuẩn bị kiểm tra GitHub Pages. Đây vẫn là bản thử nghiệm, chưa phải bản phát hành chính thức.

## Thành phần đã khôi phục
- Bản đồ chương trình 35 tuần với các chủ đề Toán 5, Tiếng Việt 5 và Tiếng Anh 5.
- Bộ sinh câu hỏi theo tuần, ngày và môn; mỗi lượt tạo 7 câu cho môn đang chọn. Theo cấu trúc 35 tuần × 7 ngày × 3 môn × 7 câu, hệ thống có thể tạo tối đa 5.145 lượt câu hỏi.
- Các màn hình chọn phi hành gia, bản đồ hành tinh, làm bài, bảng vinh danh và quản trị.
- Bảng màu thương hiệu: navy `#07141c`, vàng sao `#e8b84a`, giấy ấm `#f4efe4`, xanh teal `#1f6f78`.
- Favicon tên lửa và metadata thương hiệu.
- Lưu tiến độ bằng localStorage khi chạy ngoài môi trường Grok.

## Bảo mật trong bản khôi phục
- Danh sách họ tên thật đã được thay bằng nhãn minh họa “Học sinh 01–31”.
- Tên giáo viên đã được thay bằng nhãn vai trò chung.
- Mã PIN giáo viên mặc định kiểu `5A3` đã bị vô hiệu hóa; quản trị chưa thể mở trên website công khai.
- URL Google Apps Script chưa xác minh không được nhúng sẵn; đồng bộ trực tuyến đang tắt.
- Bản thử nghiệm chỉ lưu tiến độ trên trình duyệt/thiết bị đang dùng. Đây không phải xác thực tài khoản, không đồng bộ đa thiết bị và không phù hợp để lưu dữ liệu cá nhân.

## Giới hạn cần kiểm duyệt
- 35 tuần có bản đồ chủ đề và bộ sinh câu hỏi theo danh mục. Câu hỏi được tạo theo quy tắc trong mã, không phải 5.145 câu hỏi tĩnh đã được giáo viên thẩm định từng câu.
- Giáo viên cần rà soát độ chính xác và mức độ bám sát kế hoạch dạy học trước khi dùng chính thức.
- Chức năng quản trị, đồng bộ Google Sheets và lưu dữ liệu tập trung cần được xây dựng bằng cơ chế xác thực/phía máy chủ an toàn trước khi triển khai thật cho học sinh.
- Ảnh chia sẻ `og.jpg` chưa có trong repository; hiện mới có metadata văn bản và favicon.

## Kiểm tra
- JavaScript nội tuyến đã được kiểm tra cú pháp.
- Cần tiếp tục kiểm thử thao tác trên trình duyệt thật, thiết bị di động, các luồng làm bài và GitHub Pages trước khi merge vào `main`.
