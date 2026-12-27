> Một phần của skill **zideo** (bản cho ChatGPT / Codex). Tệp chính: `../SKILL.md`.

# Cảnh màn hình quay tự động (đang thử)

Graphic bạn tự dựng là CHÍNH; cảnh quay màn hình thật chỉ BỔ TRỢ — chèn khi nó là BẰNG CHỨNG THẬT mà graphic không giả được
(trang / repo có thật người xem mở được, câu trả lời AI thật đang hiện ra, kết quả thật sau một thao tác). Thao tác không có
kết quả đáng nhìn («tạo file rồi ls») → graphic diễn rõ hơn, đừng quay. Cảnh màn hình KHÔNG có tiếng động.
1. `list_screen_recipes(project)` — `du_an.tu_chen_bat` false (người dùng TẮT «Tự chèn cảnh quay màn hình» ở modal / editor)
   → BỎ QUA cả mục này, dựng graphic. Tool trả «chua-mo» → tài khoản chưa mở tính năng: bỏ qua, đừng thử lại.
2. `suggest_screen_moments(project)` — CHỈ chèn ở `ung_vien` (đã chấm 4 tiêu chí, loại hook / CTA / câu ý kiến, trong HẠN MỨC
   ~1 cảnh / 35 s, không hai beat liền nhau). Ứng viên mà lời không thật sự cần bằng chứng → bỏ, dựng graphic. Ghi lý do vào
   bảng đạo diễn (`tu_lieu`).
3. `cach: "chup"` (trang đứng yên) → `request_screen_take(..., anh: true, tai_moc)` — ảnh tĩnh nét, rẻ. `"quay"` khi chuyển
   động là ý chính (AI đang trả lời, nhảy tới đề mục). Neo mốc của recipe vào `giay_nhac`. Trình duyệt: URL công khai không
   đăng nhập — server tải thử trang trước và từ chối ngay trang lỗi / đòi đăng nhập.
4. Dựng tiếp beat khác trong lúc chờ (~30–60 s), rồi `screen_take_status`. `hong` vì chất lượng (chữ quá nhỏ, khung trống) hay
   vì trang → dựng graphic cho beat đó, đừng xin lại. Xong thì `capture_frame` kiểm; chỉnh zoom bằng `set_screen_zoom`.
- Recipe có `kham.ok: false` → đừng xin recipe đó. Nghi recipe gãy → `check_screen_recipes`.
- Một thao tác dài nhắc ở NHIỀU đoạn lời → quay MỘT take, đặt nhiều lần bằng `place_screen_take` với `tu_moc` / `den_moc`.
- Người dùng có ảnh chụp / bản quay màn hình của họ (tải qua `upload_link` loại media) → `place_screen_file` (không cần bật tự
  chèn, không tính hạn mức).
- Thấy tên tài khoản, email, đường dẫn thư mục nhà… trong khung → `set_screen_privacy` che vùng đó.
- Sinh lại / sửa giọng đọc làm lời đổi giây → cảnh màn hình tự neo lại; còn lệch thì `reanchor_screen_scenes`.
