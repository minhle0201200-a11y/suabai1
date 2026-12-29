# Phiếu kết quả đo trang cũ

Họ tên: Lê Minh
Lớp: CNTT2
Trình duyệt và phiên bản (chrome://version hoặc edge://version): Chromium 157 (số liệu mẫu theo đề)

| Việc đo (chế độ thiết bị, 390 px) | Kết quả bạn thấy |
|---|---|
| Trang cũ, chưa có thẻ viewport: thẻ Console gõ `innerWidth` (bề rộng trang dựng) | 980 |
| Sau khi thêm thẻ viewport, trước khi xóa Bố cục cũ: trang rộng bao nhiêu (gõ `document.documentElement.scrollWidth`); khối nào thò ra mép phải | 512 px; khung lọc 240 px và các thẻ sản phẩm rộng 200 px không co, vượt mép phải màn hình |
| Cùng lúc đó: chiều cao một liên kết menu và nút "Thêm vào giỏ" (rê chuột trong thẻ Elements) | Liên kết menu khoảng 44,8 px (14 px, bị bẻ thành 2 dòng); nút “Thêm vào giỏ” 25 px |
| Sau khi làm xong bài: `innerWidth` và `document.documentElement.scrollWidth` ở 390 px | `innerWidth`: 390; `scrollWidth`: 390 px |
