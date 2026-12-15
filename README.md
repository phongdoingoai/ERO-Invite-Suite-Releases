# EAO-Invite-Suite

Bộ ứng dụng Desktop hợp nhất dành cho **Phòng Đối ngoại (EAO) — Trường Đại học Bách khoa - ĐHQG TP.HCM** (tác giả: **Vu Duc The - IAG Partnership Coordinator - EAO-HCMUT**), thực hiện trọn vẹn quy trình từ trộn thư mời đến gửi email cá nhân hóa 1-to-1 trên một tệp danh sách Excel duy nhất.

## Tính năng chính (v2.0.5)

- **Trộn Thư mời PDF/DOCX đa cột:** Hỗ trợ mẫu `.pdf` (kể cả PDF đã ký số, đóng mộc đỏ, bản scan, có mã QR) và `.docx`; điền tên đa cột chuẩn *Hanging-Indent Centered Block*, xem trước WYSIWYG, phát hiện tràn khe và xuất hàng loạt kèm `batch_manifest.json` v1.1 (SHA-256).
- **Vá PDF đã ký số bảo vệ con dấu (Patcher):** Cập nhật nội dung từ PDF mới lên PDF đã ký/đóng dấu mà vẫn tự động khoanh vùng bảo vệ mộc đỏ, chữ ký tay, ký nháy và dấu giáp lai; dọn chữ ký số cũ bị vỡ và xuất `patch_manifest.json`.
- **Cầu nối 1-Excel & Gửi Email 1-to-1:** Chuyển tiếp 1-click từ Trộn Thư mời sang Trình gửi Email; đối chiếu định danh 100% chính xác từng đơn vị kèm kiểm tra toàn vẹn SHA-256, quản lý danh sách loại trừ (Suppressions) và lưu lịch sử chiến dịch cục bộ.
- **Kho bảo mật dùng chung (Shared Secret Vault):** Mật khẩu SMTP/Gmail và khóa Gemini API được mã hóa cục bộ theo tài khoản Windows (DPAPI / Electron safeStorage), không bao giờ lưu văn bản thuần ra đĩa hay nhật ký.
- **Tự động cập nhật Online & Offline/LAN:** Hỗ trợ cập nhật trực tuyến qua GitHub Releases (cả bản cài đặt NSIS lẫn bản Portable) và cập nhật ngoại tuyến qua thư mục nội bộ LAN hoặc tệp `.exe` cục bộ kèm `checksums.txt`, có cơ chế chống hạ cấp và khóa cập nhật khi đang chạy tác vụ.

## Phiên bản hiện tại & Tải về

- **Phiên bản:** `2.0.5` (ngày phát hành `2026-12-15`)
- **Kho phát hành Zero-Code công khai:** `https://github.com/phongdoingoai/ERO-Invite-Suite-Releases`

### Bộ tệp phát hành Windows (x64)

| Tệp phát hành | Mục đích sử dụng |
|---|---|
| `EAO-Invite-Suite-Setup-2.0.5-x64.exe` | **Bản cài đặt chuẩn (NSIS per-user, khuyến nghị):** Không cần quyền Admin, tạo lối tắt Desktop/Start Menu, hỗ trợ tự cập nhật chênh lệch `.blockmap`. |
| `EAO-Invite-Suite-Portable-2.0.5-x64.exe` | **Bản chạy ngay (Portable):** Một tệp duy nhất, chạy trực tiếp từ USB / OneDrive / thư mục có quyền ghi, hỗ trợ tự hoán đổi khi cập nhật. |
| `Huong-dan-cai-dat-2.0.5.docx` | Tài liệu Hướng dẫn Cài đặt, SmartScreen và Tự cập nhật Online / Offline LAN. |
| `Huong-dan-su-dung-2.0.5.docx` | Tài liệu Hướng dẫn Sử dụng trọn bộ quy trình 1-Excel (Trộn Thư mời, Vá PDF ký số, Gửi Email 1-to-1, Cài đặt Vault). |
| `checksums.txt` | Bảng mã băm toàn vẹn SHA-256 chuẩn UTF-8 cho toàn bộ tệp phát hành. |

## Kiểm tra toàn vẹn SHA-256 & Lưu ý Windows SmartScreen

Trước khi chạy bộ cài, mở PowerShell tại thư mục tải về và đối chiếu mã băm SHA-256 với `checksums.txt`:

```powershell
Get-FileHash .\EAO-Invite-Suite-Setup-2.0.5-x64.exe -Algorithm SHA256
```

Nếu Windows Defender SmartScreen hiển thị cảnh báo *"Windows protected your PC"* đối với bộ cài nội bộ chưa ký chứng chỉ thương mại, sau khi đã đối chiếu khớp mã băm SHA-256, chọn **More info (Thông tin khác)** → **Run anyway (Vẫn chạy)**.

## Tự động cập nhật (Online & Offline/LAN)

- **Trực tuyến (GitHub Releases):** Vào mục **Cài đặt → Cập nhật phiên bản** và bấm **Kiểm tra Online (GitHub)** (hoặc bấm trực tiếp vào nhãn phiên bản trên thanh tiêu đề khi có thông báo bản mới).
- **Ngoại tuyến / Mạng nội bộ LAN:** Đặt tệp bộ cài mới cùng `checksums.txt` vào một thư mục chia sẻ nội bộ, sau đó chọn **Cập nhật từ Thư mục nội bộ / LAN** hoặc **Chọn tệp cài đặt cục bộ (.exe)**. Hệ thống bắt buộc xác thực SHA-256 trước khi cài đặt.

Xem chi tiết lịch sử thay đổi tại [change.md](change.md).
