# Phiếu kết quả đo trang cũ

# Phiếu kết quả đo trang cũ

Họ tên: Ngô Hoàng Huy
Lớp: CNTT 2
Trình duyệt và phiên bản (chrome://version hoặc edge://version): Google Chrome 159.0.8154.113 (64-bit)

| Việc đo (chế độ thiết bị, 390 px) | Kết quả bạn thấy |
|---|---|
| Trang cũ, chưa có thẻ viewport: thẻ Console gõ `innerWidth` (bề rộng trang dựng) | 980 px |
| Sau khi thêm thẻ viewport, trước khi xóa Bố cục cũ: trang rộng bao nhiêu (gõ `document.documentElement.scrollWidth`); khối nào thò ra mép phải | 512 px; thẻ sản phẩm tràn khỏi .product-grid sang phải |
| Cùng lúc đó: chiều cao một liên kết menu và nút "Thêm vào giỏ" (rê chuột trong thẻ Elements) | Liên kết menu sản phẩm: 42,4 px; Thêm vào giỏ: 24,8 px |
| Sau khi làm xong bài: `innerWidth` và `document.documentElement.scrollWidth` ở 390 px | innerWidth: 390 px; scrollWidth: 390 px |


Ghi chú: Các số trước khi dọn bố cục được đo trên bản gốc; viewport được thêm tạm qua Elements. Số sau được đo trên bản làm việc.