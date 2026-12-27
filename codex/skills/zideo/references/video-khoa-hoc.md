> Một phần của skill **zideo** (bản cho ChatGPT / Codex). Tệp chính: `../SKILL.md`.

# Video khoá học (bài học gắn với dự án)

Dự án là video bài giảng của khoá học → gắn với bài học để dựng theo kịch bản đã duyệt và ảnh chụp app thật đã kiểm.
- `get_timeline` có dòng «bài_học» → gọi `xem_bai_hoc` TRƯỚC khi dựng: kịch bản bản duyệt theo đoạn (`p322` · «2.3» · lời),
  cảnh quay màn hình (đoạn, các bước, link clip), gợi ý đồ hoạ, gói nghiệm thu, `canh_bao` và `luat_dung`. Theo đúng `luat_dung`.
- Chưa gắn mà người dùng nói đây là bài giảng / video khoá học → `gan_bai_hoc(project)` xem danh sách, HỎI người dùng bài nào,
  rồi `gan_bai_hoc(project, bai_id)`. Không tự đoán bài.
- Cảnh quay có `clip` (máy quay tự động đã quay app thật, không tiếng) → `nhap_clip_canh(project, ["F02"])`, đặt clip đè đúng đoạn lời
  tả thao tác, cắt theo `moc` từng bước, bỏ đoạn chờ dài. Dùng clip TRƯỚC ảnh nghiệm thu.
- Đoạn tả thao tác trên app: `anh_nghiem_thu(project, doan: "p322")` → NHÌN ảnh xem trước → `nhap_anh_nghiem_thu(project, hinh)`
  → đặt ảnh gốc, khoanh / phóng đúng toạ độ `khoanh` (pixel ảnh gốc; nhân tỉ lệ khi co ảnh), số khoanh hiện theo thứ tự lời nhắc.
  Cần nhấn mạnh / đổi chữ / ghép màn → `clone_screenshot(asset)` rồi `<GiaoDienClone>`. Không tự vẽ giao diện bằng mắt.
- `canh_bao` báo kịch bản đổi sau duyệt, cảnh lệch đoạn, gói nghiệm thu cũ hơn kịch bản → nói với người dùng trước khi dựng đoạn đó.
- Lỗi «chưa được mở Video khoá học» / «chưa được ghép» là lỗi quyền: báo nguyên câu, không né.
