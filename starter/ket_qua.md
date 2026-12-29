# Phiếu kết quả đo trang cũ

Họ tên: ...
Lớp: ...
Trình duyệt và phiên bản (chrome://version hoặc edge://version): ...

| Việc đo (chế độ thiết bị, 390 px) | Kết quả bạn thấy |
|---|---|
| Trang cũ, chưa có thẻ viewport: thẻ Console gõ `innerWidth` (bề rộng trang dựng) | `980` px (theo kết quả mẫu của đề bài). |
| Sau khi thêm thẻ viewport, trước khi xóa Bố cục cũ: trang rộng bao nhiêu (gõ `document.documentElement.scrollWidth`); khối nào thò ra mép phải | `512` px. Khung lọc (`.filter-panel`, rộng cố định 240 px) và các thẻ sản phẩm (`.product-card`, rộng cố định 200 px) làm nội dung vượt mép phải màn hình. |
| Cùng lúc đó: chiều cao một liên kết menu và nút "Thêm vào giỏ" (rê chuột trong thẻ Elements) | Liên kết menu cao khoảng `45` px do chữ 14 px bị xuống hai dòng; nút “Thêm vào giỏ” cao khoảng `25` px (theo kết quả mẫu của đề bài). |
| Sau khi làm xong bài: `innerWidth` và `document.documentElement.scrollWidth` ở 390 px | `innerWidth = 390` px; `document.documentElement.scrollWidth = 390` px. Không còn cuộn ngang. |
