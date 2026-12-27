> Một phần của skill **zideo** (bản cho ChatGPT / Codex). Tệp chính: `../SKILL.md`.

# Dựng nhân vật mã từ ảnh mẫu

Người dùng gửi ảnh một nhân vật (linh vật thương hiệu, chân dung hoạt hình) và muốn nó làm người nói trong mode
Mascot: `get_mascot_code_contract` (hợp đồng + mã mẫu Zi) → viết mã theo hợp đồng → `write_mascot_code(bo, ten, code)`.
Cửa kiểm trượt thì sửa đúng lỗi nó nêu; qua thì app trả **ảnh tổng tư thế** — NHÌN và so với ảnh mẫu (màu, tỉ lệ, nét
nhận diện, tay không vắt ngang mặt), sửa rồi gửi lại cùng `bo` tới khi giống. Xong báo người dùng id bộ để chọn ở panel
Người nói. Sửa một bộ có sẵn: `get_mascot_code_contract(bo)` trả kèm mã hiện tại.
