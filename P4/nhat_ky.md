# Nhật ký phản biện trang tuyển thành viên đội tình nguyện Nắng Sớm

| Đoạn mã (dòng) | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| `<html lang="vi">` (dòng 2) | Giữ | Nội dung tiếng Việt, khai báo đúng ngôn ngữ | Trình kiểm không báo gì về dòng này |
| `<meta charset="UTF-8">` (dòng 4) | Giữ | Khai báo bảng mã UTF-8 giúp hiển thị tiếng Việt có dấu chính xác. | Kiểm tra trên trình duyệt, nội dung tiếng Việt hiển thị bình thường. |
| `<img>` (dòng 9) | Sửa | Ảnh ban đầu thiếu thuộc tính `alt`, khiến người sử dụng trình đọc màn hình không biết nội dung ảnh. | W3C báo lỗi: Error: An img element must have an alt attribute, except under certain conditions. For details, consult guidance on providing text alternatives for images. From line 9, column 5; to line 9, column 67|
| `<td rowspan="2">Hội trường A2</td>` (dòng 35) | Sửa | Ô đã gộp hai hàng nhưng hàng thứ hai vẫn có thêm một ô địa điểm, khiến bảng có số cột không đồng nhất. | W3C cảnh báo: A table row was 4 columns wide and exceeded the column count established by the first row (3). From line 35, column 33; to line 36, column 13 |
| `<h1>Đội tình nguyện Nắng Sớm tuyển thành viên</h1>` (dòng 8) | Giữ | Trang có một tiêu đề chính `h1`, thể hiện rõ nội dung và chủ đề của trang. | Kiểm tra bằng thẻ Elements, xác nhận trang có một `h1`. |
| `<a href="https://example.com/nang-som/phieu-dang-ky" target="_blank" rel="noopener">` (dòng 55) | Giữ | Liên kết mở phiếu đăng ký ở tab mới và có `rel="noopener"` theo đúng quy ước. | Kiểm tra mã nguồn bằng thẻ Elements. |
