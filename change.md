# Lịch sử phiên bản — ERO-Invite-Suite

## [Version 2.0.0] - 2026-12-13

### Mới
- **Hợp nhất danh tính ứng dụng `ERO-Invite-Suite` v2.0.0:** Chuyển đổi toàn diện từ `PhanMemGuiThuMoi` v1.0.1 sang bộ ứng dụng Desktop hợp nhất dành cho Phòng Quan hệ Doanh nghiệp (Trộn Thư mời PDF/DOCX, Vá PDF ký số, Gửi Email 1-to-1 và Tự động cập nhật).
- **Phân hệ Trộn Thư mời PDF/DOCX đa cột:**
  - Tích hợp động cơ xử lý PDF-First cục bộ hỗ trợ mẫu `.pdf` (kể cả đã ký số, đóng mộc đỏ, bản scan, có mã QR) và `.docx`, cùng danh sách `.xlsx` / `.xlsm` / `.csv` / `.docx`.
  - Hỗ trợ ghép nhiều cột thông tin theo chuẩn căn lề *Hanging-Indent Centered Block*, tự xóa dòng giữ chỗ `Kính gửi: ……`, xem trước WYSIWYG (Ngắn nhất / Dài nhất / Ca tràn khe `OVERFLOW_BLOCKED`), và hỗ trợ gợi ý cấu hình tự động bằng AI (Gemini) hoặc thủ công 100% offline.
  - Xuất hàng loạt kèm `batch_manifest.json` chuẩn v1.1 lưu mã định danh bản ghi và mã băm SHA-256 từng tệp PDF.
- **Phân hệ Vá PDF đã ký số bảo vệ con dấu (Patcher):**
  - Tự động phát hiện vùng bảo vệ (mộc đỏ, chữ ký tay, ký nháy, dấu giáp lai) và chặn vá đè va chạm con dấu.
  - Hỗ trợ 4 chiến lược vá linh hoạt từng trang (`ELEMENT_PATCH`, `BODY_SWAP_PRESERVE_PROTECTED`, `REPLACE_PAGE`, `NO_CHANGE`), bake ảnh dấu sắc nét và dọn chữ ký số cũ bị vô hiệu hóa khi sửa file.
- **Cầu nối 1-Excel & Chuyển tiếp 1-Click sang Gửi Email 1-to-1:**
  - Dùng duy nhất 1 tệp Excel xuyên suốt từ Trộn Thư mời đến Gửi Email; nút chuyển tiếp 1-click tự động nạp danh sách và thư mục PDF vào Trình hướng dẫn Chiến dịch.
  - Đối chiếu định danh 100% chính xác dựa trên `batch_manifest.json` v1.1 kết hợp xác thực toàn vẹn SHA-256 tệp đính kèm trước khi gửi.
- **Kho bảo mật dùng chung (Shared Secret Vault):**
  - Lưu trữ mật khẩu SMTP/Gmail và khóa Gemini API mã hóa cấp hệ điều hành (Windows DPAPI / Electron safeStorage), dùng chung an toàn giữa phân hệ AI Trộn Thư mời và Gửi Email mà không lộ khóa ra đĩa hay nhật ký.
- **Hệ thống Tự cập nhật Dual-Mode + Offline/LAN:**
  - Hỗ trợ kiểm tra, tải và cài đặt tự động qua GitHub Releases công khai (`phongdoingoai/ERO-Invite-Suite-Releases`) cho cả bản cài đặt NSIS (`.blockmap` + SHA-512) và bản Portable (tự hoán đổi an toàn + xác thực SHA-256 `checksums.txt`).
  - Hỗ trợ cập nhật ngoại tuyến / mạng nội bộ LAN từ thư mục chia sẻ hoặc tệp `.exe` cục bộ kèm xác thực bắt buộc `checksums.txt` (chống hạ cấp, chống nhầm loại gói NSIS/Portable, chống giả mạo SHA-256).
  - Bổ sung **In-Flight Safety Guard**: Chặn cài đặt & khởi động lại khi đang có chiến dịch gửi email hoặc tiến trình trộn/vá PDF đang chạy.
- **Bộ tài liệu phát hành chuẩn hóa:**
  - Đóng gói kèm tài liệu Word tiếng Việt `Huong-dan-cai-dat-2.0.0.docx` và `Huong-dan-su-dung-2.0.0.docx` được xác thực toàn vẹn trong `checksums.txt` cùng kênh phát hành Zero-Code công khai (`LICENSE`, `README.md`, `change.md`).
