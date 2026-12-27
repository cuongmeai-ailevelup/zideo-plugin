> Một phần của skill **zideo** (bản cho ChatGPT / Codex). Tệp chính: `../SKILL.md`.

# Clone giao diện từ ảnh chụp màn hình

Lời thoại nói về một màn hình CÓ THẬT (bảng xếp hạng, trang sản phẩm, dashboard, kết quả) và beat cần CHỈ VÀO / BIẾN ĐỔI
một phần của nó → `clone_screenshot` rồi dựng MG bằng `<GiaoDienClone>` — tự quyết, không cần hỏi. Chỉ cần hiện tĩnh làm
bằng chứng thì đặt ảnh như thường.
- Nguồn: ảnh người dùng dán vào chat (`upload_link` → `asset`), hoặc `url` (server chụp khổ desktop; trang cần đăng nhập
  thì nhờ người dùng chụp tay). Chạy 40–90 s, tool tự chờ; chưa xong thì gọi lại với `id`.
- NHÌN ảnh so sánh trả kèm (trên: gốc · dưới: clone). Lấy id khối (`gk…` — hàng bảng, mục menu, thẻ) và thành phần (`e…`).
- `ban="cl-…"` viết NGUYÊN VĂN trong mã. Toàn trang chỉ để định vị ≤ ~1,5 s (chữ trang ở cỡ gốc), rồi `nhin` phóng vào
  đúng thứ đang nói (hàng bảng: `zoom` 1,8–3, `den` = viTriClone hoặc khối); tô nổi `bien.gk…: {vien/nen: themeColor("accent")}`,
  làm mờ phần còn lại `"*": {mo: 0.3}`, tráo chỗ `hoanDoi`, đổi số `bien.e…: {chu}`.
- Đoạn liền mạch: đặt `<GiaoDienClone ban="…" rong={…} />` trong `VeTheGioi`, máy quay của cảnh lo việc phóng.
- Mỗi lần clone tự lưu vào KHO GIAO DIỆN riêng của tài khoản; kết quả có dòng `kho_giao_dien` — báo lại cho người dùng
  một dòng. Báo «KHÁC NHIỀU» thì hỏi người dùng (app đổi giao diện hay màn khác) rồi `chot_giao_dien` theo câu trả lời —
  không tự đoán thay.
- KHÔNG có ảnh mà beat nói về giao diện sản phẩm thật → `tim_giao_dien` trước (nhìn ảnh nhỏ, chọn đúng màn / biến thể) →
  `xem_giao_dien` lấy id khối / thành phần → `<GiaoDienClone ban="cl-…" />`; nội dung khác lời thì `bien.e…: {chu}`. Kho
  không có → xin ảnh (`upload_link`) hoặc `clone_screenshot(url)` trang công khai. Bản «CŨ» thì báo người dùng.
