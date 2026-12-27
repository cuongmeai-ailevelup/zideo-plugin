> Một phần của skill **zideo** (bản cho ChatGPT / Codex). Tệp chính: `../SKILL.md`.

# Chuyển động tuỳ chỉnh (velocity + nhún nảy)

Người dùng chỉnh được KIỂU + THÔNG SỐ chuyển động của từng graphic trong Inspector › Chuyển động (15 kiểu: linear · easy ·
decel · accel · strong · snappy · back · elastic · bounce · custom Bézier · pop-in · overshoot · gravity · squash · idle).
Hợp đồng beat có khối KHE CHUYỂN ĐỘNG khi tài khoản được giao quyền — làm theo nó:
- Mỗi chuyển động CHÍNH (vật vào khung, bật lên, rơi, nhún, rời khung) đi qua một khe:
  `const icon = chuyenDong("Icon bay vào", {kieu: "snappy", giay: 0.4, tre: 0.2})` rồi `icon.gia(frame, -300, 0)` /
  `icon.p(frame)` / `icon.scale(frame)` / `icon.bop(frame)` / `icon.transform(frame, {...})`. Tên tiếng Việt người dùng
  đọc được, mặc định là object literal, giây và trễ bằng GIÂY, tối đa 6 khe. Mẫu: `find_examples(ky_thuat: "chuyen-dong")`.
- GẮN KHE VÀO VẬT: máy TỰ GẮN khi biên dịch — phần tử có thuộc tính dùng khe (kể cả qua biến) hoặc `pop(…)` tự mang tên
  khe, nên bấm vật trên khung là mở đúng khe. Khe chỉ dùng gián tiếp (qua hàm con, mảng…) có thể sót: khi đó đặt
  `{...icon.gan}` lên đúng phần tử khe điều khiển. Ghi mã xong đọc `cảnh_báo_khe` (chưa khai khe / chưa gắn) và sửa ngay.
- (Cách gắn tay) đặt `{...icon.gan}` lên đúng phần tử khe điều khiển — người dùng bấm vật trên khung xem trước là mở
  đúng khe trong Inspector. Thế giới đoạn liền mạch nhận prop `gan` (có thể vắng): `{...gan?.("logo")}` trên phần tử
  `pop("logo")` điều khiển.
- Người dùng nói «nảy mạnh hơn», «vào nhanh hơn», «trượt từ trái vào» → `set_motion(project, clip_id, khe | lop, cau_hinh)`
  — KHÔNG viết lại mã. `khe` = tên trong `get_timeline › khe_chuyển_động` (dấu * = người dùng đã chỉnh — đừng ghi đè trừ
  khi họ bảo). `lop` = "vao" | "ra" | "cho": hiệu ứng của CẢ graphic, áp được cả graphic cũ không có khe.
- Graphic cũ chưa có khe mà người dùng muốn chỉnh từng vật → viết lại mã beat đó với khe (nói trước là tốn một lượt dựng).
- Cả video một cảm giác → `set_project_motion(id: "app-hien-dai" | "app-mem" | "app-co-luc" | "app-vui" | "app-hoat-hinh"
  hoặc bộ của người dùng, ap_tat_ca: true)`. Có `chuyển_động_dự_án` trong `get_timeline` thì khe mới theo `kiểu_khe_mới`.
  Đoạn liền mạch: bộ có phần `doan` (bật vào của vật · cú dời trong cảnh) — server sinh lại mã đoạn CHẠY NỀN (tool tự chờ),
  khe nằm trong mã cảnh: hai khe chung của đoạn + khe «Bật vào · <tên>» cho TỪNG vật pop(tên) (khe vật thắng khe chung).
  Người dùng muốn chỉnh chuyển động đoạn mà chưa có khe → `set_project_motion(giu: true)` (kiểu «Như hiện tại»: hình không đổi
  tới khi đổi kiểu); dự án đã bật mà thiếu khe từng vật → `sinh_lai: true`. Kiểu «Lò xo» = đúng lò xo bật vào cũ, chỉnh được.
- Lưu bộ ưng ý → `save_to_library(loai: "chuyen-dong", project, ten, clip_id?)`, chỉ khi người dùng bảo.
- Dự án MỚI dựng theo đoạn: khe đoạn tự bật (kiểu «Như hiện tại») ngay lần ghi thế giới đầu tiên — không cần gọi
  `set_project_motion(giu: true)`; phản hồi write_doan_world ghi «khe_chuyển_động» khi đã tự bật.
- **Bộ hiệu ứng pop (khung ngang 16:9).** Hợp đồng beat của video NGANG có khối BỘ HIỆU ỨNG POP: bảng chọn hiệu ứng
  xuất hiện cho từng loại element (thẻ tổng, icon, ảnh trong thẻ, thẻ cần nhớ…), kèm số frame bật sớm hơn lời người nói
  và chỗ CẤM dùng của từng hiệu ứng. Đọc bảng đó rồi làm đúng — đừng tự chọn theo cảm tính.
  - Hiệu ứng xuất hiện của CẢ graphic không viết trong mã: gửi mã xong gọi `set_motion(project, clip_id, pop: "<id>")`.
  - Trong mã chỉ có hai thứ của bộ này: `soLe(i, tu)` cho các phần BÊN TRONG một thẻ, và `<VienSang />` cho đúng MỘT
    thẻ cần người xem ghi nhớ trong mỗi cảnh.
  - Cả video theo nhịp của bộ → `set_project_motion(id: "app-pop-san-pham", ap_tat_ca: true)`.
- Lỗi «thieu-quyen» = tài khoản chưa được giao «Chuyển động tuỳ chỉnh» — báo người dùng.
