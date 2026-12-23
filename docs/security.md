# Plugin chạm được những gì

Plugin chạy ngay trong trang của ứng dụng, giống Obsidian. API `gnas` không đưa token, nhưng đó **không phải hàng rào**: mã plugin có thể

- đọc `localStorage` và IndexedDB của ứng dụng, gồm token đăng nhập, tức là làm được mọi việc tài khoản làm được (kể cả quyền quản trị nếu tài khoản có);
- đọc và sửa mọi thứ trên màn hình;
- gửi dữ liệu ra mạng.

Plugin không chạm được secret phía server.

Những gì đang bảo vệ người dùng: chế độ hạn chế bật mặc định, cảnh báo trước khi bật, duyệt tay từng phiên bản, ghim SHA-256, blocklist thu hồi từ xa, plugin tắt trên bản di động. Duyệt mã không bảo đảm phát hiện mọi mã xấu.

Người dùng gặp sự cố: mở app với `?restricted=1` rồi gỡ plugin.

Báo lỗ hổng: dùng **Security → Report a vulnerability** của repo này.
