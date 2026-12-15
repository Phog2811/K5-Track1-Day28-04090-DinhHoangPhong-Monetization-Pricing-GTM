# Bằng chứng 1 · Rủi ro và trách nhiệm (khung Day 22)

Sản phẩm: Trợ lý tư vấn buổi tối cho trung tâm tiếng Anh (bài A, tình huống giả định). Dùng khung Harm Map của Day 22: ai bị hại, loại tác hại, lớp hay lỗi, guardrail và người trong vòng. Cập nhật 15/12/2026.

## Bảng rủi ro

| # | Tình huống sai | Ai bị hại | Loại tác hại | Lớp hay lỗi | Guardrail và người trong vòng | Ai chịu |
|---|---|---|---|---|---|---|
| R1 | Trợ lý báo học phí, ưu đãi cũ hoặc sai | Phụ huynh (trả sai tiền), trung tâm (mất uy tín) | Thiệt hại tiền · mất niềm tin | Dữ liệu: bảng học phí chưa cập nhật | Trợ lý chỉ đọc bảng học phí trung tâm duyệt, bảng có ngày hiệu lực; QA đọc 5% số cuộc mỗi tháng | Trung tâm giữ đúng giá niêm yết cho phụ huynh; startup không tính tiền cuộc đó và gửi tin đính chính trong 24 giờ |
| R2 | Trợ lý tự hứa giảm giá, cam kết đầu ra ("đảm bảo IELTS 6.5") | Phụ huynh, trung tâm | Cam kết sai, rủi ro khiếu nại | Mô hình: trả lời ngoài phạm vi | Danh sách chủ đề cấm (giảm giá riêng, cam kết điểm, hoàn tiền): gặp là chuyển người | Startup (lỗi sản phẩm); trung tâm quyết có giữ cam kết hay không |
| R3 | Không chuyển người khi phụ huynh đã đòi gặp người, hoặc đang bức xúc | Phụ huynh | Mất phẩm giá, mất khách | Luật chuyển người | Từ khoá và ý định "gặp người", "khiếu nại" bật cờ chuyển ngay; QA soát riêng các cuộc có từ khoá này | Startup |
| R4 | Lộ thông tin phụ huynh, học viên (tên, Zalo, tuổi, trình độ của con) | Phụ huynh, học viên nhỏ tuổi | Riêng tư | Hệ thống: log, quyền truy cập | Log mã hoá, xoá sau 90 ngày; chỉ trung tâm đó xem được log của mình; không đưa log vào huấn luyện | Startup là bên xử lý, trung tâm là bên kiểm soát dữ liệu (Nghị định 13/2023/NĐ-CP) |
| R5 | Trợ lý đặt lịch học thử trùng giờ hoặc lớp đã đầy | Phụ huynh (đi không), trung tâm | Mất thời gian, mất khách | Dữ liệu lịch | Chỉ đặt vào khung giờ lấy từ lịch EduManager; ca không chắc thì ghi "chờ xác nhận" | Startup nếu lỗi đồng bộ; trung tâm nếu lịch nhập sai |

## Quyền dừng

| Ai | Dừng cái gì | Bằng cách nào |
|---|---|---|
| Giám đốc trung tâm | Tắt trợ lý cho trung tâm mình ngay lập tức | Nút tắt trong mục lead của EduManager; Zalo OA quay về trả lời bằng người |
| Startup (Đinh Hoàng Phong) | Tắt trợ lý ở một trung tâm hoặc toàn bộ khi chạm luật dừng | Theo [luật dừng](2-cong-luat-dung.md) |
| EduManager | Gỡ nút bật khỏi phần mềm của họ | Theo hợp đồng đối tác, báo trước cho trung tâm |
