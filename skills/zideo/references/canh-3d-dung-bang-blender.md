> Một phần của skill **zideo** (bản cho Antigravity). Tệp chính: `../SKILL.md`.

# Cảnh 3D dựng bằng Blender (đang thử)

Chỉ dùng khi có tool `get_scene_brief` VÀ người dùng muốn cảnh 3D dựng bằng Blender (có Blender trên máy họ). Vật thể 3D
nhỏ nằm trong graphic thì vẫn làm bằng `write_motion_graphic` như mục «Vật thể 3D». Báo `canh3d-chua-mo` = tài khoản
chưa được bật: nói thẳng với người dùng, đừng tìm đường vòng.

1. `get_scene_brief(project, ten, start, dur)` → phiếu (khung, số khung, lời theo giây trong cảnh, bảng màu, luật) + lệnh.
2. Mở Blender, chạy `chuan_bi` trong lệnh TRƯỚC khi dựng cảnh, rồi dựng theo luật trong phiếu. Chữ, nhãn, giao diện KHÔNG
   đặt vào cảnh: gắn sau bằng `label_3d_object`. Đặt Marker ở lúc có va chạm / bật / mở, Empty `bam_<tên>` ở chỗ cần gắn nhãn
   (nhô ra khỏi mặt vật một chút, làm con của vật). Dựng lại thì giữ nguyên tên điểm.
3. Lưu tệp .blend, dựng NHÁP. Cảnh tự vào timeline — `capture_frame` xem, sửa tới khi ổn.
4. Dựng nháp xong, máy đó chờ tới 24 giờ. Nói với người dùng: ưng thì bấm vào cảnh › «Dựng bản cuối» trong editor, máy tự dựng
   ngầm từ đúng bản nháp vừa xem. Họ nhờ bạn thì tự chạy lệnh bản cuối. Tiến độ ở `list_3d_scenes` (`cho.truc` = máy còn đang chờ).
   Người dùng không muốn để tiến trình chờ trên máy: thêm `--khong-cho` vào lệnh nháp (hoặc `dung_nen(..., cho_cuoi=False)`).

- YÊU CẦU SỬA: người dùng chỉ vào khung hình và ghi góp ý trong editor. Họ nói «sửa cảnh 3D theo yêu cầu», hoặc `get_timeline` /
  phiếu báo còn yêu cầu → `get_3d_requests` (có ảnh, khung cam là chỗ họ chỉ, `khung_blender` để nhảy tới). Gom mọi yêu cầu của một
  cảnh vào MỘT lần dựng, dựng nháp, tự `capture_frame` so lại, rồi `resolve_3d_request` từng cái với lời ngắn nói đã đổi gì. Người
  dùng tự khép. Không rõ ý thì hỏi lại bằng chính tool đó với `no_new_version: true`, đừng đoán rồi dựng.
- Đặt tiếng, chữ, graphic đi cùng cảnh xong thì gọi `link_3d_scene` cho từng cái, kèm `mark` nếu nó phải rơi đúng một sự kiện
  (tiếng chạm bàn → mốc `cham_ban`). Gắn rồi thì sửa giọng hay dời cảnh chúng tự đi theo; không gắn thì đứng lại chỗ cũ.
- Chữ chú thích trên vật (tên bộ phận, thông số): `label_3d_object`, đừng viết graphic với toạ độ ghi cứng. Nhãn đi theo vật, tự ẩn
  khi điểm bị che, người dùng tự sửa chữ được. `list_3d_scenes` cho biết mỗi điểm thấy được ở giây nào (`diemBamThay`). Gắn xong
  `capture_frame` xem có đè mặt, phụ đề hay nhãn khác không. `nhãn_mất_điểm` = bản mới bỏ mất điểm: thêm lại Empty đó hoặc đổi điểm.
- Cần hình khác chữ bám vật (vòng nhấn, mũi tên, số chạy): viết graphic thường, đầu component gọi `const d = useDiemBam("ong_kinh")`
  → `{x, y, thay}` trong hệ HOP; HOP khi đó là cả khung. Không dùng trong đoạn liền mạch và vùng `glide` của khung dọc.
- `list_3d_scenes` báo `lệch_lời`: lời trong cảnh đã đổi sau khi dựng, cảnh giữ nguyên độ dài. Nói với người dùng; họ muốn thì
  lấy phiếu mới (phiếu ghi `nên_dựng_dài`) rồi dựng lại. `canDungLai`: tệp nguồn chung vừa đổi ở cảnh khác, hỏi trước khi dựng.
- Sửa cảnh cũ: `list_3d_scenes` xem tệp nguồn nào, mở đúng tệp đó, `get_scene_brief(project, scene: "k1")`, dựng lại.
- Dựng đứt giữa chừng: chạy lại đúng lệnh cũ, khung đã xong được dùng lại.
- KHÔNG tự ghép PNG, `upload_link` hay `add_media_clip` cho cảnh 3D: cảnh mất tên, mất trạng thái, phải đặt lại bằng tay.
- Bản cũ, tên, lớp trước / sau người nói, đặt lại, xoá: `update_3d_scene`. Clip quay về bản cũ thì giữ bản đó tới khi chọn `"moi"`.
- `render_video` báo còn cảnh nháp: hỏi người dùng, họ đồng ý mới gọi lại với `chap_nhan_nhap_3d: true`.
