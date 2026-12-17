---
name: autocad-kien-truc
description: Vẽ bản vẽ kiến trúc và kết cấu trong ZWCAD/AutoCAD (qua MCP autocad-mcp) theo đúng tiêu chuẩn của template "Kien truc Arch.dwt" — đúng layer (G-*), nét/lineweight, cỡ chữ, dim style A3-xx theo tỷ lệ, và dùng block nội thất / cửa / ký hiệu có sẵn. Dùng khi người dùng yêu cầu vẽ mặt bằng, mặt cắt, mặt đứng, bố trí nội thất, mặt bằng kết cấu, bố trí thép, trục, cửa, ghi kích thước, ghi chú trong AutoCAD.
---

# Vẽ kiến trúc / kết cấu theo template "Kien truc Arch.dwt"

Template gốc: `template/Kien truc Arch.dwt` (trong thư mục skill).
Đơn vị: **mm** (INSUNITS=4), vẽ model space **tỷ lệ 1:1** (tường 220 thì vẽ 220).
Danh mục block chi tiết: xem [blocks.md](blocks.md). Đoạn LISP hỗ trợ: [helpers.lsp](helpers.lsp).

## 0A. Nguyên tắc chung (ưu tiên cao nhất)
- **Bản vẽ đang làm là chuẩn.** Layer, dim, block, tỷ lệ ký hiệu lấy theo bảng mẫu và bản vẽ có sẵn của dự án; quy tắc nhà phố ở mục 5 chỉ áp dụng khi người dùng bảo dùng.
- Chỉ vẽ trên layer **`G-*`** có sẵn.
- Mỗi lần sửa bản vẽ CPXD nhà anh Dương có quy tắc mới: ghi vào file quy tắc bổ sung, cuối dự án gộp vào skill này (chốt 16/12/2026). Quy tắc CPXD ở mục "Dự án CPXD nhà anh Dương".
- **Không rõ hoặc các nguồn mâu thuẫn → hỏi, không tự sáng tạo.** Vẽ xong mỗi bản vẽ phải soát rồi mới sang bản tiếp theo.
- Đầu dự án chạy `tools/kiem_tra_ban_ve.lsp` (chỉ đọc) để đối chiếu layer thật với bảng mẫu.

## 0B. Môi trường ZWCAD và dự án NVH Trần Hưng Đạo (rà soát 2026-11-27, cập nhật 2026-12-14)
- ZWCAD 2026, MCP `autocad-mcp` (File IPC, thư mục `C:\tools\zwcad mcp`, IPC `C:\temp`); `system execute_lisp` chạy được; các hàm `vla-*`, `entmakex` mà helpers dùng đều có (chưa chạy thử lệnh tạo đối tượng).
- Thường mở nhiều tab → **trước mỗi lần ghi** kiểm tra `(kt:guard "02. Ban ve.dwg")`. Chỉ lưu khi được yêu cầu.
- Biến hệ thống: `LTSCALE=1` (đường tim đặt linetype scale **500** ở 1:100, **không đổi LTSCALE**), `DIMLAYER="S-DIM"` (lệnh DIM tay sẽ ra layer lạ → luôn gán `G-Dim`), `HPLAYER=G-Hatch`, `DIMFXLON=0`.
- Linetype theo hệ inch. Hatch tuỳ cách tạo: tạo mới bằng `vla-addhatch` trên NVH theo hệ **metric** (ANSI31 `9.8425` = khoảng cách nét 31.25 mm; `39.37` = 125 mm); đường khác có thể ra hệ inch (ANSI31 250 = 31 mm). Tạo xong phải đo lại khoảng cách nét.
- Hai máy: MAYTHANG `D:\MR.THANG\03. Dan Dung\89. NVH Tran Hung Dao\`; oanhthang `E:\00. AUTOCAD + ZWCAD\89. NVH Tran Hung Dao\`. File trong thư mục dự án (`02. Ban ve\02. Ban ve.dwg`, `03. Phoi canh\NVH (SU 2017).skp` + `Anh\`). Khung `KHUNG LAM VIEC` (layer Plot_box): scale **0.966 = A3 1:100**, 0.483 = 1:50. In theo `IN A3 kt.ctb` (nét in có thể do CTB quyết định, chưa đọc được file).
- MB tầng 1 hiện có: trục 1–6 (5 × 3900 = 19500), A–F (2700, 3900, 4200, 3900, 1800 = 16500), mép ngoài cách trục 110; dim A3-100 hai lớp cách 500; tiêu đề h400; tên phòng h220, diện tích h176.
- Tỷ lệ ký hiệu theo bảng mẫu (1:100): `Coskhac` 1.1, `KHcat2` 1.0, trích chi tiết `A$C402D573F` 1.0, `doorname`/`vlc` 1.0; tỷ lệ khác nhân N/100.
- **Đã chốt 2026-11-28/30 (NVH, ưu tiên hơn mọi quy tắc nhà phố bên dưới):**
  - In bằng `IN A3 kt.ctb`, nét theo lineweight của layer (`G-Noithat` 0.13).
  - Bóng trục `ky hieu truc` trên `G-Thay`, theo block mẫu của bản vẽ (NVH đang chèn tỷ lệ 1.0 × k).
  - Cao độ, mặt cắt, tên cửa, trích chi tiết đặt trên `G-Others`.
  - Dim (chốt 30/11/2026, thay mọi quy ước số lớp dim khác trong file này khi làm dự án NVH): lớp ngoài cùng = một dim tổng (mép ngoài đến mép ngoài); lớp giữa = trục + các mép ngoài; lớp trong = chi tiết tường, nét thấy, nét khuất, không bắt buộc qua trục nhưng kết thúc ở 2 mép ngoài; không dim bên trong hình mặt bằng; cách lớp 500.
  - Mặt đứng: mốc cao độ chỉ −0.750 (sân trước; sân sau −0.450 chỉ mặt đứng 6-1), ±0.000, +4.500, +6.100, +7.300, +8.050 ở cả 2 bên; dim đứng 3 lớp cả 2 bên (tổng; giữa các mốc; phào chỉ, sê nô), không dim cao độ cửa ở ngoài; mỗi cửa dim riêng tại giữa cửa, từ đỉnh phào xuống.
  - Cốt nền ghi `±0.000`. Diện tích phòng dạng `S=91.0M2`.
  - Mặt bằng CAD là phác họa: cột, diềm, bậu cửa, phào chỉ sửa theo mô hình 3D. Kích thước ưu tiên mặt bằng; chiều cao, không gian theo SketchUp, làm tròn 10 mm, khớp mặt bằng.
  - Giai đoạn 1: mặt bằng, mặt đứng, mặt cắt. **Luôn hỏi số mặt cắt, vị trí và hướng nhìn trước khi vẽ.** NVH (chốt 01/12): chỉ còn mặt cắt **1-1** và **A-A**; 2-2 và B-B đã bỏ (xem mục 0F).
- Nhiều block trong `blocks.md` (cửa `cd*`, `cs*`, nội thất, vệ sinh…) **không có trong file dự án**: lấy từ template sau khi người dùng đồng ý.

## 0C. Quy ước người dùng chốt 30/11/2026 (ưu tiên hơn mọi số cũ trong file này)
- **Khi có thay đổi liên quan đến skill (quy ước mới, sửa quy ước, mẹo thao tác), nhắc người dùng lưu vào skill.**
- **Lớp dim:** ngoài cùng = một dim tổng, mép ngoài cùng đến mép ngoài cùng; giữa = trục + các mép ngoài; trong cùng = chi tiết tường, nét thấy, nét khuất (không bắt buộc qua trục, phải kết thúc ở 2 mép ngoài). Mặt bằng: lớp ngoài và giữa đến mép tường, mép cột ngoài; ốp cột đua thêm chỉ dim ở lớp trong. Không dim bên trong hình mặt bằng (kể cả mặt bằng mái). Phào chỉ phức tạp: chỉ dim tổng, chi tiết vẽ bản riêng. Cách lớp = DIMDLI (500 ở A3-100).
- **Dim lớp 1 (lớp trong cùng, gần nét tường nhất) ở mặt bằng tường xây (chốt 17/12/2026, đính chính từ "lớp 3"):**
  - Chỉ dim trên mặt bằng tường xây; không dim ở mặt bằng nội thất (dim nhầm sang tờ nội thất thì xóa, dim lại đúng tờ).
  - Dim vào các vị trí nét tường G-Cat và nét thấy G-Thay (mép cửa, vách); không dim vào trục.
  - Dim hết phần đua ngoài ban công; dim cả gờ ban công và gờ tường chân lan can; tường dày 220 ở trục A và B có dim riêng 220.
  - Hộp kỹ thuật chỉ dim 1 bao ngoài (không chia nhỏ bên trong).
  - Khi sửa chỉ động vào đúng lớp người dùng yêu cầu, không xóa hay sửa các lớp khác. Lệnh xóa theo vùng phải liệt kê dim trúng trước và so với số dự kiến (từng quét trúng 9 dim thay vì 2).
  - Dim tầng sau theo tầng đã dim trước đó, chỉ bổ sung chỗ còn thiếu.
  - Ví dụ nhà anh Dương, tầng 2: chuỗi trái từ trên xuống 220 (tường trục B), 440, 280, 400, 280, 3660 (đến mép gờ ban công dưới), 220 (tường trục A); chuỗi trên thêm 220, 880, 400 theo mép ban công và vách; chuỗi dưới thêm 220, 110, 500, 670 theo mép cửa sổ; bên phải tách 1290 thành 980 và 310 tại đáy hộp kỹ thuật, giữ 220. Chuỗi ngoài cùng 14200 (trên, dưới) và 5500 (trái, phải) giữ nguyên.
- **Dim trong nhà trên mặt bằng tường xây (chốt 17/12/2026; ngoại lệ có điều kiện của quy tắc "không dim bên trong hình"):**
  - Dim thêm các vị trí tường, thang, cửa hành lang trong nhà còn chưa có kích thước; lấy điểm từ nét G-Thay, G-Cat, G-Manh, G-Nho.
  - Đường dim trong nhà đặt cách tường 1,2 lần baseline spacing (1,2 × DIMDLI; ở A3-100 là 600).
  - Chỉ dim đủ, tránh dim nhiều gây rối; ô đã có kích thước thì không dim lại.
  - Cầu thang: dim bề rộng bậc và chiều dài bậc (dạng số bậc × bề rộng bậc, chiều dài từng vế, chiều rộng vế và chiếu nghỉ).
  - Chỉ thêm ở mặt bằng tường xây; mặt bằng nội thất không dim.
  - Gợi ý đã duyệt (17/12/2026): (1) dim trong nhà của mỗi phòng đặt về cùng một phía (trái hoặc dưới) để các chuỗi thẳng hàng giữa các tầng; (2) mỗi phòng tối đa 2 dim (rộng, dài thông thủy), chỉ thêm khi lệch trục hoặc có bậc; (3) cửa hành lang dim khẩu độ và khoảng cách từ mép cửa đến tường gần nhất; (4) ô thang, chiếu nghỉ dim thông thủy để đối chiếu mặt cắt; (5) soát bằng ảnh sau khi dim, không dim đè chữ tên phòng hay nét cửa.
- **Cắt chân dim** (khoảng từ đường dim đến gốc đường gióng, tính theo baseline spacing DIMDLI): hàng trong cùng **1,2** (600 ở A3-100), các hàng ngoài **1,0** (500); 3 hàng 600/500/500, 2 hàng 600/500, 1 hàng 600. Hàng trong phải cách mép hình ngoài cùng hơn 600; thiếu chỗ thì dời cả các hàng dim, đầu trục, ký hiệu cắt ra xa. Dim cửa đặt giữa cửa trên mặt đứng không có chân. `kt:cutdim` gọi riêng cho từng hàng.
- Chữ dim đoạn nhỏ bị chồng: đẩy sang phía kia đường dim (lệch 176) hoặc ra ngoài chuỗi.
- **Chữ:** khoảng hở giữa 2 dòng chữ, giữa chữ với `Coskhac` = 0,5 htext (110 ở A3-100). Chữ, cốt không chạm hàng dim, chân dim.
- **Ký hiệu:** `Coskhac` điểm chèn là đỉnh dưới tam giác, đặt đúng cao độ (mốc bên trái mặt đứng: tỷ lệ X âm). Cửa đi và cửa sổ cùng dùng `doorname` (tên, RxC, cốt hạ cửa so với sàn phòng); không dùng `vlc` cho cửa sổ.
- **Block đưa vào bản vẽ:** vùng "MẪU PHẦN KIẾN TRÚC" trong bản vẽ → Form_cad → block đang có trên mặt bằng. Không sửa màu, textstyle, layer của mẫu. Tên trong khung tên trùng tên hình.
- **Mặt bằng tách tờ:** tường xây, nội thất, lát sàn, trần, định vị cửa; mỗi bộ phận một block. Cấu kiện lặp từ 2 lần làm block; hatch nằm trong block của bộ phận đó. Mỗi loại cột một block tự chứa nét bao (layer 0) + hatch, chèn trên G-Cat, giáp tường cắt bằng XCLIP; không gộp hatch cột vào hatch tường.
- **Mặt đứng, mặt cắt:** mốc cao độ chỉ ghi các cốt chính, đủ 2 bên; dim đứng 3 lớp cả 2 bên (tổng; giữa các mốc; phào chỉ, đáy/đỉnh sê nô); không dim cao độ cửa ở ngoài, mỗi cửa dim riêng giữa cửa từ đỉnh phào cửa xuống. Ghi chú vật liệu không ghi cửa; gạch đường dẫn dài bằng dòng chữ dài nhất; cố xếp một hàng. Nét trục cao độ G-Tim nối tâm mốc hai bên, nằm dưới đối tượng khác. Chân nhà dùng G-Thay. Chữ bảng tên vẽ bằng nét + hatch SOLID gom block. Bồn hoa không vẽ cây; NVH giữ bồn hoa mặt trước, chỉ bỏ bồn hoa ở trục F.
- **Sân theo phía nhìn (chốt 30/11):** cốt sân trước −0.750, tam cấp 5 bậc × 150. Mặt đứng 6-1 (KT:05) thể hiện sân sau −0.450, tam cấp 3 bậc × 150. Tam cấp chỉ vẽ từ cốt nền ±0.000 xuống cốt sân. Các mặt đứng khác dùng −0.750.
- **Mặt cắt NVH (chốt):** ký hiệu KHcat2 scale 1.0·k (k = N/100), không dùng 0.5 của nhà phố ở mục 5. Góc xoay theo quy ước dự án: 0 xuống, π/2 trái, π lên, 3π/2 phải. Quy ước dự án ưu tiên hơn bảng góc của nhà phố.
- **ZWCAD:** dời cả hàng dim bằng `vla-move`, rồi đổi nhóm 13, 14 bằng `entmod` + `entupd` (chữ chỉnh tay đi theo). Block thường: sửa thẳng đối tượng trong định nghĩa bằng vla rồi REGEN (thuộc tính đi theo); block động: `-BEDIT`/`BSAVE`, tự bù thuộc tính. `vla-addleader`, `vla-get-effectivename` lỗi (đường dẫn dùng `entmakex` LEADER); `ZOOM` trong LISP hay bị cancelled, zoom bằng công cụ view.
- **Mặt cắt dóng theo mặt bằng (người dùng chốt 01/12/2026):** mọi mặt cắt phải dóng thẳng theo mặt bằng (lấy vị trí cấu kiện bị cắt và nét thấy từ hình học mặt bằng tại đúng đường cắt, cùng hệ toạ độ ngang) và so sánh với các mặt đứng liên quan (cao độ, phào, mái, sê nô) trước khi gửi soát.
- **Trình bày mặt cắt theo mặt cắt mẫu** người dùng khoanh trong bản vẽ (ô layer `plot_box`): ký hiệu cấu tạo hình thoi trên từng loại sàn và bảng lớp cấu tạo xếp một hàng dưới tên hình.
- **Hatch mặt cắt 1:100** (số đã dùng trên NVH KT:08, KT:09):

| Vật liệu | Pattern | Scale | Góc |
|---|---|---|---|
| Tường gạch cắt | ANSI31 | 9.8425 | 0 (trên mặt bằng: 90°, riêng tường trục 1: 0) |
| BTCT cắt | CHAU-01 | 20 | 0 |
| Bê tông nền, bê tông lót | AR-CONC | 0.4 | 0 |
| Cát tôn nền | CATTHO | 30 | 0 |
| Đất nền đầm | HOUND | 20 | 45° |
| Tôn mái cắt | ANSI32 | 39.37 | 45° |
| Đá ốp | AR-SAND | 2.5 | 0 |

## 0D. Quy ước người dùng chốt 01/12/2026 (góp ý mặt cắt 1-1 NVH)
- **Chiều dày:** mọi chỗ ghi chiều dày đều có `mm` phía sau (`DÀY 120mm`, `50x100x1.8mm`).
- **Ký hiệu lớp cấu tạo** (hình thoi M, S, N trong hình và ở bảng cấu tạo) dùng block `vlc`: sao chép từ bản chèn mẫu, `G-Others`, tỷ lệ 1.0·N/100, chân block chạm cấu kiện (không thêm leader). Ở bảng, kéo dài hai nét chân xuống dòng cuối. (Vẫn không dùng `vlc` cho tên cửa.)
- **Sê nô trên mặt cắt:** thành sê nô và chân tường đứng trên sàn sê nô là BTCT từ mặt sàn đến đỉnh dầm (NVH: +4.220 đến +4.500), phần trên xây gạch.
- **Sàn BTCT mái trên 2 tường đỡ** (mái bảng tên): ăn hết mép ngoài xa nhất của cả hai tường.
- **Cấu tạo sê nô chống thấm (NVH):** láng vữa tạo dốc VXM M75 dày 30mm; quét 03 lớp sika chống thấm; lưới cốt sợi thủy tinh tạo liên kết; sàn BTCT đá 1x2, M250, dày 120mm; trát trần VXM M75 dày 15mm, sơn 03 nước màu trắng.
- **Cấu tạo nền (NVH):** lát gạch ceramic (KT theo bản vẽ lát nền); vữa xi măng mác 100 dày 30mm; bê tông nền mác 100 dày 100mm; cát tôn nền đầm chặt dày 300mm; đất nền đầm chặt.

## 0E. Vì kèo thép và bản mã (người dùng chốt 01/12/2026)
- Bản vẽ thẳng, đẹp, hạn chế cắt xiên khó thi công. Bản mã dùng hình dạng giống bản mẫu (NVH: kèo Cẩm La), chỉ đổi tỷ lệ: chủ yếu góc vuông, cạnh trên theo dốc cánh, cạnh vuông góc cánh thượng, một cạnh vát 95mm vuông góc thanh xiên.
- Đoạn thanh hàn vào bản mã tối thiểu 85mm, ưu tiên 100mm; được xoay/dịch thanh một chút cho phù hợp.
- Chiều dày: bản mã liên kết vào cột (bản đế) 12mm, bản mã kèo 6mm. Chưa ghi chú trên mặt cắt, để bản chi tiết.
- Bản đế đặt đúng trên mặt dầm bê tông (nâng cánh hạ lên cho phù hợp); tâm bu lông nằm trong bề dày dầm, cách mép dầm 50mm mỗi bên.
- Phần khuất sau tường cắt (gối biên) vẫn vẽ đủ rồi XCLIP che đi (thi công liên kết trước, xây chèn sau).
- Xà gồ NVH: tất cả 50x100x1.8mm (người dùng chốt). Kiểm tra sơ bộ 01/12: thanh 1 và 2 sát mép mái ở dải biên, góc **vượt ứng suất cho phép** do gió bốc; cần kỹ sư kết cấu kiểm tra lại (`claude/KT08-keo-mai-kiem-tra.md`). Không coi 1.8mm là đã đạt tính toán.
- Gối kèo (người dùng tự sửa trên `mc vi keo nvh`, 01/12): bản đế 220x12mm trên mặt dầm; bu lông neo chữ U (block `22222` trong block kèo, tỷ lệ 0.8, 2 nhánh cách tim ±60, đai ốc + long đen, neo xuống trong dầm khoảng 300mm); sườn gia cường dày 6mm, cao 80 tại tim gối, có đường hàn tam giác hai bên; bản mã gối gọn (gối giữa: cạnh đứng thấp, hai cạnh vát lên đỉnh ngang khoảng +4.710).
- Kèo NVH sau khi người dùng sửa: không còn thanh đứng ở u 950/15550; thanh đứng đầu tiên ở u 1800/14700. Không tự vẽ lại block này; **không chạy `nvh_kt08_keo2.lsp`** (sẽ xoá phần người dùng đã sửa). Bản chi tiết kèo lấy theo block hiện tại.

## 0F. Bổ sung đến 04/12/2026: hồ sơ NVH, cửa, mặt đứng, KT:02

### Danh mục tờ và khung (NVH)
| Tờ | Nội dung | y khung |
|---|---|---|
| KT:01 | MB tường xây tầng 1 | −50883 |
| KT:02 | MB sê nô, sàn mái bê tông | −80583 |
| KT:03 | MB mái | −110283 |
| KT:04 | Mặt đứng trục 1-6 | −139983 |
| KT:05 | Mặt đứng trục 6-1 | −169683 |
| KT:06 | Mặt đứng trục A-F | −199383 |
| KT:07 | Mặt đứng trục F-A | −229083 |
| KT:08 | Mặt cắt 1-1 | −258783 |
| KT:09 | Mặt cắt A-A | −288483 |

**Giai đoạn 2 (người dùng chốt 01/12), giữ số tờ cố định theo danh sách;** y khung tờ KT:N = −50883 − 29700×(N−1). Hạng mục cần nhiều tờ thì các số sau lùi.

| Tờ | Nội dung |
|---|---|
| KT:10 | Tam cấp trước, đường dốc (đã vẽ nháp) |
| KT:11 | Tam cấp sau (trục F), góc đông bắc (chưa vẽ) |
| KT:12 | Chi tiết cột tròn sảnh (đã vẽ nháp) |
| KT:13 | Chi tiết trụ chính, cột ốp tường (đã vẽ nháp) |
| KT:14 | Sê nô |
| KT:15 | Mái, diềm, phào chỉ |
| KT:16 | Vì kèo, xà gồ, bản mã (theo mẫu kết cấu Cẩm La) |
| KT:17 | Chỉ đắp quanh cửa |
| KT:18 | Bảng tên |
| KT:19 | Chữ bảng tên |
| KT:20 | Sân khấu |
| KT:21 | MB nội thất |
| KT:22 | MB lát sàn |
| KT:23 | MB trần |
| KT:24 | MB định vị cửa |
| KT:25 | Thống kê cửa |
| KT:26 trở đi | Chi tiết cửa D1, D2, D3, S1 |

(Danh sách đổi 01/12: tờ cột tách thành KT:12, KT:13 nên các số sau lùi. Các tờ nháp MB nội thất, lát sàn, trần, định vị cửa vẫn nằm ở ô cũ KT:19–22 (y −585483, −615183, −644883, −674583) cho đến khi dời sang KT:21–24.)

Thứ tự làm: các mặt bằng nội thất, lát sàn, trần, định vị cửa trước, rồi đến các tờ khác.

- Khung ở x = 193760, các tờ cách nhau 29700. Mặt đứng, mặt cắt: ±0.000 cách đỉnh khung 17417.
- Đường cắt (tương đối A1 mặt bằng): 1-1 tại x = 10236.7, nhìn về trục 1; A-A cách trục A 9210 (qua D1 trục 6, hội trường, sân khấu), nhìn về trục A.
- **Bảng danh mục bản vẽ** chỉ làm sau khi người dùng đồng ý đã xong các bản chính. Giai đoạn 2: làm theo số tờ ở trên; sau 4 mặt bằng đó thì hỏi làm chi tiết nào trước.
- Trạng thái từng tờ và toạ độ đổi theo phiên: đọc `claude/00-Ban-giao-doc-truoc.md`; không lấy trạng thái từ skill này.

### Cửa
- Chỉ còn **một loại cửa sổ S1 = 1300×1900**, bệ +0.900, đỉnh +2.800, đặt giữa nhịp.
- Cửa đi: D1 2700×2800, D2 1200×2800 (2 cánh), D3 930×2800. D2 trên mặt đứng có chỉ bao 150 mỗi bên (tổng 1500).
- **Chỉ bao quanh cửa đi và cửa sổ dày 20mm** (trước là 50).
- Mặt bằng cửa sổ vẽ đúng hình nhìn từ trên theo mặt đứng và phối cảnh: thể hiện bệ dưới, không thể hiện đầu cửa; hai chỉ bên rộng 140, nhô 40 từ mặt tường, bo tròn r20. Kích thước bệ lấy theo block mẫu hiện tại `cua so S1 nvh`.
- Mặt đứng cửa sổ: mỗi chỉ bên có 4 rãnh dọc tại 0, 40, 100, 140 từ mép ô cửa.
- Thuộc tính `SILL`: cửa đi `%%P0.000`; cửa sổ +0.900; cửa sổ phòng nền +0.300 (kho, âm thanh) ghi +0.600.
- Người dùng thường tự sửa một block mẫu rồi nhờ sửa các block cùng loại theo đó: **đọc lại block hiện tại**, không dùng số liệu cũ.

### Mặt đứng, mặt cắt
- Trước khi vẽ mỗi mặt đứng: đối chiếu kỹ mặt bằng và các mặt đứng đã vẽ để bổ sung cấu kiện còn thiếu (vd chỉ bao cửa 150); không chắc thì hỏi.
- Chữ dim đứng bị trùng: chỉ dịch chữ ở đoạn trùng, giữ nguyên đoạn khác; chữ dịch đi vẫn phải thấy gạch tick của dim.
- Cắt bớt block cửa bị cấu kiện phía trước che (vd bậc sân khấu): đa giác XCLIP đi vòng theo phần che.

### MB sê nô, sàn mái bê tông (KT:02, chốt 01/12)
- Trong lòng nhà thể hiện thêm vì kèo, xà gồ.
- Sê nô chỉ vẽ mũi tên dốc, không ghi trị số.
- Khu bảng tên: cắt qua tường (tường 110 và 220 nét cắt), không vẽ sàn mái bảng tên.
- Block: `mb tuong se no nvh` (G-Cat), `mb san se no nvh`, `mb keo xa go nvh`.

### MB lát sàn (KT:22, chốt 01/12)
- Hội trường, sân khấu, sảnh chính, hành lang: gạch ceramic 600x1200mm, cạnh dài theo chiều dài phòng. Kho, âm thanh: ceramic 600x600mm.
- Tam cấp, đường dốc: đá tự nhiên dày 20mm, màu theo phối cảnh.
- Viên định vị (**đã duyệt**): viên nguyên tại góc phòng sát giao tường trục 2 với trục B hoặc E, cạnh cửa; hành lang đông bắt đầu ở đỉnh đường dốc sát tường trục 6; viên cắt dồn về phía đối diện, giữ cả các viên cắt nhỏ.
- **Bậc lên sân khấu, bậc và chân cửa đi: luôn hỏi phương án cho từng vị trí trước khi vẽ.** PA1: lát gạch như phòng trong nhà. PA2: ốp đá tách không gian, cùng loại đá với tam cấp, màu sẫm.
- Trình bày theo tờ mẫu lát sàn (người dùng đặt cạnh tờ lát sàn): khung, trục, tường, dim 2 lớp; không cửa. Ký hiệu vật liệu hình thoi đánh số (block `ghi chu 1` chép từ tờ mẫu, chèn G-Others, 1.107 ở 1:100); cốt `Coskhac` từng khu; viên định vị = ô gạch chéo X (G-Manh) + 2 dim, không chữ, không đường dẫn; "GHI CHÚ:" góc dưới trái liệt kê ký hiệu và ô X. Mạch gạch hatch `_USER` hai phương, gốc trùng góc viên định vị; đá hatch theo mục "Đá tam cấp hai màu" (G-Hatch). Block `mb lat san t1 nvh`.
- Phương án PA1 (lát gạch) tại cửa giữa hai cỡ gạch: lấy gạch của phòng to hơn (phòng chính); giữa hành lang và phòng: lấy gạch trong phòng.
- ZWCAD: gốc mạch `_USER` đặt bằng `entmod` nhóm 43, 44 sau `vla-evaluate` (`vla-put-origin` không tác dụng).

### MB trần (KT:23, chốt 01/12)
- Phòng có trần: trần nhôm thả 600x600mm, cốt đều +4.000 (hội trường và sân khấu liền một mảng). Hành lang, sảnh: không đóng trần (sàn BTCT hạ đáy dầm).
- Trình bày như MB lát sàn (ký hiệu hình thoi, cốt, GHI CHÚ); block `mb tran t1 nvh`.
- Chia tấm (chốt 01/12, thay cách cân giữa): cùng hướng chia và cùng góc xuất phát với gạch nền của phòng, chia từ góc ra. Mảng trần liền (hội trường + sân khấu) lấy một gốc theo phòng chính.
- Chỗ trần che nét bên dưới (vd. bậc sân khấu): đặt WIPEOUT dưới lưới trần để ẩn, chỉ hiện phần trần nhìn thấy. Wipeout nằm trong block trần, lùi 5mm so với mặt tường để không che nét tường; đưa block lưới trục lên trên (DRAWORDER). Tam cấp, đường dốc ngoài vùng trần giữ nguyên.

### Đá tam cấp hai màu (chốt 01/12; MB lát sàn và mặt đứng)
- Cùng mẫu AR-CONC: vùng đá đen tỷ lệ 0.8, vùng đá đỏ tỷ lệ 1.6 (A3-100). Ranh giới dải bằng nét G-Manh.
- Bậc trên cùng bằng cốt sảnh/hành lang: dải rộng bằng mặt bậc điển hình (trước 300, sau 250) cũng ốp đá, áp cho cả tam cấp trục A và F.
- NVH: tam cấp trước chia dải theo x 4125/4630/7130/9530/10130/12380/14880/15376 (đen, đỏ xen kẽ, bắt đầu đen; má đen); tam cấp sau toàn đá đỏ (theo SketchUp). Ghi chú chỉ cần "màu theo phối cảnh".

### Block tường và block cửa (chốt 01/12)
- Bậu cửa sổ, phào/chỉ đắp quanh cửa, nét thấy tường qua lỗ cửa sổ thuộc phần xây: nằm trong block tường (block con `chi cua so S1 nvh`, `chi cua di D1/D2/D3 nvh`). Block cửa chỉ thể hiện cửa (khung, cánh, kính).
- Cửa đi: một nét ngang ở mép ngoài khi từ nhà chính ra sảnh, hiên; giữa các phòng trong nhà chỉ có nét ngang khi hạ cốt.

### MB định vị cửa (KT:24, chốt 01/12)
- Theo tờ mẫu, thêm một hàng dim định vị cửa trong cùng: qua trục, mép lỗ cửa, hai mép ngoài.
- Cửa trên tường trong không dim được ra ngoài thì dim tại chỗ, đặt phía không vướng cánh mở (chờ duyệt).

### Ghi chú
- Chữ "GHI CHÚ:" **không gạch chân** (không dùng `%%U`).

### Diện tích phòng
- Một số lẻ. Phòng kín đo thông thủy, không trừ cột; sảnh đến mép bậc trên cùng; hành lang hở đến mép sàn/gờ.

### Bậc trong nhà, chân cửa, ốp đá, lan can đường dốc (chốt 01/12, đợt cuối)
- NVH chọn **PA2** cho cả bậc lên sân khấu, bậc 300 và mọi ngưỡng cửa: đá AR-CONC 0.8, biên G-Manh, trong block lát sàn; gạch không lan vào lỗ cửa. Công trình khác vẫn phải hỏi PA.
- Má tam cấp trên mặt bằng lát sàn hatch đá. Ghi chú lát sàn có dòng "toàn bộ chân tường ốp cao 120mm, trừ khi có chỉ định khác của chủ đầu tư".
- Mặt đứng: ốp chân tường, bồn, đế cột, mặt hông đường dốc và bậc dùng AR-CONC theo màu đá (đen 0.8, đỏ 1.6), không dùng AR-SAND.
- Lan can đường dốc (theo ảnh mẫu): **bỏ gờ chân** để thoát nước, chỉ làm lan can ở mép ngoài (thay cho phương án gờ bê tông cao 100 trước đó); NVH kéo dài thêm 5850; thép ống mạ kẽm D40, tay vịn trên và thanh giữa, khe 360/360 đo vuông góc mặt dốc (đỉnh cách mặt dốc 900); trụ đứng cách đầu dốc 55, khoảng thông trụ khoảng 1460 (NVH: 6 trụ, thông 1430). Thép layer G-Noithat; WIPEOUT trong block để che nét sau. Mỗi hướng nhìn một block, chèn vào block mặt bằng tường, mặt đứng, mặt cắt nhìn thấy. Không áp yêu cầu QCVN 10 (người dùng chốt).
- Cấu tạo đường dốc (đã duyệt): granite khò nhám 20 / vữa XM M75 20 / BT M200 đá 1x2 100 / BT lót M100 100 / cát đầm chặt / đất tự nhiên.
- Đổi cốt sân: rà cả điểm chân dim (dim mặt đứng không tự bám theo block).

## 0G. Thao tác qua MCP (rút ra đến 01/12/2026)
- Người dùng có thể đang mở file khác (vd. Form_cad.dwg): LISP đã nạp và biến mất theo; kiểm tra `DWGNAME`, hỏi trước khi chuyển bản vẽ.
- File vừa ghi qua công cụ commit có thể vẫn là bản cũ: đổi tên file mới và kiểm tra `vl-file-size` trước khi `load`.
- Soát chi tiết gần: khi người dùng chia 2 viewport, `zoom_window` của MCP và `ZOOM` trong LISP đều sai. Dùng `(vla-zoomwindow (vlax-get-acad-object) (vlax-3d-point x1 y1 0.0) (vlax-3d-point x2 y2 0.0))` kèm `include_screenshot` (viewport phải gần vuông, cửa sổ khoảng 3400×5200 là vừa), kết quả trả 1.
- Người dùng hay chuyển tab: **trước mỗi lần ghi** kiểm tra `DWGNAME`, `CTAB`, `CMDACTIVE`; sai tab thì nhờ chuyển, không ghi.
- Ghi đè file `.lsp` rồi nạp ngay: kiểm tra dung lượng file trước khi `load` (file vừa ghi có thể chưa kịp cập nhật).
- Phiên không có shell trên máy người dùng: đọc file bằng công cụ stage, ghi bằng công cụ commit.
- Đọc định nghĩa block ra txt: nạp `tools/dump_block.lsp`, gọi `(d:run (list "ten block") "duong_dan.txt")`.
- `execute_lisp` trả chuỗi tiếng Việt có thể báo timeout dù lệnh đã chạy: trả về số, cờ hoặc mã ký tự; kiểm tra trước khi chạy lại.
- `ssget` quét toàn bản vẽ dùng `"_X"`; bộ lọc toạ độ của ZWCAD không đáng tin (hatch, polyline lớn vẫn lọt) → lọc lại bằng `vla-getboundingbox` hoặc duyệt `entnext`.
- Block có wipeout làm `vlax-for` lỗi (GetIDsOfName) → đọc định nghĩa bằng `tblsearch` + `entnext`.
- Sao chép ký hiệu mẫu: `handent` → `vla-copy` → `vla-move`, bọc trong `vla-startundomark`/`endundomark`.
- Tạo hatch bên trong định nghĩa block: dùng `vla-addhatch` với danh sách đỉnh phẳng. XCLIP gọi qua `command`.
- Script dài chia thành nhiều bước (`k:s1`, `k:s2`…) để không quá thời gian của `execute_lisp`.
- Đọc bản vẽ khác đang mở (vd. Form_cad) qua `vla-get-documents`, không cần chuyển tab.
- Sửa script dựng tờ: ghi file mới đặt tên `_v2`, `_v3`, chờ vài giây rồi kiểm `vl-file-size` mới nạp. Nếu lỡ chạy bản sai: xoá đúng các đối tượng của tờ đó (duyệt `entnext` từ khung, kiểm toạ độ nằm trong vùng tờ) rồi chạy bản mới; không xoá theo cửa sổ chọn.
- Script dựng bản vẽ đã chạy thì **không chạy lại** (sinh trùng hoặc ghi đè phần người dùng đã sửa).
- Người dùng tự sửa bản vẽ giữa các phiên: đọc lại hiện trạng trước khi sửa tiếp.
- Sửa biên hatch bằng `entmod` hoặc `vla-evaluate` trên ZWCAD làm mẫu tính lại theo hệ mét: hatch tường ANSI31 cũ (tỷ lệ ghi 250) phải đặt lại tỷ lệ 250/25.4 = 9.8425 rồi soát bằng ảnh.
- Đổi kích thước hoặc vị trí cửa: sửa cả lỗ tường trong block tường (nét cắt và hatch), rồi soát đoạn tường nào mất hatch.

## 0H. Tờ chi tiết giai đoạn 2 (KT:10, 12, 13; người dùng chốt 01/12/2026)
- **Tỷ lệ:** chi tiết cùng 1:50; vừa khổ thì cho mẫu số nhỏ hơn (cột 1:25, tam cấp 1:50). Mặt cắt chỉ vẽ vùng cần thể hiện, không vẽ cả nhà. Trích phóng 1:10 vẽ ở 2.5 lần với dim LinearScaleFactor 0.4. Dim style `A3-25` (1:25), `A3-50` (1:50); chân dim hàng trong 150, hàng ngoài 125 ở A3-25.
- **Khung:** chèn khung mẫu (handle 184512), đổi SO và tên tờ; ở 1:25 hệ số khung 0.2415 (tờ 10500×7425, vùng vẽ x 320..9206, y −67..−7356 tương đối), ở 1:50 hệ số 0.483.
- **Ký hiệu chép từ handle mẫu:** cắt 376/368 (thuộc tính "A", "KT-00", góc động `ANGLE`: 0 xuống, π/2 trái), trích chi tiết 35B, cốt 179A85 (0.275 ở 1:25), bảng cấu tạo `vlc` 18A8A6 (0.25), bóng trục A1F. Mỗi loại cột/chi tiết: mặt đứng, cắt dọc, cắt ngang tại chân, giữa thân, đầu cột, kèm trích 1:10 chỗ phào và chân.
- **Chữ:** ghi chú 55 (`Thang - Ghi chu`), tiêu đề hình 100 (`Thang - Tieu De`); đường tim, ký hiệu cắt linetype scale 125 ở 1:25. Hatch ở 1:25: gạch ANSI31 2.4606, BTCT CHAU-01 5, đá SOLID.
- **Cấu tạo NVH:**
  - Cột tròn sảnh: lõi BTCT 220×220, xây gạch bao, khía và phào đắp vữa tại chỗ VXM M75, sơn trắng; đế 1440×640 cao 670: đá granite đen 20 / VXM M75 20 / gạch không nung VXM M75 quanh lõi. Đỉnh Ø380: lõi vuông chỉ còn lớp đắp mỏng ở góc, đã hỏi người dùng.
  - Trụ chính 650 (thân 550, cột góc 100×100) và cột ốp tường trục 1 (660×100 trên tường 220): lõi BTCT 220×220, phào xây gạch không nung VXM M75 + đắp vữa, trát VXM M75 dày 15mm, sơn 3 nước trắng. Thân 0..+3.200, phào +3.200..+4.100 theo mặt đứng đã duyệt (SketchUp cao hơn 200, giữ theo CAD).
  - Ống D90 thoát nước trong trụ A1, A2, A5, A6, F1–F6, vẽ minh hoạ lệch (190,190) so với tim; ống tràn D60 chưa thể hiện.
  - Ghi chú "thép, móng cột theo bản vẽ kết cấu" thay cho chi tiết thép (do kết cấu làm).
- **Tam cấp, đường dốc (KT:10):** gờ chân lan can bỏ để thoát nước; lan can chỉ ở mép ngoài. Đường dốc dài 7500, cao 750, i=10%. Cấu tạo dốc: đá granite khò nhám 20 / VXM M75 20 / BT M200 đá 1x2 100 / BT lót M100 100 / cát đầm chặt / đất tự nhiên. Tam cấp trước 5 bậc 150, mặt 300: đá 20 / VXM M75 20 / gạch không nung / BT lót M100 100 / đất đầm chặt.
- **Quy tắc làm tròn:** mọi kích thước dim làm tròn 10mm; khi bán kính tính ra lẻ (vd. Ø383) đổi tiết diện vẽ cho tròn (Ø380) rồi kiểm lại dim.
- **Lỗi hay gặp:** ký hiệu cắt đè dim thì dời theo bbox; dim lệch đè nét khung thì đổi chiều dim; chữ A/B/C của trích chi tiết đánh liền mạch giữa các tờ (xin người dùng xác nhận).
- **Quy trình:** hỏi người dùng các điểm tự chọn trước khi vẽ (chia tờ, tỷ lệ, cấu tạo); sinh LISP bằng Python (chuỗi Việt `\\U+XXXX`); soát từng vùng bằng ảnh; tự soát lỗi layer (mọi đối tượng trong vùng tờ thuộc `G-*`, trừ `Plot_box`); chỉ lưu khi người dùng yêu cầu.

## 0I. Cách làm việc với người dùng (tổng hợp 14/12/2026)
- Làm xong mỗi việc hoặc khi cần người dùng trả lời: gửi thông báo đẩy về điện thoại.
- Đã được trả lời rõ thì làm luôn, không hỏi lại cùng câu hỏi.
- Hội thoại dài: nhắc sang chat mới; trước đó ghi file bàn giao ngắn gọn, đủ để làm tiếp (NVH: `claude/00-Ban-giao-doc-truoc.md`).
- Mặt cắt: mặc định đề xuất **nhìn về nửa nhà còn lại dài hơn**, vẫn hỏi để người dùng chốt.
- Người dùng tự sửa bản vẽ hoặc block: đọc hiện trạng, không ghi đè.

## 0J. Mái, sê nô và kết cấu mái NVH (chốt 30/11 – 01/12/2026; số liệu riêng công trình, toạ độ so với gốc A1)
### Mái tôn
- Tường chắn 220 trên trục A, F, 1, 6; hai đầu hồi tường thẳng trục.
- Mái tôn y từ A−310 đến F+310, đầu hồi dừng ở mép ngoài tường (x −110..19610). Hai mép mái bằng nhau: nóc tại y 8250, i=16%, mỗi mái dài 8560.
- Tôn úp nóc rộng 400; tôn diềm đầu hồi rộng 200 mỗi bên.
### Sê nô
- Mép đua đo từ mặt ngoài tường nhà: 800; phía trên trục 6 và sảnh trục A: 1400. Không đua theo SketchUp.
- Điểm giật cách trục 2, 5, C ra ngoài 910. Tường sê nô dày 220 (nét thấy mép 0, nét khuất 100, nét thấy 320).
- Dầm nổi rộng 220 chỉ ở đoạn đua rộng (trục 2–5 phía A; C–F phía trục 6), ống chờ ngang D60 đặt giữa đoạn dầm nhìn thấy.
- 10 ống D90 trong cột giả (A1, A2, A5, A6, F1–F6), lệch tim cột 190 theo cả x và y. Sảnh và hành lang bắc: sàn BTCT hạ đáy dầm, không trần, ống chờ tràn D60 tại A2, A5, F2–F6.
### Mái bảng tên
- Tường trước và 2 hông: tường 110 xây trên sê nô (trước y −1410..−1300; hông x 3090..3200 và 16300..16410). Tường trong 220 thẳng hàng tường sê nô phía A (y −810..−590). Hai mặt phía trước của tường ngoài và trong cách nhau 600.
- Sàn BTCT dày 100, rộng 13100 (x 3200..16300), dốc 2 phía, nóc tại x 9750. Đỉnh mái +7.300 (cao 2,5 m từ đỉnh sê nô).
- Đỉnh tường trong = đường mái offset đứng lên 750, chạm +4.800 tại x 1240 và 18260.
### Cao độ
- Đỉnh dầm mái +4.500 (dầm cao 400, đáy +4.100). Sàn sê nô dày 120, mặt sàn +4.220. Đỉnh tường bao sê nô +4.800. Nóc mái tôn +6.100.
- Tường trục A, F xây bao cao 200 từ đỉnh dầm, đỉnh chéo theo mái, nằm dưới tôn.
### Kết cấu mái
- Vì kèo trên đỉnh cột trục 2–5, suốt A–F (gối tại A, B, E, F). Trục 1, 6 là tường thu hồi, giằng đỉnh 220×100.
- Xà gồ 50×100×1.8mm, khoảng cách 1000–1200 làm tròn 10 (NVH: 1020). Tôn xốp; trần nhôm thả 600×600 cốt +4.000.
- Sân khấu cao +0.450, miệng sân khấu đỉnh +4.500; lanh tô BTCT 220×150.

## Dự án CPXD nhà anh Dương (chốt 16/12/2026, cập nhật 17/12/2026)
Bản vẽ: `CPXD nha a Duong.dwg` (khung `khung cap phep`, gốc trên-trái, mặt bằng 1:50; 4 tờ 1:75: mặt đứng B-A, mặt đứng 1-5, cắt 1-1, cắt A-A). Quy tắc mới hơn thay quy tắc cũ; khi trùng thì chỉ giữ một.

### Số liệu công trình
- Trục đứng x (tầng 1) = 74149, 77589, 81049, 83469, 86629; trục B y = −249116, A y = −254396; tường 220; mặt tiền ở đầu trục 1; mặt đứng 1-5 nhìn từ phía A.
- Cốt: sàn −0.300; phòng làm việc −0.150; trong ±0.000; T2 sau +3.050 / trước +3.650; T3 sau +6.650 / trước +7.250; mái +10.850; sàn nổi trang trí mái +11.500, dày 230; lan can mái cao 600; WC, sàn, ban công hạ 300; sàn dày 120; dầm 220×450.
- Cách xử lý cốt lệch tầng: ranh giới lệch tầng nằm ở ô thang từ trục 3 đến trục 4; phần sau và phần trước lấy cốt riêng như trên, mỗi phần dim và ghi Coskhac theo cốt của chính nó.

### Mặt đứng
- Mặt đứng 1-5: tường kín, chỉ vẽ nét bao ngoài, giữ đủ 5 trục. Không có thang lên mái (mái đóng kín ở ô thang).
- Ký hiệu trục `ky hieu truc` 0.6 trên G-Thay, chỉ ở vai trục ngoài; không vẽ đường trục G-Tim; không dùng ký hiệu mặt bằng.

### Coskhac mặt đứng, mặt cắt
- Dùng block `Coskhac` (Visibility "Mat dung, Mat cat"), thuộc tính +22.00, tỷ lệ 0.66 (mặt cắt 0.825), mốc trái dùng tỷ lệ X âm.
- Chữ thuộc tính style `Thang - Tieu De`, layer G-Text, width 0.8; không dùng tag +24.000 của trạng thái mặt bằng (chữ đè lên biểu tượng, bị ngược).
- Lệch chữ theo tỷ lệ |sx|: mốc trái dx = −868·|sx|, mốc phải dx = +38·|sx|, dy = +240·|sx|.
- Cốt 0 viết `%%p0.000` (không dùng `%%c`).
- Hàm `kt:cosmd x y val side` (side "L" hoặc "R"; scale mặc định 0.66, mặt cắt đặt `*kt-cosmd-sc*` = 0.825) trong helpers.lsp chèn Coskhac theo đúng thông số trên. Không dùng `kt:cos` (tag +24.000 chỉ cho mặt bằng). CHƯA CHẠY THỬ trong ZWCAD: thử một mốc trước khi chèn hàng loạt, tên Visibility/tag có thể cần chỉnh.

### Mặt cắt (mẫu A-A)
1. Dưới sàn tầng 1 mỗi nhịp giữa mặt tường: 3 chữ nhật kín G-Cat + hatch G-Hatch: bê tông 100 (AR-CONC s0.2), cát 200 (CATTHO s15), đất 550 (HOUND s10 góc 45); tổng sâu 850. Đáy đất thẳng một đường, không giật bậc dù các nhịp lệch cốt sàn (nhịp thấp hơn thì giảm bề dày lớp đất).
2. Block `mb gm` (G-Manh, sx = −1) tại mỗi trục ở cốt sàn: rộng 220, sâu 850; nhịp có sàn thấp hơn thì scale Y để đáy móng bằng đáy đất. Không vẽ sàn bê tông 120 + dầm móng riêng.
3. Tường cắt: LWPOLYLINE G-Cat + hatch ANSI31 s10. Sàn, dầm các tầng: LWPOLYLINE G-Betong, không hatch (không dùng G-Cat cho bê tông cắt).
4. Dầm sàn bị cắt là nét G-Betong: các dải liên tục cao 330 dưới đáy sàn, chạy nối giữa các trục, bao quanh ban công và lỗ thang. Dầm dưới tường dọc lệch vào phòng khách/WC, không lệch ra hành lang.
5. Sân ngoài nhà: không có line G-Cat tại cốt sàn ngoài nhà; chỉ bê tông 100 + đất bên dưới, cùng cốt −0.300, nhô ra 500 tính từ mặt tường. Nếu có bậc tam cấp thì kéo dài thêm đúng chiều dài bậc.
6. Lưới trục: trục đứng và trục ngang cao độ từng tầng đều G-Tim, ltscale entity (group 48) = 15 (không để 375). Trục ngang cao độ phải đủ cho mọi tầng (A-A đã bổ sung +3.050, +6.650 và sửa +10.850 từ 375 xuống 15). Mặt cắt dóng thẳng theo trục mặt bằng.
7. Bóng trục `ky hieu truc` sx = −0.75, cách đường đất khoảng 2588 phía dưới.
8. Ban công: sàn 120 + dầm biên 220×450 G-Betong (không hatch); lan can = thanh đứng G-Thay cách 100, cao 1100, 2 thanh ngang trên cùng. Sàn nổi trang trí mái dày 230 cũng G-Betong, không G-Cat.
9. Hatch bằng `vla-addhatch` type 1 + `appendouterloop`, rồi `evaluate`.

### Cầu thang
- Cầu thang U 2 vế song song: chỉ có T1→T2 và T2→T3, không có thang lên mái.
- Phía A đầu thang: 2 chiếu nghỉ vuông 850×850 + 2 bậc nhỏ rộng 250 ở giữa; vế rộng 850, mặt bậc 250.
- Cao bậc = cao tầng / số bậc (làm tròn, bậc trên cùng là phần dư), ví dụ 3050/17 ≈ 179.4 làm tròn 180, bậc trên cùng 170. Phân bố bậc đang là giả định của Claude: T1→T2 chia 7+3+7, T2→T3 chia 8+3+9; cần người dùng duyệt.
- Mặt cắt thang theo mẫu: mỗi bậc là LWPOLYLINE kín 4 đỉnh (hoặc LINE) layer G-Thay, KHÔNG G-Cat, KHÔNG G-Betong; có nét dọc và lan can G-Thay. Bố cục cột: trái 850, 2 bậc nhỏ 250 giữa, phải 850; tay vịn là đường xiên G-Thay cao +900 so với mũi bậc, kèm 2 trụ đứng.
- Mặt cắt dọc theo vế thang (như 1-1): bậc thang là các LINE chuyển từ G-Cat sang G-Thay; sàn chiếu nghỉ giữ G-Betong.
- Ranh giới lệch tầng là ô thang từ trục 3 đến trục 4.

### Chưa làm
- Dải CHAU-01 s10 cao 100 đầu/chân tường, nét thấy gần/xa chiếu từ mặt bằng, cửa (G-Cua/G-Kinh), chuỗi kích thước.
- Phân bố số bậc thang 7+3+7 (T1→T2) và 8+3+9 (T2→T3) là giả định đã dùng khi vẽ.

### Mẹo ZWCAD dự án này
- `execute_lisp` treo nếu kết quả chứa ký tự non-ASCII; không dùng `let`/`entsel`; `ssget` window trả nil, dùng `"_X"` rồi tự lọc toạ độ; chữ căn giữa đọc toạ độ ở group 11.
- Ảnh chụp đen thui = cửa sổ ZWCAD bị thu nhỏ: `(vla-put-windowstate (vlax-get-acad-object) 3)` rồi zoom lại.
- Chưa QSAVE bản vẽ; không lưu khi chưa được yêu cầu.

## Danh mục hồ sơ kiến trúc cần có (người dùng chốt 17/12/2026)
Mỗi công trình làm đúng đủ các nhóm bản vẽ dưới đây; lập danh mục tờ theo đúng số lượng này rồi mới vẽ (số tờ cụ thể chốt với người dùng theo từng dự án).
1. Bìa, danh mục bản vẽ.
2. Tổng mặt bằng định vị công trình.
3. Mặt bằng tường xây các tầng: tầng 1, 2, 3, ... (mỗi tầng một tờ).
4. Mặt bằng mái.
5. Mặt đứng trước, mặt đứng 2 bên; mặt đứng sau chỉ làm nếu được yêu cầu.
6. Mặt cắt 1-1, 2-2, A-A, B-B; ngoài ra có thể bố trí thêm mặt cắt tại vị trí do người dùng chọn. Trên mặt cắt có thể trích một số chi tiết nếu cần thiết.
7. Chi tiết: cầu thang, WC, ban công, lan can, mái, giếng trời, lỗ thăm mái, trụ trang trí (nếu có).
8. Mặt bằng nội thất, mặt bằng lát nền, mặt bằng trần, mặt bằng định vị cửa cho các tầng; mặt bằng chống thấm chỉ làm nếu được yêu cầu.
9. Bảng thống kê cửa, chi tiết cửa.
- Khi làm việc trên bản vẽ nhiều tab/bên: bản vẽ đang làm là bên phải, bản vẽ công trình mẫu bên trái (nhà anh Dương, chốt 17/12/2026); kiểm tra `DWGNAME` trước khi ghi.
- Dim mặt bằng tường xây tầng sau dựa theo tầng đã dim trước đó, chỉ bổ sung chỗ còn thiếu.

## Lưu trữ skill
- Bản trên máy: `05. Skill ve\autocad-kien-truc\`; bản trong Claude: skill `autocad-kien-truc`.
- Repo GitHub: `thanghau1/Skill_Kientruc` (công khai). **Chỉ đẩy lên khi người dùng yêu cầu.**

## 0. Quy trình bắt buộc

1. `system status` → nếu lỗi/AutoCAD vừa khởi động lại thì `system init`. Nếu vẫn lỗi, xem mục 7 (sự cố kết nối).
2. `drawing info` → kiểm tra bản vẽ hiện tại có các layer `G-*`. Nếu **không có**, mở bản vẽ mới từ template
   (LISP: `(command "_.NEW" "<đường dẫn template>")`) hoặc hỏi người dùng — **không tự tạo layer lạ**.
3. Hỏi/chốt **tỷ lệ bản vẽ 1:N** (mặc định mặt bằng 1:100, chi tiết 1:20–1:50). Mọi cỡ chữ, dim style, scale ký hiệu suy ra từ N (mục 3).
4. Nạp helper (một lần mỗi phiên AutoCAD): `system execute_lisp` với
   `(load "D:/MR.THANG/03. Dan Dung/89. NVH Tran Hung Dao/05. Skill ve/autocad-kien-truc/helpers.lsp")` (dự án khác: đổi theo nơi đặt skill) → trả về "kt helpers loaded".
   Sau đó gọi `(kt:scale N)` để đặt k, dim style A3-N và linetype scale đường tim (không đổi LTSCALE).
5. Vẽ theo thứ tự: trục → cột/vách → tường → cửa → nội thất/thiết bị → hatch → kích thước → text/ký hiệu.
6. Mỗi đối tượng **phải nằm đúng layer** (bảng mục 1). Màu, linetype, lineweight để **ByLayer** — không gán đè.
7. Kết thúc: `view zoom_extents` + `view get_screenshot` để kiểm tra, rồi báo người dùng. Chỉ `save` khi được yêu cầu.

## 1. Bảng layer (giá trị thực trong DWG)

### Kiến trúc
| Layer | Màu | Linetype | LW (mm) | Dùng cho |
|---|---|---|---|---|
| G-Cat | 4 | Continuous | 0.40 | **Nét bao tường bị cắt trên mặt bằng (mặc định cho mọi tường)**, đường bao vật bị cắt, nền đất, mặt cắt |
| G-Tuong | 31 | Continuous | 0.40 | Không dùng cho nét bao tường (người dùng chuẩn hoá tường về G-Cat); chỉ dùng khi được yêu cầu |
| G-Betong | 6 | Continuous | 0.40 | Cột, dầm, sàn BTCT bị cắt |
| G-Thay | 7 | Continuous | 0.20 | Nét thấy (bậc thang, gờ, mép sàn, đường nhìn thấy) |
| G-Manh | 125 | Continuous | 0.15 | Nét mảnh, chi tiết phụ |
| G-Nho | 144 | Continuous | 0.13 | Nét rất nhỏ (gạch ốp, lam, chi tiết nhỏ) |
| G-Khuat | 252 | DASHED2 | 0.20 | Nét khuất (dầm trên, mái đua, vật bị che) |
| G-Tim | 9 | CENTER2 | 0.15 | Trục định vị, đường tim |
| G-Cua | 34 | Continuous | 0.13 | Cửa đi, cửa sổ (block cửa) |
| G-Kinh | 154 | Continuous | 0.05 | Kính, vách kính |
| G-Noithat | 13 | Continuous | 0.13 | Nội thất, thiết bị vệ sinh, bếp, xe |
| G-Cay | 118 | Continuous | 0.05 | Cây xanh, cảnh quan |
| G-Hatch | 251 | Continuous | 0.05 | Mọi hatch (HPLAYER đã đặt = G-Hatch) |
| G-Dim | 9 | Continuous | 0.13 | Kích thước |
| G-Text | 3 | Continuous | 0.20 | Text, tên phòng |
| G-text 2 | 6 | Continuous | 0.20 | Text phụ (màu khác để phân biệt) |
| G-Khung | 7 | Continuous | 0.20 | Khung tên, khung bản vẽ |
| G-Others | 8 | Continuous | 0.13 | Ký hiệu cao độ, mặt cắt, tên cửa, trích chi tiết; khác |
| Defpoints | — | — | không in | Đường dựng, điểm phụ |

### Kết cấu
| Layer | Màu | Linetype | LW | Dùng cho |
|---|---|---|---|---|
| G-Bo1 | 30 | Continuous | 0.25 | Nét bao mặt bằng kết cấu, lỗ mở |
| G-Bo2 | 2 | Continuous | 0.25 | Nét thấy dầm trên MBKC, mặt cắt dầm, cột |
| G-Bo3 | 7 | HIDDEN | 0.25 | Khung mặt cắt, khung thống kê |
| G-Khuat dam | 7 | HIDDEN | 0.20 | Nét khuất dầm trên mặt bằng kết cấu |
| G-Steel1 | 1 | Continuous | 0.30 | Cốt thép chủ |
| G-Steel2 | 4 | Continuous | 0.30 | Thép đai, thép cấu tạo |
| G-Betong | 6 | Continuous | 0.40 | Đường bao bê tông bị cắt |
| G-Tim | 9 | CENTER2 | 0.15 | Trục |

Quy tắc phân nét: **cắt (0.40) > thấy (0.20) > mảnh (0.15) > nhỏ/nội thất (0.13) > hatch/kính/cây (0.05)**.
Không vẽ gì lên layer `0` trừ khi định nghĩa block.

## 2. Linetype scale

Linetype trong file là bản imperial (CENTER2 = 1.125, DASHED2/HIDDEN = 0.375 đơn vị/chu kỳ), PSLTSCALE=1, MSLTSCALE=1.
- **Đọc `LTSCALE` hiện hành, không tự đổi** trên bản vẽ đã có nội dung.
- Đường tim trục (G-Tim): linetype scale đối tượng = **5 × N / LTSCALE** (1:100: LTSCALE 1 → 500; LTSCALE 1000 → 0.5). `kt:scale` tính, `kt:axis` tự gán.
- Bản vẽ mới trống, in từ model space: có thể đặt `LTSCALE = 10 × N` rồi mới gọi `kt:scale`.

## 3. Chữ, kích thước và tỷ lệ

Hệ số tỷ lệ: **k = N / 100** (1:100 → k=1; 1:50 → 0.5; 1:200 → 2; 1:20 → 0.2).

### Text style (đã có trong template)
| Loại | Style | Cao chữ (model) = | Ví dụ |
|---|---|---|---|
| Tiêu đề bản vẽ | `Thang - Tieu De` | 400·k | "MẶT CẮT 1-1" |
| Chữ thường (tên phòng, ghi chú) | `Thang - Tieu De` | 220·k | "P.NGỦ", "P.KHÁCH" |
| Chữ trích dẫn | `Thang - Ghi chu` | 220·k | "Chi tiết bồn hoa…" |
| Ghi chú nhỏ / kết cấu | `Thang - Ghi chu` | 125·k | "Ø10a200", ghi chú thép |
| Tiêu đề nhóm lớn | `Thang - Tieu De` | 1000·k | Chỉ dùng cho bảng tra |

Font Unicode TTF → tiếng Việt có dấu viết trực tiếp được. Khi gửi qua LISP, nếu lỗi encoding dùng mã `\U+1EBE` (ví dụ `"B\\U+1EBEP"` = BẾP).

### Dim style
Dùng dim style **`A3-N`** đúng tỷ lệ bản vẽ (có A3-10, A3-15 … A3-210, bước 5). Các style giống nhau trừ DIMSCALE = N/100:
chữ dim 220 (×DIMSCALE), mũi tên `_ArchTick`, text style `Thang - Ghi chu`, layer `G-Dim`.
Trước khi ghi kích thước: `(setvar "DIMSTYLE" ...)` qua `(command "_.-DIMSTYLE" "_R" "A3-100")` và `CLAYER = G-Dim`.
Quy ước ghi kích thước mặt bằng: 3 lớp bên ngoài — (1) chi tiết cửa/tường (đoạn tường + lỗ mở, xem mục 5), (2) khoảng trục (mỗi nhịp ≤ 5500), (3) tổng — cách nhau ≈ 600·k, lớp trong cách mép tường ≈ 1000·k. (Nội dung từng lớp và khoảng cách lớp: theo mục 0C.)

**Bắt buộc cắt chân dim sau khi ghi kích thước** (thuật toán lệnh `CD2` của người dùng, file `E:\Setup\Major\Autocad\Lisp\Lisp\CUTDIM.lsp`;
`c:cd2` cần chọn/pick tay nên không gọi được qua MCP → dùng `kt:cutdim`):
- Gom dim theo từng phía (trái / phải / trước / sau), mỗi phía gọi `(kt:cutdim (list e1 e2 ...) (list x y))` một lần.
- Điểm `(x y)` nằm trên đường cắt song song đường dim, về phía công trình; khoảng cách theo mục 0C (hàng trong 1,2 × DIMDLI, hàng ngoài 1,0 × DIMDLI). Mỗi hàng gọi một lần.
  (Quy tắc cũ 286 một đường cắt chung không còn dùng; số riêng ở mục nhà phố chỉ áp dụng khi được yêu cầu.)
- `kt:dimchainx/y` trả về list ename → nối các list lại rồi đưa vào `kt:cutdim`.

### Ký hiệu (block chú thích)
Scale ký hiệu = **k** (`Coskhac` = 1.1·k). Layer ký hiệu và bóng trục: theo bản vẽ của dự án (mục 0B); không rõ thì hỏi.

## 4. Cách thao tác qua MCP

- **Vẽ hình học**: `entity create_line / create_polyline / create_rectangle / create_circle / create_arc` với tham số `layer` đúng bảng mục 1.
- **Text**: dùng `annotation create_text` cần set layer + style trước; ổn định nhất là LISP helper `(kt:text x y "nội dung" h "Thang - Tieu De" "G-Text")`.
- **Block**: `block insert` KHÔNG có tham số layer → dùng helper `(kt:ins "tên block" x y scale rot "G-Noithat")` hoặc `layer set_current` trước khi chèn.
- **Nội thất**: điểm chèn của block nội thất KHÔNG nằm ở góc (ví dụ giường đôi lệch ~500) → luôn dùng `(kt:insll name x y 1 rot lay)` (góc dưới-trái bbox đặt tại x,y) hoặc `(kt:insc ...)` (tâm bbox tại x,y), rồi kiểm tra `(kt:bbox e)` nằm trong lòng phòng (mép trong tường).
- **Block động (cửa, vách, ghế…)**: chỉnh tham số bằng `(kt:dyn ent "Distance" 900.0)` (tên tham số trong blocks.md).
- **Thuộc tính**: `(kt:att ent "DIMENSION" "900x2200")` hoặc `block update_attribute`.
- **Hatch**: `(kt:hatch ent "ANSI31" 20.0)`; tường gạch thường ANSI31, bê tông cắt `SOLID` hoặc `AR-CONC`, nền đất `EARTH`; layer luôn `G-Hatch`.
- **Tường**: luôn vẽ CẢ HỆ tường một lần bằng `(kt:walls ws cols T)`:
  - `ws` = list `(x1 y1 x2 y2 dày)` theo tim tường; chỗ cửa tách tường thành 2 đoạn.
  - `cols` = list ename đường bao cột (từ `kt:col`) để trừ khỏi tường, hoặc `nil`.
  - Đầu tường chạm tường khác (góc L, chữ T) tự kéo dài thêm nửa bề dày tường kia → **giao vuông góc, không khuyết góc L**.
  - Ra polyline kín layer **G-Cat** (mỗi khối 1 vòng, phòng kín có lỗ được hatch đúng) + hatch ANSI31 (khoảng cách nét 31·k mm).
  - **Không** vẽ từng đoạn bằng `kt:wall` rồi để chồng nhau: các đoạn dừng ở tim trục sẽ để hở ô vuông ½×½ bề dày ở góc L.
- **Cắt chân dim**: `(kt:cutdim list-ename (list x y))` — xem mục 3.
- **Cao độ**: `(kt:cos x y "-0.150")` — block `Coskhac` scale 1.1·k, layer G-Others, thuộc tính thật là **`+24.000`**.
- `execute_lisp` trả về giá trị biểu thức cuối; với danh sách lớn hãy ghi ra file `C:/temp/*.txt` rồi đọc bằng Bash để tránh timeout.

## 5. Mẫu quy trình

### Mặt bằng kiến trúc — CHUẨN TRÌNH BÀY THEO BẢN MẪU CỦA NGƯỜI DÙNG (ưu tiên hơn mục 3)
Bản mẫu "01. Phuong an nha a Duong" (mặt bằng tầng 1, dim style A3-50). Giá trị dưới là kích thước thật trong model:

| Thành phần | Quy cách |
|---|---|
| Tên phòng (nhà phố 1:50: đặt `*kt-room-h1*` 132, `*kt-room-h2*` 100, `*kt-room-prefix*` "DT ") | text h**132**, `Thang - Tieu De`, G-Text, căn giữa (Center), dạng `P.KHÁCH`, `P.NGỦ`, `P.BẾP + ĂN`, `P.WC1`… |
| Diện tích | dòng ngay dưới tên (baseline thấp hơn 181), h**100**, dạng `DT 15.2M2` (1 số lẻ, m², tính thông thủy) → `kt:room` |
| Tiêu đề | `MẶT BẰNG TẦNG 1` h**200**, căn giữa, cách bóng trục dưới cùng ≈1460; không ghi dòng tỷ lệ |
| Số bậc thang | đánh số **lẻ** 1,3,5,… (mỗi số ở tâm 2 bậc, h**100**, căn giữa, cạnh mũi tên đi lên ~110) **theo số bậc thực** (tầng 1 tối ưu 21 bậc → 1…21, xem skill `Soat_ban_ve_kien_truc` A3); không dùng chữ "LÊN" → `kt:stairodd2` |
| Bậc thang | chia **2 phần**: một phần nét **đậm** (G-Thay, vế thấy/bị cắt), một phần nét **mảnh** (G-Manh), ngăn bởi đường gãy khúc |
| Thang và tường | Thang **không xâm lấn** tường: mép ngoài thang (kể cả chiếu nghỉ) tựa đúng **mặt tường**, không vượt qua mặt tường vào lõi tường (tường 220 chạy dọc thang vẽ thêm khi cần). Mọi nét thang (bậc, nét gãy, mũi tên, số bậc) dời **cùng một vector**; chọn bằng cửa sổ **W** (bao kín) để không kéo theo tường. Kiểm tra: không còn nét thừa chồng lên tường hoặc kéo dài quá bậc cuối |
| Tường qua cột | nét tường (G-Cat) **chạy suốt qua cột**, không ngắt tại cột → gọi `kt:walls ws nil T` (cols = nil, không trừ cột); cột vẽ đè lên |
| Ký hiệu trục (nhà phố 1:50) | block `ky hieu truc` scale **0.5**, layer **G-Tim**, ở **cả hai đầu** trục; tâm bóng cách đầu đường tim 172 → `kt:axis` |
| Đường tim | G-Tim, linetype scale 0.5, dừng cách đường dim ngoài cùng **300** (mép bóng trục cách dim ≈ 300) |
| Cao độ | `Coskhac` scale **0.55** → `kt:cos` (tự ra 0.55 khi k = 0.5) |
| Dim | style **A3-50**, override **DIMFXLON=1, DIMFXL=500** (chân dim cố định) → `kt:dim` tự gán (`*kt-dimfxl*`) |
| Dim 2 lớp mỗi phía | lớp 1 (chuỗi): mép tường ngoài → các trục → mép tường ngoài, cách mép tường **1140**; lớp 2 (tổng): mép ngoài → mép ngoài, cách lớp 1 **250**. Chân dim cắt bằng `kt:cutdim` tại điểm cách đường dim chuỗi 286 về phía công trình |
| Lớp dim thứ 3 — đoạn tường (bổ sung 2026-11-10) | Sát công trình nhất, **trong** lớp dim trục: ghi chiều dài từng đoạn tường và từng lỗ mở (cửa, cửa sổ) dọc mép ngoài tường, tính từ mép ngoài đến mép ngoài (kể cả phần tường nhô 110 ở góc). Khoảng cách đường dim đến mép tường **không giới hạn cố định**, chọn sao cho chữ dim rõ và không chạm chân dim lớp trục. Chỉ ghi phía có lỗ mở; phía tường liền không có lỗ mở thì bỏ (đã có dim tổng). Tạo bằng `vla-AddDimAligned` (style A3-50, layer G-Dim). **Khoảng cách giữa các lớp dim phải đều nhau** (từ mép tường đến lớp 3, từ lớp 3 đến lớp 2, từ lớp 2 đến lớp 1 bằng nhau ở cả bốn phía; chỉnh lại các lớp cũ nếu cần). **Luôn cắt chân dim** cho mọi lớp, kể cả lớp này, để các chân dim bắt đầu thẳng hàng trên một đường cắt |

Thứ tự vẽ:
1. Trục: `kt:axis` cho từng trục (số 1,2,3… theo chiều dài nhà, chữ A,B… theo chiều ngang).
2. Cột: `kt:col` (G-Betong + SOLID). Tường chạy suốt qua cột: truyền `cols = nil` vào `kt:walls`.
3. Tường: `kt:walls` cho toàn bộ tường (220 / 110) → nét bao G-Cat, góc giao vuông, hatch ANSI31 (khoảng cách nét 31·k mm).
4. Cửa: chèn block cửa trên G-Cua (`cd1`, `cd2`, `cd4`, `Cua 4 canh`, `cs2`, `cs4`…), chỉnh `Distance` = khẩu độ.
5. Nội thất / thiết bị: block trong blocks.md, layer G-Noithat (cây: G-Cay).
6. Thang: chia 2 phần, phần đậm G-Thay, phần mảnh G-Manh; vế bị che G-Khuat; mũi tên G-Manh; số bậc lẻ 1,3,5… theo số bậc thực bằng `kt:stairodd2`. Mặt bằng **mái không vẽ cột**.
7. Tên phòng + diện tích: `kt:room x y "P.KH\U+00C1CH" 23.1`; tránh đè lên số bậc, thiết bị.
8. **Cao độ: mỗi khu vực một `kt:cos` và PHẢI điền giá trị**. Mặc định nếu người dùng chưa cho:
   phòng khách/phòng ở `+0.000`, sân/hè `-0.150`, WC/khu rửa/lô gia `-0.050`; hỏi lại nếu nhà có cốt khác.
9. Dim: `(command "_.-DIMSTYLE" "_R" "A3-50")` rồi 2 lớp mỗi phía, sau đó `kt:cutdim` từng phía.
10. Tiêu đề h200 bằng `kt:tc`.

### Quy tắc dim không đè chi tiết
- **Đường dim, chân dim và chữ dim không được đè lên chi tiết kiến trúc** (thềm, bậc cấp, cánh cửa mở ra ngoài, ban công, lam, tường nhô, ký hiệu…).
- Kiểm tra mỗi phía sau khi ghi dim (zoom sát hoặc so bbox các đối tượng với đường dim). Nếu có xung đột: **giãn cách các lớp dim ra xa** đối tượng bị đè, tăng đều cho cả bộ lớp dim của phía đó để khoảng cách giữa các lớp vẫn bằng nhau.
- Khi giãn dim thì **dời cả đường tim trục (đầu đường tim) và ký hiệu trục (bóng trục)** ra xa tương ứng, giữ khoảng cách bóng trục – đường dim tổng như chuẩn; dời cùng phía cho tất cả trục. Cắt lại chân dim theo vị trí mới.

### Quy tắc bố trí bổ sung (nhà phố 5×15, 2026-11-10)
- **Khoảng cách lưới trục: mỗi nhịp ≤ 5500** (tim–tim). Nhịp lớn hơn phải chèn thêm trục ở vị trí hợp lý (ví dụ đầu cầu thang, nơi có tường hai bên đặc để đặt cột). **Không tạo trục phụ** (không dùng `1'`…): trục thêm vào là trục chính, sau đó **đánh số lại liền mạch từ 1 đến hết** theo chiều dài nhà (sửa attribute các bóng trục cũ). Đủ bộ cho trục mới: đường tim G-Tim (copy trục gần nhất, giữ linetype scale 0.5), hai bóng trục (`ky hieu truc`, đổi attribute), cột G-Betong + SOLID ở giao với tường, và **tách lại dim chuỗi** (dim 7000 → 4500 + 2500), dim tổng giữ nguyên.
- **Nội thất phòng khách (sofa – tivi):** tivi và bộ sofa đặt đối xứng quanh **một trục chung**; cụm chữ phòng (tên + diện tích) và **cao độ** đặt **trên đúng trục đó**, ở giữa khoảng trống giữa sofa và tivi, không đè lên bàn/sofa/tivi. Thứ tự từ trên xuống: tên phòng, diện tích (cách 180), cao độ. Sofa kê sát tường trục; kệ tivi mỏng 300 sát tường đối diện.
- **Cửa chính mở ra ngoài** (cánh quay ra phía thềm). Lật cửa bằng mirror quanh **tim tường** rồi xoá bản gốc; sau đó kiểm tra bbox đúng mặt tường phía ngoài.
- **Nhà vệ sinh:** cửa mở áp về tường vách gần nhất, có **bạo cửa 110**; thiết bị dồn về tường đối diện cửa; vòi lavabo phải sát tường (lật lại nếu thấy ngược). Thứ tự thiết bị và bề rộng tối thiểu: theo skill `Soat_ban_ve_kien_truc` (C3, C4).
- **Nhà phố luôn vẽ mặt bằng nằm ngang khổ giấy** (người dùng chốt 2026-11-11): chiều dài nhà theo phương X. Quy trình xoay (khi đã vẽ đứng): chọn toàn bộ nội dung mặt bằng (kể cả dim, trục, ký hiệu, tiêu đề), `ROTATE` **90° ngược chiều kim đồng hồ** quanh tâm mặt bằng → **mặt tiền ở bên phải**, trục số chạy 4,3,2,1 từ trái sang phải, trục chữ A ở dưới, B ở trên (mặc định; đổi chiều nếu người dùng yêu cầu). Sau xoay **dựng lại**:
  - TEXT rotation 0; `Coskhac` và `ky hieu truc` rotation 0 (thuộc tính cũng rotation 0).
  - Cặp tên phòng/diện tích: xoay làm hai dòng nằm cạnh nhau, đưa về **tên trên, diện tích dưới** cùng một tâm (tên cao +40, diện tích −141 so với tâm nhãn).
  - Cao độ: dời về **dưới nhãn phòng 730**.
  - Ký hiệu cắt `KHcat2`: giữ góc xoay (mũi tên chỉ đúng hướng nhìn), đặt lại vị trí chữ trong vòng tròn (số ở trên, `KT-xx` ở dưới, rotation 0).
  - Tiêu đề (vd. `MẶT BẰNG TẦNG 1`, h200) đặt **dưới** mặt bằng, căn giữa, cách tâm bóng trục dưới cùng ≈ 1460.
  - Nhiều mặt bằng xếp thành một **hàng ngang**, tâm cách nhau ≥ 30000 để không đè nhau.

### Quy tắc dim bổ sung (người dùng chốt 2026-11-11, nhà phố 4,66×12 — ưu tiên hơn các số 250/1140 ở bảng trên)
Gọi tên lớp dim từ ngoài vào: **lớp ngoài cùng = tổng**, **lớp giữa = trục**, **lớp trong = đoạn tường/lỗ mở**. Dim style `A3-50`.
- **Khoảng cách giữa các đường dim = 220.** Vị trí cố định cho mọi phía, tính từ mép tường (hoặc từ mép phần nhô ra ngoài tường như bậc thềm, ban công): lớp trong **450**, lớp giữa **670**, lớp ngoài cùng **890**. Phía không có lớp trong thì để trống chỗ đó, các lớp còn lại không dịch vào.
- **Lớp trục bổ sung dim 110** từ trục ra mép ngoài cột/tường ở hai đầu, cả 4 phía. Chuỗi mẫu: `0, 110, trục2, trục3, …, dài−110, dài` (trục tim cách mép ngoài 110).
- **Lớp ngoài cùng bổ sung dim phần nhô ra** (từng bậc thềm tới bậc ngoài cùng, ban công đua) nằm **cùng đường** với dim tổng, ở phía hai đầu nhà nơi có phần nhô ra. Chuỗi mẫu: `-600, -300, 0, 12000` (thềm 2 bậc × 300), ban công đua 1200: `-1200, 0, 12000`.
- Phía có phần nhô ra (thềm/ban công): các lớp dim đo từ **mép nhô ra ngoài cùng**, không đè lên thềm/ban công.
- **Chân dim:** vẫn có cố định (DIMFXLON=1) nhưng **chiều dài từng lớp khác nhau** = khoảng cách từ đường dim đến đường cắt. Đường cắt cách mép tường **164** (= 450 − 286): lớp trong dài **286**, lớp giữa **506**, lớp ngoài cùng **726**. Sau khi tạo dim: `vla-put-ExtLineFixedLen` từng dim theo bảng này rồi `kt:cutdim` theo từng phía (điểm cắt cách mép tường 164).
- **Trục/bóng trục theo dim mới:** đầu đường tim cách đường dim ngoài cùng **300** (sửa 2026-11-11, trước là 170), bóng trục cách đầu 172 (`kt:axis`) → mép bóng trục cách dim ≈ 300; đầu trục lệch từ mép nhô ra: dưới `yb−890−300`, trên `15000+890+300`, trái `−890−300`, phải `5000+890+300`; tiêu đề bản vẽ (h200, căn giữa) cách tâm bóng trục dưới cùng ≈ 1460. Khi dời lớp dim thì dời đúng đường tim, bóng trục và tiêu đề theo.
- Khi vẽ lại dim: xoá **chỉ** DIMENSION, đường tim G-Tim, bóng trục và tiêu đề h200 trong vùng toạ độ của bản vẽ (kèm điều kiện toạ độ, xem “Lưu ý thao tác”), không đụng nội dung khác.

### Quy tắc vẽ tường, cửa sổ, cửa đi bổ sung (2026-11-11)
- **Tường:** tim tường ngoài cách mép ngoài 110 (tường 220), vách ngăn 110 theo tim; trục định vị lấy theo tim. Vẽ cả hệ bằng một lần `kt:walls` (cols = nil). **Ô cửa là khoảng hở giữa các đoạn tường** trong danh sách `ws`: tách đoạn tường tại mép ô cửa, không vẽ tường rồi cắt. Cột 220×220 (`kt:col`) đặt ở giao trục với tường ngoài.
- **Dạ cửa:** tại **mọi ô cửa sổ** vẽ thêm **hai nét mảnh (`G-Manh`) nối hai đầu tường** qua ô cửa, một nét theo mặt trong và một nét theo mặt ngoài tường, để thể hiện dạ cửa. Cửa đi không vẽ dạ.
- **Cửa sổ `cs2`/`cs4`:** đặt `Distance1` = bề rộng ô cửa, **`Distance` luôn = 140** (đặt theo bề dày tường 220 thì bbox lệch và cửa nhô khỏi tường). Điểm chèn = góc trái dưới ô cửa, cao độ y = mặt trong tường + (dày tường − 140)/2 để khung nằm giữa bề dày tường.
- **Cửa đi `cd1`/`cd2`:** điểm chèn = đầu khung (jamb) tại **mặt tường phía cánh mở**; `Distance1` = bề dày tường; chiều mở: rot 0 mở +y, 90 mở −x, 180 mở −y, 270 mở +x (khi rot 90/270 điểm chèn là đầu mút tương ứng của ô cửa: rot 90 lấy mép dưới ô cửa, rot 270 lấy mép trên). `cd1`: ô cửa rộng = `Distance` + 100; `cd2`: ô cửa rộng = `Distance`. Cửa chính mở ra ngoài; cửa phòng luôn mở vào phòng. Cửa chính rộng tối thiểu 2150, nên 3300, dạng 4 cánh (`cd4`/`Cua 4 canh`) – xem `Soat_ban_ve_kien_truc` A2.
- Block động (cửa, cửa sổ) khi đổi tham số sẽ sinh block ẩn `*U…`: bình thường. Muốn chọn chúng bằng LISP thì lọc theo **layer** (`G-Cua`), không lọc theo tên block.
- **Thềm / ban công:** thềm vẽ `G-Thay`, ngoài mặt tiền, **mặt bậc rộng 300, cao 150**; ban công đua vẽ `G-Thay` + nét lan can `G-Manh` thụt vào 100; trên mặt bằng mái thể hiện ban công bằng nét `G-Khuat`.

> **Ghi chú hợp nhất (2026-11-27):** bản gốc lặp hai lần mục "dim bổ sung" và "tường, cửa bổ sung" với vài giá trị khác nhau. Giữ bản trên; các giá trị sau của bản lặp **chưa chốt, phải hỏi** trước khi dùng: bậc thềm rộng ≥ 700 (bản trên: 300, cao 150; chuỗi dim mẫu `-1400, -700, 0`); đầu đường tim cách dim ngoài cùng 170 (bản trên đã sửa thành 300); cửa phòng được mở ra sảnh/hành lang khi trong phòng chật.

### Lưu ý thao tác (rút ra khi làm)
- Trong `TEXT` tạo bằng LISP, ký tự `%` phải viết `%%%` mới hiện (`"10%%%"` → `10%`); `%%C` → Ø.
- `ssget "C"/"W"` chỉ chọn được vật thể **đang hiện trong khung nhìn** → `zoom_window` đủ lớn trước khi chọn.
- `ssget "X"` quét **cả bản vẽ** (có thể có nội dung khác như bản vẽ thử, block trùng tên ở xa): luôn kèm điều kiện toạ độ, hoặc kiểm tra điểm chèn nằm trong vùng đang làm trước khi mirror/xoá. Từng lật nhầm một block `cd4` ở ngoài vùng vẽ; đã lật lại.
- Văn bản Unicode trong chuỗi LISP gửi qua MCP: dùng `\U+xxxx`.

### Mặt bằng kết cấu / bố trí thép sàn
- Đường bao sàn, lỗ mở: G-Bo1. Dầm thấy: G-Bo2; dầm khuất (dưới sàn): G-Khuat dam. Cột cắt: G-Betong + SOLID.
- Thép chủ G-Steel1, thép đai/cấu tạo G-Steel2, ghi chú thép 125·k `Thang - Ghi chu`.
- Thép sàn: block động `Bo tri thep san` (attr `KHT` = số hiệu, `DKT` = "%%C10a200"; tham số L1, L3, D1, D2, L4, L5, `Chieu cao chu`) — mẫu chèn scale 100.

### Mặt bằng móng băng và mặt cắt móng băng (theo bản mẫu người dùng đưa, 2026-11-11)
Bản vẽ gồm: **mặt bằng kết cấu móng** (tỷ lệ như mặt bằng, dim `A3-N`), các **mặt cắt móng băng MB1, MB2**, **thép chờ cột** và **MC 1-1 (chờ cột)** vẽ tỷ lệ lớn trong cùng file, đặt cách xa nhau. Tỷ lệ chi tiết (1:20, 1:25…) và layer cụ thể của từng nét **hỏi người dùng khi vẽ**; chỉ dùng layer có sẵn (nét vàng mẫu = `G-Bo2`, thép chủ = `G-Steel1`, thép đai = `G-Steel2`, chữ xanh lá = `G-Text`, hatch = `G-Hatch`).

**A. Mặt bằng móng**
1. **Lưới trục + bóng trục cả 4 phía** (A, B, C theo cạnh dọc; 1, 2, 3 theo cạnh ngang), bóng trục hai bên trái/ phải đối xứng. Đường tim trục `G-Tim` kéo xuyên qua mặt bằng.
2. **Dim 2 lớp mỗi phía:** lớp trong = 110 – các nhịp trục – 110; lớp ngoài = tổng (vd 7600 × 7970). Phía trái/ phải làm đối xứng.
3. **Cột:** ô 220×220 tại **mọi giao trục** nằm trên đường bao móng, hatch BTCT, đặt đúng tim trục.
4. **Dải móng băng chạy dọc các trục có tường/ cột.** Đường bao ngoài của dải (hình chữ nhật nối các cột) và **bản móng ở các ô giữa**: mỗi ô là một hình chữ nhật đáy móng, bên trong thụt vào một hình chữ nhật nhỏ là **mép bản móng/ chân vát**; **bốn đường chéo ở góc** nối góc ngoài với góc trong thể hiện mặt vát của bản móng (cánh móng dốc).
5. **Móng ở biên (MB1) lệch tim, móng ở trục giữa (MB2) đối xứng qua tim.** Dim bề rộng móng ngay trên mặt bằng: tổng 1200; phần nhô mỗi phía (vd 1090 = 1200 − 110; 560/ 640 hai bên trục giữa; 600 + 600 cho móng đối xứng).
6. **Ghi tên móng** `MÓNG BĂNG MB1`, `MB2`... bằng chữ xanh lá in đậm (`G-Text`), **xoay theo hướng dải móng**, đặt trong ô, không đè nét. Tiêu đề bản vẽ `MẶT BẰNG KẾT CẤU MÓNG` h200 căn giữa dưới bóng trục.

**B. Mặt cắt móng băng (MB1: móng biên lệch tâm; MB2: móng giữa đối xứng)**
1. **Cao độ ghi bên trái bằng `Coskhac`:** `+0.000` (COS NỀN NHÀ), `-0.450` (COS SÂN), `-1.450` (đáy móng). Đường mức nét chấm gạch kéo ngang qua mặt cắt, kèm chữ `COS NỀN NHÀ`, `COS SÂN` (chữ nhỏ `Thang - Ghi chu`).
2. **Dim đứng 2 lớp bên trái:** lớp trong = từng đoạn (350 + 100 = 450 trên sân; 400 + 200 + 200 + 200 + 100 = 1100 từ −0.450 xuống lớp bê tông lót, trong đó 1000 là chiều sâu móng từ −0.450 đến −1.450); lớp ngoài = các tổng 450 và 1000.
3. **Kết cấu từ trên xuống:** giằng tường (BTCT, hatch BTCT, cao 100, cạnh cos nền nhà) → **tường móng xây gạch đặc dày 220** (hatch tường, cao 350 phía trên cos sân đến mặt móng, tính theo bản mẫu) → **móng BTCT** gồm cổ móng thẳng, vai rộng 50 mỗi bên, **mặt vát nghiêng** xuống cánh móng, đáy phẳng → **bê tông lót M100#, đá 4×6, dày 100, hatch chấm**, rộng hơn móng mỗi bên 100.
4. **MB1 (biên):** tim tường lệch về một phía; cánh móng một bên dài (900), bên kia chỉ 190 + 110 (tim tới mép ngoài) và chân thẳng. **MB2 (giữa):** đối xứng, mỗi bên cánh 450, hai bên vai 150 + 150 qua tim.
5. **Thép:** thép chủ giằng/ móng thể hiện bằng **chấm tròn đỏ (`G-Steel1`)**; thép đai và thép phân bố là nét xanh (`G-Steel2`) ôm trong mặt cắt; thép bản móng nằm sát đáy. Ghi chú thép có **số trong vòng tròn** (1, 2) + leader: `6/φ20` (thép giằng), `φ8a150`, `THÉP BẢN MÓNG /φ12a150` (nội dung ví dụ — lấy theo tính toán/ người dùng, không tự bịa).
6. **Dim ngang dưới chân:** lớp trong chia từng đoạn (100 – 110 – 190 – 900 – 100 cho MB1; 100 – 450 – 150 – 150 – 450 – 100 cho MB2), lớp ngoài = tổng 1200; **tim móng nối xuống bóng trục có dấu `*`** (trục móng).
7. **Ghi chú có leader mũi tên:** `GIẰNG TƯỜNG`, `TƯỜNG MÓNG XÂY GẠCH ĐẶC`, `BÊ TÔNG LÓT M100#, ĐÁ 4×6`, `THÉP BẢN MÓNG`. Tiêu đề dưới chi tiết (`MÓNG BĂNG MB1`) chữ xanh lá in đậm có gạch chân.
8. **Thép chờ cột (mặt cắt đứng):** thép chờ nhô **600** trên cos nền nhà, đai `φ6a150` trong cổ móng, chân thép bẻ L đặt sát đáy; ghi `THÉP CHỜ` (1), `φ6a150` (đ). **MC 1-1 (chờ cột):** ô 220×220, **lớp bảo vệ 25** mỗi phía, 4 thanh góc (chấm đỏ) `4/φ18`, đai `φ6a150`; tiêu đề `MC 1-1 (CHỜ CỘT)`.
9. Kiểm tra: bê tông lót nằm đúng dưới đáy móng, các cos khớp nhau giữa MB1, MB2 và thép chờ cột; số bậc dim cộng bằng tổng; mọi vòng tròn số thép có chú thích tương ứng.

### Mặt cắt
- **Ký hiệu cắt `KHcat2` trên mặt bằng**: đặt **ngoài vùng dim và bóng trục**, cách tường, dim, bóng trục, tiêu đề **≥ 300**. **Scale 0.5, bằng ký hiệu trục** (người dùng chốt 2026-11-11; scale 1 là quá to). Block nằm **dọc theo đường cắt** (tam giác nằm trên đường, bbox rộng 1331·scale dọc đường cắt, tức 665 ở scale 0.5; rot 0 mũi tên chỉ trái, rot 270 mũi tên chỉ lên, rot 90 chỉ xuống, rot 180 chỉ phải). Điểm chèn nằm ở **một đầu đáy tam giác**, nên tính vị trí theo mép trong của ký hiệu (mép gần mặt bằng) nằm đúng đầu đường cắt. Chèn rồi phải đặt lại chữ: số ở trên, `KT-xx` ở dưới tâm vòng tròn, rotation 0. Đường cắt (G-Manh) chạy từ mép trong ký hiệu này đến mép trong ký hiệu kia; không đặt ký hiệu đè lên tường, thềm, tường rào.
- Phần bị cắt (sàn, dầm, tường): G-Cat / G-Betong 0.40 + hatch; phần nhìn thấy phía sau: G-Thay; khuất: G-Khuat.
- Cao độ: `kt:cos` (block `Coskhac`, attr `+24.000`, ví dụ "+0.000", "+3.600"). **Nhà phố: cốt nền ghi `+0.000`** (người dùng chốt 2026-11-11); **dự án NVH Trần Hưng Đạo ghi `±0.000`** (chốt 2026-11-28, mục 0B); cốt dương luôn có dấu `+`, âm có dấu `-`. Mặt cắt nội thất dùng block `mc-*`, mặt đứng dùng `md-*`.

#### Chuẩn thể hiện mặt cắt đứng và mặt đứng (theo bản mẫu người dùng đưa, chốt 2026-11-11)
Áp dụng cho mặt cắt dọc/ ngang (trục 1-4, trục A-B) và mặt đứng. Dim style **`A3-100`** (tỷ lệ 1:100), đặt tường minh vì `kt:dim` dùng DIMSTYLE hiện hành.
1. **Cao độ và đường mức, cả hai bên.** Mỗi mức sàn (−0.450, +0.000, +3.900, +7.500, +11.100, +11.900…) kẻ **một đường mức nét chấm gạch xuyên suốt mặt cắt** (G-Manh), kéo ra **cả bên trái lẫn bên phải** tới ký hiệu `Coskhac`, ký hiệu ở ngoài cùng, **hai bên giống nhau**. Giá trị cao độ phải điền đủ.
2. **Dim đứng 2 lớp, cả hai bên, đối xứng.** Lớp trong: chuỗi chiều cao từng tầng (vd 450, 3900, 3600, 3600, 800); lớp ngoài: tổng cao (vd 12350). Chân dim cắt đúng đường mức (`kt:cutdim`).
3. **Dim ngang dưới chân.** Lớp trong: 110 (tường) – các nhịp trục – 110; lớp ngoài: tổng. Dưới cùng: bóng trục rồi tiêu đề `MẶT CẮT x-x` (`Thang - Tieu De`).
4. **Phần bị cắt:**
   - Tường: nét bao `G-Cat` (0.40) + hatch tường `G-Hatch` kín từ nền đến sàn trên.
   - **Sàn, dầm, lanh tô, cột bị cắt: `G-Betong` (0.40) + hatch.** Sàn mỗi tầng thể hiện chiều dày thật (≈ 120–150); dầm dưới sàn là phần nhô xuống ở vị trí trục có dầm.
   - **Sàn phải kéo hết bề rộng tường** (kể cả tường tum, tường biên): không được để đoạn tường nằm ngoài mép sàn; sàn mái kéo dài tới mép ngoài tường tum.
   - Móng/ nền: dưới +0.000 đến −0.450 thể hiện nền đất/ bê tông bằng hatch đậm; chân tường rộng hơn thân tường.
5. **Phần thấy phía sau (nét mảnh):**
   - **Cột trong nhà** (cột không bị cắt) vẽ bằng **hai nét đứng mảnh** `G-Manh` đúng bề rộng cột, theo từng tầng giữa hai sàn (không xuyên qua sàn).
   - **Tường trên trục không bị cắt** (vd tường trục 4 có ô cửa/ cửa sổ): vẽ nét mảnh `G-Manh` nối các đoạn tường qua ô trống, để thấy tường liên tục.
   - Cửa, cửa sổ, tủ, thiết bị thấy được: `G-Cua`, `G-Noithat` (dùng block `mc-*`/ khối chữ nhật mỏng), không hatch.
   - Lan can, bậc thềm thấy: `G-Thay`.
6. **Cầu thang:** vế cắt là bản thang có chiều dày, **hatch + viền `G-Betong`**; bậc nhìn thấy `G-Thay`/ `G-Manh`; chiếu nghỉ, chiếu tới là sàn cắt có hatch; tay vịn `G-Manh`. Số bậc, cao bậc khớp mặt bằng (quy tắc A3 của skill soát).
7. **Phần đua ra (ban công, lô gia):** sàn đua vẽ liền sàn, lan can phía ngoài. **Có dim khoảng đua** (vd 1200) nằm bên dưới sàn đua, mỗi tầng một dim, dùng `A3-100`. Tầng 1 không có ban công thì **không vẽ** lan can, ron, ô nét mảnh thừa.
8. **Tum / mái:** tường tum/ parapet thể hiện cao 800 trên sàn mái; sàn mái và **tum không đua ra ngoài ranh giới nhà** (mép ngoài tum không vượt mép tường bao, trừ khi có ban công đua đã dim).
9. **Mặt đứng riêng:** cùng quy tắc 1–3 (cao độ, dim đứng 2 lớp hai bên, dim ngang tổng); bên mặt tiền không có chi tiết thừa ở tầng không có (vd tầng 1 không ban công).
10. **Kiểm tra sau khi vẽ:** zoom từng tầng; kiểm tra (a) không còn tường ngoài sàn, (b) cột thấy đủ ở các trục, (c) dim hai bên đối xứng và cùng style `A3-100`, (d) mọi đường mức có ký hiệu cao độ cả hai bên.

## 6. Kiểm tra trước khi giao
- Không có đối tượng trên layer `0` (trừ trong block) — đếm bằng `entity count layer=0`.
- Màu/linetype/lineweight của entity = ByLayer.
- Cỡ chữ và dim style khớp tỷ lệ N đã chốt.
- Nét bao tường nằm trên **G-Cat**, là polyline kín; đọc đỉnh các khối tường: không còn cạnh dài ½ bề dày tường ở góc (dấu hiệu khuyết góc L).
- Mọi LINE G-Tim có linetype scale 0.5.
- Mọi `Coskhac` đã có giá trị thuộc tính `+24.000` (không trống).
- Chân dim đã cắt bằng `kt:cutdim` ở cả 4 phía, cho **mọi lớp dim** (kể cả dim đoạn tường và dim thêm sau này).
- Khoảng cách giữa các lớp dim đều nhau ở mọi phía.
- Screenshot sau `zoom_extents`; báo lại cho người dùng đã vẽ gì, ở tọa độ nào, tỷ lệ nào.

## 7. Sự cố kết nối autocad-mcp
- `no AutoCAD window found`: MCP chỉ nhận cửa sổ có `.dwg` hoặc `Drawing` trong tiêu đề → bản vẽ đang mở là `.dwt`. Nhờ người dùng **Save As .dwg** (cũng tránh ghi đè template).
- `mcp_dispatch.lsp not loaded` / mọi lệnh timeout: MCP gõ `(c:mcp-dispatch)` vào dòng lệnh → nếu Command Line bị ẩn thì không chạy. Nhờ người dùng bấm **Ctrl+9** để hiện dòng lệnh, Esc vài lần, rồi
  `(load "C:/Autodesk/MCP/autocad-mcp/lisp-code/mcp_dispatch.lsp")`, sau đó `system init` và nạp lại helpers.lsp.
- Tránh lệnh `command` tương tác dài (PEDIT, HATCH…) trong execute_lisp; dùng hàm VLA/entmake trong helpers.

## 8. Bài học khi vẽ công trình lớn (ví dụ nhà văn hóa 17.6×19.7)
- `execute_lisp` timeout 10 s → chia việc thành nhiều hàm `vh:*` nhỏ (mỗi lệnh < 1 s), nạp bằng `(load "C:/temp/xxx.lsp")`; `data` của `execute_lisp` là JSON `{"code": "..."}`.
- Không đặt tên tham số LISP là `t` (ký hiệu hằng) → lỗi "incorrect object to bind: T"; dùng `th`.
- Chuỗi tiếng Việt trong file .lsp: viết `\\U+1EAC` (hai dấu `\`) để AutoCAD ra đúng ký tự.
- Quy ước chèn cửa: chèn ở mặt tường phía cánh mở, khung kéo về −y cục bộ; rot 0 mở +y, 180 mở −y, 270 mở +x, 90 mở −x; sau đó dịch bbox cho tâm = vị trí cửa (`vh:doorH/doorV`). cd1 bbox rộng = Distance+100, cd2/cd4 = Distance+135 (lệch −45).
- Ghế `Ghe 1` (610×546) scale 0.79, rot 270 quay về phía −x (sân khấu bên trái); `mb-xibet2` rot 0 = két nước ở +y.
- `get_screenshot` đôi khi trả ảnh cũ/cắt → xuất `(command "_.PNGOUT" "C:/temp/x.png" "")` rồi Read file PNG để kiểm tra toàn cảnh.

## Bổ sung 2026-11-30 (dự án NVH): mặt bằng theo block, ZWCAD
- Mặt bằng chia 4 block cùng điểm gốc (giao trục A-1): `luoi truc <ct>` (G-Dim), `mb tuong xay t1 <ct>`, `mbdv cua t1 <ct>`, `mbnoi that t1 <ct>` (G-Cat). Dim lớp 3, chữ, cốt, tên cửa để ngoài block.
- Cửa, cửa sổ, cột lặp từ 2 lần: mỗi loại một block (gồm cả ốp má, bậu theo mô hình 3D); cửa động bọc trong block bao bằng `_.-BLOCK`.
- Lấy hình cấu kiện từ SketchUp: xuất mặt hình học ra txt, cắt mặt phẳng z = 1200 bằng Python.
- Cột ốp có XCLIP: sửa định nghĩa block phải nới biên clip (đối tượng SPATIAL, `entmod` được).
- Block `Coskhac` dùng VnArial không hiện ±: đổi style thuộc tính sang style Unicode.
- Dự án NVH không dùng `vlc` cho tên cửa (cửa đi, cửa sổ dùng `doorname`); `vlc` dùng cho ký hiệu lớp cấu tạo (mục 0D).
- `ssget "_C"` cần zoom thấy đối tượng; đọc lại giá trị trước khi ghi đè vì người dùng có thể đang sửa song song.
