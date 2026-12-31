# Tây Ninh một ngày

Trang lịch trình food tour Tây Ninh thứ Bảy 16/1/2027, đi từ TP.HCM, có hoạt cảnh 3D và âm thanh.

Mở `index.html` bằng trình duyệt là chạy, không cần cài đặt. Cần có mạng để tải font chữ (Google Fonts). Không chạy được 3D thì trang tự dùng hoạt cảnh 2D.

Giá vé, giờ lễ và địa chỉ quán tra cứu ngày 31/12/2026, cần xác nhận lại trước khi đi.

## Nhạc

Bài "Việt Nam những chuyến đi" phát bằng trình phát YouTube nhúng, không có file nhạc trong repo. Không mở được YouTube thì trang dùng nhạc tự tạo.

## Video

[tay-ninh-16-1.mp4](tay-ninh-16-1.mp4): hoạt cảnh chuyến đi, 92 giây, 720p, nhạc nền tạo riêng cho trang.

## Lịch chung

Mục "Cả nhóm thêm lịch" chỉ hiện khi `DB` ở cuối `index.html` có địa chỉ Firebase Realtime Database. Dán nội dung `firebase-rules.json` vào tab Rules của database. Ai có link trang đều đọc, thêm, sửa, xóa được lịch chung.
