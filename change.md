# Lịch sử phiên bản — EAO-Invite-Suite

## [Version 2.0.7] - 2026-12-22

### Tinh gọn giao diện `EAO-Event-Studio`, Tách ly không gian làm việc, Sửa phông Launcher & Vá lỗi Trộn PDF
- **Tinh gọn `AppTopBar` & Gỡ thanh trình đơn gốc (Native Menu Removal):** Loại bỏ thanh trình đơn gốc Windows (`File | Edit | View | Window`), bỏ cụm chuyển đổi phân hệ và `AccountMenuPill` dư thừa khỏi các không gian làm việc (`← Quay lại` + 3 nút chọn giao diện); hợp nhất toàn bộ tài khoản gửi thư, SMTP, Gemini API Key, kiểm tra cập nhật và hộp thoại **About** (`GlobalFooter` & `Cài đặt`).
- **Sửa lỗi hiển thị phông chữ tiếng Việt `Google Sans Flex` trên Launcher:** Bổ sung kế thừa `font-family: inherit` cho toàn bộ thẻ `<button>`, `<input>`, `<select>`, `<textarea>` và gán tường minh `var(--font-sans)` cho các thẻ Launcher, khắc phục triệt để lỗi rơi về phông hệ thống trên dấu tiếng Việt (`GỬI THƯ + FILE PDF SỐ LƯỢNG LỚN`) ở cả 3 giao diện (`Sáng Tổ Ong`, `Xanh Công Nghệ EAO`, `Trầm Ấm Hội Trường`).
- **Tách ly không gian làm việc (True Unmount Isolation) & Khung `1280×720` ghim đáy:** Gỡ bỏ giữ DOM ẩn giữa Launcher, Trộn PDF và 3 tab Gửi Email (`Chiến dịch | Lịch sử | Chặn gửi`), làm sạch bản nháp khi quay lại Launcher và hỗ trợ `+ Tạo chiến dịch mới`; khóa vùng cuộn độc lập để ghim cố định thanh xuất tệp/chân trang ở độ phân giải `1280×720`.
- **Sửa triệt để lỗi Trộn PDF (Lỗi A & Lỗi B):** Tự động hiển thị bản xem trước ngay khi chọn đủ mẫu PDF và danh sách (`Auto-Preview`), cập nhật xem trước trực tiếp sau `250ms` (debounce) khi chỉnh cột, dịch chuyển ngang/dọc (`x_offset_pt` / `y_offset_pt`) hoặc sửa tên đơn vị trực tiếp trên danh sách (`record_overrides`), đồng bộ `100%` giữa bản xem trước và PDF xuất hàng loạt; cho phép bấm **Xuất PDF** / `Ctrl+Enter` tự động mở hộp thoại chọn thư mục đích khi chưa chọn trước và hiển thị chi tiết từng dòng lỗi.
- **Củng cố xử lý lỗi không im lặng (Mailer & Patcher):** Bề mặt hóa đầy đủ thông báo lỗi khi chọn tệp, mở thư mục, thao tác cơ sở dữ liệu lịch sử/chặn gửi, gửi thử email và gợi ý cấu hình AI.

## [Version 2.0.6] - 2026-12-21

### Nâng cấp lõi Xử lý PDF Dot-Leader, Mail 1-to-1 (`WP-A`) & Giao diện `EAO-Event-Studio` (`WP-B`)
- **WP-A (PDF Dot-Leader & 1-to-1 Mail Core):** Xóa triệt để đường chấm `Kính gửi:……` (lệch dòng, khoảng tab rộng, nét vẽ vector, chấm 2 dòng) bảo toàn mộc đỏ/chữ ký `Option A`; cache template & font trong RAM + xem trước từng đơn vị (`preview_record`); gửi mail 1-to-1 chuẩn Zero Mis-send, RFC 2047/2231 UTF-8 + NFC filename, SMTP keep-alive (`maxMessages: Infinity`) và hàng đợi đồng bộ Pause/Resume/Retry.
- **WP-B (`EAO-Event-Studio` UI Freeze):** Giao diện mới với 3 chế độ màu (`Sáng Tổ Ong`, `Xanh Công Nghệ EAO`, `Trầm Ấm Hội Trường`), `AppTopBar` 1 hàng tích hợp `ThemeSwitcher3` & `AccountMenuPill`, `LauncherView` 2 thẻ 3D Glassmorphism, `SettingsModal` không làm mất nháp công việc, tờ PDF `#FFFFFF` cô lập khi xem trước trên nền tối, `GlobalFooter` (`Vu Duc The - IAG Partnership Coordinator - EAO - HCMUT`), bỏ hoàn toàn `SpatialDock` và `Sân khấu 3D`, tối ưu `Chiến dịch gửi thư | Lịch sử gửi | Danh sách chặn gửi`.

## [Version 2.0.5] - 2026-12-15

### Chuyển đổi danh tính `EAO-Invite-Suite`, hộp thoại About & nâng cấp biểu tượng
- **Thống nhất thương hiệu `EAO-Invite-Suite`:** Chuyển đổi toàn diện nhãn hiển thị & bộ cài từ `ERO-Invite-Suite` sang **`EAO-Invite-Suite`** (`EAO` Dock badge, tiêu đề cửa sổ, modal cập nhật, tệp thực thi `.exe` bộ cài/Portable và tài liệu hướng dẫn `.docx`).
- **Thông tin tác giả & nhà phát hành chuẩn hóa:** Cập nhật siêu dữ liệu PE VersionInfo của bộ cài, `LICENSE`, `README.md` và bộ tài liệu hướng dẫn sang **`Vu Duc The - IAG Partnership Coordinator - EAO-HCMUT`**; đổi tên người gửi email mặc định sang **`Phòng Đối ngoại (EAO) - HCMUT`**.
- **Hộp thoại giới thiệu `Window → About EAO-Invite-Suite`:** Bổ sung mục trình đơn gốc mở hộp thoại **About** (hỗ trợ đầy đủ Sáng & Tối) hiển thị biểu trưng, phiên bản và nguyên văn thông tin `Vu Duc The - Industry–Academia–Government (IAG) Partnership Coordinator - External Affairs Office, Ho Chi Minh City University of Technology (HCMUT)`.
- **Biểu tượng ứng dụng `256×256` RGBA tách nền mượt:** Nâng cấp biểu tượng nền xanh Cobalt viền vàng đồng, phong thư ngà với ấn triện vàng nổi IAG sắc nét trên thanh tác vụ và bộ cài Windows.
- **Tương thích nâng cấp mượt từ `v2.0.4` trở về trước:** Ghim `nsis.guid = 318990f0-04aa-5be8-85a7-611ccc227dff`, bảo toàn thư mục dữ liệu `%APPDATA%\@unit-mailer\desktop` và kênh phát hành `phongdoingoai/ERO-Invite-Suite-Releases` cùng khả năng nhận diện gói cập nhật tiền tố `EAO-`/`ERO-` để các bản `v2.0.4` tự động cập nhật đè không mất dữ liệu hay cài trùng.

## [Version 2.0.4] - 2026-12-15

### Tái thiết kế giao diện UI v3 "Editorial Ledger" & Chế độ Sáng/Tối toàn ứng dụng (`WP-1`..`WP-5`)
- **Nền tảng Thiết kế Editorial Ledger (`WP-1`):** Chuẩn hóa hệ thống token giao diện Editorial Ledger, đóng gói bộ phông chữ cục bộ hoạt động hoàn toàn ngoại tuyến (*Google Sans Flex*), xây dựng các thành phần UI nguyên thủy (primitives) và khóa bất biến CSS đồng nhất toàn ứng dụng.
- **Khung điều hướng App Shell tinh gọn (`WP-2`):** Tái cấu trúc thanh tiêu đề `TopRibbon` (bố cục một dòng đáp ứng mượt mà kèm nhãn trạng thái nhà cung cấp), thanh điều hướng phân nhóm `SpatialDock`, cùng toàn bộ hộp thoại nổi (modals) đục nền sạch inline-style chuẩn hóa vòng đời quản lý focus.
- **Không gian Gửi Email 1-to-1 (`WP-3`):** Thiết kế lại trình hướng dẫn 4 bước tạo chiến dịch, khung xem song song `DualPreviewPane`, trang `Lịch sử Chiến dịch` (xử lý chọn & chống tranh chấp bất đồng bộ), trang `Danh sách Chặn` (`Suppressions`) và trang `Cài đặt` theo ngôn ngữ Editorial Ledger.
- **Phân hệ Trộn Thư mời & Vá PDF ký số (`WP-4`):** Tách gọn cấu trúc Studio & Patcher với chân thẻ ghim đáy (*sticky footers*), nhấn nổi trực quan mục `D5`, thanh công cụ `PatcherToolbar` hai tầng không vỡ bố cục ở các kích thước màn hình (`1280×720`, `1440×920`) và tối ưu hiển thị dải KPI gọn sắc nét.
- **Chế độ Sáng/Tối toàn ứng dụng (`WP-5`):** Đồng bộ hai chiều tức thì giữa nút chuyển giao diện trên thanh tiêu đề (`ribbon-theme-toggle`) và Studio (`btn-studio-theme-toggle`), lưu bền vững qua `localStorage` khi khởi động lại, cung cấp 2 thấu kính sân khấu 3D độc lập (`Cobalt Đêm` & `Atelier Sáng`), bảo toàn mặt giấy A4 trắng chuẩn in ấn và hỗ trợ danh sách thả xuống `<select>` gốc nền tối.

## [Version 2.0.3] - 2026-12-14

### Nâng cấp toàn diện Phân hệ Vá PDF đã ký số (Signed PDF Patcher Parity)
- **Hỗ trợ đầu vào Word (`.docx`), PDF & Tự sửa trực tiếp PDF gốc (`signed_self_edit`):** Cho phép đối soát bản đã ký với tệp `.docx` (chuyển đổi qua Microsoft Word COM / LibreOffice kèm bộ nhớ đệm SHA-256, hoặc nhánh đọc văn bản thuần Python `python-docx` khi máy chưa cài Word/LibreOffice), tệp `.pdf`, hoặc bỏ trống tệp đối chiếu để tự sửa trực tiếp trên PDF gốc (`signed_self_edit`).
- **Chỉnh sửa nội dung inline & Kéo-chọn trực tiếp trên khung giấy A4:** Hỗ trợ chỉnh sửa từng mục ngay trên thẻ (`Sửa nội dung` với tiếng Việt có dấu, kiểu chữ `Thường` / `Đậm` / `Nghiêng` / `Đậm nghiêng`, cỡ chữ `7.5–24pt` và nút **`Khôi phục`** / **`Xóa`** chuẩn trạng thái gốc) kết hợp vẽ/chọn trực tiếp trên trang giấy A4 (**`+ Thêm vùng sửa chữ`**, `DIFF_MANUAL_*`) kèm khóa kiểm tra va chạm vùng bảo vệ theo `line_bbox`.
- **Chiến lược vá từng trang, Vùng bảo vệ & Xem trước kết quả sau vá:** Hỗ trợ chọn trang, chọn chiến lược vá theo từng trang (`ELEMENT_PATCH`, `BODY_SWAP_PRESERVE_PROTECTED`, `REPLACE_PAGE`, `NO_CHANGE`), bật/tắt và khoanh thêm vùng bảo vệ (**`+ Thêm vùng bảo vệ`**), xem trước ảnh PNG trực tiếp **`Xem kết quả sau vá`**, mặc định bật xóa dòng giữ chỗ `Kính gửi: ...`, nút chuyển giao diện **Sáng/Tối** riêng cho Studio (`Giao diện: Sáng` / `Giao diện: Tối`), và nút **`Dùng PDF sau vá để Trộn Thư mời →`**.

## [Version 2.0.2] - 2026-12-13

### Cải tiến giao diện Tự động cập nhật (Auto-Update UI & Hybrid `UpdateModal`)
- **Nhãn trạng thái trên thanh tiêu đề (`TopRibbon`) luôn hiển thị:** Hiện rõ trạng thái phiên bản xuyên suốt mọi màn hình (`v2.0.2 · Mới nhất`, `Có bản mới`, `Kiểm tra cập nhật`, tiến trình tải, hoặc `Sẵn sàng cài`); nhấp vào nhãn luôn mở hộp thoại cập nhật Hybrid `UpdateModal`.
- **Hộp thoại Hybrid `UpdateModal` & Biểu ngữ `global-update-banner`:** Hỗ trợ đầy đủ kiểm tra **Online (GitHub)**, **Thư mục nội bộ / LAN** (bắt buộc xác thực `checksums.txt`), **Chọn tệp (`.exe`)** cục bộ và liên kết **Mở trang Releases**; làm sạch an toàn ghi chú phát hành HTML (HTML-sanitized) và hiển thị biểu ngữ thông báo không chặn thao tác (`global-update-banner`).
- **Đồng bộ `SettingsPage` Mục 5 & Thanh điều hướng:** Khắc phục trạng thái mâu thuẫn tại `SettingsPage` Section 5 (`5. Cập nhật phiên bản (Auto-Update)`) và làm rõ nhãn nút `Cài đặt & Cập nhật`.

### Sửa lỗi & Củng cố lõi Runtime Tự cập nhật (`DEF-QA-AU-01`)
- **Khắc phục lỗi nạp `electron-updater` trên bản đóng gói (`DEF-QA-AU-01`):** Chuyển đổi sang `createRequire` tương thích CJS/ESM trong Electron 43, bổ sung kiểm tra an toàn khi khởi tạo `autoUpdater` và `CancellationToken`.
- **Kế thừa Proxy/CA & Cơ chế dự phòng Portable:** Dùng Electron `net.fetch` kế thừa proxy và chứng chỉ CA hệ thống; bổ sung nhánh dự phòng Portable qua `github.com/releases/latest` kết hợp `checksums.txt` và `change.md`; kích hoạt kiểm tra khởi động sau `1500ms`.

## [Version 2.0.1] - 2026-12-13

### Cải tiến giao diện (Editorial Studio UI Parity)
- **Tái thiết kế giao diện 2 cột Editorial Studio WYSIWYG cho Trộn Thư mời & Vá PDF ký số:**
  - **Cột điều khiển bên trái (3 thẻ kính đánh số):** Trang bị 2 vùng nhận tệp nhấp/kéo-thả màu Hồng nhung (*Rose Velvet*) cho mẫu `.pdf`/`.docx` (hoặc PDF đã ký số gốc) và màu Ngọc bích (*Jade Silk*) cho danh sách `.xlsx`/`.xlsm`/`.csv`/`.docx` (hoặc PDF nội dung mới), chip chọn nhiều cột nối chuỗi, phím tắt `Ctrl+O` / `Ctrl+Enter` / `Escape` và thẻ xuất tệp ghim đáy.
  - **4 thẻ KPI kính & Thanh công cụ chẩn đoán:** Hiển thị trực quan 4 thẻ KPI gồm thẻ cảnh báo `Cờ OVERFLOW_BLOCKED`, thanh 3 tab (`Xem trước WYSIWYG`, `Danh sách & Đối soát`, `Vá PDF ký số (Patcher)`) và 4 nút lọc nhanh (`Tất cả`, `Ngắn nhất`, `Dài nhất`, `Tràn khe`).
  - **Bàn dàn trang A4 nổi (Paper-on-Desk) & Vi chỉnh dọc (Y):** Hiển thị bản xem trước PyMuPDF sắc nét trên khổ giấy A4 nổi nền chấm, điều khiển `Vi chỉnh dọc (Y)` (`▲ -1pt | 0 | ▼ +1pt`) theo từng point và đối chiếu bảo vệ vùng con dấu trên trình Vá PDF ký số.
  - **Chuyển tiếp 1-Click sang Gửi Email 1-to-1:** Nút CTA màu ngọc lục bảo chuyển thẳng danh sách đơn vị và thư mục PDF đã xuất sang Bước 2 của Trình gửi Email, đối khớp định danh 100% qua `batch_manifest.json` v1.1.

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
