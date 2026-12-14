## P4. Phản biện trang tuyển thành viên do AI viết

- Mức: Phân tích (nâng cao, bắt buộc khi được giao)
- Mức AI: AI-2 (được nhờ AI giải thích thông báo của công cụ và đề xuất cách sửa; mọi đề xuất phải tự kiểm chứng và ghi vào nhật ký)
- Kiến thức: cả bốn lesson của buổi

**Bối cảnh.** Bạn Quân, đội phó đội tình nguyện Nắng Sớm, nhờ trợ lý AI viết trang tuyển thành viên. Trên máy tính trang trông gần ổn nên Quân định gửi cho cả khoa. Phần lớn sinh viên sẽ mở bằng điện thoại, một số dùng trình đọc màn hình; họ không đọc được lịch tập huấn thì đợt tuyển hụt người. Quân nhờ bạn kiểm lại.

**Yêu cầu.** Trang `trang-ai.html` có một số vấn đề thuộc phạm vi buổi học; đề không nói bao nhiêu và ở đâu.

1. Dùng ít nhất ba công cụ: trình kiểm W3C, chế độ thiết bị 390 px, thẻ Elements. Tự tìm lỗi bằng công cụ; chỉ hỏi AI về thông báo đã tìm thấy.
2. Với mỗi vấn đề: chỉ ra dòng, nêu hậu quả với người xem, sửa trong tệp.
3. Ghi nhật ký giữ - sửa - loại bỏ, ít nhất 5 dòng, trong đó ít nhất 2 dòng "Giữ" cho đoạn đã soát và thấy đúng.

Tệp phát: `P4.zip` (link sẽ gắn trên LMS).

**Đầu vào.** `trang-ai.html`, `images/doi-tinh-nguyen.png` (ảnh gốc 400 x 240 px), trong thư mục `P4`.

**Đầu ra.** Tệp `trang-ai.html` đã sửa (trình kiểm không lỗi, không cảnh báo; ở 390 px đọc được, không cuộn ngang) và tệp `nhat_ky.md` theo mẫu, dòng đầu là ví dụ:

| Đoạn mã (dòng) | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| `<html lang="vi">` (dòng 2) | Giữ | Nội dung tiếng Việt, khai báo đúng ngôn ngữ | Trình kiểm không báo gì về dòng này |
| ... | Giữ, Sửa hoặc Loại bỏ | ... | Thông báo của công cụ, số đo, ảnh chụp |
