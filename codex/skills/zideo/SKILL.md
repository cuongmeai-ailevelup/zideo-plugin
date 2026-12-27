---
name: zideo
description: >-
  Dựng motion graphic tự động cho video talking-head bằng engine Zideo (qua MCP server `zideo`),
  theo đúng phong cách kênh và KHÔNG đè mặt người nói. HÃY DÙNG skill này khi user nói "dùng
  zideo dựng/edit video X", "zideo build video <tên>", "cho zideo làm motion graphic cho video
  <tên>", hoặc muốn tự động thêm/hoàn thiện motion graphic cho một project Zideo đã nạp video vào
  timeline. Skill điều phối các tool của MCP `zideo` — LUẬT dựng nằm trong chính tool response
  (get_timeline / get_prompt_contract / get_catalog), skill này chỉ nói CÁCH gọi chúng.
---
# Zideo — dựng motion graphic tự động

Bạn đang điều khiển engine **Zideo** qua MCP server `zideo` để dựng motion graphic cho từng beat
của một video talking-head. Mục tiêu: đồ hoạ đúng phong cách kênh, **đa dạng**, và **không bao giờ
đè lên mặt người nói**.

> NGUỒN LUẬT là tool response của MCP, KHÔNG phải trí nhớ của bạn. `get_timeline`,
> `get_prompt_contract`, `get_catalog` trả về luật dựng — **tuân theo chúng tuyệt đối**, đừng tự
> chế phong cách, thứ tự chọn hình, hay bảng màu.

## Đọc skill này thế nào (bản cho ChatGPT / Codex)

Skill chia thành nhiều tệp trong `references/`. Các tool nằm ở MCP server `zideo` — tên tool trong skill (vd `get_timeline`)
chính là tên tool của server đó.

- **Đọc mỗi lần tối đa 120 dòng** (`sed -n 1,120p`, rồi `121,240p`…): kết quả lệnh quá dài bị cắt ở giữa. Thấy «truncated output» ở
  tệp skill hay ở câu trả lời của tool là CHƯA đọc đủ: đọc nốt phần thiếu trước khi dựng, đừng đoán.
- **Gọi tool `zideo` có câu trả lời dài** (`get_prompt_contract`, `get_catalog`, `get_timeline`, `get_transcript`) qua công cụ chạy mã thì viết dòng
  đầu tiên là `// @exec: {"max_output_tokens": 60000}`, gọi một mình tool đó. Không có dòng này thì đoạn giữa bị cắt, đúng chỗ chứa luật dựng.
- Không mở, không in tệp `~/.zideo/ket-noi.json`: trong đó có khoá tài khoản của người dùng. Tool `zideo` báo 401 thì nhờ người dùng
  lưu lại token theo trang Tài khoản của Zideo.

- **Trước khi dựng, ĐỌC ĐỦ các tệp quy trình theo thứ tự** (bắt buộc, đừng đoán phần còn lại):
  - `references/quy-trinh-buoc-2.md` — bước 2: Đọc trạng thái + luật + danh sách beat — MỘT lệnh
  - `references/quy-trinh-buoc-3.md` — bước 3: Với TỪNG beat, làm đủ vòng
  - `references/quy-trinh-buoc-4-5.md` — bước 4–5: Đa dạng · Xong
- Các tệp chủ đề bên dưới chỉ đọc khi việc đang làm, người dùng hoặc kết quả tool nhắc tới chủ đề đó.

## Quy trình (làm đúng thứ tự)

1. **Xác định project.** Lấy tên video từ yêu cầu của user. Không rõ → gọi `list_projects` rồi hỏi
   lại. Chỉ thao tác đúng project được yêu cầu.

2. **Đọc trạng thái + luật + danh sách beat — MỘT lệnh** → đọc `references/quy-trinh-buoc-2.md`.
3. **Với TỪNG beat, làm đủ vòng** → đọc `references/quy-trinh-buoc-3.md`.
4. **Đa dạng · Xong** → đọc `references/quy-trinh-buoc-4-5.md`.

## Chủ đề khác (đọc khi cần)

| Chủ đề | Tệp |
|---|---|
| Cảm giác chuyển động | `references/cam-giac-chuyen-dong.md` |
| Chuyển động tuỳ chỉnh (velocity + nhún nảy) | `references/chuyen-dong-tuy-chinh.md` |
| Cảnh màn hình quay tự động (đang thử) | `references/canh-man-hinh-quay-tu-dong.md` |
| SFX của tôi (bộ tiếng động riêng) | `references/sfx-cua-toi.md` |
| Clone giao diện từ ảnh chụp màn hình | `references/clone-giao-dien-tu-anh-chup-man-hinh.md` |
| Video khoá học (bài học gắn với dự án) | `references/video-khoa-hoc.md` |
| Giọng đọc AI (đọc lại / sửa chữ / sinh lại) | `references/giong-doc-ai.md` |
| Tiếng người nói (tắt / âm lượng từng đoạn, tách âm thanh) | `references/tieng-nguoi-noi.md` |
| Đặt tiếng đúng nhịp (đỉnh tiếng = lúc hình đáp) | `references/dat-tieng-dung-nhip.md` |
| Logic SFX | `references/logic-sfx.md` |
| Nhạc nền AI (không lời) | `references/nhac-nen-ai.md` |
| Ảnh đời thường (ảnh chụp do AI tạo) | `references/anh-doi-thuong.md` |
| AI xem video và đặt tiếng động | `references/ai-xem-video-va-dat-tieng-dong.md` |
| Cảnh 3D dựng bằng Blender (đang thử) | `references/canh-3d-dung-bang-blender.md` |
| Người dùng chê / khen tiếng động | `references/nguoi-dung-che-khen-tieng-dong.md` |
| Style của tôi (thư viện người dùng) | `references/style-cua-toi.md` |
| Lưu phong cách video | `references/luu-phong-cach-video.md` |
| Thẻ chuyển phần (video avatar Khoá học / dán từng phần) | `references/the-chuyen-phan.md` |
| Khoảng nghỉ (video avatar Khoá học) | `references/khoang-nghi.md` |
| Chỉnh người nói & video avatar theo lời người dùng | `references/chinh-nguoi-noi-video-avatar-theo-loi-nguoi-dung.md` |
| Tải video lên & thay video người nói | `references/tai-video-len-thay-video-nguoi-noi.md` |
| Gợi ý lưu vào thư viện | `references/goi-y-luu-vao-thu-vien.md` |
| Dựng nhân vật mã từ ảnh mẫu | `references/dung-nhan-vat-ma-tu-anh-mau.md` |

## Vài lằn ranh
- Không tự chế phong cách/màu/font — mọi thứ đó nằm trong contract và catalog của MCP.
- **Font chỉ lấy qua `themeFont()`** — không gõ tên font trong `fontFamily` (máy người xem không có
  font đó thì chữ đổi hẳn mặt). Hướng thẩm mỹ có dòng **VAI CHỮ RIÊNG** (thường là font thương hiệu
  người dùng tự tải lên) → chữ đúng vai đó gọi `themeFont("<tên vai>")`; không có thì dùng khoá
  chuẩn trong contract. Đừng tự bịa tên vai hay khoá `tl-…`. Người dùng muốn video dùng font riêng
  của họ: agent **không tải font lên được** — hướng dẫn họ vào Cài đặt → Style thư viện → Chỉnh
  style → **FONT TẢI LÊN**, rồi «+ thêm vai chữ» trỏ vào font đó và Lưu; lượt dựng sau sẽ thấy vai
  trong hướng thẩm mỹ.
- Beat đóng video thường đã có component cố định của kênh — đừng ghi đè.
- Nếu một tool trả lỗi, **đọc lỗi rồi sửa theo đúng lỗi** (contract, gate, capture đều trả thông
  điệp cụ thể) — đừng đoán.
- **Lỗi THIẾU QUYỀN không phải lỗi để sửa.** «tài khoản của bạn không được dựng…», «gói của bạn
  không có…» (một style, một tính năng), «Hết hạn mức…», «chưa được mở…» là quyền quản trị viên giao
  cho tài khoản này. Dừng đúng việc đó, báo người dùng nguyên câu lỗi và gợi ý liên hệ quản trị viên
  (hết hạn mức thì chờ sang tháng hoặc nâng gói). **Đừng lách:** không tự đổi sang theme/style hay
  kiểu dựng khác thứ người dùng chọn, không tạo project mới để né hạn mức, không gọi lại với tham số
  khác cho lọt. Tool bị khoá (vd sinh ảnh AI) thì beat vẫn dựng bằng cách khác mà `luật_chọn` cho
  phép được — nhưng nói rõ với người dùng là đã bỏ qua tool đó.
