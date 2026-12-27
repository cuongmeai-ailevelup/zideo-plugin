> Một phần của skill **zideo** (bản cho ChatGPT / Codex). Tệp chính: `../SKILL.md`.

# Quy trình — bước 3: Với TỪNG beat, làm đủ vòng

3. **Với TỪNG beat, làm đủ vòng:**

   a. Gọi `get_prompt_contract(<project>, <beat>)` — đọc lời thoại của beat, **VÙNG AN TOÀN**
      (toạ độ được phép vẽ), và **BẢNG HÌNH**. Gọi `get_catalog` khi cần — đọc **`luật_chọn`** (thứ tự
      ưu tiên chọn hình) và xem thư viện component **để tham khảo**.

   b. **MỌI BEAT LÀ MOTION GRAPHIC BẠN TỰ VIẾT** (`write_motion_graphic`). Component thư viện **chỉ để
      tham khảo**: không đặt vào beat — `set_component` / `add_clip` kèm kind thư viện bị server từ chối
      (`thu-vien-chi-tham-khao`), trừ `outro-follow` có sẵn ở beat đóng video. Thấy một hình thư viện
      hợp với câu thì `see_components` xem ảnh / `get_catalog` xem data mẫu, mượn ý bố cục rồi **tự vẽ
      lại** theo lời thoại và hộp HOP của beat. Chọn **hình** (ghi vào `archetype`) theo `luật_chọn` —
      xét từ trên xuống, lấy cái ĐẦU TIÊN hợp; đừng mặc định về một khuôn thẻ chữ:
      - Câu về **thứ có hình riêng** (giao diện app, khung chat, terminal, sơ đồ đặc thù) → vẽ chính thứ đó.
      - Câu có **quan hệ/cấu trúc** (tăng giảm, phần của tổng, chuỗi bước, trước–sau, xếp hạng, phễu)
        → hình quan hệ (chart-*/proof-*/wf-*/diagram-node/map-tree/gauge).
      - **Danh sách phẳng / định nghĩa / hai vế** → list-scan/card-rows/compare/stepper.
      - Chỉ **một cụm chữ đắt / số lớn** → stamp/bignum.
      - Beat chỉ là câu cảm thán/đưa đẩy, không có gì đáng vẽ → **bỏ trống**.
      **Khớp hình với SỐ MỤC thật.** Hình ngụ ý NHIỀU mục (stepper, compare, list-scan, card-rows,
      timeline, carousel) mà dữ liệu beat chỉ có **1 mục** → ĐỔI sang **hình đơn** (bignum/stat/
      punch/stamp). Vẽ khung nhiều-mục với đúng 1 mục là ra thưa hoác, chết không gian.
      `stamp` (cụm chữ đóng dấu) **tối đa MỘT lần cả video** — server trả `stamp-qua-lieu`.

      **Kể bằng chuyển động, không bằng trang chiếu.** Chuyển động phải giải thích một điều — nhân quả,
      quy mô, thay thế, đổi trạng thái; mỗi beat MỘT hành động chính, xảy ra lúc hình đứng yên. Ngoài
      `archetype` (HÌNH), ghi thêm `co_che` (CÁCH hình kể) khi beat có một trong sáu cơ chế: `gom-mot-moi`
      (rời rạc → một mối) · `noi-tiep` (máy quay đi trạm này sang trạm kia) · `tay-sang-may` (làm tay →
      tự động) · `bam-ra-nhieu` (một cú bấm → quy mô lớn) · `thao-tac-app` (thao tác trong app thật — ảnh
      chụp hoặc giao diện dựng lại bằng mã) · `hanh-dong-he-qua`. Đừng lặp một cơ chế ba beat liền — `get_timeline.phân_bổ_cơ_chế`
      liệt kê cái chưa dùng. Dụng cụ có sẵn trong sandbox: `useCamera` (thế giới lớn + máy quay giữ → đi
      → giữ; chỉ takeover/glide/stage/split), `goChu` + `<ConTro/>` (terminal gõ chữ), `<ConTroChuot di={[{f,x,y}…]} nhan={F}/>` (con trỏ chuột macOS bấm giao diện), `<VetMarker/>`
      (vệt dạ quang sau chữ), `trangThai([f…])` (máy trạng thái theo lời — một giao diện đi qua 3–5 trạng thái thay vì
      cắt khung), `bayGiua(a, b, bat)` (FLIP — vật bay giữa hai bố cục), `dongHoTua` / `soDem` / `<SoLat/>` (đồng hồ tua,
      số đếm có nhoè, số lật), `<GoiTin/>` (gói tin chạy trên dây), `<WipeTruocSau/>`, `<Iris/>`. Nghiêng một TẤM PHẲNG (terminal,
      thẻ bay vào) chỉ bằng `perspective()` TRONG transform; VẬT CÓ KHỐI thì dựng 3D thật — xem «Vật thể 3D» bên dưới. Chữ chỉ làm giao diện trông thật (tên cột, đường dẫn, log) bọc `data-zd-ket-cau`:
      ra khỏi sàn chữ chính, nhưng sàn cứng 14px dọc / 12px ngang và ≤ 40% diện tích chữ — chữ mang ý không bao giờ gắn.
      Style tiết chế: quầng màu chỉ được trên VẬT (`<svg>`/`<img>` hoặc `data-zd-vat`), không trên chữ / thẻ.
      VÙNG «sau» (SAU LƯNG — chỉ khung dọc ĐÃ TÁCH NỀN): người nói đứng trọn khung phía TRƯỚC graphic — vật sau đầu / vai bị
      người che (logo «ném ra sau lưng», vật chui ra từ sau vai, vòng sáng sau đầu). Vẽ VẬT, không tô nền; chữ cần đọc đặt hai
      bên / trên đầu, không sau mặt. Dùng vài beat mỗi video. Chưa tách nền → server trả `sau-can-tach-nen`.
      MÁY QUAY NGƯỜI NÓI — `set_host_camera(beat, zoom, lia)` (cả hai khung): `day-cham` cho beat người nói trọn khung không
      graphic, `nhan` / `zoom-giat` cho câu chốt (zoom-giat 1–2 lần mỗi video), `vao-ra`, `cat-gan`; `lia: trai|phai` = khung
      vụt vào kèm nhoè ở chỗ đổi ý lớn (2–3 lần mỗi video). Không đặt cú máy mạnh trên beat graphic đang chuyển động nhiều.
      Người dùng nhờ «zoom vào / zoom ra người nói ở câu X» → `set_host_camera` cho (các) beat chứa câu đó: zoom vào = `nhan`
      / `day-cham` / `cat-gan`, zoom ra = `lui-ra`; `muc` (1,05–1,6) chỉnh độ phóng đỉnh. Cú máy đặt bằng tool này chạy ở MỌI
      dự án, kể cả dự án đã tắt đẩy máy tự động — KHÔNG bị khoá, đừng bảo người dùng nhờ admin mở khoá. Xong capture_frame kiểm.

   b'. **BẮT BUỘC gọi `find_examples` TRƯỚC KHI viết `write_motion_graphic`.** LLM tự sáng
      tác từ scratch có xu hướng bọc mọi archetype trong một khung/thẻ trắng "cho an toàn dễ đọc
      chữ" — đó là chỗ chất style biến mất. Đo trên kb27 clay-proof qua MCP: 13/17 MG bọc panel
      viền + boxShadow xung quanh chart/gauge/wf/proof/diagram, trong khi kb30-clay dev cùng
      style chỉ 6/16 (37%) dùng panel, còn lại vẽ TRỰC TIẾP trên trang giấy kem. Chênh do LLM
      không xem ví dụ thật của style.
      Với TỪNG beat sắp `write_motion_graphic`:
      - Gọi `find_examples(project, clip_id, archetype: '<đã chọn>', role: '<vai của beat>')`.
      - Đọc mã trả về — chú ý CẤU TRÚC OUTER: có `<AbsoluteFill style={{background: PAPER}}>`
        rồi vẽ trực tiếp, hay có bọc `<div style={{border, boxShadow, background: SURF}}>` bao
        nội dung? Style của bạn theo cấu trúc nào thì bám cấu trúc đó. Chép cấu trúc, KHÔNG
        chép chữ hay số của ví dụ.
      - Thư viện trống archetype đó → tool báo, cứ tự viết theo hợp đồng nhưng NÊN kiêng bọc
        panel ngoài nếu style yêu cầu "vẽ trực tiếp trên nền" (đọc kỹ tokens.notes).
      - Beat định dùng máy quay / terminal / marker / 3D, hoặc một cơ chế kể → thêm `ky_thuat` hoặc
        `co_che` vào `find_examples`: tool trả kèm **mẫu viết sẵn** cho đúng dụng cụ đó. Mượn cấu trúc
        (thế giới + khoá máy quay, nhịp gõ, chỗ đặt vệt), nội dung lấy từ lời thoại.

   c. **Zone phải khớp bậc — và TÊN VÙNG ĐỔI THEO KHUNG.** Xem `get_timeline` để biết dự án
      dọc hay ngang trước khi chọn.

      | bậc | khung DỌC 9:16 | khung NGANG 16:9 |
      |---|---|---|
      | bậc-2 (list/compare/flow/stat…) | `split` — người nói co xuống dải dưới, graphic dải trên | `glide` — người nói dạt sang một bên, graphic vào nửa còn lại |
      | bậc-3 / thứ-có-hình | `stage` / `takeover` | `stage` / `takeover` |
      | chỉ chữ, số nhỏ | `over` | `over` |

      **`split` CHỈ có ở khung dọc.** Đặt nó cho dự án ngang thì server trả lỗi `zone-sai-khung`;
      và nếu lọt qua thì renderer bỏ luôn vùng vẽ, graphic phủ TOÀN KHUNG đè lên mặt người nói.
      Ngược lại `glide` ở khung dọc thì không tách được host (chỉ đè có scrim) — dọc dùng `split`.
      **Khung dọc có thể đổi kiểu người nói** (người dùng chọn ở modal / Công cụ): chia đôi đường chia riêng, chia
      NGƯỢC (người nói dải trên, graphic dải dưới) hoặc THẺ PiP nhỏ ở góc (graphic trọn bề ngang dưới / trên thẻ).
      Vẫn là zone `split` — đọc «vùng_cạnh_nhau» trong get_timeline và vẽ đúng trong hộp HOP của từng clip.

      **ĐÍCH PiP 70% — khung DỌC 9:16** (chủ chốt 8/12/2026). Trong THỜI LƯỢNG người nói CÓ MẶT, 70% phải là PiP;
      xê dịch 60–80%, không cần quá gắt, cốt khớp ngữ cảnh. Mục tiêu của chủ: dồn không gian cho nội dung, đừng để
      người nói chiếm nửa khung. Cách làm:

      * Đọc **«bố_cục_người_nói»** của `get_timeline` — nó nói đang bao nhiêu % PiP, cảnh nào còn đổi được, cảnh nào
        người dùng đã chốt tay. Mỗi dòng beat cũng có trường **«người_nói»**: `PiP` · `chia nửa` · `chia ngược` ·
        `trọn khung` · `vắng`.
      * Chọn PiP cho những beat **THÔNG TIN QUAN TRỌNG CẦN KHÔNG GIAN** — không phân biệt intro / body / outro.
        Đổi bằng `set_host_layout(canh: ["h5", "h7"], bo_cuc: "pip")`.
      * **Thẻ PiP đặt được TỪNG CẢNH** (8/12/2026): thêm `goc` (`tl` trái trên · `tr` phải trên, mặc định · `bl` trái
        dưới · `br` phải dưới) và `hinh` (`vuong` · `doc` 2:3 · `tron`) —
        `set_host_layout(canh:["h7"], bo_cuc:"pip", goc:"bl", hinh:"tron")`. Không gửi thì theo khung chung của dự án;
        cỡ thẻ, lề và độ cận mặt luôn theo dự án (đổi cho cả video bằng `set_host_frame`).
        **Đổi góc là ĐỔI CHỖ GRAPHIC:** thẻ góc TRÊN thì graphic trọn bề ngang BÊN DƯỚI, thẻ góc DƯỚI thì graphic BÊN
        TRÊN. Hộp HOP của `get_prompt_contract` tự đổi theo, nhưng cảnh ĐÃ CÓ graphic thì phải viết lại cho hộp mới rồi
        `capture_frame`. Dùng góc để TRÁNH VẬT trong hình: nội dung dồn bên phải thì thả thẻ sang trái.
        Dòng beat của `get_timeline` nói rõ «PiP tròn góc trái dưới», cứ đọc ở đó.
      * **BỐ CỤC TỰ DO — chỉ tài khoản được mở** (10/12/2026; «bố_cục_người_nói» của `get_timeline` nói rõ khi đang MỞ,
        không thấy dòng đó thì tài khoản không có — đừng thử, server trả `khong-co-quyen-bo-cuc-tu-do`):
        - `set_host_layout(canh:["h7"], bo_cuc:"pip", tran:true)` — graphic trải **TRỌN khung 1080×1920**, thẻ người nói
          đè lên góc. Dùng cho cảnh cần cả khung: video / ảnh minh hoạ trọn khung, sơ đồ lớn, nền thế giới. Người dùng bảo
          hoặc bạn tự chọn đều được. HOP lúc đó là cả khung và hợp đồng trả `vungTranh` (thẻ + lề 32): tô nền / ảnh / video
          dưới thẻ thoải mái, nhưng **chữ, số, nhãn, vật cần đọc không nằm trong vùng tránh**. Graphic ĐÃ DỰNG ở cảnh đó
          giữ hộp cũ — viết lại để trải trọn khung, rồi `capture_frame` kiểm thẻ không che chữ.
      * **FOOTAGE DƯỚI NGƯỜI NÓI — MỌI tài khoản** (mở 21/12/2026): footage / ảnh to trọn khung phủ chỗ thẻ người nói mà
        người nói còn có mặt → `add_media_clip` / `edit_clip` kèm `duoi_nguoi_noi: true`: thẻ nằm TRÊN footage thay vì
        footage che thẻ. **TUYỆT ĐỐI không vẽ / ghép thẻ người nói VÀO ảnh, video hay graphic** để «giữ» người nói — thẻ là
        lớp của app: nút tắt người nói, đổi góc, đổi cỡ chỉ ăn trên lớp đó (đã có khách bị dính thẻ vào 27 video, bấm tắt
        không ăn, phải xuất lại hết).
      * `bo_cuc: "nguoc"` — chia ngược cho riêng một cảnh (người nói dải TRÊN, graphic dải DƯỚI). Dùng TIẾT KIỆM: đổi
        xuôi ↔ ngược giữa chừng làm người xem mất phương hướng, cùng lý do với việc `glide` giữ một bên suốt video.
      * Mẫu số là beat **CÓ MẶT** (mọi bố cục trừ `vắng`), nên beat `toan_khung` cũng làm tụt tỉ lệ.
      * Cảnh PiP cho graphic **TRỌN BỀ NGANG bên dưới thẻ** — rộng hơn dải trên của cảnh chia nửa nhiều. Hộp HOP của
        `get_prompt_contract` đã tính sẵn theo kiểu khung của CHÍNH beat đó, cứ vẽ theo nó. Đổi bố cục một cảnh đã có
        graphic thì phải **viết lại graphic cảnh đó** cho hộp mới rồi `capture_frame` xem lại.
      * **NGƯỜI DÙNG CHỐT TAY thì đừng đổi.** Họ chọn ở panel clip hoặc ở trang Storyboard; `set_host_layout` sẽ TỪ
        CHỐI những cảnh đó, và chúng ra khỏi mẫu số của đích — chốt tay của họ kéo tỉ lệ chung xuống là bình thường,
        không phải thứ bạn phải bù lại. Chỉ khi CHÍNH người dùng bảo đổi thì gọi kèm `chot: true`.
      **Không nhét bậc 2/3 vào `over`** — sẽ đè mặt người. Ở khung NGANG dải `over` chỉ cao 400px:
      hình nhiều tầng (map-tree, wf-tree/gantt/swimlane/kanban…, chart-radar) → `glide`, hình giao
      diện (mockup-app, chat, terminal) → `stage`; server chặn nếu ép `over`. Cửa ải cũng trả về
      graphic khung ngang có **một nửa số chữ dưới 18px** — cỡ chữ đặt sàn px, đừng suy thuần từ H.
      Xem trên điện thoại thì nhãn nên ≥ 30px, «minh hoạ» ≥ 26px.
      **Khung NGANG — người nói chuyển chỗ ~1 giây đầu beat** (spring 26 khung, ~70% xong ở ~0,6s): beat
      `glide` thì khung người nói còn phủ sang nửa graphic, beat `takeover`/`stage` thì người nói còn mờ
      dần phía sau. Phần tử chính VÀO từ ~0,6s (hợp đồng ghi đúng số khung); trước đó để trống. Đo trên
      gtkh-peach 27/9: 31/39 graphic vào từ khung 0 → luồn dưới khung người nói hoặc nằm trên bóng người
      xám. Beat trước CÙNG vùng (trọn khung nối trọn khung) thì người nói đứng yên — vào ngay, đừng để
      trống trang; hợp đồng ghi rõ từng beat. **Pha RA:** máy quay lia cuối ≤ 40px, đẩy cuối ≤ 1,05 lần,
      mọi chữ cách mép HOP ≥ 60px — 16/39 clip bị cú lia cuối cắt chữ ở mép.
      **Beat dài (> 9 giây — dự án đặt mật độ beat thưa):** kể 2–3 NHỊP trên CÙNG một hình, mỗi nhịp mở
      đúng mốc lời trong khối timing (thêm tầng, đổi trạng thái, máy quay sang trạm kế); không đứng yên quá
      ~4 giây, không đổi hẳn hình giữa beat. Lập bảng đạo diễn thì ghi sẵn các nhịp vào `hanh_dong`, và xếp
      xen kẽ takeover / glide — beat dài mà hai takeover liền nhau là người nói vắng 25–40 giây.
      Sang nhịp mới thì cho lớp cũ rời khung hẳn hoặc để lớp mới đè lên — đừng THU NHỎ lớp cũ để nhường
      chỗ (duyệt gtkh-clay 27/9: chữ lớp cũ tụt còn 15–21px ở 3/24 clip). Lớp đè lên chữ phải có nền đục;
      màu surface của vài style hơi trong, chữ bên dưới lộ mờ. Hai beat liền nhau đừng dùng lại cùng một
      hình (cột bậc thang, cửa sổ ứng dụng) — beat dài thì người xem nhớ hình rõ hơn.

      **Mode mascot** (`get_timeline` có `người_nói_là_nhân_vật`): TRỘN vùng, đừng để toàn
      `split`. Chọn trước **25–40% số beat** được trọn khung — sơ đồ quan hệ, so sánh trước/sau,
      số liệu lớn, danh sách ≥4 mục, ảnh nguồn thật — graphic zone `takeover` và **chừa trống góc
      dưới TRÁI** (nhân vật sẽ ló góc ở đó, cao ~560px). Beat bình luận, cảm thán, kể chuyện giữ
      `split`: ở đó nhân vật chính là nội dung. Beat `over` (nhân vật đứng lớn) thì chữ chỉ nằm
      TRÊN ĐẦU nhân vật. Số chính xác của cả hai luôn nằm trong VÙNG AN TOÀN của
      `get_prompt_contract` — lấy theo đó, đừng tự ước.

   d. **Tạo ô (hoặc dùng ô sẵn) rồi mới gắn.** Ba trường hợp theo dòng beat của `get_timeline`:
      - Beat có `clip_để_sửa` **không** kèm `chưa_có_component` → đã dựng rồi, bỏ qua (trừ khi user bảo sửa).
      - Beat có `chưa_có_component` **kèm `clip_để_sửa` + `ô_đã_có`** → ô trống có sẵn (lượt trước bị
        ngắt). **Gắn thẳng vào id đó, TUYỆT ĐỐI đừng `add_clip`** (thêm ô là chồng hai graphic một beat).
      - Beat có `chưa_có_component` **không** kèm ô → `add_clip(project, track:'anim', start, dur, zone)`
        (start/dur từ dòng beat, zone chọn ở bước c) → lấy id `a…`.
      Rồi viết vào ĐÚNG id: `write_motion_graphic(clip_id, …)`. **Không ghi lên clip host (`h…`)** —
      renderer không đọc kind ở đó.
      **Làm lại / sửa một beat = ghi đè ĐÚNG `clip_id` cũ** (`write_motion_graphic` cùng id). Mỗi khoảng thời
      gian chỉ MỘT ô graphic: tạo ô mới chồng khít ô đã có bị server từ chối (`o-trung-cho`, kèm `clip_da_co`
      là id phải dùng). Muốn bỏ hẳn bản cũ thì `edit_clip(clip_id, delete: true)` — **đừng** viết mã trong suốt
      để «tắt» nó: bản thừa vẫn nằm trên timeline và dễ vẽ chồng lên bản thật.

   e. **Giao diện cụ thể, trông như thật.** Tự dựng webapp / app / trang web / hộp chat AI / terminal như
      màn hình có thật, với **nội dung cụ thể tự nghĩ ra** cho hợp ý beat (câu prompt, câu trả lời, tin nhắn,
      tên tệp, số minh hoạ hợp lý) — **cấm thanh xám / khung rỗng giả chữ**. Con số lời thoại đã nói thì giữ
      đúng. Dựng lại giao diện sản phẩm / thương hiệu thật được nhắc tới (logo qua add_logo) càng sát càng
      tốt. Nhưng **đừng chép lại cả câu đang nói lên hình**: chữ trên hình trùng ≥ 60%
      câu thoại của beat thì cửa ải trả `chep-loi` — hình phải nói THÊM thứ lời không nói (số, cấu trúc,
      quan hệ, trước → sau); giữ tối đa một cụm từ khoá 2–5 tiếng làm tiêu đề.

   f. **Icon/logo thật, đừng vẽ tay.** Danh từ cụ thể/khái niệm có biểu tượng → `search_icon`
      (Iconify) → `pull_asset` → dùng `getAssetUrl`. Tên thương hiệu → `add_logo`. Chỉ vẽ `<path>`
      cho sơ đồ/giao diện tự chế mà không kho nào có.

   f1. **Người dùng dán ảnh vào chat để dùng trong video → tự tải lên, đừng nhờ họ.** Gọi
      `upload_link`, rồi chạy `curl -sS --data-binary "@<đường dẫn>" "<url>&ten=<tên gợi nhớ>"` cho
      từng ảnh — đường dẫn là dòng `[Image: source: …]` cạnh ảnh (Windows PowerShell: `curl.exe`).
      Mỗi lệnh trả `id` (`broll/up-…`); gọi `view_asset(id)` để nhìn lại ảnh nào vào ô nào, không
      bắt người dùng đổi tên tệp. Chỉ khi không có đường dẫn tệp (chat web) mới nhờ họ tải ở trang
      **Assets → Tải lên** của Zideo, xong gọi `list_assets`. Ảnh tải lên chỉ tài khoản đó thấy.

   f2. **Beat nhắc ĐÍCH DANH một thứ có thật trên web → `capture_reference`.** Một repo GitHub,
      một bài báo, một bài trên X, một video YouTube: `search_image` không bao giờ có, còn
      `generate_asset` thì **vẽ ra một thứ bịa** — sai đúng chỗ người xem kiểm được. Tool trả về
      dữ liệu thật (tiêu đề, tác giả, ngày, sao/fork) + ảnh của chính nguồn.
      · Có `anh` với `anh_tu` là `thẻ-github`/`og`/`thumbnail` → đặt nguyên khối, đừng cắt.
      · `anh_tu: chụp` → **phóng cho vừa bề ngang vùng vẽ**, thu nhỏ là chữ thành vệt xám; đọc
        `chụp_cảnh_báo` trước khi dùng.
      · `anh_tu: thẻ-<nền-tảng>-chính-thức` (X · Instagram · TikTok · Facebook) → thẻ bài do
        **chính nền tảng render**, đúng giao diện tới từng pixel và đã dịch tiếng Việt. **Đừng
        bao giờ tự vẽ lại giao diện của họ** — đây là thứ người xem thuộc lòng, sai một chút là
        thấy ngay. Đặt nguyên khối, phóng ~1,7–3× cho vừa bề ngang. `nen: 'toi'|'sang'` chọn nền.
      · YouTube → không có thẻ nhúng dùng được, nhưng có **thumbnail 1280×720** + tiêu đề + kênh:
        đặt thumbnail rồi tự phủ nút play và tiêu đề nếu muốn giống YouTube.
      · Reddit → **không có ảnh** (Reddit chặn trình duyệt tự động): vẽ thẻ từ tiêu đề +
        `u/tác-giả` + `r/chuyên-mục`.
      · **Không có ảnh → VẼ THẺ bằng mã từ các trường trả về.** Không phải thất bại: thẻ vẽ tay
        đọc rõ hơn ảnh chụp và đúng tông màu video. Giữ nguyên văn tiêu đề/tên tác giả — đây vẫn
        là luật (e) trung thực dữ liệu.
      · Chỉ có TÊN mà không có URL (lời thoại nói "repo Remotion") → dựng URL hiển nhiên
        (`https://github.com/remotion-dev/remotion`) rồi gọi; sai thì tool báo, không im lặng.

   g. **VÒNG TỰ SỬA — CỬA ẢI BẮT BUỘC, không được bỏ để chạy nhanh.** `đạt: true` (và field
      `chưa_xong_beat_này` tool trả kèm) chỉ nghĩa MÃ CHẠY — CHƯA phải bố cục dựng được. **Không
      sang beat khác khi beat này còn `cảnh_báo` chưa xử hoặc nhìn còn lỗi.** (Đây là bước hay bị
      bỏ nhất khi dựng vội — và đó đúng là lúc beat ra thưa/rỗng. Đừng bỏ.)
      1. `capture_frame(<project>, <beat>)` ở HAI mốc (một lúc mọi thứ đã vào, một lúc giữa chuyển động).
         Ảnh trả về đã thu nhỏ cho nhẹ — vẫn đủ soi mọi lỗi bố cục. Cần ĐỌC chữ rất nhỏ hoặc soi mép 1px thì
         thêm `net: true` (ảnh nguyên cỡ, đắt gấp 2,25 lần) — đừng bật sẵn.
      2. Đọc `soi_bố_cục` trả kèm ảnh. Còn `cảnh_báo` → sửa **số hình học** (chiều cao, khoảng cách,
         cỡ chữ) rồi gửi lại chính clip đó, chụp lại. **Còn cảnh_báo là CHƯA xong beat.**
         Sửa kiểu này thì gửi **`va: [{tim, thay}]`** chứ ĐỪNG gửi lại cả `code`: `write_motion_graphic(<project>,
         <clip>, va: [{tim: "gap: 16", thay: "gap: 24"}])`. Mỗi `tim` phải khớp **đúng một lần** (khớp 0 hoặc nhiều
         lần thì bị từ chối kèm số lần — nới `tim` dài ra cho đủ riêng); các vá áp lần lượt; mã sau khi vá qua ĐÚNG
         cửa ải như mã gửi đầy đủ. Chỉ gửi `code` đầy đủ ở lượt ĐẦU của clip, hoặc khi đổi hẳn cách kể.
      3. **Nhìn ảnh** ở cỡ đọc được: (a) không đè mặt người; (b) không tràn/rớt chữ, không thẻ rỗng
         ruột, ảnh không teo; (c) **graphic LẤP phần lớn dải/khung** — chừa >1/3 dải trống ở phải
         hoặc đáy, hay teo về một góc = HỎNG, phải giãn khối / thêm tầng nội dung thật / canh giữa;
         (d) **chữ OVER phải đọc được trên nền host SÁNG** — chữ sáng đặt thẳng trên video (over/punch/
         stamp) rơi trúng tường/mic/ánh đèn là chìm; phải có nền pill/scrim tối hoặc shadow/stroke đậm.
      4. Lặp tới khi **hết cảnh_báo VÀ nhìn không còn lỗi**. Quá **3 lượt** vẫn hỏng → bố cục sai từ
         gốc, **đổi sang hình khác**, đừng chỉnh số mãi.

   h. **NHẤN ZOOM — chỉ khi người nói THẬT SỰ chỉ vào một thứ cụ thể** trong graphic («dòng lệnh này», «con số 42%
      ở đây», «tin nhắn thứ hai»). Mã phải khai vùng trước bằng `vungNhan("ten", {x, y, w, h}, hienTu)` —
      `write_motion_graphic` trả `vùng_nhấn_đã_khai`; mẫu ở `find_examples(ky_thuat: 'nhan-zoom')`. Rồi gọi
      `nhan_zoom(project, clip_id, lan: [{vung, chu: '<từ khoá trong lời thoại>'}])`:
      - vùng NHỎ cần đọc to (một dòng, một con số) → `zoom` (mặc định); vùng lớn hoặc cần giữ ngữ cảnh xung quanh →
        `zoom: false, lam_toi: true`; khoảnh khắc chốt quan trọng nhất → cả hai.
      - Trần (máy chủ chặn): 1 cú mỗi beat (2 nếu beat ≥ 8 giây) · ≤ 25% số beat cả video · không hai graphic liền
        nhau · không ở dải `over` khung ngang · không dùng với graphic có `useCamera` (máy quay đã tự nhấn).
        `get_timeline.nhấn_zoom` cho biết còn bao nhiêu lượt.
      - Đặt xong thì `capture_frame` ở các mốc `chụp_kiểm` tool trả về: vùng phải nằm giữa khung, chữ đọc được,
        không cắt mất phần đang được nói tới.
