# Chơi cùng Sam

Game học cho bé 2 tuổi: con vật, màu sắc, đếm số, hình khối, cơ thể, đồ vật.
Chạy trên trình duyệt điện thoại, không cần cài đặt.

- `index.html` – toàn bộ game
- `sw.js` – lưu game vào máy để chơi khi không có mạng
- `manifest.webmanifest`, `icon-*.png` – tên và biểu tượng khi thêm ra màn hình chính

Khi sửa game, tăng `APP_VERSION` trong `index.html` và số `choi-cung-sam-vN` trong `sw.js`. Có mạng thì game luôn tải trang mới nhất.
