---
## 💡 Nhiệm Vụ
👤 **Trần Phan Tuyết Lan**  
- 💻 Developer – Xây dựng và phát triển hệ thống  
- 📑 Writer – Viết tài liệu & báo cáo  
- 🚀 Maintainer – Triển khai và bảo trì dự án#
 ---
🚀 File Sharing System
Hệ thống chia sẻ file trực tuyến, hỗ trợ xác thực người dùng, upload/download và quản lý file cá nhân.  
Được phát triển bằng **ASP.NET** + **MySQL**.
---
## ⚙️ Cách khởi chạy project
1. **Yêu cầu môi trường**
   - Visual Studio với workload **ASP.NET and Web Development**.
   - Hệ quản trị cơ sở dữ liệu **MySQL**.
2. **Chuẩn bị**
   - Tải source code hoặc clone repo:
     ```bash
     git clone https://github.com/TPTLan/FileSharing.git
     ```
   - Mở file solution:
     ```
     FileSharingSystem.sln
     ```
   - Nếu thư mục `Migrations` có file cũ → **xóa đi**.
   - Mở file `appsettings.json` và cấu hình `username` + `password` MySQL.

3. **Database**
   - Tạo database trống với tên **`filesharingdb`** (không cần tạo bảng).
4. **Migration**
   - Vào: `Tools` → `NuGet Package Manager` → `Package Manager Console`.
   - Chạy lần lượt:
     ```powershell
     Add-Migration InitialCreate
     Update-Database
     ```
5. **Khởi động dự án**
   - Sau khi migrate thành công, chạy dự án từ Visual Studio.
---
## ✨ Chức năng chính

### 🔑 Xác thực
- [x] Đăng ký tài khoản (kèm email xác thực, link kích hoạt có hiệu lực 5 phút).
- [x] Yêu cầu mật khẩu tối thiểu 6 ký tự, bao gồm số + chữ hoa + chữ thường + ký tự đặc biệt (trừ `/ \" ' *`).
- [x] Đăng nhập bằng tài khoản đã kích hoạt.
---
### 🏠 Trang chủ & Chia sẻ file
- Upload nhiều định dạng: hình ảnh, tài liệu, audio, video, nén/giải nén, font, csv, apk, iso...
- Tích hợp **quét virus** (API free → có thể chậm, yêu cầu re-upload nếu server quá tải).
- Thông báo trạng thái upload ở góc dưới trái.
- Nếu file có virus → từ chối upload.
- Hiển thị danh sách file (ngày đăng, dung lượng, loại file).
- Xem danh sách file cá nhân.
- Tải file trực tiếp.
- Mở trực tiếp trên web với các định dạng:
  - Tài liệu: `.pdf`, `.docx`, `.txt`
  - Hình ảnh: `.jpg`, `.png`, `.gif`...
  - Video: `.mp4`, `.avi`, `.mov`...
---
### 📂 Quản lý file
- Hiển thị danh sách file cá nhân (ngày đăng, dung lượng, loại file).
- Phân loại file (ảnh, tài liệu, excel...).
- Xóa file cá nhân.
- Tải về file.
- Tìm kiếm file theo tên.
- Xem profile cá nhân.
---
### 👤 Quản lý tài khoản
- Xóa tài khoản (xóa toàn bộ dữ liệu, muốn dùng lại phải đăng ký mới).
- Đổi mật khẩu (yêu cầu mật khẩu cũ hợp lệ).
- Đổi email đăng nhập.
---
## 📌 Ghi chú
- Hệ thống hiện tại sử dụng API quét virus miễn phí, nên thời gian phản hồi có thể chậm.
- Database chỉ cần tạo trống, migration sẽ tự động sinh bảng.
---
