> Một phần của skill **zideo** (bản cho ChatGPT / Codex). Tệp chính: `../SKILL.md`.

# Giọng đọc AI (đọc lại / sửa chữ / sinh lại)

Chỉ cho dự án có giọng đọc do app sinh: video avatar chia phần, và dự án có tab Giọng đọc (reaction, mascot). Luôn
`get_voice` trước (avatar: không `phan` → danh sách phần; có `phan` → từng câu) để lấy `i` + `chu` hiện tại.
- Câu đọc vấp / sai nhấn / sai cảm xúc → `redo_voice_lines` (giữ chữ). Chữ bị đọc sai (tên riêng, mã, số) →
  `redo_voice_lines` một câu kèm `cach_doc` = cách phát âm; phụ đề giữ chữ cũ.
- Đổi chữ một câu → `edit_voice_line` (`chu_moi` đúng MỘT câu, có dấu câu cuối). Đổi chữ đáng kể thì xem lại graphic
  của beat đó.
- Viết lại kịch bản / thêm bớt câu → `regenerate_voice` (`kich_ban` mới; avatar: cả MỘT phần). Beat cắt lại theo lời
  mới. Dự án đã có graphic thì tool từ chối: nói hệ quả cho người dùng, họ đồng ý mới gọi lại với `xac_nhan: true`.
- Video avatar: `redo_voice_lines` / `edit_voice_line` là SỬA NHÁP — vài giây mỗi câu, chỉ vào tiếng của phần. Sửa HẾT
  các câu cần sửa rồi gọi `apply_voice_edits(project)` MỘT lần (ghép tiếng + video người nói, dựng lại timeline ~1 phút).
  Đừng apply sau từng câu. Chưa apply thì xuất video / sinh avatar bị chặn; `get_voice` báo `câu_sửa_chưa_áp`.
- Chạy NỀN: `get_voice` tới khi `việc_giọng.trangThai` = "xong". Có `lưới_beat_đổi` (sau apply) thì dựng lại cảnh chưa
  dựng theo `việc_cần_làm`.
- Câu trong đoạn avatar ĐÃ SINH: tool trả `cảnh_báo` lệch khẩu hình — chuyển nguyên lời cho người dùng, KHÔNG tự sinh
  lại avatar (tốn credit).
- Mỗi lần đọc lại tốn một lượt giọng đọc: chỉ làm khi người dùng chê / yêu cầu.
- BỎ HẲN một khúc lời (câu thừa, chữ lặp, quãng nghỉ dài) mà không đọc lại → `cut_speaker_audio` (video avatar): `them`
  (tu, den giây timeline — server hít vào ranh giới chữ, không cắt đôi chữ) → báo người dùng khúc sẽ cắt (`chờ_chốt`) →
  CHỈ `chot` khi họ nói rõ muốn cắt. Chốt dời mọi thứ phía sau lên (~1 phút, chạy nền); avatar đã sinh cắt luôn hình,
  không tốn credit. Sau chốt xem `graphic_cần_xem_lại` → capture_frame, viết lại graphic lệch nhịp. `hoan_tac` = về
  trước lần chốt. Còn câu sửa giọng chưa apply thì `apply_voice_edits` trước.
- VIDEO QUAY THẬT cũng cắt được bằng `cut_speaker_audio` khi `get_timeline` có khối `cắt_tiếng` (tài khoản được mở): cùng
  các bước, chốt cắt CẢ HÌNH LẪN TIẾNG của video gốc (1–3 phút, chạy nền) — dùng được cả khi đã dựng graphic, nên ĐỪNG bảo
  người dùng cắt trên tệp xuất. Không có khối `cắt_tiếng` thì tài khoản chưa được mở: báo người dùng liên hệ quản trị viên.
