# Memo Quyết Định · Sương Mai (AI Adoption & Change Management)

- **Gửi:** Cố vấn sản phẩm & Nhóm Sương Mai
- **Từ:** Lê Tuấn Đạt (`2A202603949`) & Đỗ Thanh Mai (`2A202603862`)
- **Phạm vi:** Trợ lý **Sương Mai (Option B — Inbox Cuối Ngày Co-Creation)** cho nhóm sinh viên và người đi làm trẻ trên 3 workflow (`W1` gom Inbox 20:00, `W2` duyệt đặt lịch, `W3` nhắc việc gấp & báo lỗi).

## Quyết định đề xuất: SỬA (đề xuất có điều kiện trước khi mở pilot 30 ngày)

Nhóm đề xuất **chưa mở rộng ngay mà Sửa 2 điểm nghẽn thiết kế (`A1, A2`) và đo baseline trên 100 ảnh ẩn danh trước khi chạy pilot 30 ngày trên 15–20 người dùng**. Đây là **đề xuất có điều kiện**, không phải kết luận đã đạt kết quả pilot, vì hiện tại nhóm chưa có số đo thực tế hằng ngày cho tỷ lệ duyệt (`M1`), thời gian xử lý (`M2`) và độ chính xác OCR (`M3`).

1. **Triệu chứng và nguyên nhân gốc:** Trong kiểm thử nguyên mẫu (`W2, W3`), người dùng khựng `3–4 giây` khi gõ tay giờ cho mục thiếu hạn, phải mở tab phụ đối chiếu lại ảnh gốc vì nghi lọc nhầm, và chưa được nhắc kịp cho việc có hạn trước `20:00`. Qua quét 5 vùng, nhóm xác định 2 nguyên nhân gốc: (`A1`) thiếu chip chọn giờ nhanh 1 chạm và thiếu luồng nhắc sớm việc gấp; (`A2`) thẻ duyệt thiếu trích đoạn/ảnh gốc đối chiếu và thiếu nút báo sai 1 chạm.
2. **Bằng chứng và framework:** Dựa trên quan sát `2` phiên thử nghiệm nguyên mẫu Lab 19 (ẩn danh `U1, U2`), cả hai người dùng đều ưu tiên quyền tự bấm Duyệt nhưng gặp vướng ở thao tác gõ tay và đối chiếu ảnh; tuy nhiên cỡ mẫu còn nhỏ (`n = 2`), chưa phản ánh lỗi OCR thật. Nhóm áp dụng **Mollick** để giữ ranh giới `Delegated` (AI gợi ý chip giờ nhanh, người bấm chốt) cho `A1` và **Chuỗi kiểm soát tin cậy** (che PII trước OCR – đính kèm trích đoạn gốc trên thẻ – nút báo lỗi đẩy về QA) cho `A2`.
3. **Can thiệp chính:** Cập nhật `W2` bổ sung 3 chip chọn giờ nhanh + ảnh thu nhỏ đối chiếu + nút *"Không phải việc / Sửa hạn"*, và bổ sung nhắc sớm ở `W3` cho ca hạn trước `20:00` (phụ trách: `Đạt` phần luồng UI/PII, `Mai` phần bộ kiểm thử & QA; hoàn thành trước ngày mở pilot).
4. **Căn cứ quyết định & ưu tiên chỉ số:** Chỉ cho phép mở pilot sau khi đạt `M3 ≥ 85%` trên `100` ảnh mẫu ẩn danh. Trong pilot, nhóm **ưu tiên chất lượng và độ tin cậy (`M3, M5`) hơn tốc độ (`M2`)**: nếu `M5 ≥ 10%` (lọc nhầm việc thật hoặc đặt sai lịch) thì **Dừng/thu hẹp ngay** về ghi chú chữ, không mở rộng dù tỷ lệ mở Inbox (`M1`) có cao.
5. **Việc tiếp theo:**
   - **Ngày 1–7 (`Mai` & `Đạt`):** Che PII mẫu, bổ sung chip chọn giờ nhanh + trích đoạn gốc trên thẻ duyệt, và chạy đo baseline `M3` trên `100` ảnh ẩn danh.
   - **Ngày 8–21 (`Đạt` vận hành, `Mai` rà QA mỗi thứ Sáu):** Chạy pilot trên `15–20` người dùng, đo đủ `M1–M5` (`M1 ≥ 65%`, `M2 ≤ 4s`, `M4 ≥ 90%`, `M5 < 5%`).
   - **Ngày 30 (họp chốt):** Đối chiếu số đo thật với dashboard [`dashboard-v2.md`](dashboard-v2.md) để quyết định **Tiếp tục** mở rộng lên mốc 60 ngày hoặc **Dừng/thu hẹp**.

---

*Khai báo sử dụng AI (theo `RULES.md`):* Nhóm sử dụng trợ lý AI để rà đủ 5 vùng chẩn đoán, gợi ý cấu trúc bảng 2 cấp `M1–M5` và phản biện tính liên kết `A# → M# → Memo`; nhóm đã tự kiểm tra lại toàn bộ số liệu quan sát từ Lab 19 (`n = 2` phiên ẩn danh), đánh dấu rõ `Chưa đo` cho mọi chỉ số chưa có baseline thật và tự chốt ngưỡng quyết định.
