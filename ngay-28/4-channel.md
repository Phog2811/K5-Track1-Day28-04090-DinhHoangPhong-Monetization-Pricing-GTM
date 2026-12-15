# Trạm 4 · Gặp khách ở đâu (ô 3)

Cách làm: [docs/06](../docs/06-tram-4-gap-khach-o-dau.md). Người mua là giám đốc trung tâm, nên pain moment là lúc **họ** đau, không phải lúc phụ huynh nhắn tin.

## Pain moment

| Phần | Của bạn |
|---|---|
| Mấy giờ | 8h sáng thứ Hai, ngay sau cuối tuần (45% tin nhắn tư vấn rơi vào 18h–23h và cuối tuần) |
| Khách đang làm gì | Giám đốc trung tâm xem lại lead cuối tuần và thấy hàng chục tin nhắn hỏi học phí, lịch học thử từ tối thứ Bảy, Chủ nhật chưa ai trả lời, vài phụ huynh đã đăng ký học thử ở trung tâm khác |
| Đang nhìn vào app, kênh nào | Màn hình máy tính ở văn phòng trung tâm: phần mềm quản lý trung tâm EduManager (mục lead, lịch học thử) và trang quản trị Zalo OA |

## Điểm nhúng

- Sản phẩm nằm ở: một tiện ích "Trợ lý tư vấn buổi tối" bật bằng một nút trong mục quản lý lead của EduManager, nối vào Zalo OA và fanpage sẵn có của trung tâm; lịch học thử trợ lý đặt đổ thẳng vào danh sách lead của EduManager. Không phải website riêng.

## Tiền nuôi kênh

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Doanh thu một khách mỗi tháng | 12.390.000đ | channel, B13 |
| Doanh thu một khách mỗi tháng (USD) | 476,5 USD | channel, B14 |
| Ngân sách CAC | 102.799.296đ (doanh thu × biên × 12 tháng) | channel, B16 |
| Chi phí thật để có một khách bằng người đi bán | 25.000.000đ | channel, B6 |
| Ngân sách CAC ÷ chi phí thật (lần) | 4,1 lần | channel, B17 |
| Biên lãi gộp nếu chia doanh thu cho đối tác | 55,9% | channel, B18 |

- Kết luận vùng chết: Doanh thu một trung tâm 476,5 USD/tháng nằm trong vùng chết 50–1.000 USD (`channel!B24` báo "Trong vùng chết"): quá đắt để chủ trung tâm tự đăng ký trên mạng rồi tự cài, mà cũng chỉ vừa đủ nuôi người đi bán; ngân sách CAC gấp 4,1 lần 25 triệu chỉ đúng nếu trung tâm ở lại đủ 12 tháng, điều chưa có dữ liệu, và mỗi trung tâm phải ứng trước 25 triệu tiền mặt, hoàn vốn khoảng 2,9 tháng lãi gộp (nháp `channel!H18`).

## Kênh 90 ngày

Đúng 1 kênh.

- Kênh: Partner-led
- Lý do bằng số: Ở 476,5 USD/tháng (vùng chết), đi bán trực tiếp cần ứng 25 triệu mỗi trung tâm, tức 750 triệu cho 30 trung tâm, trước khi biết khách có ở lại 12 tháng không; EduManager đã có 1.200 trung tâm và đang đứng đúng màn hình lúc 8h sáng thứ Hai, chi phí kênh chỉ phát sinh khi có doanh thu (30%), biên sau chia còn 55,9%, mục tiêu đàm phán xuống 20% để biên đạt 61,4% (nháp `channel!H17`).
- Tên công ty đối tác: EduManager (tên giả trong Đề bài A), phần mềm quản lý trung tâm có 1.200 trung tâm đang dùng
- Đối tác được gì ngoài hoa hồng: Một tính năng mới không phải tự xây (trực tin nhắn tối, cuối tuần) giúp giữ chân khách của họ; lịch học thử tự đổ vào module lead nên trung tâm mở EduManager nhiều hơn; báo cáo tháng (lịch học thử, đăng ký) hiện ngay trong EduManager
- Nếu họ bỏ mình ngày mai, họ mất gì: Mất khoảng 3,7 triệu/tháng mỗi trung tâm đang dùng (30% của 12,39 triệu), mất tính năng mà khách của họ đã quen nên phải tự xây lại hoặc nghe khách phàn nàn; rủi ro thật là EduManager tự làm chatbot riêng, nên hợp đồng cần độc quyền 12 tháng và dữ liệu cấu hình (bảng học phí, kịch bản) thuộc trung tâm

## Kế hoạch 90 ngày

| Chặng | Mục tiêu bằng số | Người chịu trách nhiệm | Làm gì, thu dữ liệu hay chỉ số gì |
|---|---|---|---|
| Tháng 1 · học sâu với ít khách, làm tận tay | 5 trung tâm do EduManager giới thiệu chạy thử miễn phí 30 ngày | Đinh Hoàng Phong (founder) đi gặp, tự cài và tự đọc 150 cuộc QA mỗi trung tâm; 1 đầu mối phía EduManager chọn 5 trung tâm | Thu containment thực tế từng trung tâm (so ngưỡng 54%), lý do chuyển người, số lịch học thử ngoài giờ, tỷ lệ retry thật (đang giả định 8%), câu trung tâm hỏi trước khi trả tiền |
| Tháng 2–3 · nhân rộng qua kênh đã chọn | 30 trung tâm trả tiền qua EduManager | Đinh Hoàng Phong + đầu mối EduManager | Nút bật trong mục lead và webinar EduManager cho 1.200 trung tâm; đèn báo sớm (Day 27): tỷ lệ giới thiệu → chạy thử ≥ 30%, chạy thử → trả tiền ≥ 50%, containment mỗi trung tâm ≥ 60% trong 2 tuần đầu |
| Tháng 4 trở đi · chỉ mở rộng sau khi thắng rõ một ngách | Chỉ mở rộng khi có ≥ 25 trung tâm tiếng Anh trả tiền, rời bỏ dưới 5%/tháng, biên lãi gộp ≥ 60% | Đinh Hoàng Phong | Điều kiện đạt thì mới xét ngách kế (trung tâm toán, kỹ năng trong EduManager) hoặc kênh thứ hai; chưa đạt thì ở lại sửa containment và giá |
