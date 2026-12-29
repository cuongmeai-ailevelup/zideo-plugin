> Một phần của skill **zideo** (bản cho ChatGPT / Codex). Tệp chính: `../SKILL.md`.

# Quy trình — bước 4–5: Đa dạng · Xong

4. **Đa dạng.** KHÔNG dùng cùng một kind quá **2 beat liên tiếp**. Cả video quanh quẩn một khuôn
   là hỏng dù từng beat đều "đúng".

4b. **MODE MASCOT — đặt tư thế nhân vật.** CHỈ khi `get_timeline` trả `người_nói_là_nhân_vật`.
   Ở mode này người nói không phải video người thật mà là một bộ ảnh tĩnh, nên **tư thế là nửa
   còn lại của nội dung** — bỏ qua bước này là nhân vật đứng nguyên một dáng suốt video, và ảnh
   tĩnh không đổi tư thế thì nhìn ra trong hai giây.

   Làm **sau khi graphic đã xong**, không phải trước: lúc đó mới biết beat nào graphic trọn
   khung (nhân vật `goc` hoặc `vang`), beat nào dải trên (`split`), beat nào không có gì (`over`).

   - `get_mascot_catalog(<project>)` — bộ này có ĐÚNG những tư thế nào (mỗi bộ một khác), kèm
     **câu nói** và **chữ đánh số** (`chỉ số:chữ@giây`) của từng beat, và vùng graphic đã dựng.
   - `set_mascot(<project>, beats: [...])` — gửi **cả video trong một lượt**. Mỗi mục là TOÀN BỘ
     kế hoạch tư thế của beat đó.
   - **Đổi tư thế GIỮA beat** khi câu đổi thái độ (nêu vấn đề → bất ngờ → chốt): thêm
     `doi: [{chu, cam_xuc}]`, `chu` là chỉ số chữ trong beat. **Beat không bị tách**, độ dài giữ
     nguyên. Tối đa 2 điểm đổi · beat < 3s giữ một tư thế · mỗi tư thế giữ ≥ 1s. Nhịp tốt là
     mỗi tư thế 3–4s: beat 6–10s thường có 1–2 điểm đổi.
   - **Không chắc thì chọn trung tính.** Nhân vật cười lúc câu đang nói chuyện buồn là hỏng cả
     đoạn; dùng lại một tư thế trung tính chỉ hơi nhàm. Hai cái sai đó không cùng hạng.
   - **Tư thế cuối beat trước ≠ tư thế đầu beat sau** — `set_mascot` chặn, có `force`.
   - Vùng: `split` (graphic dải trên) · `over` (nhân vật lớn, beat không graphic) · `goc`
     (graphic trọn khung, nhân vật ló góc dưới trái — **ưu tiên hơn `vang`**) · `vang` (nhân vật
     biến mất, chỉ khi graphic cần đúng từng góc khung). Beat đầu và beat cuối không được `vang`;
     không quá 8s liền vắng nhân vật. Toàn `split` (0 beat trọn khung) bị chặn.
   - Chuyển động **tự theo tư thế** (sốc giật mình, vui nảy, khóc run…) — không phải chọn. Muốn
     nhấn bằng tiếng động ở cú giật mình thì `add_sfx_clip` đúng mốc đổi tư thế, 2–3 lần một video.
   - **Nhép miệng cũng tự động** khi bộ đã có khẩu hình (`get_mascot_catalog` có mục
     `nhép_miệng`): im thì ngậm, đọc thì mỗi âm tiết một cử động — không phải đặt gì, đừng đi tìm
     tool. Tư thế chưa có khẩu hình thì miệng đứng yên: beat nói dài hoặc quan trọng ưu tiên tư thế
     đã có. Nhịp nhép (nhanh · vừa · chậm) là lựa chọn của người dùng trong editor — agent không đổi.
   - **Beat không có motion graphic tự được vá một BONG BÓNG THOẠI** kiểu truyện tranh (chữ là
     chính lời đang nói, cắt thành cụm theo nhịp). Nên chụp khung một beat chưa dựng sẽ thấy nó —
     đó không phải phần tử ai đó đặt vào và **không phải chừa chỗ** cho nó: dựng graphic cho beat
     đó là bong bóng tự mất. Đừng vẽ lại một cái bong bóng trong mã của mình.
   - Bộ dưới 12 tư thế (`bộ_ít_tư_thế`) → cuối lượt nhắc người dùng vẽ thêm tư thế.
   - **Bộ NHÂN VẬT MÃ** (`get_mascot_catalog` có `loại_nhân_vật: MÃ`): nhân vật vẽ bằng code, tự thở / chớp / nhép
     môi — không có luật «tư thế trùng qua ranh giới beat». Thêm **cử chỉ tay** `cu_chi: {loai, chu?}` (khoá trong
     `cử_chỉ_có_sẵn`, ~40–60% số beat, khớp câu: «nhìn cái này» → chi-vao tự chỉ vào graphic, «thứ nhất» → mot-ngon,
     «chắc chắn» → chat) và `nhin: "graphic"` cho beat câu đang nói về graphic phía trên.

4c. **DUYỆT ĐỘC LẬP — sau khi MỌI beat đã dựng xong, một lượt cho cả video.** Người dựng không tự chấm
   bài của mình. Mở MỘT agent phụ (tool Agent / subagent) không tham gia lúc dựng, giao nó đúng việc:
   gọi `contact_sheet(<project>)` — mỗi graphic BA khoảnh khắc **vào · giữa · ra**, kèm bảng ô (clip,
   archetype, cơ chế, lời thoại, mốc giây; cảnh của đoạn có thêm ô HÀNH ĐỘNG CHÍNH và mọi ô graphic kèm
   `co_chu_tren_man` — chấm `doc_duoc` theo số đo đó, không ước từ ảnh thu nhỏ) — **chỉ nhìn và chấm, không sửa gì**, rồi trả JSON mỗi clip:
   `{so, clip, diem: {doc_duoc, nhan_qua, bo_cuc, chat_lieu, cu_the, khong_chep_loi, dung_style,
   chan_that, vao_ra, mot_tieu_diem, tat_tieng, khung_cuoi}, hinh_noi, ket_luan, loi, sua}` — thang 10, một câu lỗi và một câu cách sửa
   cho clip có tiêu chí dưới 8. Mười hai tiêu chí (cảnh của đoạn liền mạch thêm tiêu chí thứ mười ba):
   - `doc_duoc` — chữ MANG Ý đọc được trên màn điện thoại ở cỡ thật; không chữ nhỏ, chìm nền, tràn thẻ (chữ kết cấu
     `data-zd-ket-cau` được nhỏ hơn — trừ điểm nếu nó đang mang thông tin chính).
   - `nhan_qua` — hình cho thấy một điều xảy ra / dẫn tới điều gì, không phải một trang chiếu tĩnh; cộng điểm khi
     cùng một giao diện ĐỔI TRẠNG THÁI đúng lúc từ khoá được nói thay vì cắt sang khung mới.
   - `bo_cuc` — lấp đúng vùng vẽ, không đè mặt người nói, không dồn một góc, không khối chồng nhau.
   - `chat_lieu` — ít vật hơn nhưng to, rõ ràng; không lưới thẻ rời rạc, không mẫu rẻ tiền (biên lai,
     mã vạch, giấy chứng nhận).
   - `cu_the` — nói đúng nội dung beat này, không phải một khuôn chung dán chữ khác vào.
   - `khong_chep_loi` — không viết lại câu đang nói lên hình.
   - `dung_style` — màu, font, cách tách lớp của style dự án (style tiết chế: không phát sáng chữ / giao diện — quầng chỉ trên vật thể).
   - `chan_that` — giao diện trông như màn hình thật, có nội dung cụ thể (không thanh xám / khung rỗng giả chữ);
     tên, giá, bằng chứng, CTA khớp phiếu chỉ đạo; so sánh cùng thang đo.
   - `vao_ra` — ô VÀO không giật / không đè nhau lúc đang bay vào; ô RA đã kể xong (không còn chạy dở
     khi cắt sang ý sau).
   - `mot_tieu_diem` — hiểu được thông điệp mà không phải đọc nhiều thứ cùng lúc; chữ trên hình không
     tranh chỗ với mặt người nói hay phụ đề.
   - `tat_tieng` — TẮT TIẾNG XEM CÓ HIỂU KHÔNG. Làm TRƯỚC khi đọc cột lời thoại: chỉ nhìn các ô của clip, viết một câu
     «hình này nói rằng …» vào `hinh_noi`, rồi mới mở lời ra so. Câu đó trùng ý chính của lời → 9–10; đúng chủ đề nhưng
     thiếu mối quan hệ (cái gì dẫn tới cái gì, cái gì hơn cái gì) → 6–7; không đoán ra → dưới 5. Đừng chữa bằng cách chép
     lời lên hình: chữa bằng nhãn đúng vật, mũi tên có hướng, hai trạng thái trước và sau.
   - `khung_cuoi` — KHUNG CUỐI ĐỨNG YÊN CÓ TỰ GIẢI THÍCH KHÔNG. Chỉ nhìn ô RA như một ảnh đăng riêng: còn đủ vật, đủ nhãn,
     thấy được kết quả thì đạt. Khung cuối trống, chỉ còn chữ đơn lẻ, hoặc phải nhớ các bước trước mới hiểu → dưới 8.
     Cảnh của đoạn liền mạch chỉ xét ô RA của cảnh cuối đoạn. Beat vùng `over` chỉ đỡ một cụm chữ thì chấm theo cụm chữ đó.
   - `lien_mach` (CHỈ ô có `doan` — cảnh của đoạn liền mạch; thêm vào `diem`) — ô RA của cảnh trước và ô
     VÀO của cảnh sau giống hệt; vật cũ biến hình / đổi vai thay vì biến mất rồi hiện cái mới; máy quay đi
     có chủ đích (tới đúng thứ lời đang nói), không lắc qua lại; thẻ người nói không đè nội dung chính. Đa dạng
     trong đoạn đo theo HÀNH ĐỘNG (co_che), không theo kiểu hình — hai cảnh liền cùng một hành động mới là lặp.
   **Kết luận mỗi clip — một trong ba:** `dat` (mọi tiêu chí ≥ 8) · `sua-cuc-bo` (hỏng ở số hình học,
   cỡ chữ, màu, nhịp — sửa đúng clip đó, giữ nguyên hướng) · `xem-lai-huong` (hình kể sai điều lời nói,
   sai quan hệ — đổi hình hoặc cách kể). Ghi vào bảng: `set_beat_direction` với `dat` → `da-duyet`,
   hai mức còn lại → `can-sua` kèm `ghi_chu` là lời chấm. Clip cần sửa → dựng lại đúng clip đó (bước 3,
   vẫn qua vòng tự sửa g), **chỉ sửa khoảng đó, giữ nguyên phần đã đạt**, rồi gọi agent phụ chấm lại
   bằng `contact_sheet(<project>, clips: [các clip vừa sửa])` thêm MỘT lượt. Tối đa hai lượt chấm cho
   một video — lượt thứ hai vẫn còn clip dưới 8 thì báo người dùng tên các clip đó cùng lời chấm, đừng lặp.
   Cuối cùng ghi kết luận CẢ VIDEO vào phiếu: `set_project_brief(ket_luan_duyet, ghi_chu_duyet)`.
   Không mở được agent phụ (môi trường không có tool đó) → bỏ phần chấm và **nói rõ với người dùng** là
   video chưa qua duyệt độc lập — không tự chấm thay.
   `contact_sheet` trả «đang dựng» ở lần gọi đầu mỗi phiên (máy chủ dựng bundle): gọi lại sau ~30 giây.
   Video dài trả nhiều trang: mỗi lượt tối đa 8 trang, gọi tiếp với `trang_tu`.

4d. **CHỮ — hai cửa ải mới ở `write_motion_graphic`, không phải việc tự nhớ.** Cửa ải quét chữ THEO THỜI
   GIAN: đoạn chữ ≥ 2 tiếng hiện chưa tới max(0,5s, 40% nhu cầu đọc ≈ 0,3s + 0,25s/tiếng) → trả
   `thoi-gian-doc` (sửa: cho vào sớm hơn, giữ tới hết beat, hoặc rút chữ). Sàn cỡ chữ áp CẢ HAI khung
   (`co-chu`): khung dọc — chữ phụ ≥ 22px, nửa số chữ ≥ 26px; khung ngang — chữ phụ ≥ 20px, nửa ≥ 22px.
   Đạt mà response có `chữ_cần_xem` (chữ hiện hơi ngắn, hoặc chữ gõ nằm trong khung canh giữa nên trôi)
   thì sửa luôn trong vòng tự sửa. Cuối video: `check_captions` — từ máy nghe không chắc + tên riêng lệch.

4e. **SOÁT KHÁCH QUAN — `review_video(<project>)`, cùng lúc với 4c.** Thứ ảnh tĩnh không thấy: tiếng
   động đè lên lời đang nói hoặc to giật mình ở khoảng lặng, tiếng động dồn, nhạc lấn giọng, và những
   khoảng hai lớp hình cùng đòi mắt (graphic chồng media, chữ chồng graphic). Có mốc giây + id clip —
   agent dựng tự sửa (hạ `vol` của clip sfx bằng `edit_clip`, dời/rút ngắn một clip), không cần agent phụ.
   Video có hiệu ứng chớp / glitch / đổi nền liên tục → gọi thêm với `nhay_sang: true` (dựng bản nháp,
   vài phút) để dò nháy sáng > 3 lần/giây. Phiếu chỉ đạo tắt tiếng động tự gắn thì phần âm chỉ còn nhạc.

4f. **NGƯỜI NÓI — bám mặt và tách nền (khi cần).** Dự án mới nạp video đã tự đo đường đi của mặt và tự
   bật bám mặt; dự án cũ thì không đổi gì. Người dùng than «mặt bị cắt / lệch trong dải chia nửa / ô glide»
   → `track_face(<project>)` đọc số trôi, rồi `ap_dung: true` và chụp lại vài beat. Dự án đã TÁCH NỀN →
   `check_matting` (người trên nền trắng + nền đen ở 6 mốc): thấy vệt ma, viền sáng, ngón tay mất thì báo
   người dùng MỐC GIÂY đó — đừng tự tách lại.

4g. **BIẾN THỂ — chỉ khi người dùng xin «làm thêm vài bản để thử».** Bản gốc phải ĐÃ DUYỆT. `make_variants`
   (tối đa 6): mỗi biến thể là một dự án riêng, đổi ĐÚNG MỘT thứ (chu-mo-dau · hinh-beat · style · khung ·
   nhac · nhip · mo-dau-noi) kèm một câu giả thuyết. Dựng đúng thay đổi đó trên dự án biến thể, KHÔNG sửa gì
   khác và không bao giờ sửa bản gốc. `variants_status` so từng biến thể với bản gốc («đúng một thay đổi» /
   «đổi ngoài phạm vi» / «chưa đổi gì») và đổi trạng thái (cho-duyet → da-duyet chỉ khi người dùng đã xem).
   Câu nói mở đầu mới mà chưa có bản ghi thật → «chờ tư liệu», báo người dùng cần ghi gì — không sinh giọng,
   không cắt ghép câu khác. Xuất: `export_variants` dựng lần lượt các bản đã duyệt và kiểm từng tệp (thời
   lượng, khung, tiếng). Bảng có CSV để người dùng mở bằng bảng tính.

5. **Xong.** Khi mọi beat đã có motion graphic đạt yêu cầu, báo user tóm tắt (bao nhiêu beat, dạng
   hình đã dùng — mode mascot thì kèm cả chuỗi tư thế — và kết quả duyệt độc lập) và nhắc bước xuất video.
   User báo **file xuất ra khác bản xem trước** (mất mũi tên, hình méo, thiếu nền, sai font) → việc
   ĐẦU TIÊN là bảo họ **tải lại trang editor (F5) rồi xuất lại**: tab mở từ trước lần máy chủ cập
   nhật vẫn xuất bằng bộ vẽ cũ. Vẫn khác sau khi tải lại thì mới báo lỗi, kèm tên video và giây bị
   lệch — đừng sửa mã graphic để «né» chỗ file xuất sai khi bản xem trước đang đúng.
