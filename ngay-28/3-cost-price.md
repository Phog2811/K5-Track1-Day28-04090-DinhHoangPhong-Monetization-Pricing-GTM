# Trạm 3 · Chi phí và giá (ô 2, phần số)

Cách làm: [docs/05](../docs/05-tram-3-chi-phi-va-gia.md). Mọi số chép từ [`3-cost-price.xlsx`](3-cost-price.xlsx), tab `cost` và `price` (in bằng `py scripts/tom_tat.py`). Một khách = một trung tâm cỡ vừa, một tháng.

## Sáu con số

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí mỗi job (chia cho job hoàn thành) | 1.821đ / hội thoại hoàn thành | cost, B40 |
| Giá sàn (3 ×) | 5.462đ / hội thoại hoàn thành | price, B23 (mỗi job) hoặc B24 (mỗi đơn vị tính tiền) |
| Giá trần (cách bạn chọn) | 6.000đ / hội thoại hoàn thành (12.600.000đ / tháng, theo nhân công) | price, B29 (một tháng) hoặc B30 (mỗi đơn vị tính tiền) |
| Giá bán đề xuất | 5.900đ / hội thoại hoàn thành | price, B6 |
| Biên lãi gộp | 69,1% | price, B21 |
| Ngưỡng sống còn | 54,0% containment | price, B34 |
| Eval hiện tại | 70,0% containment | price, B33 |

## Số đi kèm

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí AI một job, không cache (USD) | 0,0500 USD | cost, B19 |
| Chi phí AI một job, có cache (USD) | 0,0258 USD | cost, B20 |
| Cache tiết kiệm | 48,4% | cost, B21 |
| Tổng chi phí một tháng | 3.823.392đ | cost, B38 |
| Chi phí mỗi job thử | 1.274đ | cost, B39 |

Bốn lớp một tháng: API 2.012.400đ (tính trên 3.000 cuộc thử, vì cuộc phải chuyển người vẫn tốn tiền mô hình) · retry 160.992đ (8%, ước tính) · hạ tầng 1.200.000đ · HITL (QA nội bộ 150 cuộc × 3 phút) 450.000đ. Nếu chia nhầm cho 3.000 cuộc thử thì chi phí mỗi job thấp hơn thực tế 30%.

Doanh thu 12.390.000đ/tháng (5.900đ × 2.100), lãi gộp 8.566.608đ. Biên 69,1% nằm trong khoảng 60–85%, không có dấu hiệu bỏ sót chi phí.

## Biến thể HITL

- Chọn: A
- Lý do (một câu): Ca chuyển người (900 cuộc/tháng) do tư vấn viên ca ngày của trung tâm xử lý, vì nếu mình nhận về (biến thể B, thêm 5.400.000đ/tháng) thì chi phí mỗi job thành 4.392đ, giá sàn 13.176đ vượt xa giá trần 6.000đ (tab `cost`, nháp G32–H35), tức không có giá nào vừa có lãi vừa rẻ hơn thuê người.

## Giá trần: chọn cách nào

- Lý do chọn: Theo nhân công ra 9,0–12,6 triệu/tháng (50–70% của 18 triệu lương 2 tư vấn viên), theo giá trị ra 32,4–81,0 triệu/tháng (10–25% của 324 triệu học phí từ 180 lịch học thử × 30% × 6 triệu), chênh khoảng 6 lần; chọn theo nhân công vì giám đốc trung tâm tự kiểm được ngay bằng bảng lương của chính họ, còn con số 324 triệu cần attribution mà mình chưa chứng minh được (Trạm 2).

## Ngưỡng sống còn

- Một câu: Ở giá 5.900đ và biến thể A (chi phí tháng không đổi theo containment, doanh thu = giá × 3.000 × containment), containment phải đạt ít nhất 54,0% để biên lãi gộp còn 60%; eval hiện tại 70,0%, dư 16 điểm, nên không cần đổi giá hay biến thể, nhưng containment là biến làm gãy mô hình: tụt 10 điểm xuống 60% thì biên còn 64,0%, xuống 50% thì còn 56,8% (tab `price`, nháp G32–H36), nên tháng 1 phải đo containment riêng từng trung tâm.

Phép giải: 1 − 3.823.392 ÷ (5.900 × 3.000 × c) = 60% ⇒ c = 3.823.392 ÷ (0,4 × 5.900 × 3.000) = 54,0% (công thức ở `price!B34`).
