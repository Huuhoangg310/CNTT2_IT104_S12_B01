# Phiếu kết quả đo trang cũ

Họ tên: Nguyễn Hữu Hoàng
Lớp: CNTT2
Trình duyệt và phiên bản (chrome://version hoặc edge://version): Chorme
| Việc đo (chế độ thiết bị, 390 px) | Kết quả bạn thấy |
|---|---|
| Trang cũ, chưa có thẻ viewport: thẻ Console gõ `innerWidth` (bề rộng trang dựng) | 980 px; `scrollWidth` là 980 px. Trang bị thu nhỏ còn khoảng 0,4 lần; chữ menu 14 px chỉ hiện khoảng 5,6 px. |
| Sau khi thêm thẻ viewport, trước khi xóa Bố cục cũ: trang rộng bao nhiêu (gõ `document.documentElement.scrollWidth`); khối nào thò ra mép phải | 512 px (`innerWidth` và `scrollWidth` ). Khung lọc rộng 240 px, thẻ sản phẩm rộng 200 px không co, cộng thêm khoảng cách và vùng đệm nên nội dung tràn khỏi màn hình 390 px. |
| Cùng lúc đó: chiều cao một liên kết menu và nút "Thêm vào giỏ" | Liên kết menu cao 42,4 px, chữ bị xuống hai dòng. Nút "Thêm vào giỏ" cao 24,8 px. Cả hai đều dưới 44 px. |
| Sau khi làm xong bài: `innerWidth` và `document.documentElement.scrollWidth` ở 390 px | innerWidth = 390 px; scrollWidth = 390 px. Nội dung xếp dọc, ảnh giữ đúng tỷ lệ, không cuộn ngang. |