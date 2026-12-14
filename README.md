# ASCII Christmas Tree 2026

## Chạy trên web

Trang web nằm trong `index.html` và vẫn dùng `assets/Christmas.mp3` làm nhạc mặc định. Nhấn **Bật nhạc** để phát như trước. Nút **Chọn nhạc** cho phép thay bằng tệp âm thanh từ thiết bị, link âm thanh trực tiếp, hoặc link video công khai từ YouTube, TikTok hay Facebook.

Tệp âm thanh và link âm thanh trực tiếp dùng các nút âm lượng của trang. Video từ YouTube, TikTok và Facebook được mở trong trình phát nhúng chính thức của nền tảng; dùng điều khiển âm thanh trên trình phát đó. Link mạng xã hội rút gọn hoặc video không công khai có thể không phát được. Trình duyệt cũng có thể yêu cầu nhấn phát trong trình nhúng.

Để tạo link mở trực tiếp chương trình bằng GitHub Pages:

1. Đẩy `index.html`, thư mục `assets/` và các tệp dự án lên GitHub.
2. Mở **Settings → Pages** trong repository.
3. Ở **Build and deployment**, chọn **Deploy from a branch**, nhánh `main`, thư mục `/(root)`, rồi nhấn **Save**.
4. Sau khi GitHub Pages hoàn tất triển khai, link trang sẽ hiện ở phần **Pages**. Mở link đó để chạy chương trình.

> Trình duyệt chặn tự phát âm thanh. Nhấn **Bật nhạc** hoặc nút phát trong trình nhúng để bắt đầu nghe.

## Điều khiển

- **Tạm dừng** hoặc `Space`: dừng/tiếp tục hoạt cảnh
- **Chạy lại** hoặc `R`: bắt đầu lại
- **↑ / ↓**: tăng/giảm tốc độ quay
- **− Tốc độ / + Tốc độ**: chỉnh tốc độ bằng nút cảm ứng trên điện thoại
- **Chọn nhạc**: chọn tệp, link âm thanh trực tiếp hoặc video từ nền tảng được hỗ trợ
- **Bật nhạc / Tắt nhạc** hoặc `M`: điều khiển tệp/link âm thanh
- **Âm lượng** hoặc `+ / -`: chỉnh âm lượng
- **Tắt tiếng** hoặc `0`: tắt tiếng/bật lại

## Chạy bản Python trên máy

Cài `pygame` rồi chạy. Bản Python vẫn dùng nhạc nền `assets/Christmas.mp3`:

```bash
python -m pip install pygame
python christmas_tree.py
```
