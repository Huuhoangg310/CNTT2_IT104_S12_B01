# Phiếu kết quả đo trang cũ

Họ tên: Nguyễn Hữu Hoàng
Lớp: CNTT2
Trình duyệt và phiên bản (chrome://version hoặc edge://version): Chorme
| Việc đo (chế độ thiết bị, 390 px) | Kết quả bạn thấy |
|---|---|
| Trang cũ, chưa có thẻ viewport: thẻ Console gõ `innerWidth` (bề rộng trang dựng) | 980 px; `scrollWidth` là 980 px. Trang bị thu nhỏ còn khoảng 0,4 lần; chữ menu 14 px chỉ hiện khoảng 5,6 px. |
| Sau khi thêm thẻ viewport, trước khi xóa Bố cục cũ: trang rộng bao nhiêu (gõ `document.documentElement.scrollWidth`); khối nào thò ra mép phải | 512 px (`innerWidth` và `scrollWidth` theo mẫu). Khung lọc rộng 240 px, thẻ sản phẩm rộng 200 px không co, cộng thêm khoảng cách và vùng đệm nên nội dung tràn khỏi màn hình 390 px. |
| Cùng lúc đó: chiều cao một liên kết menu và nút "Thêm vào giỏ" (rê chuột trong thẻ Elements) | Liên kết menu: chữ 14 px, dạng nội tuyến, bị xuống hai dòng; chiều cao thực tế cần đo lại trong Elements (line-height theo CSS là 22,4 px). Nút "Thêm vào giỏ": cao 25 px theo mẫu. |
| Sau khi làm xong bài: `innerWidth` và `document.documentElement.scrollWidth` ở 390 px | Theo mẫu: `innerWidth` = 390 px; `scrollWidth` = 390 px. Nội dung xếp dọc, ảnh co vừa khung và giữ tỷ lệ, không cuộn ngang. |
