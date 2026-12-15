# Trạm 1 · Ai trả tiền (ô 1)

Cách làm: [docs/03](../docs/03-tram-1-ai-tra-tien.md). Bài A · Trợ lý tư vấn buổi tối cho trung tâm tiếng Anh (tình huống giả định của đề).

## Hai câu định vị

| Kiểu | Câu định vị | Túi tiền (phần mềm / nhân sự / vận hành) | Ai duyệt chi | Khách đem bạn ra so với |
|---|---|---|---|---|
| Câu A · công cụ, nền tảng | Nền tảng chatbot AI cho trung tâm tiếng Anh, kết nối Zalo OA và fanpage | Phần mềm (khoản nhỏ, cạnh phần mềm quản lý, Zalo OA trả phí) | Chủ trung tâm, thường có kế toán soát | Các chatbot đóng gói giá vài chục USD/tháng (ví dụ Tidio Starter 33 USD/tháng, tra 15/12/2026) và công cụ trả lời tự động có sẵn của Zalo OA |
| Câu B · nhận một phần việc đang có người làm | Tư vấn viên trực tin nhắn buổi tối và cuối tuần cho trung tâm tiếng Anh: trả lời học phí, lịch khai giảng, kiểm tra trình độ, đặt lịch học thử; ca khó chuyển tư vấn viên của trung tâm | Nhân sự (quỹ lương ca tối, cuối tuần) | Giám đốc trung tâm (chủ trung tâm), người ký quỹ lương tư vấn | 2 tư vấn viên ca tối và cuối tuần: 2 × 9.000.000đ = 18.000.000đ/tháng |

## Câu được chọn

- Chọn: B
- Lý do theo túi tiền: Câu B rơi vào túi nhân sự, nơi giám đốc trung tâm đang chi sẵn 18.000.000đ/tháng cho ca tối, nên giá 12,39 triệu/tháng được so với 18 triệu tiền lương (rẻ hơn 31%) chứ không bị so với chatbot 33 USD ở túi phần mềm; người gật đầu cũng là người đang trực tiếp đau vì tin nhắn tối không ai trả lời.

## Lần ngược 4 bước

Cho câu đã chọn.

| Bước | Câu trả lời |
|---|---|
| 1. Việc nào | Trả lời tin nhắn tư vấn trên Zalo OA và fanpage ngoài giờ hành chính: học phí, lịch khai giảng, kiểm tra trình độ, đặt lịch học thử |
| 2. Hôm nay ai làm | 2 tư vấn viên ca tối và cuối tuần của trung tâm |
| 3. Đang tốn bao nhiêu (tiền, giờ công, khách mất) | 18.000.000đ/tháng lương (Đề bài A); khoảng 1.350 trên 3.000 cuộc/tháng (45%) rơi vào 18h–23h và cuối tuần; mỗi lịch học thử đáng kỳ vọng 30% × 6.000.000đ = 1.800.000đ học phí, nên tin nhắn tối trả lời chậm là mất tiền thật. Số khách đang mất vì trả lời chậm: chưa đo, sẽ đo ở tháng 1 |
| 4. Ai duyệt khoản đó | Giám đốc trung tâm (chủ trung tâm), người duyệt quỹ lương tư vấn viên |

## Phạm vi: nói thật

| Việc người đang làm | Sản phẩm nhận / Vẫn để người | Ghi chú |
|---|---|---|
| Trả lời học phí, ưu đãi đang niêm yết | Sản phẩm nhận | Chỉ theo bảng học phí trung tâm cung cấp, không tự đặt giá |
| Trả lời lịch khai giảng, giờ học, địa chỉ cơ sở | Sản phẩm nhận | Theo lịch trung tâm cập nhật |
| Gửi bài kiểm tra trình độ, hẹn lịch kiểm tra | Sản phẩm nhận | |
| Đặt lịch học thử | Sản phẩm nhận | Lịch đổ vào danh sách lead của trung tâm |
| Xin giảm giá ngoài bảng, khiếu nại, hoàn học phí | Vẫn để người | Chuyển tư vấn viên |
| Phụ huynh muốn nói chuyện với người, ca hỏi khó | Vẫn để người | 30% số cuộc (900/tháng); ca tối được trả lời vào sáng hôm sau, nói trước với trung tâm |
| Chốt đăng ký, thu học phí, gọi lại sau buổi học thử | Vẫn để người | Đây là việc bán hàng của trung tâm |

## Định nghĩa một job

- Một job là: một cuộc hội thoại tư vấn mà trợ lý trả lời xong và đóng lại không chuyển tư vấn viên: sau câu trả lời cuối của trợ lý, phụ huynh không yêu cầu gặp người trong 24 giờ.

| Phép kiểm | Trả lời |
|---|---|
| Khách có coi đó là giá trị không (không phải "một lần gọi API")? | Có: đó là đúng việc tư vấn viên ca tối đang được trả lương để làm; một cuộc gồm khoảng 8 lượt gọi mô hình nhưng chỉ tính là 1 job |
| Đếm tự động được không? Đếm bằng gì? | Được: log hội thoại Zalo OA và fanpage có cờ "chuyển người"; job = cuộc có cờ đó vẫn tắt sau 24 giờ kể từ tin nhắn cuối |
| Viết thành câu chặt được không? | Được: "sau câu trả lời cuối của trợ lý, phụ huynh không yêu cầu gặp người trong 24 giờ", cùng kiểu với Intercom tính outcome khi khách không hỏi thêm sau câu trả lời |
