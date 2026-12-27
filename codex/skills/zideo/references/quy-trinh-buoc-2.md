> Một phần của skill **zideo** (bản cho ChatGPT / Codex). Tệp chính: `../SKILL.md`.

# Quy trình — bước 2: Đọc trạng thái + luật + danh sách beat — MỘT lệnh

2. **Đọc trạng thái + luật + danh sách beat — MỘT lệnh.** Gọi `get_timeline(<project>)`. Nó trả
   TẤT CẢ trong một response:
   - `thư_viện_component`, `chế_độ_dựng`, `khung` (dọc 9:16 hay ngang 16:9), `theme`, `dải_graphic`,
     `hướng_dẫn_asset` — **luật dựng của kênh, theo sát**;
   - mảng `beat`: mỗi dòng có `số`, `beat` (id), `bắt_đầu`, `dài`; dòng đã có graphic thì kèm
     `clip_để_sửa` (id `a…` truyền vào write_motion_graphic) + `kind`/`zone`/`hình`;
   - `beat_chưa_có_component`: các beat còn TRỐNG ô vẽ — phải `add_clip` tạo ô trước (bước 3d).

   Beat nào chưa có graphic thì cần dựng. Chạy lại chỉ dựng beat còn thiếu. (KHÔNG có tool
   `get_project_status` — mọi trạng thái nằm trong `get_timeline`.)
   Response có `cập_nhật_plugin` → plugin của người dùng đã cũ: nhắc họ **một lần** trong cuộc trò
   chuyện (bản mới có gì + các bước trong `cách_cập_nhật`, chạy ở Terminal/PowerShell chứ không phải
   khung chat), rồi làm tiếp việc đang làm — đừng dừng chờ họ cập nhật.

2a. **KIỂU VIDEO — đọc `get_timeline.kiểu_video` TRƯỚC mọi thứ.** Người dùng chọn kiểu lúc tạo dự án (hoặc ở
   Inspector); đừng tự đổi — chỉ `set_video_format` khi họ yêu cầu. Ba kiểu:
   - **Giải thích bằng hình** (mặc định): mỗi ý một graphic, mọi luật chọn hình bên dưới áp đủ.
   - **Chữ nhấn**: KHÔNG motion graphic (`write_motion_graphic` bị từ chối). Video là ba lớp dựng sẵn: khung bám
     mặt phóng vừa, phụ đề chạy suốt video (server tự sinh từ lời), và vài cụm CHỮ NHẤN lớn trên đầu người nói.
     Việc của bạn chỉ là chọn chữ nhấn: `add_highlight` — NGUYÊN VĂN một đoạn liền trong lời (server từ chối chữ
     không có trong lời, trùng giờ, vượt trần), `key_words` = tiếng khoá. Chọn ĐÚNG theo
     `get_timeline.kiểu_video.luật_chọn_cụm` (tần suất, số tiếng, loại cụm ưu tiên / tránh, luật riêng của người
     dùng — mặc định ~1 cụm / 15 giây, 2–4 tiếng, câu trả lời thẳng / luận điểm / con số / câu chốt, bỏ đưa đẩy).
   - **Mẫu chữ** (`set_text_template`): hình dáng phụ đề, chữ nhấn, thẻ câu hỏi + luật chọn cụm. Người dùng nói
     «chữ to hơn / in hoa / nền vàng / nhấn dày hơn / luôn nhấn tên sản phẩm» → `viec chinh` đúng trường đó, rồi
     capture_frame xem lại. Đổi luật chọn cụm KHÔNG tự chọn lại cụm cũ: chọn lại bằng remove_highlight /
     add_highlight. Người dùng ưng và muốn dùng lại → `viec luu` (tên họ đặt). Chọn mẫu khác: `viec xem` → `chon`.
     Kiểu các nút không làm được (chữ rơi, bay theo đường cong, khung bong bóng, icon cạnh chữ…) → `write_text_template_code`
     viết mã MG cho MỘT lớp (pd / cn / ch), đọc dữ liệu bằng `useChu()`; cần quyền «Mẫu chữ bằng mã» (thiếu thì báo người dùng
     nhờ admin). Viết xong BẮT BUỘC capture_frame trên dữ liệu thật; lưu mẫu thì mẫu mang theo mã.
   - **Trả lời câu hỏi**: y hệt Chữ nhấn, thêm THẺ CÂU HỎI ở đầu video — server tự dựng từ `câu_hỏi` (chữ sáng
     dần theo nhịp đọc rồi thu lại). Chưa có câu hỏi → báo người dùng điền (Inspector › Kiểu video) — KHÔNG tự
     nghĩ câu hỏi, không tên / avatar / tích xanh / khung bình luận giả. Chữ nhấn không được rơi vào lúc thẻ còn.
   Hai kiểu chữ chỉ có ở video DỌC 9:16. Bỏ qua 2b–4b (bảng hình, hợp đồng mg); duyệt bằng contact_sheet /
   capture_frame: chữ nhấn đọc được, không đè mặt, đúng lúc nói; `check_captions` soát chính tả phụ đề.

2b. **Phiếu chỉ đạo + bảng đạo diễn — TRƯỚC beat đầu tiên.** `get_timeline` trả `phiếu_chỉ_đạo` và
   `bảng_đạo_diễn`; dự án mới thường ghi «CHƯA CÓ» / «CHƯA LẬP».
   - `set_project_brief` — ghi những gì người dùng ĐÃ NÓI: khán giả/kênh, một câu thông điệp, CTA và
     ưu đãi thật, tư liệu (tên · vai trò · quyền dùng), cách đặt người nói, thứ phải giữ nguyên, thứ
     cấm. **Chưa nói thì để trống** — CTA, giá, ưu đãi, tên tư liệu mà đoán là bịa trên hình. Người
     dùng muốn tắt tiếng động tự gắn thì `sfx_tu_dong: false`; không cho tốn tiền thì `tra_phi: "khong"`;
     nói «không caption / không phụ đề» thì `caption: "khong"` — server bỏ yêu cầu `<CaptionBand />` mà vài style
     (clay-proof) bắt buộc, và hợp đồng dặn không dùng dải phụ đề. Chỉ ghi `cam_dua_vao` thì KHÔNG đủ: cửa ải
     của style vẫn chặn mọi graphic thiếu CaptionBand.
     **Phụ đề thiết kế** (khung 9:16 + 16:9, kiểu «Giải thích bằng hình»): `get_timeline.phụ_đề_thiết_kế` BẬT thì
     server tự vẽ phụ đề theo lời, đổi kiểu theo bố cục người nói (dọc: nhãn trên đường chia / chữ to khi người nói
     vắng / dải karaoke; ngang: dải dưới). Graphic KHÔNG dùng <CaptionBand />, không tự làm dải chữ, và chừa làn
     phụ đề (toạ độ trong hợp đồng) — cửa ải trả `de-phu-de` khi chữ graphic rơi vào làn. Bật/tắt: phiếu `caption`.
     Người dùng muốn đổi KIỂU phụ đề này («giống mẫu X», «một hàng», «bỏ chữ nhấn / chữ to», «có graphic thì sub
     nằm giữa, không có thì để dưới») → `set_captions` với `mau_chu` / `so_hang` / `canh_chia` / `canh_vang` /
     `tu_khoa`, làm THẲNG trên dự án đang dựng — KHÔNG nhân bản dự án, không đổi kiểu video, không xuất rồi dựng lại.
     Mẫu vẽ phụ đề BẰNG MÃ (`kiểu_phụ_đề.ma_phu_de`) thì mã tự quyết số hàng / chữ nhấn / font: muốn khác bản của mẫu
     → `write_text_template_code {phu_de_thiet_ke: true, lop: "pd", xem: true}` lấy mã, sửa (canh quanh `chu.tamY`, đúng
     `chu.soHang` hàng, bỏ nhánh tô nhấn), gửi lại kèm `code`. Xong capture_frame một cảnh chia nửa + một cảnh vắng người nói.
     Video nhắc tên thương hiệu / sản phẩm / người → ghi `tu_rieng` (viết ĐÚNG như phải hiện) — hợp đồng
     nhắc lại cho mọi beat, và `check_captions` soát phụ đề theo danh sách đó.
   - `get_transcript` cả video, rồi `set_beat_direction` MỘT lượt cho mọi beat: mắt nhìn vào đâu (một
     thứ), hành động hình (cái gì đổi), chữ trên hình (thêm điều lời không nói), tư liệu, tiêu chí duyệt
     («đạt khi …»). Beat chỉ là ý kiến riêng, lời hứa, câu cảm thán → `trang_thai: "de-trong"` (người
     nói trọn khung). Nhìn cả bảng trước khi dựng: hai beat liền nhau đừng cùng hình VÀ cùng cách kể.
   - **Vật thể 3D — TỰ CHỌN, không chờ người dùng chỉ** (khung dọc 9:16 lẫn ngang 16:9). Lúc lập bảng, dò lời thoại
     tìm beat hợp một trong bốn trường hợp, ghi «vật 3D: <vật>» vào hành động hình, lúc dựng gọi `find_examples` với
     `ky_thuat` tương ứng:
     1. **Vật hữu hình** (thiết bị, sản phẩm, linh kiện, máy móc, phương tiện, công trình) — nhất là khi lời kể CẤU
        TẠO, so sánh bộ phận, tách lớp, xoay xem các mặt → `"vat-3d"`.
     2. **Thiết bị mang giao diện** — lời kể dùng app / web / chat trên điện thoại, laptop: thiết bị 3D thật, màn hình
        là giao diện HTML tự dựng dán khít bằng `khopManHinh(...)` → `"thiet-bi-3d"`.
     3. **Vật tượng trưng** cho khái niệm có đồ vật quen mắt: ổ khoá (bảo mật), đồng xu / két (tiền), tên lửa (tăng
        tốc), nam châm (thu hút), bánh răng (tự động hoá), cúp, đồng hồ cát, hộp quà, kính lúp, loa — vật đổi trạng thái
        theo lời → `"vat-tuong-trung-3d"`.
     4. **Logo nổi khối** khi thương hiệu là nhân vật chính của beat: `add_logo` trả `duong_svg` → `<KhoiLogo d={…} />`
        trong `<ThreeCanvas>` → `"logo-3d"`.
     TRẦN: tối đa 1 beat mỗi đoạn và 3 beat cả video (server cảnh báo `vat-3d-day` khi vượt); chọn chỗ đáng nhất.
     KHÔNG dùng cho con người, con vật, khuôn mặt, đồ ăn, chữ 3D, biểu đồ, hay khái niệm không có đồ vật đại diện rõ.
     Người dùng chỉ định thì làm theo họ, bỏ qua trần.
     **GIỐNG THẬT NHẤT CÓ THỂ** — chuẩn là robot hút bụi trong mẫu: nhựa bóng phủ clearcoat phản chiếu ánh sáng studio
     (`<MoiTruongStudio/>`), mép vát bằng mặt cắt xoay (latheGeometry) chứ không trụ / hộp cạnh sắc, đủ chi tiết nhỏ
     của vật thật (khe, ốc, đèn LED, gai lốp, lông chổi, chân linh kiện…), tỉ lệ đúng vật thật, bóng đổ mềm dưới vật,
     nhìn chéo từ trên ~20°, xoay chậm. Màu phẳng kiểu đồ chơi / khối thô = chưa đạt — `capture_frame` xem lại và
     làm tiếp tới khi trông như ảnh chụp sản phẩm.
   - Server tự chèn phiếu + dòng của beat vào `get_prompt_contract` — dựng đúng hướng đã chốt; đổi ý
     thì sửa bảng trước. Mã đạt thì dòng tự sang «chờ duyệt». Người dùng xin bảng → `export_direction_table` (CSV).
   - **STORYBOARD — `get_timeline.storyboard` có `bat: true` thì DỪNG sau khi lập bảng.** Bảng đạo diễn chính là
     storyboard người dùng xem trên web (mỗi ô một beat: ảnh người nói, đủ lời thoại, dự định của bạn). Mỗi dòng
     ghi thêm `hinh` (archetype định dùng, đúng tên trong BẢNG HÌNH — ô có nút xem ảnh mẫu) + `bo_cuc` (vùng vẽ) +
     `hanh_dong` + `phac_thao` (một <svg xmlns="http://www.w3.org/2000/svg"> khung dây gọn ~1500–3000 ký tự, tối đa 6000: hộp, mũi tên, nhãn ngắn; viewBox theo
     khung; vẽ trong vùng `bo_cuc`) — ô thiếu chúng là ô trống nghĩa, người dùng không hình dung được graphic. Beat «de-trong» thì thôi.
     Lập xong cả video thì DỪNG, gửi người dùng link `storyboard.link`, KHÔNG viết motion graphic. Người dùng góp ý
     từng ô rồi dán cho bạn một khối «Góp ý storyboard…» (hoặc bảo «đọc góp ý storyboard» → `get_storyboard_feedback`).
     Làm đúng dòng «Việc:» của khối đó: sửa bảng, kèm `da_ap` («đã đổi gì», một câu) ở MỖI dòng đã sửa theo góp ý
     và `da_ap_chung` cho góp ý chung — rồi DỪNG gửi lại link (vòng sau), hoặc dựng luôn nếu «Việc:» bảo dựng.
     Ô «bỏ graphic» = `trang_thai: "de-trong"`. `storyboard.trangThai` «da-duyet» thì dựng đúng theo bảng.
     Người dùng bảo dựng ngay / bỏ qua storyboard thì cứ dựng — server chỉ nhắc, không chặn.
   - **XƯỞNG MG + KHO RIÊNG.** Người dùng muốn thiết kế motion graphic để lưu kho (không gắn video) → `create_workshop`
     (khung, số ô, giây/ô, nền «mau» người nói mẫu 9:16 · «tron» · «du-an»); `get_timeline.xưởng` báo chế độ: không lời thoại,
     không bảng đạo diễn / storyboard — dựng theo yêu cầu của họ. Mẫu nào ưng: `preview_motion_graphic` (bản chạy thử MP4 cho
     NGƯỜI DÙNG — bạn vẫn tự kiểm bằng capture_frame) rồi gửi link trang duyệt; họ bấm «Duyệt — lưu vào kho» trên đó.
     `learn_from_project(clip_ids)` chỉ khi họ bảo lưu — mẫu bạn lưu ở trạng thái CHỜ DUYỆT, gửi link để họ duyệt; đừng lưu
     cả video cho đủ số. Hợp đồng beat có mục «MẪU CỦA BẠN» → `find_examples(…, mau_id)` lấy mã, mượn cấu trúc / đường cong /
     nhịp, nội dung vẫn theo lời beat.
   - Dự án cũ đã dựng xong mà không có phiếu: không bắt buộc lập lại, trừ khi người dùng yêu cầu.
   - Người dùng đưa VIDEO MẪU («dựng giống video X») → `recipe_from_reference(<project>, du_an_mau: X,
     ap_dung: true)` TRƯỚC khi lập bảng: đo nhịp đổi cảnh, người nói đứng đâu bao nhiêu % thời lượng, hình
     đổi trước hay sau lời, nhạc / tiếng động. Dự án mẫu đã xuất thì đo bản xuất (video đã dựng). Mục nhãn
     «không» (hình kể gì) thì NHÌN ảnh bảng cảnh tool trả kèm. Hợp đồng mọi beat nhận khối LUẬT TỪ VIDEO MẪU.

2c. **DỰNG THEO ĐOẠN LIỀN MẠCH — khi `get_timeline` có khối `đoạn_liền_mạch`** (khung ngang 16:9 HOẶC dọc
   9:16, kiểu «Giải thích bằng hình»). Video chia thành vài ĐOẠN dài (mỗi đoạn một đề mục, 25–120 giây). Trong một đoạn, mọi beat là CẢNH của cùng một
   THẾ GIỚI: vật cũ biến hình / đổi vai, máy quay đi xuyên thế giới, không cắt cảnh. Mỗi cảnh vẫn là một
   graphic riêng để người dùng sửa, nhưng mã do SERVER sinh — `write_motion_graphic` bị từ chối trên cảnh
   (`canh-cua-doan`). Bước 3 bên dưới thay bằng vòng này, cho TỪNG đoạn:
   1. Đọc lời CẢ đoạn (`get_transcript`, từ `bắt_đầu` tới hết đoạn) + tên/ý chính. AI chia đoạn sai đề mục
      → `set_doan` (doi_ten · gop · tach). Thẻ người nói: `phai` (thẻ dọc phải, mặc định) · `trai` ·
      `goc_tren` / `goc_duoi` (thẻ ngang NHỎ ở góc phải — khi cảnh cần gần trọn khung) · `vang` (người nói
      ẨN, thế giới graphic TRỌN khung — cảnh cần cả khung: bản đồ, con đường dài, sơ đồ rộng; tự chọn tối đa 45%
      đoạn) · `tron` (beat chỉ là ý kiến riêng, không graphic). Không bao giờ đặt người nói giữa khung.
      NGƯỜI DÙNG BẢO «ẩn người nói» → `set_doan(hanh_dong: "nguoi_noi", id, kieu: "vang", beat?, ep: true)` — `ep`
      bỏ trần 45%. Khung ngang ẨN ĐƯỢC; ĐỪNG xoá clip người nói (renderer sẽ kéo thẻ cảnh trước sang) và đừng
      thay bằng `goc_duoi` khi người dùng đã nói ẩn.
      KHUNG DỌC thay thẻ bằng BỐ CỤC: `chia` (B — người nói nửa dưới, sân khấu graphic y 96–979, mặc định) ·
      `vang` (A — người nói vắng, sân khấu giãn tới y 1400; cho cảnh cần cả sân khấu: sơ đồ cao, danh sách dài,
      màn hình điện thoại; server chặn khi A vượt 45% thời lượng đoạn) · `tron`.
   2. Gọi `get_prompt_contract(<project>, clip_id: <id beat một cảnh của đoạn, vd "h3">)` → HỢP ĐỒNG CỦA ĐOẠN:
      API thế giới, mọi cảnh với lời theo KHUNG (`từ@khung`), thẻ người nói / vùng trống, bảng màu, chỉ đạo.
      Luật nội dung thường (chữ không chép lời; giao diện có nội dung cụ thể, không thanh xám giả chữ) vẫn áp cho thế giới.
   3. NGHĨ MỘT THẾ GIỚI cho cả đoạn trước khi viết: những vật nào sống suốt đoạn, mỗi ý của lời làm vật nào
      đổi thế nào (sáng lên, tách đôi, thu lại thành chi tiết của vật lớn hơn…), máy quay nhìn vào đâu ở
      từng cảnh. Thế giới lớn hơn khung (vd 6000×4000) để máy quay có đường đi. KHUNG DỌC: khung nhìn chỉ rộng
      972 — xếp thế giới THEO CHIỀU DỌC (vd 2400×5200), vật chính lấp ~70% bề ngang sân khấu ở zoom dự định.
      `write_doan_world`: mọi thứ đổi theo thời gian đi qua `s.<tham_số>` hoặc `pop(tên)`; chuyển động nền
      lặp dùng `frameGoc`, KHÔNG dùng `frame` (về 0 ở mỗi cảnh → giật ở chỗ nối).
      Vật 3D trong thế giới (beat đã đánh «vật 3D» ở bảng): `find_examples(ky_thuat: "vat-3d")` trả kèm mẫu
      THẾ GIỚI — mỗi bộ phận một `<ThreeCanvas orthographic>` riêng, ghép khít lúc lắp nguyên, bay theo `s` / `pop`.
   4. `write_doan_canh` cho từng cảnh THEO THỨ TỰ: chỉ khai cái đổi (`tr`, `pop`, `cam` — KHÔNG có ô
      tiêu đề / thanh HUD / bộ đếm ở cả hai khung, đừng khai tieuDe / dem), khung tính từ đầu cảnh. NEO THEO TỪ KHOÁ: thay số
      khung bằng chuỗi — `"deploy"`, `"hai nhánh"`, `"deploy#2"`, `"deploy+6"` — để vật đổi ĐÚNG lúc người nói gọi tên;
      không khai khung 0 (server tự nối từ cuối cảnh trước). Đọc `nay.trangThaiCuoi` — đó
      là đầu vào cảnh sau. Hành động chính xảy ra lúc máy quay ĐỨNG; máy lùi ra toàn cảnh thì cho nhãn nhỏ
      mờ đi (chữ trên màn phải ≥ 16px sau zoom — dọc ≥ 22px). `lop_canh` (lớp riêng một cảnh) phải mờ hẳn trước `dur`.
   5. Lỗi trả về (bảng `mã_lỗi` trong hợp đồng đoạn): `nhip-sai` (sửa đúng từng dòng, chưa có gì được lưu) ·
      `chu-nho-doan` (chữ < 16px trên màn, dọc < 22px) · `co-chu` (sàn cỡ chữ ở khung đã yên — tính TRÊN MÀN, tức cỡ trong thế
      giới × zoom) · `thoi-gian-doc` · `noiLech` (khung cuối cảnh trước ≠ khung đầu cảnh sau). Cảnh hỏng thì bảng nhịp
      đã lưu nhưng mã giữ bản cũ — danh sách cảnh đánh `hongCuaAi`. `canhBao` không chặn nhưng nên sửa (vd máy quay bị
      kẹp ở mép thế giới → vật lệch khỏi vùng trống: nới `the_gioi`, đặt vật cách mép ≥ 1920/zoom — khung dọc ≥ 486/zoom). Sửa tới khi `ok: true`.
      Màu chỉ dùng các khoá trong `bảng_màu.khoá_themeColor` của hợp đồng đoạn. Khai `archetype` / `co_che` cho mỗi cảnh.
   6. Contact sheet chụp mỗi cảnh: khung đầu · 1–2 khoảnh khắc HÀNH ĐỘNG CHÍNH (đọc từ bảng nhịp — lúc nhiều thay đổi
      xong nhất) · khung cuối; mỗi ô kèm `co_chu_tren_man` (cỡ chữ ĐO trên màn, đã nhân zoom, chỉ chữ trong khung).
      Ảnh thu nhỏ 1/3 — đừng ước cỡ chữ từ ảnh. Cần nhìn kỹ một lúc khác thì `capture_frame` (tối đa 6 mốc mỗi lượt).
   Cả hai khung: không có ô tiêu đề, thanh HUD hay bộ đếm nào trên khung — đừng tự vẽ chúng trong thế giới;
   phụ đề thiết kế (nếu bật) tự chạy ngoài sân khấu, không cần chừa chỗ trong thế giới.
   Câu mở đoạn (beat id đuôi `m`) là người nói trọn khung — không đặt graphic. Bảng đạo diễn (2b) vẫn
   lập theo beat = theo cảnh. Duyệt (4c) chấm thêm tiêu chí `lien_mach` cho các ô có `doan`.
   **RANH ĐOẠN** (21/12/2026): cảnh cuối đoạn chỉ MỜ 14 khung khi sau ranh là người nói trọn khung, thẻ chuyển phần,
   hoặc hết đoạn liền mạch. Đoạn sau mở bằng graphic → CẮT THẲNG, không tối: dựng khung 0 cảnh đầu đoạn sau GIỐNG HỆT
   khung cuối đoạn trước (hợp đồng cảnh đầu đoạn có `nối_từ_đoạn_trước`: mốc để `capture_frame`, điểm nhìn + trạng thái
   cuối). KHÔNG cần gộp đoạn để hết chớp tối. `get_timeline` ghi `ranh_cuối` mỗi đoạn; dự án dựng trước ngày này còn
   ranh tối (`ranh_đoạn_còn_tối` / `mã_cũ`) → `set_doan(hanh_dong: "mo_cuoi", id, che_do: "tu")` MỘT lần (sinh lại mọi
   cảnh đoạn). `che_do: "bat" / "tat"` ép riêng ranh cuối đoạn `id`. Gộp / tách đoạn trả `beat_truoc_sau` — lưới beat đổi
   thì ghi lại các cảnh ở beat mất / mới.
