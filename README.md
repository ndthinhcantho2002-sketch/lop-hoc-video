# Lớp học video (prototype)

Website xem video bài giảng có đăng nhập và phân quyền:

- **Quản trị (giáo viên):** tải video bài giảng lên, chọn khóa học từ danh sách thả xuống hoặc tạo khóa mới, quản lý khóa học, tạo tài khoản học sinh và ghi danh học sinh vào khóa.
- **Học sinh:** đăng nhập thấy ngay mục lục khóa học (khóa của em / khóa đang có), chọn khóa rồi chọn bài để xem. Trình phát không có nút tải, chặn chuột phải, có watermark tên và email học sinh chạy trên video.

## Chạy thử

Mở file `index.html` bằng trình duyệt (Chrome, Edge, Firefox). Không cần cài đặt gì.

Tài khoản thử (mật khẩu `123456`):

| Vai trò | Email |
|---|---|
| Quản trị | admin@demo.vn |
| Học sinh | an@demo.vn |
| Học sinh | ha@demo.vn |

## Giới hạn của bản prototype

- Tài khoản, khóa học và video chỉ lưu trong trình duyệt đang dùng (localStorage và IndexedDB).
- Mật khẩu chưa được mã hóa.
- Chặn tải chỉ ở mức giao diện.

## Hướng phát triển bản thật

- **Next.js** cho giao diện và API.
- **Supabase** cho đăng nhập, cơ sở dữ liệu và phân quyền (Row Level Security).
- **Bunny Stream** (hoặc VdoCipher) để lưu và phát video HLS, link xem có hạn, giới hạn domain, DRM và watermark.
