# MS HUYEN ENGLISH
1. Giải nén ZIP. Mở https://app.netlify.com/drop, đăng nhập và kéo thư mục chứa index.html vào. Chọn tên site nếu còn khả dụng.
2. Chia sẻ URL HTTPS. Nút Share link sao chép URL có hash lớp và Unit.
3. Dữ liệu gốc chưa được cung cấp: tất cả Unit đang cập nhật. Số Unit theo yêu cầu, chưa xác minh Book Map. Không có câu hỏi giả.
4. Tải JSON template trong mục quản lý. Điền nội dung đã duyệt vào data/library.json theo cấu trúc programmes > units > cards. Giữ ID duy nhất trong mỗi cấp. Mỗi card có question, answer, vocabulary (word, ipa, meaning), structure, followUp. Viết hoa âm tiết nhấn trong word; giao diện in đậm từ. Nhập JSON là bản xem thử lưu cục bộ; xuất JSON rồi thay file data/library.json, triển khai lại cùng site để mọi người nhận bản mới. Xóa localStorage của site để bỏ bản xem thử cũ.
5. Giọng đọc phụ thuộc trình duyệt/hệ điều hành; không bảo đảm giọng nam bản xứ. Tiến độ lưu trên thiết bị, không đồng bộ. Không có phân quyền quản trị; mọi dữ liệu xuất bản đều công khai.
6. Mở qua HTTP/HTTPS, không mở file HTML trực tiếp vì fetch JSON có thể bị chặn. Có thể thử bằng python -m http.server 8000 nếu đã cài Python.
