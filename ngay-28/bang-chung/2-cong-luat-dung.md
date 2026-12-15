# Bằng chứng 2 · Chuỗi cổng và luật dừng (khung Day 23)

Sản phẩm: Trợ lý tư vấn buổi tối cho trung tâm tiếng Anh (bài A, tình huống giả định). Dùng khung mức tự động và cổng của Day 23. Ngày 0 = 15/12/2026. Ngưỡng chốt trước khi có số tháng đầu, không sửa sau khi thấy số.

## Mức tự động theo chặng

| Chặng | Mức tự động | Trợ lý được làm gì | Người làm gì |
|---|---|---|---|
| Tháng 1 (5 trung tâm chạy thử) | Mức 2: tự trả lời trong phạm vi, có giám sát | Trả lời học phí, lịch, kiểm tra trình độ, đặt học thử từ bảng trung tâm duyệt | Founder đọc lại 150 cuộc mỗi trung tâm; tư vấn viên ca ngày xử lý ca chuyển |
| Tháng 2–3 (30 trung tâm) | Mức 2, QA giảm về 5% số cuộc | Như trên | QA 5%; trung tâm xử lý ca chuyển |
| Tháng 4+ | Chỉ mở chủ đề mới (ví dụ báo giá combo) khi qua cổng 3 | | |

## Cổng

| Cổng | Khi nào xét | Điều kiện qua | Không qua thì |
|---|---|---|---|
| Cổng 1 · từ chạy thử sang thu tiền (mỗi trung tâm) | Cuối 30 ngày chạy thử | Containment ≥ 60% (cao hơn ngưỡng sống còn 54% để có đệm), 0 lần báo sai học phí bị khiếu nại, trung tâm đồng ý trả tiền | Kéo dài chạy thử 14 ngày và sửa bảng dữ liệu; vẫn không qua thì dừng ở trung tâm đó |
| Cổng 2 · từ 5 lên 30 trung tâm | 15/01/2027 | ≥ 4/5 trung tâm qua cổng 1; retry đo thật ≤ 16% (gấp đôi giả định 8%, biên vẫn 67,8%) | Ở lại 5 trung tâm, không nhận thêm qua EduManager |
| Cổng 3 · mở ngách hoặc chủ đề mới | 15/03/2027 trở đi | ≥ 25 trung tâm trả tiền, rời bỏ < 5%/tháng, biên lãi gộp ≥ 60% | Không mở rộng |

## Luật dừng

| # | Khi nào | Làm gì | Ai quyết |
|---|---|---|---|
| D1 | Containment một trung tâm dưới 54% hai tuần liền | Tắt trợ lý ca đó, quay về người trực; sửa bảng dữ liệu rồi mới bật lại | Đinh Hoàng Phong |
| D2 | 1 lần báo sai học phí hoặc hứa giảm giá bị phụ huynh khiếu nại | Tắt chủ đề đó (ví dụ trả lời học phí) ở trung tâm đó trong 24 giờ, đính chính, xem lại bảng | Đinh Hoàng Phong, báo giám đốc trung tâm |
| D3 | Bất kỳ sự cố lộ dữ liệu phụ huynh | Tắt toàn bộ hệ thống, báo trung tâm và cơ quan chức năng theo Nghị định 13/2023/NĐ-CP | Đinh Hoàng Phong |
| D4 | Biên lãi gộp toàn bộ dưới 50% một tháng | Dừng nhận trung tâm mới, xem lại giá hoặc tỷ lệ chia EduManager | Đinh Hoàng Phong |

Rút lại thế nào: trợ lý chỉ ngồi trên Zalo OA và fanpage của trung tâm, nên tắt trợ lý là Zalo OA quay về trả lời bằng người như trước; không có dữ liệu nào bị khoá lại ở phía startup.
