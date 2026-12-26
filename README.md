# NTZ QUICK

Ứng dụng Windows giúp mở nhanh game Roblox và Roblox Studio, có hẹn giờ tự vào game.

> **Early Access (v1.1.0).** Bản thử nghiệm, có thể còn lỗi.

## Tải về

Tải `.exe` ở trang [Releases](https://github.com/NTZStudio/NTZQUICK/releases) rồi mở lên, không cần cài Python.

File chưa được ký số nên Windows SmartScreen có thể cảnh báo.

## Tính năng

### Shortcut game
- Tạo ô game với tên, ảnh và phím tắt riêng.
- Bốn kiểu link: Normal, Deep Place, VIP Server và Studio.
- Tìm shortcut của bạn hoặc tìm game Roblox, xem thông tin game.

### Tự động vào game
Nằm ở **Game → Tự động**.
- **Khi mở máy:** vào game đã chọn sau số giây bạn đặt. Cần bật “Khởi động cùng Windows”.
- **Hẹn giờ:** lặp mỗi X giờ tại phút đã chọn (tính từ 0h), hoặc mỗi ngày một lần. Báo trước 30 giây.
- Tạo bao nhiêu ô hẹn giờ cũng được. Nếu trùng giờ, chỉ ô đứng trước được chạy.

Ứng dụng phải đang chạy thì hẹn giờ mới hoạt động.

### Studio và Player
- Mở Roblox Studio vào đúng Place ID.
- Tra cứu người chơi Roblox theo username.

### Khác
- Chạy ngầm ở khay hệ thống, khởi động cùng Windows.
- Chọn trang mặc định khi mở app.
- Tự cập nhật từ GitHub Releases, tắt được trong Setting.

## Cách dùng nhanh

1. Vào tab **Game**, bấm **+** để tạo shortcut.
2. Dán link game hoặc link server VIP, đặt phím tắt rồi lưu.
3. Muốn tự vào game thì mở trang **Tự động**, bấm vào một ô, chọn shortcut và giờ.

## Lỗi đã biết

- Hotkey ẩn/hiện app và `Ctrl+Shift+S` có thể không phản hồi.
- File dữ liệu bị hỏng có thể làm mất danh sách shortcut. Nên sao lưu `shortcuts.json`.
- Dữ liệu được lưu ở `%USERPROFILE%\OneDrive\Tài liệu\NTZ_QuickData`, kể cả trên máy không dùng OneDrive.

## Chạy từ mã nguồn

Cần có file `NTZ_QUICK.py`.

```bat
py -m pip install PyQt6 keyboard
py NTZ_QUICK.py
```

---

NTZ QUICK do NTZ Studio phát triển, không liên kết với Roblox Corporation.
