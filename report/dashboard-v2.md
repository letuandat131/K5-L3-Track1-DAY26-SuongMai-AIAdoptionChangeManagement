# Dashboard Hành Động v2 · Nhóm Sương Mai

## 1. Khóa phạm vi và triệu chứng

- **Công cụ AI:** **Sương Mai (Option B — Inbox Cuối Ngày Co-Creation)**: trợ lý AI gom ghi chú rời rạc, tin nhắn tự gửi và ảnh chụp màn hình trong ngày vào hàng đợi `20:00`, trích xuất đầu việc & hạn chót để người dùng duyệt trước khi đặt lịch nhắc.
- **Nhóm người dùng:** Sinh viên và người đi làm trẻ thường xuyên chụp ảnh màn hình hoặc nhắn tự nhắc vội trong ngày nhưng thiếu thói quen rà lại ghi chú (tách biệt với Cố vấn phê duyệt pilot và người rà bảo mật).
- **Ba workflow trong phạm vi (`W1–W3`):**

| Mã & tên | Điểm bắt đầu | Đầu vào & quyền lấy | Các bước chính hiện tại (`AS-IS`) | Đầu ra & điểm kết thúc | Ngoài phạm vi |
|---|---|---|---|---|---|
| **`W1` · Lưu nhanh & gom Inbox `20:00`** | Người dùng lưu ghi chú chữ hoặc chụp ảnh màn hình trong ngày. | Ghi chú/ảnh do chính người dùng chọn chia sẻ vào app (chưa cấp quyền đọc hộp thư Zalo/Email trực tiếp). | Hệ thống gom đầu vào trong ngày; AI đọc trích tên việc + hạn và tách ảnh slide/không phải việc sang tab `Nhiễu đã lọc`. | Thẻ nháp xuất hiện trong Inbox lúc `20:00` (hoặc ở tab nhiễu); xong khi hàng đợi `20:00` sẵn sàng. | Ảnh mờ không đọc được chữ, ảnh chứa giấy tờ tùy thân/tài chính nhạy cảm (bị loại/chặn trước OCR). |
| **`W2` · Rà soát & bấm Duyệt đặt lịch nhắc** | Người dùng mở thông báo Inbox lúc `20:00`. | Danh sách thẻ nháp của `W1` kèm giờ gợi ý (nếu có). | Người dùng đọc danh sách, gõ bổ sung giờ cho mục thiếu hạn, mở tab `Nhiễu` kiểm tra đối chiếu khi nghi sót, rồi bấm **Duyệt**. | Lịch nhắc được kích hoạt sau khi người dùng bấm Duyệt (hoặc đánh dấu *"Không phải việc"*). | Tự động đặt nhắc không qua xác nhận (`Option C`) không nằm trong phạm vi thiết kế. |
| **`W3` · Xử lý việc gấp trước `20:00` & báo trích sai** | Người dùng lưu ghi chú có hạn trước `20:00` hoặc phát hiện bản nháp sai giờ. | Ghi chú mới lưu trong ngày và phản hồi lỗi từ người dùng. | Hiện tại chưa có nhắc sớm trước `20:00` và chưa có luồng gom lỗi trích sai về đội phát triển. | Đạt mục tiêu khi ca hạn trong ngày được nhắc trước giờ hẹn và lỗi trích sai được ghi nhận ẩn danh cho QA. | Các đầu việc dài hạn nhiều tuần không có ngày giờ cụ thể trong tuần hiện tại. |

- **Triệu chứng quan sát được:**
  - *Ai & bước nào:* Người dùng thử nghiệm nguyên mẫu tại bước **rà Inbox (`W2`)** và **xử lý việc gấp trước `20:00` (`W3`)**.
  - *Dấu hiệu quan sát được:* Người thử **khựng 3–4 giây** khi phải tự gõ tay giờ cho các mục thiếu hạn, đồng thời phải **mở tab phụ đối chiếu lại ảnh gốc** để chắc AI không lọc nhầm hoặc trích sai; với việc có hạn trước `20:00`, thông báo cuối ngày không kịp nhắc.
  - *Đơn vị 1 ca & quy tắc tính:* `1 đầu việc / ảnh chụp được người dùng lưu trong ngày` (tính từ lúc lưu đến khi bấm Duyệt, Bỏ qua hoặc Xóa). **Quy tắc đưa vào / loại ra:** hai ảnh chụp trùng lặp cho cùng một việc trong vòng 10 phút chỉ tính `1` ca; ảnh người dùng tự xóa ngay trong ngày (chụp nhầm màn hình) không tính vào mẫu số độ chính xác; ca ngoại lệ ảnh mờ gắn cờ `Cần kiểm tay` được theo dõi riêng để không bị che khuất trong số trung bình.

---

## 2. Chẩn đoán 5 vùng & chọn framework

| Vùng | Trạng thái | Tín hiệu đã thấy | Điều chưa biết (cần đo) |
|---|---|---|---|
| **Sẵn sàng** | `Chưa đủ dữ liệu` | Đã có nguyên mẫu giao diện `Option B` (Lab 19) và mô tả quy trình rõ, nhưng chưa tích hợp OCR thật và chưa khóa checklist ẩn thông tin nhạy cảm trên ảnh chụp. | Tỷ lệ ảnh mờ/thiếu sáng trong thực tế và mức độ sẵn sàng cấp quyền đọc ảnh của người dùng pilot. |
| **Workflow** | `Có tín hiệu` | Ở `W2`, người thử khựng `3–4 giây` khi gõ tay giờ cho 2 mục thiếu hạn; ở `W3`, chưa có cơ chế nhắc sớm nếu hạn rơi trước `20:00`. | Tỷ lệ ca có hạn gấp trước `20:00` trên tổng đầu việc hằng tuần của 15–20 người dùng. |
| **Con người** | `Có tín hiệu` | Người dùng `U1` đánh giá cao banner *"Lịch nhắc chỉ bật sau khi bấm Duyệt"* (giữ quyền làm chủ), nhưng ngại thao tác gõ tay lặp lại ở các ô thiếu giờ. | Tỷ lệ người dùng duy trì thói quen mở Inbox `20:00` liên tục sau ngày thứ 7 và ngày thứ 14. |
| **Tin cậy** | `Có tín hiệu` | Cả hai người thử `U1, U2` đều tự mở tab `Nhiễu đã lọc` hoặc chuyển màn hình để đối chiếu lại ảnh/lịch gốc vì chưa thấy căn cứ trích xuất ngay trên thẻ duyệt. | Tỷ lệ trích sai hạn hoặc lọc nhầm ảnh học tập trên tập `≥ 100` ảnh thật (`Chưa đo`). |
| **Đo lường** | `Chưa đủ dữ liệu` | Mới có dữ liệu định tính từ các phiên kiểm thử nguyên mẫu có người điều phối ở Lab 19; chưa đo baseline năng suất & độ tin cậy trên dữ liệu dùng thật. | Baseline thực tế của tỷ lệ duyệt Inbox, thời gian xử lý mỗi thẻ và tỷ lệ phải sửa hạn. |

### Lựa chọn framework và lý do
- **Mollick (`Just Me / Delegated / Automated`):** Dùng cho vùng **Workflow & Con người (`A1`)** để phân ranh trách nhiệm rõ: giữ bước rà & đặt lịch ở mức `Delegated` (AI trích sẵn + gợi ý 3 chip giờ nhanh, người dùng bấm chốt), còn việc gấp trước `20:00` dùng nhắc sớm có người xác nhận chứ **không** đẩy lên `Automated` tự đặt lịch như Option C (từng khiến người thử giật mình khi lịch tự bật).
- **Chuỗi kiểm soát tin cậy (`Trước – Trong – Sau`):** Dùng cho vùng **Tin cậy (`A2`)** để chặn lỗi theo 3 lớp: che vùng nhạy cảm (*Trước*), gắn trích đoạn/ảnh thu nhỏ đối chiếu ngay trên thẻ (*Trong*), và nút *"Không phải việc / Sửa hạn"* chuyển log ẩn danh về hàng QA của AI Lead (*Sau*).

---

## 3. Khối A · Chẩn đoán và can thiệp

| Mã & Triệu chứng · Vùng · Workflow | Bằng chứng và nguyên nhân gốc (kèm hạn chế) | Framework & can thiệp cụ thể | Chỉ số liên kết (Khối B) |
|---|---|---|---|
| **`A1`:** Người dùng khựng `3–4 giây` khi gõ tay giờ thiếu hạn và lo sót việc hạn trước `20:00`.<br>*(Workflow · Con người — `W2, W3`)* | **Nguyên nhân gốc:** Thiếu thao tác chọn giờ nhanh (1 chạm) tại ô thiếu hạn và thiếu luồng cảnh báo sớm cho đầu việc gấp trước `20:00`.<br>**Bằng chứng:** Quan sát 2 phiên thử nghiệm nguyên mẫu Lab 19 (`n = 2` người thử ẩn danh `U1, U2`): `U1` khựng 3–4 giây ở 2 mục thiếu hạn; `U2` đề xuất giữ giao diện Inbox B nhưng mượn chip chọn giờ nhanh của C.<br>**Hạn chế:** Quan sát trên nguyên mẫu tĩnh cỡ mẫu nhỏ (`n = 2`), chưa có số đo thời gian trung vị khi dùng hằng ngày. | **Mollick (`Delegated` có ranh giới):** Bổ sung 3 chip chọn giờ nhanh (`19:00`, `21:00`, `09:00 mai`) ngay trên thẻ `W2` và bật bộ lọc phát hiện từ khóa hạn trong ngày (`< 4 giờ` trước hạn) để nhắc sớm tại `W3`.<br>**Owner:** `Đạt` (luồng UI) + `Mai` (luật bắt hạn gấp).<br>**Dấu hiệu xong:** Thẻ thiếu hạn có chip 1 chạm và ca gấp có nhắc sớm trước giờ mở pilot. | `M1`, `M2`, `M4` |
| **`A2`:** Người dùng phải mở tab phụ hoặc chuyển màn đối chiếu lại ảnh gốc khi nghi AI trích sai.<br>*(Tin cậy — `W1, W2`)* | **Nguyên nhân gốc:** Thẻ duyệt thiếu căn cứ trích xuất từ ảnh/ghi chú gốc và thiếu nút báo sai 1 chạm đẩy về hàng QA.<br>**Bằng chứng:** Trong kiểm thử Lab 19 (`n = 2` phiên), `U1` chủ động mở tab `Nhiễu đã lọc (1)` kiểm tra ảnh slide; ở luồng tự động, `U2` phải qua lại 2 màn hình để đối chiếu lịch nghi sai trước khi bấm Hoàn tác.<br>**Hạn chế:** Mới đo trên kịch bản mẫu cố định, chưa có tỷ lệ lỗi OCR trên ảnh thực tế của người dùng (`Chưa đo`). | **Chuỗi kiểm soát tin cậy:** Đính kèm ảnh thu nhỏ / đoạn chữ trích xuất ngay trên thẻ duyệt (`W2`), bổ sung nút *"Không phải việc / Sửa hạn"* đẩy về bảng lỗi hằng tuần cho AI Lead, và hoàn tất bước che SĐT/dữ liệu nhạy cảm trước khi OCR.<br>**Owner:** `Mai` (QA & prompt) + `Đạt` (quy trình che PII).<br>**Dấu hiệu xong:** 100% thẻ duyệt hiện trích đoạn gốc và lưu được phản hồi sửa lỗi ẩn danh. | `M3`, `M5` |

---

## 4. Thiết kế can thiệp: AS-IS → TO-BE, bàn giao và kiểm soát

### Luồng trước (`AS-IS`) và sau (`TO-BE`)
| Bước | Trước (`AS-IS` · Lab 19) | Sau (`TO-BE` · Sửa cho pilot) | Việc của Người vs AI |
|---|---|---|---|
| `W1` · Lưu & gom | Chụp ảnh / lưu note; đến `20:00` gom vào danh sách, ảnh lọc tách sang tab riêng nên dễ bị nghi sót. | Vẫn gom `20:00`, nhưng che PII trước khi OCR và gắn sẵn thẻ trích đoạn chữ gốc + phân loại `Cần duyệt / Nhiễu`. | **AI:** OCR, che thông tin nhạy cảm, gán nhãn nháp. **Người:** chụp/lưu như thói quen cũ. |
| `W2` · Duyệt & đặt nhắc | Mở Inbox `20:00`, phải gõ tay giờ cho mục thiếu hạn (khựng 3–4s), tự mở tab phụ đối chiếu ảnh. | Hiện ảnh thu nhỏ + trích đoạn gốc ngay trên thẻ; chọn 1 chạm qua 3 chip giờ nhanh rồi bấm **Duyệt** để ghi lịch. | **AI:** gợi ý giờ & trích đoạn (`Delegated`). **Người:** kiểm nhanh và quyết định bấm Duyệt. |
| `W3` · Việc gấp & báo lỗi | Chưa nhắc trước `20:00`; nếu AI sai chưa có luồng gom lỗi về team. | Nếu hạn rơi trong ngày (`< 4h` tới hạn hoặc trước `20:00`), đẩy nhắc sớm dạng cảnh báo nhẹ; nút *"Sửa hạn / Không phải việc"* ghi log lỗi về QA. | **AI:** phát hiện mốc giờ trong ngày & ghi log ẩn danh. **Người:** xác nhận việc gấp và gắn cờ khi AI sai. |

### Kiểm soát tại ba thời điểm, bàn giao và đường lui
| Thời điểm kiểm soát | Cơ chế kiểm soát & điều kiện chặn | Người phụ trách & dấu hiệu theo dõi |
|---|---|---|
| **Trước khi AI xử lý** | Chỉ quét ảnh/note trong thư mục người dùng đã cấp quyền; tự động che vùng SĐT/mã nhạy cảm trước khi gọi OCR; từ chối/gắn nhãn ảnh mờ không đủ độ nét. | `Đạt` (quy trình quyền & che PII) · Theo dõi: `100%` ca mẫu qua bước che PII trước pilot. |
| **Khi có đầu ra AI (`W2, W3`)** | Tách rạch ròi **tạo nháp** (AI gợi ý + chip giờ + trích đoạn ảnh gốc) với **phê duyệt** (người dùng bấm Duyệt mới kích hoạt lịch); nếu thiếu căn cứ giờ/ngày thì giữ trống và gắn nhãn `Cần kiểm tay`, không tự đoán. | `Người dùng cuối` duyệt tại phiên `20:00` (hoặc khi có cảnh báo `< 4h`); không có trường hợp AI tự chốt lịch không qua người. |
| **Sau khi dùng đầu ra (`W3` QA)** | Nút 1 chạm *"Không phải việc / Sửa hạn"* ghi log ẩn danh về bảng lỗi tuần; rà mẫu ngẫu nhiên 20 ca/tuần. Nếu cùng loại lỗi lặp quá ngưỡng `M5 ≥ 10%`, tắt lọc ẩn tự động và quay về danh sách thô/nhắc thủ công. | `Mai` (đóng lỗi thứ Sáu hằng tuần, cập nhật bộ kiểm thử & prompt v2/v3). |

- **Tóm tắt bàn giao:** Chuyển giao lúc `20:00` (hoặc ngay khi phát hiện hạn `< 4h`); gói chuyển gồm *tên việc nháp + hạn gợi ý + ảnh thu nhỏ/trích đoạn gốc + 3 chip giờ*; hạn xác nhận trong buổi tối cùng ngày; quá hạn không có phản hồi thì giữ ở trạng thái chờ sang ngày hôm sau chứ **không tự bật nhắc sai**.

---

## 5. Khối B · Đo lường và quyết định

| Mã & Tên chỉ số | Cấp & Định nghĩa | Công thức & Đơn vị | Baseline | Target & Ngưỡng | Dữ liệu đo & Kỳ đo | Owner & Hành động nếu xấu |
|---|---|---|---|---|---|---|
| **`M1` · Tỷ lệ hoàn tất duyệt Inbox `20:00`** | **Workflow:** Phản ánh mức người dùng thật sự dùng quy trình mới hằng tối. | `(Số phiên mở Inbox có ≥ 1 lượt bấm Duyệt ÷ Tổng số phiên gửi thông báo 20:00) × 100` (`%`) | `Chưa đo` *(sẽ đo tuần 1–2 trên 15–20 người dùng pilot; kiểm tra log ẩn danh mỗi ngày)* | Target `≥ 65%`; Ngưỡng xấu `< 40%` trong 7 ngày liên tiếp | Nhật ký sự kiện ẩn danh của app pilot, tổng hợp **hằng tuần** | **Owner:** `Đạt`. **Nếu xấu:** Rút ngắn số thẻ hiển thị tối đa 5 thẻ/tối, phỏng vấn nhanh 3 người bỏ mở Inbox để đổi khung giờ nhắc. |
| **`M2` · Thời gian xử lý 1 thẻ thiếu hạn** | **Workflow:** Đo trực tiếp hiệu quả xóa điểm khựng `3–4 giây` ở `A1`. | `Trung vị (giây) từ lúc mở thẻ đến khi bấm Duyệt hoặc Bỏ qua` (`giây/thẻ`) | `Chưa đo` *(mới có quan sát khựng 3–4s trên `n=2` ca mẫu; đo baseline tuần 1 trước/sau bật chip)* | Target `≤ 4 giây/thẻ`; Ngưỡng xấu `> 8 giây/thẻ` | Bộ đếm thời gian thao tác ẩn danh trên giao diện `W2`, đo **hằng tuần** | **Owner:** `Đạt`. **Nếu xấu:** Giảm bớt trường bắt buộc điền tay, chỉ giữ 1 chạm chọn 3 chip giờ mặc định. |
| **`M3` · Tỷ lệ trích đúng đầu việc & hạn** | **Sản phẩm:** Đo chất lượng đầu ra thô của mô hình AI trước khi người sửa (`A2`). | `(Số thẻ người dùng bấm Duyệt giữ nguyên nội dung & hạn ÷ Tổng thẻ AI trích xuất) × 100` (`%`) | `Chưa đo` *(đo trước trên `100` ảnh ẩn danh ở tuần 1 trước khi mở pilot)* | Target `≥ 85%`; Ngưỡng xấu `< 70%` | Bảng đối chiếu nhãn mẫu 100 ảnh + log sửa tay hằng tuần (tách riêng đầu ra thô vs sau duyệt) | **Owner:** `Mai`. **Nếu xấu:** Tạm khóa tự trích trên ảnh mờ, chuyển sang gắn cờ `Cần kiểm tay` và tinh chỉnh prompt trích ngày/giờ. |
| **`M4` · Tỷ lệ việc gấp trước `20:00` được nhắc kịp** | **Workflow:** Đo hiệu quả lấp lỗ hổng `W3` cho ca có hạn trong ngày. | `(Số ca hạn trước 20:00 có cảnh báo sớm đúng hạn ÷ Tổng ca hạn trước 20:00 được lưu) × 100` (`%`) | `0%` *(trong AS-IS chưa có luồng nhắc trước 20:00)* | Target `≥ 90%`; Ngưỡng xấu `< 75%` hoặc phát sinh phản hồi trễ việc | Log sự kiện `W3` kết hợp khảo sát ngắn cuối tuần trên nhóm pilot | **Owner:** `Đạt` & `Mai`. **Nếu xấu:** Chuyển mọi ghi chú chứa từ khóa *"hôm nay / gấp / giờ cụ thể"* sang chế độ nhắc ngay lập tức thay vì đợi `20:00`. |
| **`M5` · Tỷ lệ lọc nhầm hoặc sai nghiêm trọng** | **Sản phẩm:** Chặn rủi ro AI lọc nhầm việc thật thành nhiễu hoặc tự tạo lịch sai (`A2`). | `(Số ca người dùng báo lọc nhầm việc thật + ca đặt sai lịch ÷ Tổng ca xử lý) × 100` (`%`) | `Chưa đo` *(đo trong tuần 1 trên `100` ca mẫu + log báo lỗi pilot)* | Target `< 5%` lọc nhầm và `0` ca tự đặt sai không qua duyệt; Ngưỡng dừng `≥ 10%` | Nút báo lỗi *"Không phải việc / Sửa hạn"* + kiểm mẫu 20 ca/tuần | **Owner:** `Mai`. **Nếu xấu:** Tắt bộ lọc ẩn tự động (đưa toàn bộ ảnh ra danh sách chờ duyệt) để tránh bỏ sót việc thật. |

- **Quy tắc so sánh trước–sau:** Mọi kỳ đo giữ nguyên định nghĩa `1 ca` và quy tắc loại trừ (Mục 1); tách riêng chất lượng **đầu ra AI thô** (`M3`, trước khi người sửa) khỏi **kết quả sau người duyệt** (`M1, M2`); nhóm ca ngoại lệ ảnh mờ (`Cần kiểm tay`) đếm tách riêng để không làm lệch số trung bình.

---

## 6. Lộ trình 30–60–90 ngày và luật quyết định

### Lộ trình 30–60–90 ngày
| Mốc | Việc phải hoàn thành | Người phụ trách | Điều kiện qua mốc | Việc làm nếu không qua |
|---|---|---|---|---|
| **30 ngày** *(Sửa & chạy thử kiểm soát)* | Hoàn tất chip chọn giờ nhanh (`A1`), gắn trích đoạn gốc + nút báo sai (`A2`), chốt che PII và đo xong baseline `100` ảnh + `2` tuần pilot trên `15–20` người. | `Đạt` (UI/pilot & PII), `Mai` (eval `100` ảnh & QA) | `M3 ≥ 85%` trên 100 ảnh trước pilot; `M1 ≥ 65%`, `M5 < 5%` trong 2 tuần pilot. | Nếu `M3 < 70%` hoặc `M5 ≥ 10%`: **dừng mở rộng**, tắt bộ lọc ẩn tự động, giữ ở chế độ chỉ trích văn bản ghi chú chữ (tạm bỏ OCR ảnh). |
| **60 ngày** *(Ổn định thói quen & đánh giá lại)* | Tối ưu luồng `W3` cho việc gấp trước `20:00`, thu đủ dữ liệu 4 tuần dùng thật của `≥ 20` người và đối chiếu tỷ lệ sót việc so với tuần đầu. | `Đạt` (vận hành pilot), `Mai` (cập nhật prompt theo log sửa) | `M1 ≥ 65%` duy trì 4 tuần, `M2 ≤ 4s`, `M4 ≥ 90%`, `M5 < 5%`. | Nếu `M1 < 40%` (người dùng bỏ mở Inbox `20:00`): đổi điểm chạm sang nhắc theo phiên sáng/chiều hoặc dừng dự án nếu không giữ được thói quen. |
| **90 ngày** *(Quyết định mở rộng)* | Đánh giá tổng hợp hiệu quả giảm sót việc, chi phí vận hành OCR/LLM mỗi người dùng/tháng và hoàn tất rà soát tuân thủ trước khi nhân rộng. | `Đạt` & `Mai` báo cáo Cố vấn sản phẩm | Đủ cả `M1–M5` đạt target trong 60 ngày liên tiếp và chi phí API nằm trong ngân sách được duyệt. | Chốt giữ ở quy mô nhóm nhỏ hoặc **Dừng** phát triển tiếp nếu chi phí duy trì cao hơn giá trị tiết kiệm thời gian. |

### Luật quyết định: Tiếp tục / Sửa / Dừng (theo thứ tự ưu tiên)
1. **Ưu tiên Chất lượng & Tin cậy trước Tốc độ:** Không mở rộng dù `M1` (tỷ lệ dùng) hay `M2` (tốc độ) đạt tốt nếu chỉ số chất lượng/tin cậy (`M3 < 70%` hoặc `M5 ≥ 10%`) chưa đạt ngưỡng an toàn.
2. **DỪNG / THU HẸP NGAY:** Khi `M5 ≥ 10%` (lọc nhầm việc thật hoặc sai nghiêm trọng) trong `7 ngày` hoặc có sự cố lộ thông tin nhạy cảm từ ảnh chụp → `Mai` tắt ngay tính năng lọc ẩn/OCR tự động, `Đạt` thông báo người dùng chuyển về nhắc thủ công và kiểm tra lại trong `48 giờ`.
3. **SỬA / ĐO LẠI:** Khi `M3` trong vùng `70%–84%` hoặc `M1` dưới `65%` hoặc còn thiếu baseline (trạng thái hiện tại trước pilot) → giữ ở phạm vi `15–20` người, sửa đúng bước gây nghẽn (`A1, A2`) và đo lại sau `14 ngày`.
4. **TIẾP TỤC (trong pilot → mở rộng):** Chỉ chuyển từ pilot sang mở rộng khi đạt đồng thời `M3 ≥ 85%`, `M5 < 5%`, `M1 ≥ 65%` và `M4 ≥ 90%` qua trọn kỳ đo `30 ngày` liên tiếp.
