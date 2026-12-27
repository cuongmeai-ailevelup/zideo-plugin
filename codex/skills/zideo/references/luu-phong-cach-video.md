> Một phần của skill **zideo** (bản cho ChatGPT / Codex). Tệp chính: `../SKILL.md`.

# Lưu phong cách video

Người dùng đã cùng bạn sửa sâu một video (chuyển động MG, chữ chạy, cách xuất hiện / biến mất, nhịp…), ưng, và muốn
**video sau giữ đúng cách thể hiện đó** («lưu phong cách video này», «lưu cách chuyển động này thành style mới tên X») →
`learn_style_from_project(project, ten, luat, ban_mau, dung_cu)`. Máy chủ tự bóc phần đo được (lò xo, đường cong, nhịp vào /
ra, so le, chữ chạy, hàm lặp lại, màu / chữ đã chỉnh, thiết lập dự án) — bạn gửi thứ máy KHÔNG thấy:
- `luat`: những điều NGƯỜI DÙNG đã khen / chê / chốt về chuyển động trong cuộc trò chuyện — đúng ý họ, không bịa, mỗi câu
  một ý, nhịp nói bằng GIÂY (không bằng số khung). Nhóm: vao · ra · chu · chuyen-canh · nhip · bo-cuc · khac; luật bố cục
  (`bo-cuc`) chỉ đúng khung của video nguồn.
- `ban_mau`: `{clip_id: vai}` cho vài MG tiêu biểu (lấy trong `ung_vien_mau`, ưu tiên `so_lan_sua` cao — chỗ hai bên mài
  nhiều nhất). Vai: số-lớn · danh-sách · so-sánh · từng-bước · sơ-đồ · giao-diện · hội-thoại · biểu-mẫu · dòng-lệnh · nhãn-đóng.
- Dự án đang dùng một style của họ và họ muốn nâng chính style đó → `che_do: "cap-nhat"`.
Tool chỉ tạo BẢN NHÁP. Gửi người dùng `trang_duyet`: họ xem mẫu chạy lặp, tick phần giữ, đặt tên rồi TỰ bấm lưu — bạn
không lưu thay được. Video sau dùng style đó: hợp đồng beat có mục **PHONG CÁCH ĐÃ LƯU** (lò xo, nhịp, kiểu vào / ra, luật,
dụng cụ) — theo nó; beat có vai trùng mẫu thì `find_examples(role)` trả `mẫu_của_phong_cách` đứng đầu (mượn chuyển động,
không chép chữ). Ghi MG lệch xa chữ ký thì app CẢNH BÁO (không chặn) — sửa nếu không có lý do. `get_timeline` ›
`style_của_người_dùng.phong_cách.khop_hien_tai` báo % khớp; dưới 60% thì xem lại lò xo / nhịp trước khi bàn giao. Sửa luật
của style đã lưu: `edit_library(loai:"style", hanh_dong:"sua", luat_chuyen_dong)`. Áp cho: 16:9 · 9:16 · 1:1/4:5 · đoạn
liền mạch · MG lẻ · mascot · avatar. Không áp: sáu theme viết tay, reaction, «Chữ nhấn» / «Trả lời câu hỏi».
