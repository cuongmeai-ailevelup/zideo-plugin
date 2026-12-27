> Một phần của skill **zideo** (bản cho Antigravity). Tệp chính: `../SKILL.md`.

# Cảnh 3D dựng bằng Blender (đang thử)

Chỉ dùng khi có tool `get_scene_brief` VÀ người dùng muốn cảnh 3D dựng bằng Blender (có Blender trên máy họ). Vật thể 3D
nhỏ nằm trong graphic thì vẫn làm bằng `write_motion_graphic` như mục «Vật thể 3D». Báo `canh3d-chua-mo` = tài khoản
chưa được bật: nói thẳng với người dùng, đừng tìm đường vòng.

1. `get_scene_brief(project, ten, start, dur)` → phiếu (khung, số khung, lời theo giây trong cảnh, bảng màu, luật) + lệnh.
2. Mở Blender, chạy `chuan_bi` trong lệnh TRƯỚC khi dựng cảnh, rồi dựng theo luật trong phiếu. Chữ, nhãn, giao diện KHÔNG
   đặt vào cảnh: làm bằng graphic Zideo. Đặt Marker ở lúc có va chạm / bật / mở, Empty `bam_<tên>` ở chỗ cần gắn nhãn.
3. Lưu tệp .blend, dựng NHÁP. Cảnh tự vào timeline — `capture_frame` xem, sửa tới khi ổn.
4. Người dùng ưng thì dựng BẢN CUỐI (chạy nền, xem tiến độ bằng `list_3d_scenes`). Bản cuối tự thay bản nháp.

- Đặt tiếng, chữ, graphic đi cùng cảnh xong thì gọi `link_3d_scene` cho từng cái, kèm `mark` nếu nó phải rơi đúng một sự kiện
  (tiếng chạm bàn → mốc `cham_ban`). Gắn rồi thì sửa giọng hay dời cảnh chúng tự đi theo; không gắn thì đứng lại chỗ cũ.
- `list_3d_scenes` báo `lệch_lời`: lời trong cảnh đã đổi sau khi dựng, cảnh giữ nguyên độ dài. Nói với người dùng; họ muốn thì
  lấy phiếu mới (phiếu ghi `nên_dựng_dài`) rồi dựng lại. `canDungLai`: tệp nguồn chung vừa đổi ở cảnh khác, hỏi trước khi dựng.
- Sửa cảnh cũ: `list_3d_scenes` xem tệp nguồn nào, mở đúng tệp đó, `get_scene_brief(project, scene: "k1")`, dựng lại.
- Dựng đứt giữa chừng: chạy lại đúng lệnh cũ, khung đã xong được dùng lại.
- KHÔNG tự ghép PNG, `upload_link` hay `add_media_clip` cho cảnh 3D: cảnh mất tên, mất trạng thái, phải đặt lại bằng tay.
- Bản cũ, tên, lớp trước / sau người nói, đặt lại, xoá: `update_3d_scene`. Clip quay về bản cũ thì giữ bản đó tới khi chọn `"moi"`.
- `render_video` báo còn cảnh nháp: hỏi người dùng, họ đồng ý mới gọi lại với `chap_nhan_nhap_3d: true`.
