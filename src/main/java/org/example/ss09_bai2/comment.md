Phần 1 - Phân tích logic:
Tại sao if (guestName == null) vô dụng? 
Đoạn code kiểm tra if bên trong hàm không bao giờ được thực thi đối với khách mới là 
vì cơ chế Validation của Spring Boot diễn ra trước khi hàm được gọi:

Mặc định là Bắt buộc: Annotation @CookieValue mặc định có thuộc tính required = true.

Cản trở tại "Cửa khẩu": Khi một Request gửi đến, Spring sẽ kiểm tra xem trong Header của 
HTTP Request có Cookie tên là guest_name hay không.

Nếu không thấy, Spring lập tức ném ra MissingRequestCookieException và trả về lỗi 400 ngay tại tầng Filter/Interceptor.

Kết quả: Luồng xử lý bị ngắt ngay lập tức. Code bên trong hàm của bạn (từ dòng 3 đến dòng 8) chưa kịp chạy,
nên dòng check null trở nên hoàn toàn vô nghĩa.