# Bằng chứng 3 · Operating dashboard (khung Day 27)

Sản phẩm: Trợ lý tư vấn buổi tối cho trung tâm tiếng Anh (bài A, tình huống giả định). Dùng khung ba tầng của Day 27: báo sớm, vận hành, kết quả. Cập nhật 15/12/2026.

Cột "Hiện" lấy **số của đề bài A cho một trung tâm điển hình**, chưa phải số đo của khách thật. Chỉ số nào đề không cho số thì để XÁM, sẽ đo từ tháng 1. Ngưỡng nối với tab `price` và `channel` của [`3-cost-price.xlsx`](../3-cost-price.xlsx).

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | L1 | Containment mỗi trung tâm (cuộc tự xong ÷ cuộc thử) | 70% (Đề bài A, eval và chạy thử) | Xanh ≥ 60% · Vàng 54–60% · Đỏ < 54% (ngưỡng sống còn `price!B34`) | Log Zalo OA, fanpage | O1, G2 | XANH |
| BÁO SỚM | L2 | Tỷ lệ giới thiệu từ EduManager → chạy thử | Chưa có | Xanh ≥ 30% · Vàng 15–30% · Đỏ < 15% | EduManager | G1 | XÁM |
| VẬN HÀNH | O1 | Biên lãi gộp mỗi trung tâm | 69,1% (`price!B21`) | Xanh ≥ 60% · Vàng 50–60% · Đỏ < 50% | Tự tính từ log và hoá đơn mô hình | G2 | XANH |
| VẬN HÀNH | O2 | Tỷ lệ retry | 8% (Đề bài A, ước tính) | Xanh ≤ 10% · Vàng 10–16% · Đỏ > 16% (16% thì biên còn 67,8%, `cost!H37`) | Log lỗi, timeout | O1 | XÁM (chưa đo thật) |
| VẬN HÀNH | O3 | Cuộc QA có lỗi (sai học phí, hứa ngoài phạm vi, không chuyển khi phải chuyển) | Chưa có | Xanh 0 · Vàng 1–2 cuộc trên 150 · Đỏ ≥ 3 hoặc 1 bị khiếu nại (luật dừng D2) | QA 5% | L1 | XÁM |
| KẾT QUẢ | G1 | Trung tâm chạy thử → trả tiền | Chưa có | Xanh ≥ 50% · Vàng 30–50% · Đỏ < 30% | Hợp đồng | | XÁM |
| KẾT QUẢ | G2 | Rời bỏ trung tâm mỗi tháng | Chưa có | Xanh < 5% · Vàng 5–8% · Đỏ > 8% (ngân sách CAC 12 tháng cần khách ở lại) | Hợp đồng | | XÁM |

Đèn bật trước: L1 containment. Nếu L1 một trung tâm chuyển Vàng, xem O3 ở trung tâm đó trước khi đổi giá.
